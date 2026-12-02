# Catalog import — bring in what the merchant already sells

Most established sellers arrive with a catalog already live on a sales channel,
built long before ApparelHub. Everything else in this skill only sees products
ApparelHub made. Catalog import closes that gap: it reads the merchant's
existing listings off a connected channel and keeps them as **tracked
listings**, so you can see and reason about their whole catalog.

> **Say this to the merchant BEFORE you start an import, every time:**
> it changes nothing on their store, and those products keep being fulfilled
> exactly as they are today. ApparelHub only reads.

---

## 1. What a tracked listing is, and is not

| It IS | It is NOT |
|---|---|
| A read-only mirror of a listing on the channel: title, description, price, currency, status, SKUs, variants, the channel's own image URL | An ApparelHub product. You cannot sync it, price-cascade it, edit it, or put it on a fulfillment provider |
| Refreshed every time you import again | Written back to the channel. Nothing is ever pushed to the merchant's store from this path |
| Linked to its product when ApparelHub created it (`made_in_apparelhub: true`, `product_uuid`) | Duplicated. A listing ApparelHub made is recognised and linked, not imported a second time |
| Kept when it leaves the channel, stamped `removed_at` | Deleted. Removed listings are hidden by default, never thrown away |

Images are the channel's own URLs, referenced rather than copied.

**Fulfilment is untouched until you bind.** Orders for the merchant's own
products keep going wherever they go today. Once the catalog is imported, those
orders are *recorded* in ApparelHub with `fulfilled_by: "merchant"`, so you can
read every order from one place; see "Orders fulfilled by the merchant's store"
in `orders-and-fulfillment.md`. To have ApparelHub make one, bind it to an
ApparelHub product (section 8).

---

## 2. Which channels

Catalog import works where the channel reports **`catalog_read: true`**:
**Shopify, WooCommerce, Wix and TikTok Shop**. Any other channel is refused with
`409 catalog_read_unsupported`; tell the merchant it is not available for that
channel yet rather than retrying.

Two places report it:

- `GET /agents/v1/store/{store_uuid}`: each entry in `active_integrations`
  carries `capabilities.catalog_read` (and the integration `uuid` you need).
- `GET /agents/v1/store/{store_uuid}/catalog`: its `channels` list carries
  `catalog_read` and `last_run` for every connected channel, even before any
  import has run.

---

## 3. The workflow

Use it when an established seller wants to see or manage what they already
sell ("what's in my shop?", "bring my existing products in", "which of my
listings did you make?").

1. **Find the integration.** `GET /store/{store_uuid}`, pick the channel in
   `active_integrations`, check `capabilities.catalog_read` is `true`, keep its
   `uuid`.
2. **Tell the merchant** it changes nothing on their store and their products
   stay fulfilled as today.
3. **Start the import.**
   `POST /store/{store_uuid}/ecommerce/integration/{integration_uuid}/catalog/import`
   → `202 {"run": {"uuid": "...", "status": "queued", ...}, "message": "..."}`.
   No body is needed.
4. **Poll the run** every few seconds until `status` is `completed` or
   `failed`: `GET /store/{store_uuid}/catalog/runs/{run_uuid}`.
5. **Read the result** with `scope=external` to see the merchant's own
   products (the ones ApparelHub did not create):
   `GET /store/{store_uuid}/catalog?scope=external`.

```bash
curl -s -X POST "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/ecommerce/integration/<integration_uuid>/catalog/import" \
  -H "x-api-key: $APPARELHUB_API_KEY"

curl -s "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/catalog/runs/<run_uuid>" \
  -H "x-api-key: $APPARELHUB_API_KEY"

curl -s "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/catalog?scope=external&limit=100" \
  -H "x-api-key: $APPARELHUB_API_KEY"
```

**Multi-workspace (agency) accounts:** every call above is scoped to the
request's active workspace, which is the Default one unless you pass
`?workspace=<workspace_uuid>`. Add it to all three calls when the store lives
in another workspace. If you forget, you get `409 wrong_workspace` with
`retry_with.workspace`; retry the same call with that value (see
`references/workspaces.md`).

**Re-running is safe.** A second import updates what is there and never
duplicates. Listings that have left the channel since the last import get
`removed_at` set.

---

## 4. The run

`GET /store/{store_uuid}/catalog/runs/{run_uuid}` →

```json
{"run": {
  "uuid": "...", "integration_uuid": "...",
  "status": "running",
  "pages": 3, "seen": 150, "created": 140, "updated": 0,
  "ours": 10, "removed": 0, "images_fetched": 40,
  "error": null,
  "started_at": "2026-10-22T12:00:00", "finished_at": null
}}
```

| Field | Meaning |
|---|---|
| `status` | `queued` → `running` → `completed` or `failed` |
| `seen` | Listings read from the channel so far |
| `created` / `updated` | New tracked listings / ones refreshed from an earlier import |
| `ours` | Listings ApparelHub created, linked to their product |
| `removed` | Listings that left the channel since the last import |
| `images_fetched` | Listings whose image had to be looked up separately (capped per run; a later import fills in more) |
| `error` | Why a `failed` run stopped. `null` otherwise |

**A failed run is stated, never silent.** What was read before it stopped is
kept, and **nothing is marked removed on a partial pass**, so a failure can
never make listings look like they vanished. Report the `error`, fix the cause
(most often: reconnect the channel), and import again.

---

## 5. Reading the catalog

`GET /store/{store_uuid}/catalog`

| Param | Values |
|---|---|
| `integration` | One channel's integration uuid (optional) |
| `scope` | `all` (default), `external` (only listings ApparelHub did not create), `ours` (only ones it did) |
| `include_removed` | `true` to include listings that have left the channel |
| `workspace` | Workspace uuid, on agency accounts when the store is not in the Default workspace (applies to all three endpoints) |
| `limit` / `offset` | `limit` 1 to 500 (default 100), `offset` 0 or more |

Response:

```json
{
  "listings": [{
    "uuid": "...", "integration_uuid": "...", "channel": "WooCommerce",
    "external_id": "...", "title": "...", "description": "...",
    "image_url": "https://shop.example.com/...",
    "price": 24.99, "currency": "USD",
    "channel_status": "live",
    "product_sku": "...",
    "variants": [{"external_variant_id": "...", "sku": "...", "title": "...", "price": 24.99}],
    "made_in_apparelhub": false, "product_uuid": null,
    "first_seen_at": "...", "last_seen_at": "...", "removed_at": null
  }],
  "total": 1, "limit": 100, "offset": 0,
  "channels": [{"integration_uuid": "...", "channel": "WooCommerce", "catalog_read": true, "last_run": {"...": "..."}}]
}
```

`channel_status` is `live`, `draft`, `archived` or `unknown`. Page with
`offset` until you have `total`.

---

## 6. Refusals

| Status | `error` | What to do |
|---|---|---|
| `404` | `store_not_found` / `integration_not_found` | Wrong store, or that channel is not connected to this store. Re-read `GET /store/{store_uuid}` |
| `404` | `run_not_found` | The run uuid is not on this store |
| `409` | `wrong_workspace` | The store is in another workspace. Retry the same call with `?workspace=` set to `retry_with.workspace` |
| `409` | `import_in_progress` | An import for this channel is already running. The body includes that `run`: **poll it, do not start another** |
| `409` | `integration_inactive` | The channel is disconnected. Ask the merchant to reconnect it, then import |
| `409` | `catalog_read_unsupported` | This channel cannot be imported yet. Do not retry |
| `400` | `invalid_paging` / `invalid_scope` | Fix `limit`/`offset` or `scope` |

Bind refusals are listed in section 8.

---

## 7. MCP

On the ApparelHub MCP server (0.17.0+) the same flow is three tools:
`import_channel_catalog` (start; on `import_in_progress` it returns the run
already going, with `already_running: true`), `get_catalog_import_run` (poll),
and `list_tracked_listings` (read, including each channel's `catalog_read`).
Section 9's one-table view is `where_its_listed` (0.25.0+).

### 7a. One shop, several stores: offer an import once

A merchant often connects ONE shop under several ApparelHub stores. Each
channel in `channels[]` therefore carries two run fields:

| Field | Meaning |
|---|---|
| `last_run` | The latest import started from THIS store's connection |
| `shop_last_run` | The latest import of the SHOP, across every store connected to it that you can reach |

**Offer an import when `shop_last_run` is null, not when `last_run` is.** A
shop imported under a sibling store has already been imported; running it
again from this store only re-reads the same listings. `shop_url` names the
shop and `is_primary_for_shop` marks the connection that receives orders for
items no store made.

---

## 8. Make a tracked listing fulfillable (bind it to a product)

When the merchant wants ApparelHub to make an item they already sell, bind its
tracked listing to an ApparelHub product. From then on, orders for that listing
are **ordinary ApparelHub orders**: sent to the product's fulfillment provider
under the store's usual settings, and counted and billed like any other order.

**What it never does:** change the merchant's listing on the channel. Its title,
images, price and SKUs stay exactly as they are. While bound, that product
**cannot be synced to that channel** (`409 bound_to_existing_listing`), because
it would create a duplicate listing. Tell the merchant both things.

1. **Build the product first, the normal way**, in the same store: their artwork
   on one of our blanks, variants added, then synced to fulfillment
   (`POST /store/{store_uuid}/products/{product_uuid}/sync?target=merchandise`).
   Bind refuses a product that cannot be made yet.
2. **Preview** with `dry_run`:
   `POST /store/{store_uuid}/catalog/{listing_uuid}/bind`
   `{"product_uuid": "...", "dry_run": true}`
   returns `ready`, `mapped`, `unmapped` (channel variants still needing a match),
   `product_variants` (the choices), and `blocked` when the product cannot be made.
   Changes nothing.
3. **Fill the gaps.** Channel variants auto-match by option names
   (`Black / Medium` matches a Black, M variant; size spellings like `XXL` and
   `2XL` are treated as the same). For anything in `unmapped`, choose a product
   variant (ask the merchant when the names don't make it obvious) and pass
   `variant_map`: `{"<external_variant_id>": "<variant_uuid>"}`. TikTok Shop
   listings carry no option names, so they always need a map. A listing with no
   variants is keyed by its own `external_id`.
4. **Bind** with the same body minus `dry_run`. **Every** channel variant must
   map: an order can never arrive for a size ApparelHub cannot make.

```bash
curl -s -X POST "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/catalog/<listing_uuid>/bind" \
  -H "x-api-key: $APPARELHUB_API_KEY" -H "Content-Type: application/json" \
  -d '{"product_uuid": "<product_uuid>", "variant_map": {"<external_variant_id>": "<variant_uuid>"}}'
```

A bound listing appears in `GET /store/{store_uuid}/catalog?scope=external` with
`bound: true` and `binding` (`product_uuid`, `product_name`, `bound_at`, and each
channel variant's `variant_uuid`). `made_in_apparelhub` stays `false`: it is
still the merchant's listing.

**Unbind** with `DELETE /store/{store_uuid}/catalog/{listing_uuid}/bind`. New
orders for it go back to being recorded as fulfilled by the merchant. Orders
already sent to the provider are not affected.

| Status | `error` | What to do |
|---|---|---|
| `409` | `unmapped_variants` | Some channel variants have no match. The body lists `unmapped` and `product_variants`; add them to `variant_map` |
| `409` | `product_not_synced_to_provider` / `variants_not_synced_to_provider` | Sync the product to fulfillment, then bind |
| `409` | `product_not_active` / `product_has_no_variants` | Activate the product, or add its variants |
| `409` | `product_not_in_store` | Use a product in this store |
| `409` | `listing_made_in_apparelhub` | Nothing to do: ApparelHub made it and already fulfils it |
| `409` | `listing_already_bound` | Unbind first to bind a different product |
| `409` | `listing_removed` | It left the channel; nothing to fulfil |
| `400` | `unknown_channel_variant` / `variant_not_in_product` | A `variant_map` key or value is wrong |
| `409` | `listing_not_bound` | (unbind) Nothing to do |

MCP (0.20.0+): `bind_tracked_listing` previews and binds in one call (it only
binds when everything maps; otherwise it returns `bound: false` with what is
left), and `unbind_tracked_listing`.

---

## 9. Where everything is listed, in one table

`GET /store/listings/matrix` answers "where is every product listed?" across
all of the merchant's stores and, by default, all of their workspaces. It is
the same data the merchant sees on their **Where it's listed** page, so what
you tell them matches what they see. Use it instead of composing stores x
products x tracked listings yourself.

| Param | Values |
|---|---|
| `all_workspaces` | `true` (default): every workspace you can reach. `false`: only the request's workspace (`?workspace=`) |
| `store` | Only this store uuid and the storefronts it is connected to |
| `provider` | Only storefronts on this channel, by name (`WooCommerce`, `TikTok Shop`) |
| `fulfillment_provider` | Only products made with this fulfillment provider, by uuid (take it from `fulfillment_providers` in the response), plus channel listings bound to one. An unknown uuid returns no rows |
| `q` | Product name contains this text |
| `filter` | `all` (default), `nowhere` (listed on no storefront), `failed` (a failed sync somewhere), `external` (only the merchant's own channel listings), `ordered` (ordered at least once) |
| `synced_after` / `synced_before` | `YYYY-MM-DD`, inclusive UTC days, on when the row was last synced with its fulfillment provider. A row never synced matches neither bound. Bad input is `400 invalid_date` |
| `listed_after` / `listed_before` | Same, on when the row last went live on a sales channel |
| `sort` | `name` (default), `listed_at` (last went live on a shop), `created_at`, `updated_at`, `synced_at` (last sync to its fulfillment provider), `last_ordered_at` (latest non-cancelled order). Rows without the value come last in either direction |
| `dir` | `asc` (default) or `desc` |
| `group` | `workspace`: rows come back grouped by their first store's workspace, each carrying `workspace` |
| `limit` / `offset` | Rows per page, 1 to 1000 (default 200) |

Response, trimmed:

```json
{
  "storefronts": [{
    "key": "woocommerce:shop.example.com", "provider": "WooCommerce",
    "shop_label": "shop.example.com", "admin_url": "https://shop.example.com/wp-admin/admin.php?page=wc-admin",
    "stores": [{"uuid": "...", "name": "Acme Apparel", "workspace_uuid": "...", "workspace_name": "Default",
                "integration_uuid": "...", "is_primary_for_shop": true, "last_import_at": "..."}],
    "listed": 12
  }],
  "rows": [{
    "kind": "product", "uuid": "...", "name": "Acme Tee", "product_uuid": "...",
    "created_at": "...", "updated_at": "...", "synced_at": "...", "listed_at": "...",
    "ordered": true, "last_ordered_at": "...",
    "workspace": {"uuid": "...", "name": "Default"},
    "stores": [{"uuid": "...", "name": "Acme Apparel", "workspace_uuid": "...", "workspace_name": "Default"}],
    "store_cells": {"<store uuid>": {"woocommerce:shop.example.com": {"status": "listed", "managed_by": "apparelhub", "...": "..."}}},
    "cells": {"woocommerce:shop.example.com": {"status": "listed", "managed_by": "apparelhub",
              "store_uuid": "...", "workspace_uuid": "...", "integration_uuid": "...", "error": null}}
  }, {
    "kind": "tracked", "uuid": "tracked:...", "name": "Their Mug", "external_id": "900",
    "listing": {"uuid": "...", "store_uuid": "...", "workspace_uuid": "...", "bound": false, "binding": null},
    "cells": {"woocommerce:shop.example.com": {"status": "listed", "managed_by": "channel", "...": "..."}}
  }],
  "total_rows": 2, "limit": 200, "offset": 0,
  "fulfillment_providers": [{"uuid": "...", "name": "Printful"}],
  "totals": {"products": 2, "storefronts": 1, "listed_nowhere": 0, "failed": 0, "external": 1, "ordered": 1,
             "per_storefront": {"woocommerce:shop.example.com": 2}}
}
```

How to read it:

- **A storefront is one real shop**, however many ApparelHub stores are
  connected to it. `stores[]` names every one (primary first); `admin_url` is
  the channel's own admin for that shop.
- **A product ApparelHub made is one row** however many stores hold it. A
  **tracked listing** (section 1) is one row per shop however many stores
  imported it; its `listing` is the copy to bind (section 8), in the store and
  workspace it names.
- **`cells[<storefront key>]`**: `status` is `listed`, `in_progress`, `failed`
  (with `error`), `not_listed`, `draft` or `archived`. `managed_by` is
  `apparelhub` (ApparelHub made it and syncs it: act on it through
  `store_uuid`) or `channel` (the merchant made it on the channel and manages
  it there: you can report it, not change it). **A missing key** means the
  product is in no store connected to that shop, which is different from
  `not_listed`.
- `in_no_store: true` on a product row: ApparelHub made it and it is still on
  a shop, but no store holds it any more.
- `workspace_uuid` on cells and stores tells you which workspace to pass when
  you act on something, since the table spans workspaces.
- `cells` is the best status per storefront; `store_cells` keeps every
  (store, storefront) status, which answers "which of my stores lists it
  where" when one shop is connected under several stores.
- **`ordered` / `last_ordered_at`**: whether at least one non-cancelled order
  holds one of the product's variants, and when the latest was placed. It is
  a yes/no on purpose: counts and revenue come from the analytics endpoints.
  A channel listing that is not bound to a product is never `ordered`
  (order lines carry the channel's variant id, not its product id, so there
  is no reliable link); bind it (section 8) and it inherits its product's
  orders. `filter=ordered` and `sort=last_ordered_at` use the same fact.
- **Narrowing by time and provider** answers the questions a merchant
  actually asks: "what went live on TikTok Shop this week" is
  `provider=TikTok Shop&listed_after=<7 days ago>`; "what did I sync with
  Printful before October" is `fulfillment_provider=<Printful uuid>&synced_before=2026-09-30`.
  `totals` describe the narrowed set, so one `limit=1` read gives the counts.

Refusals: `400 invalid_paging` / `invalid_filter` / `invalid_date`; `403 workspace_forbidden`
and `404 workspace_not_found` for an explicit `?workspace=` you cannot reach.
MCP: `where_its_listed` (0.25.0+; `sort`, `dir`, `group` and the timestamps need 0.25.1; the date
bounds, `fulfillment_provider`, `ordered` / `last_ordered_at` and `fulfillment_providers` need 0.25.2), same parameters.


## 10. Products the merchant already has at Printful (read-only)

An established seller often built their products at Printful before they met
ApparelHub, sometimes pushed to their Shopify store by Printful's own app. Their
catalog import (sections 3 to 5) then shows tracked listings that no ApparelHub
product stands behind. This call shows what actually exists at the provider.

```bash
curl -sS "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/merchandise_provider/<printful_provider_uuid>/products?limit=20&offset=0&workspace=<workspace_uuid>" \
  -H "x-api-key: $APPARELHUB_API_KEY"
```

**Read-only.** Nothing is written to Printful, the sales channel or ApparelHub.
Printful only for now (`422 provider_not_supported` otherwise). Each page costs
the provider one call per product, so `limit` is 1 to 50 (default 20); page with
`offset` until `has_more` is false.

Each product carries everything needed to recreate it: `name`, `sync_product_id`,
`catalog_product_id`, per variant `catalog_variant_id` / `retail_price` / `size` /
`color` / `sku`, `print_files` per placement, and the channel `external_id` of
the product and each variant.

**Read `store_type` before doing anything with these products:**

| `store_type` | Meaning | What it implies |
|---|---|---|
| `platform_integrated` | Printful's own channel app (e.g. its Shopify app) pushes these listings and receives their orders | **Printful already fulfils them.** Never submit their orders through ApparelHub, or every order is made and shipped twice |
| `api_manual` | An API store, the kind ApparelHub's own connection uses | Safe to manage through ApparelHub |
| `unknown` | The type could not be read | Treat it as `platform_integrated` |

`listing_match` names the tracked listing a product is behind, matched **exactly**
by `external_id` on a channel of the same platform (never by title), with
`variants_matched` / `channel_variants`.

`state` on the page:

- `ok`;
- `empty`: no products at Printful and no tracked listings;
- `provider_store_not_visible`: the connected Printful store has no products, but
  this store has tracked listings. Those listings come from a DIFFERENT Printful
  store than the one connected. Tell the merchant to reconnect Printful with that
  store; `message` says it in plain words.

Errors are refusals, never an empty page:

| Status | `error` | What to do |
|---|---|---|
| 409 | `reconnect_required` (`remedy: reauthorize`) | The merchant reconnects Printful for this store |
| 409 | `provider_not_connected` (`remedy: connect`) | Connect Printful to this store first |
| 429 | `provider_rate_limited` | Wait `retry_after` seconds (also the `Retry-After` header), then retry the same request |
| 502 | `provider_error` | Printful did not answer; retry shortly |
| 403 | `forbidden` with `capability: provider.products.read` | The caller's workspace role cannot read provider products (see below) |

**Who can call it.** The store must be in the active workspace (`?workspace=`),
and the role must hold `provider.products.read`: Director, Creator or
Merchandiser. Operator and Viewer cannot (the response exposes the provider
account's prices and print files, and each call spends the provider's rate
budget). A key scoped to a workspace follows the same rule.
