# Eros

**Confirmez chaque commande avant d'expédier.**

WhatsApp order confirmations for Moroccan cash-on-delivery (COD) shops. A shop sends Eros each new order; the buyer gets a WhatsApp message with two buttons — **Confirm** or **Cancel** — and the seller sees the status update in a dashboard. Only parcels that customers are actually waiting for need to go out.

**Live site:** [https://51-21-7-210.sslip.io](https://51-21-7-210.sslip.io)  
**Status:** pre-launch. The product is deployed and usable for onboarding and dashboards. Outbound WhatsApp sending stays disabled until Meta approves the utility templates.

This repository is a **public showcase** (README and screenshots). The source code is private.

---

## The problem

In Morocco, cash on delivery is the usual way to sell online. A large share of the cost sits in logistics: a customer who is unsure, unreachable, or no longer wants the order can refuse the parcel at the door. The shop still pays for the outbound trip and often the return.

Calling every buyer by hand does not scale, especially at night or on Friday. Eros automates that confirmation on the channel customers already use: WhatsApp.

## How it works

```mermaid
flowchart LR
  A[Shop sends the order] --> B[Eros queues a WhatsApp template]
  B --> C[Customer taps Confirm or Cancel]
  C --> D[Eros updates the order status]
  D --> E[Seller sees it on the dashboard]
```

```mermaid
sequenceDiagram
  participant Shop as Shop website
  participant Eros as Eros
  participant WA as WhatsApp Cloud API
  participant Buyer as Customer
  participant Dash as Seller dashboard

  Shop->>Eros: New order (HTTP API)
  Eros->>WA: Approved utility template<br/>(shop name, customer, items, total, support line)
  WA->>Buyer: Message with Confirm / Cancel buttons
  Buyer->>WA: Taps a button
  WA->>Eros: Signed webhook
  Eros->>Eros: Record the decision (idempotent)
  Eros->>Dash: Status is visible immediately
  Eros->>WA: Short acknowledgement to the buyer<br/>and an alert to the seller
```

Shops connect with an API key. Eros normalizes Moroccan phone numbers, rejects duplicates of the same shop order number, and talks to Meta with approved templates (required for the first message outside the 24-hour window).

## Features

- **Automatic WhatsApp confirmation** — French or Arabic templates, with Confirm / Cancel quick-reply buttons. The shop name is the first line of the message, so the buyer knows which shop wrote even when several shops share the platform number.
- **Optional support link** — each shop can set a support WhatsApp number; the confirmation then includes a `wa.me` link so the customer can ask a question (size, colour, and so on). If none is set, the text asks them to reply to the message.
- **Seller dashboard** — today’s and recent orders by status, confirmation rate, search and filters, order history and message timeline. Failed sends can be retried; a seller can also mark an order confirmed or cancelled by hand.
- **STOP / START** — a buyer who writes STOP (or an equivalent keyword in French or Arabic) is not messaged again. START undoes it. Opt-outs are visible to the seller.
- **Shared platform number, with routing** — by default, shops send from one WhatsApp Business number. Button taps and inbound messages are routed to the right shop from the buyer’s recent orders. An admin can still give a shop its own number.
- **Onboarding** — a four-step wizard: shop profile, WhatsApp connection, API key and a test order, then the Meta template checklist.
- **Admin area** — accounts, manual subscriptions and payments, usage, one-time invitation links, a reversible account switch-off, a global send kill switch, and an audit log. Sellers never see this area.
- **Invite-only signup until public launch** — public registration can be closed; access is then by invitation. Creating an account (or accepting an invite) requires checked boxes for the [terms of use](https://51-21-7-210.sslip.io/conditions) and the [privacy policy](https://51-21-7-210.sslip.io/confidentialite).
- **Languages** — shop language can be French, Arabic, or Darija written in Latin script. Confirmation templates exist in French and Arabic.

The public product page is at [/bienvenue](https://51-21-7-210.sslip.io/bienvenue).

## Tech stack

| Layer | Choice |
|---|---|
| API and web app | Fastify, TypeScript, Node.js 22+ |
| Database | PostgreSQL |
| Job queue | PostgreSQL-backed worker (retries with backoff) |
| Front end | Server-served HTML, CSS and JavaScript (French UI, light/dark theme, no external front-end service) |
| WhatsApp | Meta WhatsApp Cloud API and approved Utility templates |
| Production | Docker Compose on AWS EC2, Caddy for automatic HTTPS |
| Tests | Vitest, against a real PostgreSQL test database |

## Architecture

One multi-tenant backend serves every shop. Tenant isolation is a first-class rule: the shop is taken from the API key or the logged-in user, never from a value the caller puts in the body or the URL, and data queries are scoped by shop.

In production the stack is three containers: PostgreSQL, the API process (which also runs the queue worker), and Caddy in front for HTTPS. Migrations run when the API starts.

WhatsApp tokens that belong to a shop are stored encrypted. Sending uses the shop’s own account when an admin has set one, otherwise the shared platform number from the server configuration. Outbound sending is controlled by a kill switch and is off by default until templates are approved.

## Security

- **No secrets in this repository** — and none in the private source tree either: environment files are not committed.
- **API keys** are shown once, stored as a SHA-256 fingerprint, and can be revoked by regenerating.
- **WhatsApp access tokens** are encrypted at rest with AES-256-GCM and are never sent back in full to the browser.
- **Passwords** are hashed with scrypt (unique salt). Session cookies are HttpOnly and SameSite; only a hash of the session token is stored. Write requests from the dashboard are CSRF-protected.
- **Webhooks** from Meta are accepted only with a valid HMAC signature. Button taps are applied only if they come from the phone on the order. Repeated Meta deliveries are ignored.
- **Daily backups** of the production database are compressed and encrypted with GPG (AES-256). A short rotation of daily and weekly copies is kept, and encrypted copies are pulled off the server. The encryption key and the backup passphrase are kept outside the server (password manager), because a restore needs both.
- **Legal pages** describe seller and end-customer data, processors, retention, and access rights, as a first draft under Moroccan law 09-08 / CNDP. They still need a legal review before commercial launch.

## Project status

Eros is **pre-launch**. The site, dashboards, order API, webhook, queue, backups, and legal pages are already running at the live URL above.

What remains before shops can message real customers:

1. A dedicated shared WhatsApp number, and Meta approval of the three Utility templates (French confirmation, Arabic confirmation, seller alert).
2. Sending is then turned on.
3. Legal review of the terms and privacy pages, and the CNDP formalities, before a commercial launch.

There are no public usage or delivery-rate figures to share yet.

## Screenshots

All shots are from the live site (1280×800). The login form is empty. The WhatsApp conversation on the login page is a marketing mock-up. Dashboard, orders and settings are the live shop **oo**, filled for this capture with five clearly labelled `DEMO-SHOWCASE-…` orders (fake names and numbers). Phone numbers and emails are blurred. Those demo orders were removed afterwards.

![Login](docs/screenshots/01-login.png)

![Seller dashboard](docs/screenshots/02-dashboard.png)

![Orders](docs/screenshots/03-orders.png)

![Settings](docs/screenshots/04-settings.png)

![Admin](docs/screenshots/05-admin.png)


## Author

**Eros** was imagined, designed, and led by **Batboy** ([@batwork55-dev](https://github.com/batwork55-dev)): the idea, the product decisions, the database design (shops, orders, customers, messages, and their statuses), code review, and testing.

The code was written with **Grok Bot** as a development assistant: the server, the seller and admin dashboards, the WhatsApp integration, and the backup system.

## Contact

Maintainer contact will be added here.

## License

All rights reserved. See [LICENSE](LICENSE). This showcase does not grant a license to use, copy, or distribute the product or its source code.
