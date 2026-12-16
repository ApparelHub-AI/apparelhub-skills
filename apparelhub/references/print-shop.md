# Working with a local print shop (print shop clients)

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

## 4. Orders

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
