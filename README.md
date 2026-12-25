# Restaurant Ordering System by Pixel Force

This repository contains the exact guest-facing design from the Restaurant
Ordering System platform, plus the full platform source for self-hosting.

## Live GitHub Pages design

GitHub Pages serves `index.html` at the repository root. It is a self-contained
static guest build of the same Platform and Storefront design: same layout,
copy, colours, typography, cards, sections, and food photography.

Guests see only:

- **Platform** — the marketing homepage, features, integrations, pricing plans,
  FAQ, demo/signup forms, and WhatsApp demo contact.
- **Storefront** — the clearly labelled Ember & Oak (Demo) menu, categories,
  search and dietary filters, dish customisation, cart, promo codes, demo
  checkout, order tracking timeline, reviews, and table-reservation form.

The static demo runs entirely in the browser. Demo orders, reviews,
reservations, cart, and favourites are stored only in that browser. Demo and
signup forms open WhatsApp to Pixel Force at **+92 320 4783912** with the
request prefilled; the visitor still presses Send in WhatsApp.

Plan prices are intentionally not invented: plans show **Set your price**
until the platform owner configures real pricing. Card, wallet, JazzCash,
Easypaisa, WhatsApp-notification, email, and SMS integrations show
**Not configured** until real merchant/provider credentials are connected and
tested. Cash on delivery and pay at counter are the working demo payment
choices. Demo reviews and the demo restaurant are clearly labelled.

## Full platform source

The complete source is in [`source/`](source/):

- `source/client/src/` — Platform, Storefront, Admin, Kitchen, POS, Driver,
  QR Tables, and Super Admin React screens, theme, and images.
- `source/client/index.html` — full-platform client entry.
- `source/server/src/` — action definitions, database schema, demo seed, and
  the public runtime contract.
- `source/drizzle/` — SQLite migrations.
- `source/package.json` — public npm registry dependencies only.

Admin, Kitchen, POS, Driver, QR Tables, Super Admin, and the database cannot
run on GitHub Pages because Pages only serves static files. Run those screens
through the published platform link or a Bun/Node host using `source/`.

For a self-hosted deployment, the host must provide:

1. A database created from `source/drizzle/` and accessed through Drizzle.
2. A `POST /actions` endpoint that validates requests, enforces verified
   owner authorization for owner actions, and dispatches to
   `source/server/src/actions.ts`.
3. Session/authentication for the platform owner and any staff roles.
4. Real payment, messaging, maps, and AI provider credentials before those
   integrations are marked active.

The public client fetch contract is documented in `source/client/src/api.ts`,
and the server host contract is documented in `source/server/src/runtime.ts`.
No database file, customer/order/staff records, secrets, or hosted-platform
local dependencies are included in this repository.
