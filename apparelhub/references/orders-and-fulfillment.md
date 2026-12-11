# Orders & Fulfillment — Reading Order Data Correctly

How to interpret order data, payment status, and fulfillment state without giving the merchant misleading answers.

---

## 1. List orders

```bash
curl -sS "https://api.apparelhub.ai/agents/v1/orders?limit=10" -H "x-api-key: $APPARELHUB_API_KEY"
```

Useful filters:
- `?status=pending|in_production|shipped|delivered|cancelled`
- `?store_uuid=<uuid>` to scope to one store
- `?since=<iso8601>` for orders since a date

## 1b. Create an order

`POST /agents/v1/orders` makes one of two very different things, chosen by `order_type`:

| `order_type` | What it is | Items |
|---|---|---|
| `product` | The store's own product variants, sent to its fulfillment provider to be **made and shipped**. Needs `recipient`. | `{variant_uuid, quantity, custom_price?}` |
| `manual` (the default) | A **bookkeeping-only** record of a sale the merchant handled themselves. **Never fulfilled**: nothing is made or shipped. | `{name, quantity, price}` |

Never use `manual` to get something printed. The address field is `recipient` (with `state_code` and
`country_code`), not `shipping_address`.

```bash
curl -sS -X POST "https://api.apparelhub.ai/agents/v1/orders" -H "x-api-key: $APPARELHUB_API_KEY" \
  -H "Content-Type: application/json" -d '{
    "store_uuid": "<store_uuid>",
    "order_type": "product",
    "recipient": {"name": "Jane Doe", "address1": "123 Main St", "city": "Springfield",
                  "state_code": "IL", "zip": "62701", "country_code": "US", "email": "jane@example.com"},
    "items": [{"variant_uuid": "<variant_uuid>", "quantity": 2}],
    "shipping_cost": 5.00, "tax": 0
  }'
```

- **A product order can cost the merchant money.** Some providers create a draft that waits for
  `POST /orders/<uuid>/confirm`; others start production at once. Run `POST /orders/estimate-costs`
  first, show the user the total, and place the order only after they agree.
- `shipping_cost` and `tax` are what the merchant charged the customer, not the provider's cost.
- The order can come back held (negative profit, or an address the provider doesn't ship to). Read
  `hold_reason` / `hold_details` and tell the user (§5b).
- **400s name the fix** (`error_code` + `field`): `invalid_order_type`, `use_recipient` (you sent
  `shipping_address`), `use_variant_uuid` (you sent `items[].product_uuid`),
  `product_item_on_manual_order` (set `order_type: "product"`), `recipient_missing`. Don't retry
  the same body; change the field it names.

## 2. Order detail

```bash
curl -sS "https://api.apparelhub.ai/agents/v1/orders/<uuid>" -H "x-api-key: $APPARELHUB_API_KEY"
```

Key fields:
- `payment_status` — `paid` / `pending` / `refunded` / `partial`
- `payment_method` — `sales_channel` / `stripe` / `manual`
- `fulfillment_status` — `pending` / `submitted` / `in_production` / `shipped` / `delivered` / `cancelled`
- `shipments[]` — multiple shipments possible (a multi-item order may ship in batches). Each has `carrier`, `tracking_number`, `tracking_url`, `shipped_at`, `delivered_at`.
- `items[]` — line items. Each has `thumbnail_url` (the product mockup), `variant`, `quantity`, `price`.

---

## 3. ⚠️ Payment authority — sales channel wins for storefront orders

This is the rule that prevents you from giving merchants wrong answers about who charged the customer's card.

### The rule

**The sales channel is the AUTHORITATIVE source of payment status for any order that originated from a storefront** (Shopify, WooCommerce, Wix, TikTok Shop, future channels). ApparelHub MIRRORS the storefront's payment state — it does NOT independently process card charges for these orders.

| Order origin | `payment_method` | Who charged the card | What does `payment_status` mean? |
|---|---|---|---|
| Storefront order (Shopify, WC, Wix, TikTok Shop) | `sales_channel` | The storefront's own payment gateway | Mirror of the storefront's payment state. We didn't touch the money. |
| Manual ApparelHub order with "Pay with credit card" via Stripe Connect | `stripe` | ApparelHub via Stripe Connect | We actually processed the charge. `stripe_payment_intent_id` and `stripe_charge_id` are populated. |
| Manual order, no payment | `manual` | Nobody (yet) | Awaiting payment. May be linked later via `link-stripe-payment` (off-platform sale) OR via `link-ecommerce-order` (if it gets matched to a storefront order). |

### Why this matters

If a merchant asks "did I receive payment for order #155733798?", and that order's `payment_method=sales_channel`, the answer is "yes, the customer paid via [Shopify/WC/Wix/TikTok Shop]'s payment gateway. The funds settle in your sales-channel account on their normal schedule."

DO NOT say "ApparelHub received the payment" — we didn't. DO NOT look for a Stripe charge ID on a `sales_channel` order — there isn't one.

If a merchant wants to attach a Stripe charge to a storefront-linked order via `link-stripe-payment`, that endpoint REFUSES with `400 order_linked_to_sales_channel`. That's by design — the storefront's payment gateway charged the card, not us, and recording a Stripe charge would double-attribute the payment.

---

## 4. Fulfillment status interpretation

| Status | Meaning |
|---|---|
| `pending` | Order received, not yet submitted to fulfillment provider |
| `submitted` | Draft created on Printful/Printify, awaiting confirmation OR awaiting payment |
| `in_production` | Production has started on the fulfillment provider's side |
| `shipped` | At least one shipment has left the warehouse — see `shipments[]` for tracking |
| `delivered` | Carrier reports delivered |
| `cancelled` | Order cancelled. See `cancellation_reason` if present. |

### Multi-shipment orders

A single order can split into multiple shipments — for example, a 5-item order where 2 items are produced at one Printful facility and 3 at another, OR an order where 1 item ships earlier than the rest.

Always iterate `shipments[]` to give the merchant the complete tracking picture, not just `response_data.tracking_number` (which is the FIRST shipment only).

### Packages: what is in each box, and whether it arrived

`shipments[]` lists one entry per **physical package** (deduplicated by tracking number), each with the items inside it:

| Field | Meaning |
|---|---|
| `package_id` | The tracking number (else the provider's shipment id) |
| `items[]` | `{order_item_id, name, quantity, delivered}` for what is in this box |
| `state` | `label_created` (the carrier has never scanned it), `in_transit`, `delivered`, `exception` (returned to sender or a carrier failure), `not_moving` (flagged as possibly lost, see `stuck`), `unknown` (the provider gives no signal) |
| `delivered_at`, `estimated_delivery` | From the provider |
| `stuck` | `null`, or `{reason, since, signal, issue_uuid}` when the package looks lost |

Each order item also carries `package_id` and `delivered`, and the order carries `delivery_summary` (`{packages, delivered, in_transit, unknown, delivered_at}`). **An order is `delivered` only when every package is.** One delivered package does not mean the order arrived.

⚠️ `unknown` means the provider told us nothing. Never read it as delivered, and never as lost.

With the merchant, use the words their order page shows for `state`: **Label created**, **In transit**, **Delivered**, **Delivery problem** (`exception`), **Not moving** (`not_moving` or `stuck`), **No delivery update yet** (`unknown`).

### Possibly lost packages (`stuck`)

The platform flags a package when:
- the carrier never scanned its label 5 business days after it shipped (`signal: carrier_never_scanned`), or
- it is still undelivered 3 business days past its estimated delivery, or
- it is still undelivered 10 business days after it shipped when there is no other signal (`signal: provider_reports_not_delivered`).

Providers do not share carrier scan history, so these are the signals available.

For each flagged package the platform opens a `lost_in_transit` fulfillment issue and sets `needs_attention.kind: stuck_in_transit`. The issue uuid is `needs_attention.issue_uuid`, and also `stuck.issue_uuid` on the package; use whichever is present. It alerts the merchant only while the provider will still accept the claim; past the deadline the issue opens silently with `notified: false` and a `notify_skipped_reason`. Next step: open the issue and help the merchant file it (see `fulfillment-issues.md`).

### Reprints

`reprints[]` lists reprints the fulfillment provider created for this order (Printify reports them): `{provider_order_id, stage: created | shipped | delivered, order_item_ids, tracking}`. The platform follows each one and updates the matching open issue: created marks it filed upstream, delivered resolves it as reprinted. Don't ask the merchant to record a Printify reprint by hand.

### The sales channel's order status (`channel_status`)

`channel_status` is `{current, desired, reason, checked_at, mismatch}`:
- `current` is what the sales channel shows (for example WooCommerce `processing` or `completed`).
- `desired` is what it should show for the **whole checkout**: `completed` only when every item, across every order the checkout was split into, is delivered.
- `mismatch: true` means the channel shows completed before delivery. That is never reverted automatically, because reopening an order is visible to the buyer, so tell the merchant.

`GET /orders?channel_mismatch=true` lists the orders that are out of sync either way. `reconcile_order` reports the status as a `channel_status` change, and pushes Completed only when the platform's push is enabled.

Example summary:
> "Order #155733798 has 3 shipments: 2 already in transit (UPS tracking 1Z..., 1Z...), 1 still in production at the Printful Charlotte facility."

---

## 5. Order cancellation

Orders can be cancelled from either side:
- Merchant clicks "Cancel" in apparelhub.ai → we call the fulfillment provider's cancel endpoint
- Storefront cancellation (Shopify/WC/Wix order moves to `cancelled` state) → webhook arrives, we cascade-cancel the local order AND attempt to cancel on the fulfillment provider

The audit log records exactly what happened:
- `details.provider_cancel.status = "success"` — fulfillment provider confirmed cancel
- `details.provider_cancel.status = "not_found"` — order didn't exist on the provider's side (already cleaned up OR never submitted)
- `details.provider_cancel.status = "failed"` — provider returned an error; check `details.provider_cancel.error`
- `details.provider_cancel.status = "not_attempted"` — we didn't call the provider (typically because the order never reached the submitted state)

If a customer asks "did my order get cancelled," check the local order status AND the audit trail for the `provider_cancel.status`. Local cancelled + provider success = clean cancel. Local cancelled + provider failed = the merchant may still get charged by the provider; flag this.

### Paid orders that cannot be cancelled

Some providers start production as soon as an order is paid. On Toolbox POD
a cancel after payment is normally refused with a message saying the order
is already being made; treat a paid Toolbox POD order as final, check it
before confirming, and send the merchant to Toolbox POD support if something
is wrong (`references/toolbox-pod.md` section 4).

---

## 5b. Orders held because the provider cannot ship there (`hold_details`)

A provider can be limited to some countries (`ships_to`, see
`references/provider-selection.md` section 7). When an order for such a
product is going elsewhere, the platform holds it and **never sends it to
the provider**, so nothing is charged. The order has `requires_approval:
true`, a plain `hold_reason`, and a structured `hold_details`:

| Field | Meaning |
|---|---|
| `code` | `destination_unsupported` for this case. Other codes are provider payment holds, see `references/toolbox-pod.md` section 4. |
| `country` | Where the order is going. |
| `provider_name`, `ships_to` | The provider and where it can ship. |
| `product_variant_ids`, `items[]` | The affected lines. Match on `product_variant_id`; `order_item_uuids` is always empty. |
| `message` | Merchant-ready explanation. Show it as written when present. |
| `suggested_reroute` | `{product_uuid, product_name, provider_uuid, provider_name}` or `null`. |

**Act on `suggested_reroute`:**

- **Set:** the same design exists on a provider that ships there, in a
  store connected to the same storefront the order came from. With the
  merchant's agreement, move it:
  `POST /agents/v1/orders/<order_uuid>/reroute` with
  `{"product_uuid": "<suggested_reroute.product_uuid>"}`. The order is
  recreated in that store, the held order is closed, and the storefront
  link (and tracking) moves with it. Handle the new order as usual.
- **`null`:** nothing to move it to. A storefront order is cancelled and the
  customer refunded **on the storefront**. A manual order (no storefront)
  can be cancelled, or the design built on a provider that ships there and
  the order created again.

Reroute refuses with `409` and a merchant-readable `message`:
`not_destination_held`, `destination_unsupported`,
`product_not_in_connected_store`, `reroute_variants_missing`,
`recipient_unavailable`, or `reroute_channel_mismatch` (the target store is
not connected to the order's storefront, so tracking could not reach the
customer: cancel and refund there instead). Do not retry a 409 with the
same product.

⛔ Never change the shipping address to get an order through, and never
move an order to a product the merchant did not agree to.

MCP callers: `get_order_details` returns `hold_details`; `reroute_order`
moves it.

---

## 6. Reading fulfillment provider data on the order

The order object includes provider-side metadata in `manufacturing_metadata`:
- `provider_order_id` — external ID on Printful/Printify
- `provider_status` — provider's view of order state (may lag our `fulfillment_status` by a few minutes due to webhook delivery)
- `estimated_ship_date` — provider's promise

When these conflict with our `fulfillment_status`, our status is the source of truth (we update it from webhooks AND from order-detail polling). If they disagree by more than a few hours, surface to support — it suggests a webhook miss.

---

## 7. Common questions and how to answer

### "Did the customer pay for this order?"

Check `payment_status`. If `paid`, AND `payment_method=sales_channel`, the storefront processed the charge — say so explicitly. If `payment_method=stripe`, ApparelHub processed via Stripe Connect — say so. If `pending`, the customer hasn't paid yet.

### "Where is my order?"

Iterate `shipments[]`. Give the merchant tracking numbers + carrier + URLs for each shipment. If `fulfillment_status` is `in_production`, tell them no shipments have left yet — production is in progress.

### ⚠️ `needs_attention`: the order will NOT complete on its own

Every order returned by `GET /orders` and `GET /orders/<uuid>` carries `needs_attention`. It's `null` when nothing needs the merchant. Otherwise it's `{kind, severity, title, message}` (plus `reason` and `recovery_action` for `provider_failed`) and **you must tell the user**, quoting `message`:

| `kind` | What happened | What to suggest |
|---|---|---|
| `provider_failed` | The fulfillment provider refused the order it already holds (billing, address, print files). `reason` is the provider's own words (for example `No payment method added`). The order reads `fulfillment_status: cancelled` with `status: failed`; it is terminal on its own, but fixable. | Fix the cause `reason` names on the provider account, then, if `recovery_action` is `resubmit_to_fulfillment`, resubmit the SAME order (next subsection). If `recovery_action` is `null`, nothing at the provider can be resubmitted: create a new order. |
| `provider_cancelled` | The provider cancelled the order. The buyer paid and nothing will ship. | Find out why with the provider; refund or recreate the order. |
| `cancel_not_stopped` | The buyer cancelled on the sales channel, but production had already started, so it will still ship. | Contact the provider to try to stop it, and handle the refund on the channel. |
| `not_submitted` | Paid, but never sent to the provider (often the channel hasn't released the shipping address yet). Retried hourly. If the channel's ship-by deadline is close or passed, the message says so and `severity` is `error`. | Wait, or push it with `submit-fulfillment` once the address exists. If the deadline is close, treat it as urgent. |
| `ship_by_at_risk` | The sales channel's ship-by deadline (`ship_by_at`) is within a day and the order hasn't shipped. | Check what's holding it (provider status, holds) and get it moving now. |
| `ship_by_missed` | The ship-by deadline passed and the order hasn't shipped. Late shipping updates can count against the merchant's shop. | Get it shipped as soon as possible, and suggest messaging the buyer that it's on the way. |
| `channel_tracking_failed` | The order shipped, but the sales channel refused the tracking update, so the buyer can't see tracking there. Retried automatically. | Quote the channel's reason. The merchant can add the tracking number on the channel directly. |
| `stuck_in_transit` | A package looks lost (see "Possibly lost packages"). Carries `package_id`, `reason`, `signal`, `since`, `issue_uuid`. | Open the issue (`issue_uuid`), check the claim deadline, and help the merchant file it with the provider before the window closes. |
| `channel_status_mismatch` | The sales channel shows the order completed, but not every item has been delivered. Not reverted automatically. | Tell the merchant. Check the open packages, and file a lost-package claim if one is stuck. |

**`ship_by_at`** is the sales channel's ship-by deadline in UTC (set for TikTok Shop orders, `null` when the channel has none). When the merchant asks "is anything urgent?", sort open orders by it.

An ordinary `cancelled` with `needs_attention: null` is a cancellation the merchant or buyer made and that was honoured. Nothing to do. ApparelHub also alerts the merchant in-app and by email for each of these, so you can say "you should also have an email about this." MCP: `list_my_orders` and `get_order_details` return the same field.

### Recovering a provider-failed order (`recovery_action: resubmit_to_fulfillment`)

When `needs_attention.kind` is `provider_failed` and `recovery_action` is `resubmit_to_fulfillment`,
the provider still holds the order and refused to run it, almost always for billing. The order is
recovered in place, on the same ApparelHub order and the same provider order:

1. **Quote `needs_attention.reason` to the merchant** and have them fix it on their provider
   account (for `No payment method added`: add or update the payment method in the Printful account).
   Nothing in ApparelHub can fix a provider billing problem.
2. **Resubmit the SAME order**: `POST /agents/v1/orders/<uuid>/submit-fulfillment` with `{}` (or
   `POST /agents/v1/orders/<uuid>/confirm`; both take the same path for this case). This confirms the
   provider order that already exists, exactly as the "Confirm order" button on a failed order does in
   the provider's own dashboard. **It never creates a second provider order, so there is no double
   charge.** Do not create a new ApparelHub order for the same sale.
3. **Read the result.** `200` with top-level `resubmitted: true` and `external_id` (the provider order
   id): the order is back to `status: pending` / `fulfillment_status: submitted`, `needs_attention` is
   `null`, and status polling resumes. `502` with `error_code: provider_resubmit_refused`: the provider
   refused again and `message` carries its reason; the order is unchanged and still flagged. **Do not
   loop on the 502.** Report the reason to the merchant and wait for them to fix it.

MCP: `submit_order_to_fulfillment` and `confirm_order` return `resubmitted: true` on success and
`provider_refused` (with the provider's message) on the 502.

**Not recoverable this way:** an order the merchant cancelled AFTER the provider failure. Its
`needs_attention` is `null`, it no longer shows as on hold, and `submit-fulfillment` / `confirm` return
`409 order_already_submitted_to_provider`. Treat it as cancelled; a new order is the only way forward.
A provider-failed order does not show as `on_hold` either: it is `fulfillment_status: cancelled` with
`status: failed` until it is resubmitted, and a status refresh never flips it back to `on_hold`.

### Profit on a split checkout (`checkout_split`)

When one checkout on a storefront shared by several of the merchant's stores includes items from
more than one of them, ApparelHub creates **one order per store**, and each order holds only its
own share of the sale's revenue, shipping and tax. So one order's own profit (`profit_margin`,
MCP `profit`) can be negative while the sale as a whole made money.

Shipping starts out shared by item value, because that's all that's known when the orders are
created. Once every order in the split has been priced by its provider, the buyer's shipping is
re-divided by what each provider actually charged to ship (`provider_shipping_cost` on each order),
so each order's own profit becomes realistic. Only shipping moves: the buyer's total and the
checkout's combined profit don't change. So an order's `shipping_cost`, `total_price` and
`profit_margin` can change after it was created; read them fresh rather than caching them.

`GET /orders/<uuid>` then carries `checkout_split` (`null` when the checkout wasn't split):

```json
"checkout_split": {
  "order_count": 2,
  "profit": 0.22,
  "profit_complete": true,
  "checkout_total": 76.29,
  "orders": [
    {"uuid": "...", "store_name": "Acme Apparel", "fulfillment_provider_name": "Printify", "profit": -7.11, "cost_known": true, "is_current": true},
    {"uuid": "...", "store_name": "Acme Co",      "fulfillment_provider_name": "Printful", "profit": 7.33,  "cost_known": true, "is_current": false}
  ]
}
```

- **When asked how a sale did, report `checkout_split.profit`**, and mention that the order is
  one part of it. Don't present a split order's own negative profit as "this sale lost money."
- **Never add `checkout_split.profit` up across the orders in the split**: every order in it
  carries the same figure, so summing counts the sale more than once. For totals across many
  orders, sum each order's own `profit_margin` (or use analytics), which already adds up correctly.
- `profit_complete: false` means a part hasn't been priced by its provider yet; call the figure
  provisional.
- It's `null` if the caller can't open every order in the split.

MCP: `get_order_details` returns `cost`, `profit` and the same `checkout_split`.

### Orders fulfilled by the merchant's store (`fulfilled_by: "merchant"`)

After a merchant imports their channel catalog (`catalog-import.md`), an order for one of their
own products, the ones not made in ApparelHub, is recorded with `fulfilled_by: "merchant"`. An
ApparelHub-fulfilled order has `fulfilled_by: null`.

- **Their store fulfils it.** ApparelHub never sends it to a fulfillment provider, so it has no
  `fulfillment_provider_name` and never shows `needs_attention`.
- **Don't try to act on it.** Approve, submit, confirm, cancel, hold, record payment and item
  edits all return `409 {"error": "fulfilled_by_merchant"}`. That's expected, not a failure: tell
  the merchant to ship, cancel or refund it in their store.
- **Its status follows the channel.** `POST /orders/{uuid}/reconcile` pulls the store's own status
  (shipped, delivered, cancelled) onto it.
- **Filter:** `GET /orders?fulfilled_by=merchant` lists only these; `?fulfilled_by=apparelhub`
  lists only the orders ApparelHub fulfils.
- **Revenue is reported apart.** The orders dashboard summary carries a separate
  `merchant_fulfilled` block, and analytics label them `merchant:<channel>` on the fulfillment
  dimension. Their cost is outside ApparelHub, so they never count toward margin.
- **Notifications are opt-in.** The store setting `notify_on_tracked_orders` (off by default)
  decides whether the merchant is notified about them. They're recorded either way.

MCP: `list_my_orders` and `get_order_details` return `fulfilled_by`, and `list_my_orders` takes
the same filter.

### "Why hasn't this order shipped?"

Check `fulfillment_status` and the order's audit trail. Common causes:
- `payment_status` still `pending` — fulfillment doesn't submit until payment confirms (auto-submit gates on paid)
- `requires_approval=true` (held by `hold_orders_above_amount`) — merchant has to approve manually
- Provider has a SKU mapping issue (look in audit log for `auto_submit_sku_unmapped`)
- Provider rejected the submission (look in audit log for `provider_submit_failed`)
- **The order is paid and approved but was never sent to the provider** (`fulfillment_status` is `pending`/`approved`, no provider order id). Usually the sales channel had not released the buyer's shipping address yet: TikTok Shop withholds it for a while after an order is placed. Look on the timeline for `awaiting_recipient_address` or `submit_failure_alerted` (`kind: address_pending`). ApparelHub retries these automatically every hour and alerts the merchant in-app and by email; to push one through now, `POST /orders/<uuid>/submit-fulfillment` (an empty body is fine). See "Approve can succeed while the submit fails" below.

### "Was this order successfully submitted to Printful?"

Look for `ORDER_CREATED` and `ORDER_CONFIRMED` rows in the order's audit log:
- `ORDER_CREATED` means draft submitted to provider
- `ORDER_CONFIRMED` means draft flipped to production
- BOTH should exist for an order in `in_production` or beyond

If `ORDER_CREATED` exists but `ORDER_CONFIRMED` doesn't, the order is stuck in draft on the provider's side — usually because `auto_fulfill_on_payment` was off OR the merchant cancelled before confirmation.

### "My storefront shows the order as paid/cancelled/shipped but ApparelHub doesn't (or vice-versa)"

The two drifted — usually a missed webhook. Run a reconcile (section 11): it pulls the latest payment/cancellation from the channel and pushes the latest fulfillment/tracking to it, then tells you exactly what it changed.

### "An order was placed on my Shopify store but ApparelHub never got it at all"

Reconcile needs an order to reconcile. When the order is missing entirely, run a
sync, which asks the connected Shopify shop for recent orders and imports the
ones ApparelHub should have received:

```bash
curl -sS -X POST "https://api.apparelhub.ai/agents/v1/orders/sync" \
  -H "x-api-key: $APPARELHUB_API_KEY" -H 'Content-Type: application/json' \
  -d '{"store_uuid": "<store_uuid>"}'      # omit the body to sync every store
```

What it imports is deliberately narrow, because an imported paid order is sent
to the fulfillment provider exactly as a live one would be: only orders placed
**after the shop was connected**, not cancelled, not already fulfilled on
Shopify, and not placed in the last few minutes (that webhook is still on its
way). It also refreshes the store's fulfillment-provider order statuses, and
today's analytics for any store that gained orders.

Read the response, don't just report the count:

- `shopify[].processed` — imported by this call; `skipped_already_present` — were
  already here (the webhook did arrive).
- `shopify[].not_eligible_reasons` — e.g. `{"fulfilled_upstream": 2}`. These are
  decisions, not failures: tell the merchant why an order was left alone.
- `shopify[].truncated: true` — more orders exist than one call reads; run it again.
- `shopify[].outcome: "auth_revoked"` with `reconnect_url` — the shop's access
  was revoked; the merchant must open that link to re-authorize before any
  order can arrive.
- `errors[]` — anything that failed, per order. Surface it.

---

## 8. The configurable fulfillment workflow (read + set it)

Each store has a **fulfillment workflow** that decides what happens to a paid
order before it reaches the manufacturer. As an agent you can read it and set it.

```bash
# Read the store's workflow + notification settings
curl -sS "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/settings" \
  -H "x-api-key: $APPARELHUB_API_KEY"

# Set it
curl -sS -X PATCH "https://api.apparelhub.ai/agents/v1/store/<store_uuid>/settings" \
  -H "x-api-key: $APPARELHUB_API_KEY" -H "Content-Type: application/json" \
  -d '{"fulfillment_mode":"review","approval_authority":"agent"}'
```

### `fulfillment_mode` — how much to automate

| Mode | What happens on a paid order |
|---|---|
| `auto` | Draft created on the provider, then auto-confirmed → production. Hands off. |
| `confirm` | Draft created automatically; waits for ONE confirm before production. |
| `review` | Held BEFORE submission; requires approval, then drafts + proceeds. Safest. |

### `approval_authority` — who handles an order that needs review

| Authority | Meaning for you (the agent) |
|---|---|
| `human` | Held orders wait in the merchant's dashboard. You are NOT expected to act. |
| `agent` | Held orders are YOURS to decide — poll the queue (section 9) and act via the API. |
| `rules` | Orders flow through automatically; only guardrail trips stop, then routed to you. |

### Smart guardrails (escalate an otherwise-auto order to review)

- `hold_orders_above_amount` (number or null) — hold when order total exceeds this.
- `hold_below_margin_pct` (number or null) — hold when profit margin % is below this.
- `hold_on_negative_margin` (bool) — always hold an order that would lose money.
- `hold_first_time_customer` (bool) — hold the first order from a new customer.
- `hold_channel_risk_review` (bool, **ON by default**) — hold an order the SALES
  CHANNEL has flagged as under its own risk review.

When a guardrail trips, the order is held with `hold_reason` set to one of
`high_value` / `low_margin` / `negative_margin` / `first_time_customer` /
`channel_risk_review`; review-mode holds use `review_mode`.

### `channel_risk_review` behaves differently from the others — know this before you act

The other guardrails only apply once the store's `fulfillment_mode` has already
let an order through. This one **overrides the mode, including `auto`**, because
the signal is not our judgement about the order — it is the channel saying it may
still void the sale. Sending it to fulfillment would mean paying to print a
garment for an order that can disappear.

What that means for you:

- **Do not "fix" it by flipping the store to `auto`.** It will still hold. If a
  merchant genuinely wants these orders to flow, the setting to change is
  `hold_channel_risk_review: false`, and that is their call, not yours.
- **The next step is usually to WAIT, not to decide.** A `channel_risk_review`
  hold typically clears on its own when the channel finishes reviewing, unlike
  `high_value` or `low_margin`, which wait on a human. Reconciling the order
  (section 12) pulls the channel's current state on demand.
- The order is fully visible and real — `payment_status` is `paid`, because the
  buyer WAS charged. Only fulfillment is held.

---

## 9. Acting on orders that need a decision (the agent approval loop)

### The queue (poll-first — the guaranteed path)

```bash
curl -sS "https://api.apparelhub.ai/agents/v1/orders?requires_approval=true&store_uuid=<store_uuid>" \
  -H "x-api-key: $APPARELHUB_API_KEY"
```

Each held order already carries everything you need to decide — no extra
round-trip: `hold_reason`, `total_price`, `cost_total`, `profit_margin`,
`fulfillment_status` (`on_hold`), and `items[]`.

### The actions

```bash
# Release the hold and send the order to PRODUCTION (the ApparelHub-side approval)
curl -sS -X POST ".../agents/v1/orders/<uuid>/approve" -H "x-api-key: $APPARELHUB_API_KEY"

# For a sales-channel order, approve submits to the provider AND confirms the
# provider draft (Printful, Printify) in the same call. No separate confirm.
#   "auto_submitted": true, "in_production": true -> the provider is making it.
#
# ⚠️ Approve returns 200 even when the order did not reach production. Always
# read the result:
#   "auto_submitted": false  -> approved, but NOT in production
#   "next_step": "confirm"   -> a provider DRAFT exists but sending it to
#        production failed ("confirm_error" says why). The order is already
#        recorded as a draft: call /confirm (below), it works right away.
#   "next_step": "resolve_provider_hold" -> the provider needs the merchant
#        first ("hold_details", e.g. a declined card). Fix it, then /confirm.
#   "provider_status": "draft" -> nothing prints until it is confirmed.
#   "submit_error": "..."     -> the submit itself failed; why
#   "submit_error_kind": "address_pending" -> the channel has not released the
#        shipping address yet; ApparelHub retries hourly and alerts the merchant.
#        Tell the user, then re-check later (or submit-fulfillment, below).
#   "submit_error_kind": "product_unavailable" -> the provider cannot make a
#        product on this order (a discontinued garment, or a product set up for a
#        different provider). Do NOT resubmit as-is: it fails the same way, and
#        the hourly retry skips it until the product changes. Two real options:
#        rebuild the design on a garment the provider still makes, or cancel and
#        refund.
#   "submit_error_kind": "other" -> needs a fix first. Tell the user the reason.
# Never report "approved, it's on its way" without checking auto_submitted.

# Push a paid order that never reached its provider (empty body = use the
# stored/channel shipping address). ALSO the recovery for a provider-failed
# order (needs_attention.kind=provider_failed, recovery_action=
# resubmit_to_fulfillment): re-confirms the SAME provider order, never a
# second one. 200 resubmitted:true, or 502 provider_resubmit_refused (do not loop).
curl -sS -X POST ".../agents/v1/orders/<uuid>/submit-fulfillment" -H "x-api-key: $APPARELHUB_API_KEY" \
  -H 'Content-Type: application/json' -d '{}'

# Flip an existing draft to production (status "draft": after submit-fulfillment,
# on a "prepare, then I confirm" store, or after an approve that returned
# next_step "confirm"). A submit-fulfillment result is a DRAFT: nothing prints
# until this is called. Not needed after an approve with auto_submitted true.
curl -sS -X POST ".../agents/v1/orders/<uuid>/confirm" -H "x-api-key: $APPARELHUB_API_KEY"

# Keep it held with a reason / cancel it
curl -sS -X POST ".../agents/v1/orders/<uuid>/hold"   -H "x-api-key: $APPARELHUB_API_KEY" -d '{"reason":"manual review"}'
curl -sS -X POST ".../agents/v1/orders/<uuid>/cancel" -H "x-api-key: $APPARELHUB_API_KEY"
```

### ⚠️ There are TWO different "holds" — don't confuse them

| | ApparelHub approval hold | Printful design-approval hold |
|---|---|---|
| What | The store's workflow held the order BEFORE it was sent to the manufacturer (review mode / a guardrail trip) | The manufacturer (Printful) paused an order it already accepted (design/address review) |
| Signal | `fulfillment_status` = `on_hold`, `requires_approval` = true, `hold_reason` set | `fulfillment_substatus` set (e.g. `design_approval_pending`); an entry in `GET /orders/<uuid>/holds` |
| How to act | `POST /orders/<uuid>/approve` (or `hold` / `cancel`) | `GET /orders/<uuid>/holds` then `POST /orders/<uuid>/holds/<hold_uuid>/approve` or `.../request-changes` |

The approval hold is yours to clear via the workflow. The Printful design hold
often returns a deep link to resolve on Printful's side — relay it to the
merchant rather than guessing.

---

## 10. Opt-in callback (so you don't have to poll constantly)

Set an `agent_callback_url` (https) in the store settings and you get a signing
secret back **once** (`agent_callback_secret` in the PATCH response — store it;
it is never shown again). After that, when an order is held for an
`agent`/`rules` store we POST an `order.awaiting_approval` event to your URL:

- Header `X-ApparelHub-Event: order.awaiting_approval`
- Header `X-ApparelHub-Signature: sha256=<hex>` where `<hex>` is
  `HMAC-SHA256(secret, raw_request_body)`.

Verify before trusting it:

```python
import hmac, hashlib
expected = 'sha256=' + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
assert hmac.compare_digest(expected, request.headers['X-ApparelHub-Signature'])
```

The body carries the order summary + `actions` (relative approve/confirm/hold/
cancel paths). Delivery is best-effort: **polling the queue in section 9 is the
guaranteed path**, so a missed callback is just a missed nudge, never lost work.

---

## 11. Reconcile a sales-channel order with its channel

When a **sales-channel order** (Shopify / WooCommerce / Wix / TikTok Shop) drifts
out of sync with the channel it came from — a missed webhook, a status that
changed on only one side — reconcile it:

```bash
ah_curl POST /orders/<order_uuid>/reconcile
```

This applies only to orders that **originated from a connected store** (the order
has an `ecommerce_provider_name`). Native ApparelHub orders (built in the app /
manual) have no channel to reconcile against — the call returns
`reconcilable: false` and changes nothing, and you should not offer it for them.

It uses a **field-aware direction model** (the channel owns money, ApparelHub +
the fulfillment provider own production):

| Concern | Direction |
|---|---|
| Payment paid / refunded | **Pull** from the channel (it's authoritative) |
| Order cancellation | **Pull** from the channel |
| Fulfillment status + shipment tracking | **Push** to the channel |

It pulls **fresh** data from the channel on every call (no stale cache). The
response is a structured summary — it never throws for the normal skip cases:

```json
{
  "reconcilable": true,
  "provider": "Shopify",
  "applied_count": 1,
  "changes": [
    {"field": "payment_status", "direction": "pull", "from": "pending", "to": "paid", "applied": true}
  ],
  "errors": []
}
```

- `reason` (when `applied_count` is 0 and nothing ran): `not_a_sales_channel_order`,
  `integration_inactive`, or `integration_locked`.
- `errors[]` surfaces real conflicts — e.g. the channel cancelled an order
  ApparelHub already **shipped** (`phase: "apply_cancel"`). Reconcile never fakes
  a cancel on a shipped order; it reports the conflict so a human can decide.
- Every run writes a committed `order_reconciled` audit row, and any applied
  change adds a "Synced with <channel>" entry to the order timeline.

**Automatic reconcile:** a store owner can turn on `auto_reconcile_orders` (Store
Settings → Order sync, or `PATCH /store/<uuid>/settings`). When on, a background
worker reconciles the store's open sales-channel orders on a schedule. The manual
call above always works regardless of that setting.

## 12. Edit a draft order's items (add another variant before confirm)

You can add or remove items on an order **while it is still a DRAFT** (before it
is confirmed to production) — e.g. add another color/size of the same product.
This is the ONLY window for editing items; once the order is confirmed / in
production it is locked.

```
# Add an item (e.g. another variant of the same product)
POST /agents/v1/orders/<order_uuid>/items      {"variant_uuid": "...", "quantity": 1, "custom_price": 24.99, "shipping_cost": 5.00}

# Remove a line item (order must keep at least one)
DELETE /agents/v1/orders/<order_uuid>/items/<order_item_id>

# Replace the whole item set (bulk / quantity edits)
PUT /agents/v1/orders/<order_uuid>/items       {"items": [{"variant_uuid": "...", "quantity": 2, "custom_price": 24.99}], "shipping_cost": 5.00}
```

**Pricing on an edit (optional):**
- **`custom_price`** — per **item**, the per-unit retail price. Omit it and the
  item uses the variant's own price. (This is the retail price the customer pays;
  for Printful/Gelato it also flows to the provider draft as the retail price.)
- **`shipping_cost`** / **`tax`** — per **order** (top-level, not per item), the
  order-level retail shipping and tax. These are what the customer pays, NOT the
  provider's own shipping cost (the provider computes that itself). Omit them and
  the order's existing shipping/tax are preserved. The order total is always
  re-priced as `subtotal + shipping_cost + tax`. Negative values are rejected.

MCP tools: `add_order_item` (accepts `custom_price` + `shipping_cost`),
`remove_order_item`.

**How each provider applies the edit (automatic — you don't choose):**

| Provider | Under the hood |
|----------|----------------|
| Printful, Gelato | Edits the existing provider draft **in place** (same order id). |
| Printify | No edit API, so it **cancels + re-creates** the order (a NEW order id). Nothing is charged on a draft, so this is safe. |

The order detail carries **`supports_in_place_order_edit`** (true = in place;
false = will cancel + re-create) so you can tell the user in advance. The edit
result's **`edit_method`** is `in_place`, `recreated` (with a new
`fulfillment_external_id`), or `local` (no provider draft yet).

**Errors:** `409 order_not_editable` (already confirmed — not editable),
`409 variant_not_synced` (sync the product first), `403 variant_not_in_store`,
`400 items_empty` (can't remove the last item — cancel the order instead),
`502 provider_edit_failed` (retry-eligible). Editing never touches the
create/submit/confirm flow — it only changes the draft's items and re-prices.
