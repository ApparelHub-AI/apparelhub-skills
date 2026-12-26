# Working with a local print shop (its clients, and the shop itself)

Read this when the account works with a **local print shop**: a shop that
prints and ships the orders itself and invited this account to work with it.
You can tell from `GET /agents/v1/partner/me` (MCP: any tool that reads it,
for example `recommend_garment`):

| `role` | What it means |
|---|---|
| `client` | This account is linked to a print shop. `partner` is the shop (use `partner.brand.display_name`, else `partner.display_name`, when you name it). `allowed_provider_uuids` are the providers it may choose. |
| `shop` | This account IS the print shop. |
| `none` | No print shop involved: nothing in this file applies. |

Call the shop by its name when you talk to the merchant, never "partner shop".
The MCP tool `get_print_shop` reads the same thing in one call.

### The shop's own address

A print shop can have its own white-label address (for example
`https://<shop>.apparelhub.ai`) where its clients sign up and sign in under
the shop's brand. `/partner/me` returns it as `partner.host_url` while it is
active (null otherwise). Send a client to that address when the shop has one;
only ApparelHub support can give a shop an address or change it, so never
invent one.

### When the shop is being transferred

ApparelHub can transfer a print shop to another account (for example, an
agency handing a shop to its real owner). For the shop itself (`role` is
`shop`), `/partner/me` returns `pending_transfer` while one is waiting:
the new account's email, masked, and `expires_at`. Otherwise it's null.
`get_print_shop` shows it too.

Nothing changes until that account accepts, and it can't accept before
`accept_after` (a 24 hour wait by default). The shop can't accept, withdraw
or speed up a transfer. If the merchant didn't expect it, tell them to use the
"This wasn't us" button in the transfer email: it stops the transfer straight
away and needs no sign-in. Otherwise they can contact ApparelHub support.

Once a transfer completes, the shop runs from the new account, with its
clients, garments, open jobs and address. The previous account loses access,
the shop's webhook is switched off and its production and support emails are
cleared, so the new owner has to set them again.

---

## 1. Which providers a client can use

A client chooses only from the providers its shop allows (by default, the
shop itself). The provider list, catalog browse, garment search and
recommendations already apply that rule, so do not suggest Printful, Printify
or any other provider the list does not show. A provider the account was
connected to BEFORE it joined the shop keeps working.

## 2. Connecting a store to the shop

There is no token and no sign-in: the shop's production is already linked to
the account. Attach it to a store with the MCP tool `connect_print_shop`
(`store_uuid`), or over HTTP:

    POST /agents/v1/store/create/merchandise_provider/<shop provider uuid>
    {"store_uuid": "<store uuid>"}

The shop's provider is the entry in `GET /agents/v1/merchandise/providers`
named after the shop. Do not use `connect_fulfillment_provider` (it wants an
API token the shop does not have). Connect into the store the account already
has; do not create a second store just for this.

## 3. Garments

Search the shop's own catalog: `find_garments` with `providers=<shop name>`
(MCP: `recommend_garment` does this for a client and recommends a tee first).
The shop sets the garments, colours, sizes, print methods and costs. If the
catalog is empty, say so and ask the merchant to check with the shop; never
fall back to another provider's garments.

### Print method

Each of the shop's blanks is offered with one or more print methods (its
`template_techniques`: DTG, DTF, screen, embroidery). When the blank offers
more than one, set the product's `print_method` (create_product /
update_product) to the one the design suits: photoreal art suits DTG or DTF;
flat, few-colour art suits screen; embroidery needs a stitch-ready design.
- A method the blank doesn't offer is refused (`print_method_not_offered`);
  pick one it does. It is never swapped for you.
- If the shop later stops offering the product's method, syncing answers
  `print_method_not_offered` and new orders are held: change the method with
  update_product, then sync or send again.
- Leaving it unset on a multi-method blank lets the shop choose (you'll see a
  `print_method_unset` warning).

### Price

A shop may set its own **suggested retail** for a style: it knows its local
market. It shows on the garment's variants as `suggested_retail` (dollars) in
`get_garment_details`. Use it as the product price unless the merchant says
otherwise; when it's absent, price from the shop's cost as usual. First run
already uses it for a client's first product.

When the account IS the shop, set it per style with
`PATCH /agents/v1/partner/catalog/styles/<style_uuid>`
`{"suggested_retail_cents": 2899}` (whole cents; `null` goes back to the
default), or with a **Suggested Retail** column (dollars) in the catalog CSV,
where a blank cell keeps the current value. It's optional; readiness doesn't
require it.

## 4. Orders

* **Placing one:** `create_order` with `order_type: "product"` takes each
  line's `variant_uuid`; read it from `get_product` (MCP 0.32.1+). Run
  `estimate_order_costs` first and confirm the total with the merchant.

* **Submitting IS sending.** `submit_order_to_fulfillment`
  (`POST /orders/<uuid>/submit-fulfillment`) puts the order in the shop's
  production queue. There is **no confirm step**: `confirm_order` answers a
  `conflict` with `confirm_not_needed`, and its `suggestion` says either to
  submit or that the order is already in the queue (`already_sent`).
* An order can be HELD instead of sent when the shop is paused, a line is not
  in the shop's active catalog, or the order has no usable ship-to address.
  Read `get_order_details` guidance, fix the cause, then submit again.
* Progress (in production, shipped with tracking, picked up) comes from the
  shop's queue onto the order: read it with `check_order_status`.
* `get_order_details` shows `expected_ship_by` (UTC): when the shop expects to
  ship the whole order, from its turnaround in business days. It is null when
  the shop has not set a turnaround; do not invent a date then.
* Where the shop ships is in the provider's `ships_to` (see
  `references/provider-selection.md` section 7).

## 5. Where the shop delivers, before you list

A print shop may ship to some countries or regions only, or be **pickup
only** (buyers collect at the shop). Check before you list, and tell the
merchant in plain words. Nothing is refused for it: the listing goes through,
and an order from outside the shop's reach is HELD, not sent.

* **On the product:** `GET /agents/v1/product/<uuid>` (MCP: `get_product`)
  returns `fulfillment_constraints` for a product on the shop's blank:
  `ships_to` (ISO countries, or `COUNTRY-REGION` such as `US-TX` where a
  country is limited), `pickup_only` with `pickup_city`, `turnaround_days`,
  `print_methods` (`offered`, `chosen`) and `notes`, ready-made sentences
  with a `code` (`ships_to_limited`, `pickup_only`, `ships_to_not_set`,
  `turnaround`, `print_method_unset`). Repeat a note's `message` rather than
  inventing your own wording.
* **At listing:** a channel sync returns `sync_details.fulfillment_warnings`
  (MCP: `sync_to_channel` / `ship_product` return `fulfillment_warnings`) when
  the channel sells beyond the shop's reach. Same codes as the store view's
  `shipping_warnings`. `fulfillment_warnings_unavailable` means the check
  couldn't run: say so, never "no problems".
* **In setup readiness:** a store on the shop carries
  `fulfillment.constraints` with the same notes.
* When the shop has ended its program, none of this appears.

## 6. When this account IS the print shop: working the production queue

When `role` is `shop`, the shop's own agent (yours) can run its queue. Each
**production job** is one order line to make. Its `job_kind` is `garment`
today; read it rather than assuming.

| Step | MCP tool | HTTP |
|---|---|---|
| See what's waiting | `list_production_jobs` (`states: ["new"]`) | `GET /agents/v1/partner/jobs?state=new` |
| Open a job: what to print, the print files, the ship-to | `get_production_job` | `GET /agents/v1/partner/jobs/<uuid>` |
| Move it along | `update_production_job` (`accept`, `start`, `printed`, `ready_for_pickup`, `picked_up`, `problem`, `resume`, `cancel`) | `POST /agents/v1/partner/jobs/<uuid>/transition` |
| Ship one parcel with tracking | `ship_production_jobs` | `POST /agents/v1/partner/jobs/ship` |

Rules:
* Offer only the job's `allowed_actions`. Anything else answers
  `invalid_transition`.
* **Confirm writes with the user.** The buyer's order follows each change:
  `problem` puts the buyer's order on hold with your `reason` (say what's wrong
  in words a buyer can read), `cancel` means the job won't be made, and the
  tracking number you ship with is sent to the buyer.
* **Print files** are signed links that expire (about 7 days). Use them to
  download the artwork for printing. Never post, store or share them
  anywhere public. The ship-to is the buyer's personal data: use it only to
  send that order.
* **Shipping is safe to retry.** `ship_production_jobs` leaves jobs already
  shipped with the same tracking number as they are (`already_shipped`) and
  refuses one shipped with a different number. A pickup-only shop doesn't
  ship: use `ready_for_pickup`, then `picked_up`.

### Worked example (placeholders)

    You: "Anything new to print?"
    -> list_production_jobs {states: ["new"]}
       2 jobs: ORD-1001 2 x Tee, Black, M (front); ORD-1002 1 x Hoodie, Navy, L (front, back)
    You (to the user): "Two new jobs. Accept both?"   user: "Yes."
    -> update_production_job {job_uuid: <ORD-1001 job>, action: "accept"}
    -> update_production_job {job_uuid: <ORD-1002 job>, action: "accept"}
    -> get_production_job {job_uuid: <ORD-1001 job>}
       print_files.front: a signed link -> download it for the press
    ... later: "ORD-1001 is printed and boxed, UPS 1Z999AA10123456784."
    You: "Ship ORD-1001 with UPS tracking 1Z999AA10123456784?"   user: "Yes."
    -> ship_production_jobs {job_uuids: [<ORD-1001 job>], carrier: "UPS",
                             tracking_number: "1Z999AA10123456784"}

### DTF shops: batch the day's jobs onto gang sheets

A shop that presses with DTF can lay its **accepted DTF jobs** onto gang sheets,
so they print on one run of film. Only jobs whose print method is `dtf` are
ever included.

| Step | MCP tool | HTTP |
|---|---|---|
| See the plan first (changes nothing) | `batch_dtf_jobs` (`action: "preview"`) | `POST /agents/v1/partner/dtf-batches` `{"dry_run": true}` |
| Make the sheets; the jobs move to in production | `batch_dtf_jobs` (`action: "batch"`) | `POST /agents/v1/partner/dtf-batches` |
| Export the print file | `batch_dtf_jobs` (`action: "export"`) | `POST .../dtf-batches/<batch>/export` |
| Undo, until it's printed | `batch_dtf_jobs` (`action: "unbatch"`) | `POST .../dtf-batches/<batch>/unbatch` |
| The sheet is printed | `batch_dtf_jobs` (`action: "mark_printed"`) | `POST .../dtf-batches/<batch>/printed` |

* Each transfer on a sheet is numbered top to bottom. The `index` says which
  job, order and placement number 3 is, and the preview shows the same
  numbers, so the shop can match each pressed transfer to its job.
* The film width, maximum sheet length and gap come from the shop's settings
  (ApparelHub sets them). A shop that doesn't say uses 22 in film.
* **Confirm with the user** before `batch`, `unbatch` and `mark_printed`: they
  change job status the shop's clients see.
* The print file and preview are signed links that expire. Hand them to the
  user for the printer; never store or share them.
