# Estinel

**Security, people and money for residential estates, on one multi-tenant system:** the control room, the gatehouse, the patrol and every household. *(Estinel = Estate + Sentinel; formerly Enuona.)*

**[Open Estinel](https://estinel.josephokafor.workers.dev)** · **[Case study](https://portfolio.josephokafor.workers.dev/work/estinel)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens/estinel-home-dark.webp">
  <img alt="Estinel's estate console: today's visitors, priority-coded alarms, live site plan, and service-charge collection" src="docs/screens/estinel-home-light.webp" width="100%">
</picture>

## What it does

- **Seven surfaces on one estate system:** an ISA-18.2 control room for multi-estate operators, a 6-pillar estate admin office, an offline-capable gatehouse tablet, an NFC patrol phone, resident apps on iPhone and Android, an Adire visitor pass, and WhatsApp or USSD flows for zero-data guests and residents.
- **Database-enforced multi-estate isolation:** every tenant table carries `estate_id` under PostgreSQL Row-Level Security (RLS), refusing cross-estate reads and writes even if a query omitted its `WHERE` clause.
- **Trigger-locked audit ledger:** every platform and estate write appends to a SHA-256 hash-chained `audit_ledger` where database triggers block `UPDATE`, `DELETE` and `TRUNCATE` even by the table owner.
- **Households, domestic staff & atomic CSV imports:** 25 contract-checked endpoints across 5 estate roles (`estate_manager`, `control_room`, `gate_guard`, `patrol_guard`, `household`), streets, houses, domestic staff schedules, and all-or-nothing 5,000-row CSV street-list imports.
- **Private under NDPA 2023:** guards verify passes and house numbers without seeing resident phone numbers.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screens/estinel-command-dark.webp">
    <img alt="Estinel control room alarm console" src="docs/screens/estinel-command-light.webp" width="66%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screens/estinel-phone-dark.webp">
    <img alt="Estinel on a phone" src="docs/screens/estinel-phone-light.webp" width="22%">
  </picture>
</p>

## Engineering

| | |
|:--|:--|
| **Row-Level Security fence** | Integration tests against real embedded PostgreSQL execute unscoped `SELECT` and cross-estate `INSERT` statements inside active transactions to prove PostgreSQL itself blocks every leak. |
| **Tamper-evident SHA-256 ledger** | Disabling triggers as a database superuser to alter a past row immediately trips hash-chain verification and pinpoints the exact sequence number broken. |
| **One codebase, two boot doors** | `worker.ts` runs at the Cloudflare Workers edge over Hyperdrive to Supabase PostgreSQL; `server.ts` runs on Node.js with `pg.Pool`. |
| **Dual-door Argon2id** | Native Rust `@node-rs/argon2` on Node is aliased to a pure-JS Argon2id implementation on Workers with identical stored hash parameters (`memoryCost: 19456`), proven cross-verifiable in tests. |
| **Standard-traced specification** | Governed by a 52-page specification with 45 numbered rules traced to ISA-18.2, EEMUA 191, WCAG 2.2 and the Nigeria Data Protection Act (NDPA) 2023. |

```mermaid
flowchart LR
  S[Control Room · Gate Kiosk · Resident · USSD] -->|HTTPS + CSRF| W[Estinel API: Hono on Workers & Node.js]
  W -->|Scoped Transaction| H[(PostgreSQL + Row-Level Security via Hyperdrive)]
  W -->|ledger_append| L[(Trigger-Locked SHA-256 Audit Ledger)]
```

**Stack:** TypeScript, Hono, PostgreSQL (Row-Level Security), Supabase, Cloudflare Workers, Hyperdrive, Node.js, Argon2id, Vitest, Playwright, W3C Design Tokens.

Estinel is rolling out across a 17-part build plan: Parts 0 and 1 (authentication, 5-role RBAC, PostgreSQL RLS fence, households, domestic staff, atomic CSV import and the immutable audit ledger) run live alongside the 7-surface console while remaining gate and billing modules wire in next.

## Source code

The code lives in a private repository (`estinel-source`). I'm glad to walk an engineering team through it, live and in detail.

**[mrchidubem8@gmail.com](mailto:mrchidubem8@gmail.com)** · [Portfolio](https://portfolio.josephokafor.workers.dev) · [LinkedIn](https://www.linkedin.com/in/dubicventures)
