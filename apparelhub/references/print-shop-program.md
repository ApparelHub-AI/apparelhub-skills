# Print-shop partner program: linking an account to a local print shop

Read this when the merchant mentions a local print shop they work with, has
an invite link or code from a shop (`.../join/<code>`), asks why their
fulfillment options are limited to one shop, or when the account you're
working in IS a print shop.

A local print shop can have a **partner account** on ApparelHub. The shop's
clients are **their own ApparelHub accounts linked to the shop**: each client
owns its stores, products, designs and billing, and can leave. The shop
produces the client's orders. Ask `print_shop_link` (action `status`) or
`GET /agents/v1/partner/me` first: it answers whether the active account is a
**shop**, a **client**, or **neither**.

> The program is being rolled out shop by shop. If `partner/me` says `none`
> and the merchant has no invite, this program doesn't apply to them; don't
> suggest it.

---

## 1. The client side (an account linked, or about to be linked, to a shop)

| Goal | MCP tool | Agent API |
|---|---|---|
| Is this account linked, and may it leave? | `print_shop_link` `status` | `GET /agents/v1/partner/me`, `GET /agents/v1/partner/link` |
| Which shop does this invite code belong to? | `print_shop_link` `join_info` | `GET /agents/v1/partner/join/<code>` |
| Link this account to the shop | `print_shop_link` `accept` | `POST /agents/v1/partner/link/accept` `{code}` |
| Leave the shop | `print_shop_link` `leave` | `POST /agents/v1/partner/link/unlink` `{reason?}` |

Rules worth knowing before you act:

- **Confirm with the merchant before `accept`.** Show them the shop name from
  `join_info` first. Linking changes who produces their orders.
- **Only an account owner or admin** can link or leave (403 otherwise). A
  workspace member can't do it on the account's behalf.
- **One shop per account.** `409 already_linked` means they're already with
  this shop; `409 linked_elsewhere` means another shop, and they'd have to
  leave that one first. Tell them which; don't leave a shop on your own
  initiative.
- **A dead code is always `404 invite_unavailable`**, whether it's mistyped,
  revoked, expired, used up, or the shop isn't live yet. Ask the merchant to
  get a fresh link from the shop.
- **Leaving keeps everything.** Stores, products, designs and connections stay
  with the account. Orders already sent to the shop keep going until the
  merchant switches provider. `409 self_unlink_disabled` means leaving is
  handled by support for this shop.

## 2. The shop side (the active account IS the print shop)

`partner/me` returns `role: shop` and the list of `partner.*` capabilities
your role holds. Only offer the actions those capabilities allow.

| Goal | MCP tool | Agent API | Capability |
|---|---|---|---|
| Shop profile, status and counts | `print_shop_console` `overview` | `GET /agents/v1/partner/console` | `partner.clients.read` |
| Linked clients | `print_shop_console` `clients` | `GET /agents/v1/partner/clients?status=` | `partner.clients.read` |
| Invite links | `print_shop_console` `invites` | `GET /agents/v1/partner/invites` | `partner.invites.manage` |
| New invite link | `print_shop_console` `create_invite` | `POST /agents/v1/partner/invites` `{label?, max_uses?, expires_in_days?}` | `partner.invites.manage` |
| Revoke an invite | `print_shop_console` `revoke_invite` | `POST /agents/v1/partner/invites/<uuid>/revoke` | `partner.invites.manage` |

- A member of the shop's account passes `workspace=<uuid>` (from
  `list_my_workspaces`) so the request acts in the shop's account.
- **The shop sees clients as aggregates only**: account name, plan, membership
  status and link dates. Never their stores, products, designs or customers.
  Don't try to reach a client's data from the shop's key; it isn't there.
- **The shop can't drop a client.** Only the client, or ApparelHub support,
  ends a link.
- An invite link is `https://apparelhub.ai/join/<code>`. It works only while
  the shop is live. `expires_in_days: null` makes one that never expires;
  omitting it uses the shop's default.

## 3. What this does not cover yet

Production jobs (the shop's order queue), the shop's catalog and blank photos,
statements, and white-label branding are later phases of the program. When
they ship, this file gains a section for each.
