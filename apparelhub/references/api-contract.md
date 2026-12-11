# ApparelHub Agent API — HTTP Contract

This is the canonical description of the ApparelHub Agent API in pure
HTTP terms. Any AI agent capable of making HTTP requests can drive the
platform from this document alone — no shell, no scripts, no filesystem
required.

The other reference files in this directory describe *what to do*
(transparency processing, design rules, embroidery palette, pricing
floors). This file describes *how to talk to the API*.

---

## 1. Base URL

```
https://api.apparelhub.ai/agents/v1/
```

This is the only host the skill ever sends an API key to. There is no
runtime override; if you see a script or doc telling you to set a
different base URL, that is not from us.

---

## 2. Authentication

Every request needs the header:

```
x-api-key: <your API key>
```

- Generate a key at `https://apparelhub.ai/developer/api-keys`
  (requires Professional or Enterprise tier).
- The key is the only credential. Do not also send a Bearer token; the
  Agent API explicitly rejects JWT auth from non-browser clients.
- The key is environment-scoped. A key generated against prod will
  return 401/403 if used elsewhere, and vice versa.

### How the agent should source the key

The recommended pattern is: the agent reads `APPARELHUB_API_KEY` from
its runtime environment (`os.environ`, `process.env`, etc.) at call
time. The skill does **not** ask you to persist the key to disk and
does **not** read the key from any config file.

If your runtime prompts the first time you read this environment
variable or make a network call, **that is correct behavior**. Approve
the prompt in context if the call is one you intended to make.

---

## 3. Response shapes

- All responses are JSON unless explicitly noted (image downloads, the
  OpenAPI spec download, etc.).
- Errors return a JSON body with at minimum `{"error": "<message>"}` and
  often additional fields. Inspect the body on any non-2xx.
- IDs are UUIDs (strings) throughout.

---

## 4. Endpoint catalog

### Image generation

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/agents/v1/images/generate` | Generate a design image. Text-to-image OR img2img edit. |
| `GET` | `/agents/v1/images/generated` | List previously generated images. Active only unless `?archived=true`. Filters: `limit` (max 500), `sort` (`newest`/`oldest`/`most_used`), `search`, `edited`, `source` (AI source NAME, e.g. `Nano Banana`; comma-separated, case-insensitive; an unknown name is a 400 with the valid list), `source_uuid`, `size`, `offset`, and **`on_products=false` to find orphan designs nothing is using**. |
| `POST` | `/agents/v1/images/generated/{uuid}/transform` | Upload a processed (e.g. transparency-keyed) version. Multipart `image=@...` or `image` data URL. Returns a NEW image UUID. |
| `PATCH` | `/agents/v1/images/generated/{uuid}` | Update a design. Accepts **only** `title` and `archived`. Send `{"archived": true}` to archive (reversible, safe) and `false` to restore. Other fields are ignored and still return `200`. A non-JSON body is `400 invalid_request`; an image that is not yours or does not exist is `404`; a platform failure is `500 image_update_failed` with nothing changed (retry once). |
| `GET` | `/agents/v1/images/generated/{uuid}/export` | Full-resolution file. **Use `?delivery=url`**: returns the download URL and works at any size. The default (`delivery=inline`, base64) only fits up to 4 MiB; larger images answer `413 export_too_large` with the same URL in `data` (see `error-handling.md`). |
| `DELETE` | `/agents/v1/images/generated/{uuid}` | Permanently delete a design and its files. Irreversible. Returns `409 image_in_use` (with the blocking `products[]`) if a live product uses it; archive it instead. |

**`POST /images/generate` request body**:

```json
{
  "prompt": "vector flat illustration saguaro cactus silhouette on solid bright green background #00FF00",
  "source": "Nano Banana",
  "size": "1024x1024"
}
```

- `source` is the model NAME as a string: `"Nano Banana"`, `"Seedream 4.0"`, `"Seedream 4.5"`, `"OpenAI"`, `"Flux 1.1 Pro"`, `"Flux 2 Pro"`, `"Google Imagen 4"`, `"GPT Image 2"`, `"Grok Imagine"`, `"Wan 2.7"`. **Not** a UUID.
- For img2img edit mode, add `source_image_uuid` (an existing image you generated) OR submit multipart with `images=@/path/to/file.png`. Only `Nano Banana` and `OpenAI` support edit; Replicate-backed models return 422 if you try.
- Optional, text-to-image only: `background_color` (`#RRGGBB` key screen you chose), `intent` (`"all_over"` leaves prompt and background alone), `auto_key` (`false` sends the prompt verbatim and removes nothing), `prompt_improvement` (`"skip"` keeps your wording). With none of them the background is decided from the prompt. See `references/design-rules.md` section 3c.

**What comes back besides the image** (200, 202 and the status poll):

| Block | Read it for |
|---|---|
| `design_intent` | What the platform understood: `background` (`isolated` / `full_scene` / `unknown`), `key_color`, `garment` (`category`, `descriptor`), `source`. Also on `GET /agents/v1/images/generated/{uuid}`. |
| `print_ready` | What was done to the background: `applied`, `reason`, and a `message` when the design is not print-ready. |
| `prompt_improvement` | Advice on the prompt. `applied: true` means the rewritten prompt was generated instead of your wording (only when the prompt named the product). |
| `background_state` | Measured from the stored design: `transparent`, `opaque_box`, `opaque_varied`, `unknown`. Status poll and design reads. |

Uploads carry `upload_assessment` (`has_transparency`, `opaque_uniform_background`, `looks_like_photo`) on the status poll and the design detail. See `references/byo-artwork.md` section 4.

**`POST /images/generated/{uuid}/transform` request**:

Multipart `image` upload, e.g.:

```
Content-Type: multipart/form-data; boundary=...
... boundary line ...
Content-Disposition: form-data; name="image"; filename="design.png"
Content-Type: image/png

<binary png bytes>
```

For HTTP-only agents that cannot do filesystem multipart: the endpoint also accepts a JSON body `{"image_data_url": "data:image/png;base64,..."}` containing the same bytes inline.

### Mockup generation

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/agents/v1/merchandise/product/preview` | Start a mockup job. Returns a `job_uuid`. |
| `GET` | `/agents/v1/merchandise/product/preview/{provider_uuid}/job/{job_uuid}` | Poll job status + retrieve preview URLs. |
| `PATCH` | `/agents/v1/merchandise/product/preview/job/{job_uuid}/archive` | Archive an orphaned job (cleanup). |
| `GET` | `/agents/v1/merchandise/product/preview-jobs/{provider_uuid}` | Paged mockup jobs with their previews (`limit` max 50, `offset`, `previews_per_job` max 10). By default only jobs that already have a preview. **`include_without_previews=true`** also returns jobs with none yet (pending, failed, still rendering) with `total_preview_count: 0` and `previews: []`; same response shape. |
| `GET` | `/agents/v1/merchandise/product/preview/{provider_uuid}/jobs` | Every mockup job for this provider in the workspace, as a plain list. **`200 []` when there are none** (not an error); `404 provider_not_found` only for an unknown provider. |

**Preview request body — the field names matter**:

```json
{
  "merchandise_provider_uuid": "<provider uuid>",
  "generated_image_uuid": "<the transparency-keyed image uuid from /transform>",
  "provider_product_ref_id": "71",
  "templates": [
    {
      "provider_ref_id": "front",
      "area_width": 1800,
      "area_height": 2400,
      "width": 1584,
      "height": 1056,
      "top": 312,
      "left": 108,
      "image_url": "https://...processed-image-url..."
    }
  ],
  "variant_ids": [4016, 4017, 4018, 4019, 4020]
}
```

⚠️ Here the field names are `merchandise_provider_uuid` and
`provider_product_ref_id`. In the **product create** endpoint below, the
same data uses **different names** (`provider_uuid` and `product_ref_id`).
Don't copy field names between phases.

**Polling**:

`status == "completed"` means the mockups are **published**, not merely
rendered: every preview that landed carries a `preview_url` on our CDN by
the time you see that status. While the provider has finished rendering
but publishing is still catching up, the status stays `pending`.

So the rule is the simple one: **poll until `completed`, `failed` or
`expired`.** Checking `preview_url` as well is still correct and costs
nothing, and the packaged `ah_poll_mockup` does it — but it is now a
belt-and-braces check rather than a second gate you have to wait out.

Two consequences worth knowing:

- **Each poll is fast** and stays fast no matter how many mockups the job
  renders. Publishing runs on a background worker, not on your request, so
  a 12-mockup job polls no slower than a 2-mockup one.
- **Abandoning the poll no longer costs you the mockups.** Publishing used
  to happen *on* the poll, so a run that stopped polling left its mockups
  unpublished forever. It now finishes on its own.

A `completed` job can still be a **partial** set: if some camera angles
failed to download, the job completes with the ones that succeeded and
`failure_reason` says which are missing. Four usable mockups beat
withholding everything, so treat `completed` as "this is what you get",
not "all six arrived".

Reasonable polling parameters: 8-second interval, 30-minute total budget.
The budget is a cap, not an expectation — most jobs finish in well under a
minute. Transient HTTP 502/503/504/429 from the job endpoint are worth
retrying (~5 consecutive) rather than treating as failure.

> Older notes describe a "two-phase completion gate" with a gap of 20+
> minutes between `completed` and a populated `preview_url`. That gap came
> from publishing happening on the poll itself: nothing advanced until
> somebody polled again. It no longer applies.

### Product creation

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/agents/v1/product/create` | Create the product shell. |
| `POST` | `/agents/v1/product/{uuid}/variants` | Add ONE variant per call (no batch endpoint). |
| `PATCH` | `/agents/v1/product/{uuid}` | Update the product, including its listing imagery (`gallery_images`, `display_image`). Shape below. |
| `DELETE` | `/agents/v1/product/{uuid}` | Hard delete (cascades to variants). |
| `GET` | `/agents/v1/product/{uuid}` | Inspect. |
| `GET` | `/agents/v1/product` | List products (active unless `archived=true`). **`search`** filters by a case-insensitive match on the product name or description (`q` and `name` are aliases; max 200 characters, else `400 invalid_search`). A search with no match is an empty list, never the whole catalog. Use it to confirm a create landed before retrying a create that timed out or was rate limited. |
| `GET` | `/agents/v1/product/{uuid}/provider-options` | List the variant matrix the provider exposes. |

**`POST /product/create` request body** — these field names silently
break products if you use the wrong ones:

```json
{
  "name": "Saguaro Sunset Tee",
  "description": "...",
  "generated_image_uuid": "<the transparency-keyed image uuid>",
  "preview_job_uuid": "<the job uuid from the mockup phase>",
  "provider_uuid": "<provider uuid>",
  "product_ref_id": "71",
  "price": 27.99,
  "print_data": [
    {
      "provider_ref_id": "front",
      "area_width": 1800,
      "area_height": 2400,
      "width": 1584,
      "height": 1056,
      "top": 312,
      "left": 108,
      "image_url": "https://...processed-image-url..."
    }
  ]
}
```

The four field-name gotchas:

| Wrong (mockup endpoint name) | Right (create endpoint name) |
|---|---|
| `merchandise_provider_uuid` | `provider_uuid` |
| `provider_product_ref_id` | `product_ref_id` |
| `retail_price` | `price` |
| (mockup uses `templates`) | (create uses `print_data`) |

`product_ref_id` must be a STRING. Even if the catalog returned it as a
number, pass it as `"71"` not `71`. `provider_product_ref_id` in the
mockup endpoint is also a string.

### Variants

```json
POST /agents/v1/product/{product_uuid}/variants
{
  "name": "Black",
  "price": 27.99,
  "color": "Black",
  "size": "S",
  "provider_variant_id": 4016
}
```

One request per variant. There is no bulk endpoint.

**Without variants, sync to fulfillment fails** with `400 "No valid
variants found to sync"`. Add every color × size combo BEFORE syncing.

### Product listing imagery

`GET /agents/v1/product/{uuid}` returns the current imagery:

```json
{
  "display_image": "https://cdn.apparelhub.ai/.../black-front.png",
  "images": [
    {
      "url": "https://cdn.apparelhub.ai/.../black-front.png",
      "source": "mockup",
      "ai_generated": false,
      "preview_uuid": "<preview_uuid>",
      "image_uuid": null,
      "thumbnail_url": "https://cdn.apparelhub.ai/.../black-front-thumb.png",
      "added_at": "2026-08-20T14:02:11Z",
      "alt": "Black tee, front"
    }
  ],
  "images_version": 7,
  "gallery_images": ["https://cdn.apparelhub.ai/.../black-front.png"]
}
```

- **`images`** is the gallery, in listing order. Read this one.
- **`images_version`** is an integer that increments on every gallery write — the
  optimistic-concurrency token.
- **`gallery_images`** (read side) is a flat array of URL strings, same order.
  **Deprecated**, kept for back-compat; it carries no `source` / `ai_generated`, so
  it cannot distinguish a mockup from a print file.

`PATCH /agents/v1/product/{uuid}` writes it:

```json
{
  "gallery_images": [
    "https://cdn.apparelhub.ai/.../black-front.png",
    { "url": "https://cdn.apparelhub.ai/.../studio.jpg",
      "source": "upload",
      "ai_generated": false }
  ],
  "display_image": "https://cdn.apparelhub.ai/.../black-front.png",
  "expected_images_version": 7
}
```

| Field | Notes |
|---|---|
| `gallery_images` | Bare URL strings OR objects (`{url, source, ai_generated}`), mixed freely. ⛔ **REPLACE in the order given — not a merge.** To add one image, read the current list, append, send the whole thing. `null` resets the gallery to the product's mockups. |
| `display_image` | The cover. Independent of order. Auto-inserted into the gallery if absent. If you replace the gallery and omit the current cover, **the cover follows to the new first image**. |
| `expected_images_version` | Optional. Mismatch → `409` (below). Send it whenever the list you are writing came from a list you read. |

`source` values: `mockup`, `upload`, `ai_mockup`, `print_file`, `unknown`.
`ai_generated` is tri-state — `true` / `false` / `null` (unknown, **not** no).

Limits: max **20** images per product, **512** characters per URL, deduplicated by
URL (a repeat collapses silently rather than erroring).

Version conflict:

```json
409 {
  "error_code": "images_version_conflict",
  "current_version": 9,
  "expected_version": 7
}
```

Re-read the product, reapply your intent to the CURRENT gallery, and write again.
Do not retry the same body.

⛔ **`print_data[].image_url` is the PRINT FILE** (manufacturing) and is untouched by
any of the above. An image with `source: "print_file"` is excluded from channel sync
unless it is the product's only image. Full contract, ordering rules and channel
caps: `references/product-imagery.md`.

### Stores and sync

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/agents/v1/store` | List the user's stores. |
| `GET` | `/agents/v1/store/{uuid}` | Inspect one store (integrations, settings). Each entry in `providers` carries `connection_state` and **`reconnect_required`**: when it is `true`, the provider refused the stored credential and the merchant must reconnect (start the connect flow again; retrying cannot fix it). |
| `GET` | `/agents/v1/store/{store_uuid}/merchandise_provider/{provider_uuid}/products` | Read the products that ALREADY EXIST at the store's connected Printful account (read-only). See `references/catalog-import.md` section 10. |
| `POST` | `/agents/v1/store` | Create a store: body `{"name": "Acme Apparel"}`. `name` is trimmed and must not be empty, or the call returns `400 store_name_required`. Only create one when the user asks for a new store. |
| `POST` | `/agents/v1/store/create/merchandise_provider/{provider_uuid}` | Start connecting a fulfillment provider. Send `{"store_uuid": "<store_uuid>"}` to connect INTO an existing store (recommended whenever the account has one). Without `store_uuid` it creates a store first and then needs a non-empty `name` (the field is `name`, not `store_name`). See `references/error-handling.md` section 2e-bis. |
| `GET` | `/agents/v1/store/{uuid}/products` | List products on a store. Supports `?fields=...` for sparse payloads. |
| `POST` | `/agents/v1/store/{uuid}/products` | Add products to a store: body `{"product_uuids": [...]}`. |
| `DELETE` | `/agents/v1/store/{uuid}/products/{product_uuid}` | Remove a product from a store. |
| `POST` | `/agents/v1/store/{uuid}/products/{product_uuid}/sync?target=merchandise` | Sync to fulfillment provider (Printful / Printify). |
| `POST` | `/agents/v1/store/{uuid}/products/{product_uuid}/sync?target=ecommerce&integration_uuid=<integration_uuid>` | Sync to sales channel (Shopify / WooCommerce / Wix). |
| `DELETE` | `/agents/v1/store/{uuid}/products/{product_uuid}/sync?target=merchandise` | Unsync from fulfillment. |
| `DELETE` | `/agents/v1/store/{uuid}/products/{product_uuid}/sync?target=ecommerce&integration_uuid=<integration_uuid>` | Unsync from sales channel. |
| `GET` | `/agents/v1/store/{uuid}/audit-log` | Compliance trail. Supports `?action=...` filtering. |
| `POST` | `/agents/v1/store/{uuid}/ecommerce/integration/{integration_uuid}/catalog/import` | Start a catalog import: bring the merchant's EXISTING channel listings in as read-only tracked listings. `202` with the `run` to poll. See `references/catalog-import.md`. |
| `GET` | `/agents/v1/store/{uuid}/catalog/runs/{run_uuid}` | Catalog-import run status + counts. |
| `GET` | `/agents/v1/store/{uuid}/catalog` | Tracked listings (`scope=all\|external\|ours`, `integration`, `include_removed`, `limit`, `offset`) plus each channel's `catalog_read` and `last_run`. |

**Default sales-channel sync to DRAFT** when supported (e.g. Shopify).
Push as `?listing_state=draft` (or omit — draft is the default). Only
push as `active` when the user explicitly says "make it live."

### Orders and fulfillment

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/agents/v1/orders` | List recent orders. |
| `POST` | `/agents/v1/orders` | Create an order. `order_type: "product"` (made and shipped; needs `recipient` with `state_code`/`country_code` and `items[].variant_uuid`) or `"manual"` (the default: bookkeeping only, never fulfilled; items `{name, quantity, price}`). Not `shipping_address`. See `references/orders-and-fulfillment.md` §1b. |
| `GET` | `/agents/v1/orders/{uuid}` | Inspect one order. |
| `POST` | `/agents/v1/orders/{uuid}/approve` | Approve a held order. |
| `POST` | `/agents/v1/orders/{uuid}/submit-fulfillment` | Submit an order to its fulfillment provider (send `{}`). Also recovers a provider-failed order (`needs_attention.recovery_action` = `resubmit_to_fulfillment`) by confirming the SAME provider order again: `200` with `resubmitted: true`, or `502 provider_resubmit_refused` (do not loop). See `references/orders-and-fulfillment.md` §7. |
| `POST` | `/agents/v1/orders/{uuid}/confirm` | Confirm a draft order with its provider (starts production; on Toolbox POD this is what pays). Accepts a provider-failed order too, with the same resubmit semantics as `submit-fulfillment`. |
| `POST` | `/agents/v1/orders/{uuid}/cancel` | Cancel an order. |
| `POST` | `/agents/v1/orders/{uuid}/reroute` | Move an order held as `destination_unsupported` to `hold_details.suggested_reroute.product_uuid` (body `{"product_uuid"}`). Only within the order's own storefront; 409 otherwise. See `references/orders-and-fulfillment.md` section 5b. |
| `POST` | `/agents/v1/orders/sync` | Import missed orders from connected Shopify shops (scoped: post-connect, not cancelled/fulfilled) and refresh provider statuses. Optional `{store_uuid}`. Read `shopify[]` + `errors[]`. |
| `POST` | `/agents/v1/orders/{uuid}/link-ecommerce-order` | Link a manual ApparelHub order to a storefront order. |

Payment authority rules live in `references/orders-and-fulfillment.md`.

### Analytics (read-only; `advanced_analytics` tier gate)

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/agents/v1/analytics/summary` | Headline KPIs + prior-period deltas. |
| `GET` | `/agents/v1/analytics/timeseries` | KPI series by `interval` (day/week/month). |
| `GET` | `/agents/v1/analytics/breakdown` | Aggregates by `dimension` (product_type/sales_channel/fulfillment_provider/product/variant/hold_reason). |
| `GET` | `/agents/v1/analytics/ops` | Fulfillment velocity + hold/cancel/refund rates. |
| `GET` | `/agents/v1/analytics/export` | CSV (`report` = summary/timeseries/breakdown/ops/orders). |
| `GET` | `/agents/v1/analytics/portfolio` | Per-client (per-workspace) roll-up — agency (Enterprise) accounts only. |

Shared params `start`/`end`/`store`/`currency` (+ `?workspace=`). All six return
`403 feature_unavailable` (`feature: advanced_analytics`) below Professional;
`portfolio` additionally `403`s (`feature: client_portfolio`) for non-agency
accounts. Currencies are segmented, never summed; margins cover only cost-known
orders (`margin_coverage`). Full contract in `references/analytics.md`.

### Garment catalog

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/agents/v1/merchandise/{provider_uuid}/products` | Browse the catalog. Supports `?fields=` to trim payload. |
| `GET` | `/agents/v1/merchandise/{provider_uuid}/product/{product_ref_id}` | Full detail for one garment, including the variant matrix. |

### Merchandise connections (per-user PATs)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/agents/v1/store/{uuid}/merchandise_provider/{provider_uuid}/connect-pat` | Connect a Printify PAT or Gelato key. Not for sign-in providers (Printful, Toolbox POD), which connect through `store/create/merchandise_provider`. |
| `DELETE` | `/agents/v1/store/{uuid}/merchandise_provider/{provider_uuid}/connection` | Disconnect. |
| `GET` | `/agents/v1/store/{uuid}/merchandise_provider/{provider_uuid}/connection/health` | Health-check the connection. Toolbox POD returns itemised `checks` and merchant-ready `fixes[]` (`references/toolbox-pod.md` section 7). |

### Membership (read-only)

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/agents/v1/membership` | Current tier, features, usage quotas. Also `billing_provider` and a `billing` block (same shape as below). |
| `GET` | `/agents/v1/membership/billing-route` | Where a payment action for this account must go. |

**Some accounts cannot be upgraded through this API at all.** Merchants who
installed from the Shopify App Store pay through Shopify's own hosted plan page,
so plan selection is not an API call you can make on their behalf:

```json
{ "provider": "shopify",
  "checkout_url": "https://admin.shopify.com/store/<shop>/charges/<app>/pricing_plans",
  "shop_domain": "cool-shop.myshopify.com",
  "reason": "billing_provider_shopify" }
```

- `provider: "stripe"` is the ordinary path. Nothing changes for you.
- `provider: "shopify"` means: do **not** try to start, change, or pay for a
  subscription. Give the merchant the `checkout_url` and let them complete it in
  their Shopify admin.
- `checkout_url` can be `null` even when the provider is Shopify. That still
  means Shopify. Tell them to open their Shopify admin; never fall back to
  suggesting a payment page on apparelhub.ai.

`GET /agents/v1/pricing` returns `sellable_by` per tier (`["stripe"]`,
`["shopify"]`, or both). A tier that does not list the merchant's provider
cannot be bought by them, so do not offer it.

### OpenAPI spec

```
GET /agents/v1/openapi.json
```

Authoritative reference for every endpoint, every field. Fetch any time
you're unsure about a field name or response shape. Renderable in any
Swagger viewer.

---

## 4b. Workspace scoping (enterprise accounts)

On Enterprise (agency) accounts the account is divided into isolated
**workspaces**, and every request acts within ONE active workspace. Most
accounts have a single Default workspace and can ignore this.

- **Discover workspaces.** `GET /agents/v1/workspaces` →
  `{workspaces:[{uuid,name,is_default}], active_workspace, key_scope}`. Resolve a
  workspace name → uuid here (the user names a client, e.g. "Acme Co"; you need its uuid),
  then scope with `?workspace=`. A scoped key lists only its scoped workspace(s),
  each with the key's role, in `key_scope.workspaces` (`[{workspace_uuid, role}]`).
- **Active workspace.** No param means the account's **Default** workspace.
  `?workspace=<workspace_uuid>` on any list / get / create call targets a
  specific one (combines with `?limit=`, `?fields=`, etc.).
- **A bad `?workspace=` fails the whole request** (no silent fallback): an
  unknown uuid returns `404 {"error":"workspace_not_found"}`; a
  real-but-inaccessible workspace returns `403 {"error":"workspace_forbidden"}`.
- **Response fields tell you where an asset lives (Model A).** Products and
  generated images carry a `workspaces` array
  (`[{"uuid","name","is_default"}, ...]`) — every workspace the asset belongs to
  (via store association, or its home workspace if storeless). Stores carry
  single `workspace_uuid` / `workspace_name` / `workspace_is_default`.
- **Workspace-scoped keys.** A key can be scoped to one OR MORE workspaces (each
  with a role); it rejects any `?workspace=` outside that set
  (`403 workspace_forbidden`) and a role lacking a capability returns
  `403 {"error":"forbidden","capability":"design.generate"}` on image generation.

```bash
curl -sS "https://api.apparelhub.ai/agents/v1/store?workspace=<workspace_uuid>" \
  -H "x-api-key: $APPARELHUB_API_KEY"
```

Full detail (Model A visibility, scoped keys, worked curls): `references/workspaces.md`.

---

## 5. Status-code semantics

| Code | Meaning | Action |
|---|---|---|
| 200 / 201 / 204 | Success | Parse the body if present. |
| 400 | Malformed request | The body usually names the offending field. Common cause: wrong field name (see §4 gotchas). |
| 401 | Missing or invalid API key | Verify the key, check the environment scoping. Don't retry without fixing. |
| 403 | Key present but lacks scope (e.g., USER key hitting `/admin/*`); `workspace_forbidden` (targeting a workspace this key/user can't act in); `forbidden` + `capability` (a workspace-scoped key's role lacks the op) | Tell the user; do not retry with a different key or workspace. |
| 404 | Resource doesn't exist; `workspace_not_found` (a bad `?workspace=` uuid — see §4b) | Verify the UUID. May indicate a race with a delete from another session. |
| 409 | Conflict (e.g., `shopify_auth_revoked`, `order_linked_to_sales_channel`, `sales_channel_uniqueness`) | The body explains. Do not bulldoze; surface to the user. |
| 422 | Semantic rejection (e.g., Replicate-backed source on the edit endpoint) | The body names the constraint. |
| 429 | Rate limited | Back off (exponential, ≥1s) and retry. |
| 502 / 503 / 504 | Transient gateway issue | Retry up to ~5 times; if persistent, surface to the user. |

---

## 6. Multipart upload conventions

The transform endpoint is the only place the platform expects multipart
input. Three valid ways to deliver the bytes:

### 6a. Multipart from disk (shell-bound agents)

```
curl -sS -X POST https://api.apparelhub.ai/agents/v1/images/generated/<uuid>/transform \
  -H "x-api-key: $APPARELHUB_API_KEY" \
  -F image=@/path/to/transparent.png
```

### 6b. Multipart from in-memory bytes (HTTP-only agents)

Send a `multipart/form-data` body with one part named `image`, content
type `image/png` (or `image/jpeg`), the binary bytes as the body of that
part. Any HTTP library exposes this as `files={"image": bytes_io}` or
equivalent.

### 6c. Data URL fallback (agents that can't do multipart)

```
POST /agents/v1/images/generated/<uuid>/transform
Content-Type: application/json
x-api-key: <key>

{ "image_data_url": "data:image/png;base64,iVBORw0KGgo..." }
```

Useful for tool-calling agents whose function definition only supports
JSON-shaped arguments.

---

## 7. Idempotency notes

- Mockup job creation (`POST /merchandise/product/preview`) is **not**
  idempotent — calling it twice with the same body produces two jobs.
  Capture the `job_uuid` from the first response and reuse it.
- Variant creation is not idempotent — calling it twice with the same
  `provider_variant_id` creates two variants on the same product. Track
  what you've added.
- Sync endpoints are idempotent — re-syncing an already-synced product
  updates the existing listing rather than creating a duplicate.
- Cancel and disconnect endpoints are idempotent — calling on an
  already-cancelled order or already-disconnected integration returns 200
  with a "nothing to do" message.

---

## 8. Versioning

The Agent API path is `/agents/v1/`. Backwards-incompatible changes
introduce `/v2/` rather than breaking `v1/` consumers. The skill's
v2.0 release does NOT correspond to an API version bump; the underlying
Agent API is still `v1`.

---

## 9. Quick links

- API docs (browser, requires auth): `https://apparelhub.ai/developer/api-docs`
- OpenAPI spec (JSON, authed): `https://api.apparelhub.ai/agents/v1/openapi.json`
- API keys: `https://apparelhub.ai/developer/api-keys`
- Product manager: `https://apparelhub.ai/merchandise/my-products`
- Stores: `https://apparelhub.ai/stores`
- Orders: `https://apparelhub.ai/orders`
