# Estinel

**Security, people and money for residential estates, on one multi-tenant system:** the control room, the gatehouse, the patrol and every household. *(Estinel = Estate + Sentinel; formerly Enuona.)*

**[Open Estinel](https://estinel.josephokafor.workers.dev)** · **[Case study](https://portfolio.josephokafor.workers.dev/work/estinel)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens/estinel-dues-dark.webp">
  <img alt="Estinel's dues screen: what each household has paid and owes, with a ledger that balances" src="docs/screens/estinel-dues-light.webp" width="100%">
</picture>

<sub>Sample estate, sample people.</sub>

## What it does

- **Seven surfaces on one estate system:** an ISA-18.2 control room for multi-estate operators, a 6-pillar estate admin office, an offline-capable gatehouse tablet, an NFC patrol phone, resident apps on iPhone and Android, an Adire visitor pass, and WhatsApp or USSD flows for zero-data guests and residents.
- **Database-enforced multi-estate isolation:** every tenant table carries `estate_id` under PostgreSQL Row-Level Security (RLS), refusing cross-estate reads and writes even if a query omitted its `WHERE` clause.
- **Trigger-locked audit ledger:** every platform and estate write appends to a SHA-256 hash-chained `audit_ledger` where database triggers block `UPDATE`, `DELETE` and `TRUNCATE` even by the table owner.
- **Households, domestic staff & atomic CSV imports:** 84 contract-checked endpoints across 5 estate roles (`estate_manager`, `control_room`, `gate_guard`, `patrol_guard`, `household`), streets, houses, domestic staff schedules, and all-or-nothing 5,000-row CSV street-list imports.
- **Private under NDPA 2023:** guards verify passes and house numbers without seeing resident phone numbers.

<p>
  <img alt="The control room: a panic alarm, the estate map, cameras and the steps to follow" src="docs/screens/estinel-command.webp" width="70%">
  <img alt="The resident app: invite a visitor, pay dues, hold for emergency" src="docs/screens/estinel-resident.webp" width="25%">
</p>

## Engineering

| Promise | How it is kept |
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

## Where it stands

Estinel is being built in 17 parts. **Parts 0 to 8 are live:**

| Live | What works |
|:--|:--|
| Estates and households | Sign-in, five roles, streets, houses, people, domestic staff, CSV import |
| Visitor passes and the gate | Codes and signed QR, one visit or repeating; the guard admits or refuses, and walk-ins ring the household |
| Live estate | An admit at the gate appears in the control room within two seconds |
| Alarms and patrols | An alarm stays on screen until someone answers it; NFC checkpoints, shifts and guard SOS |
| Dues | Levies, invoices, receipts and a double-entry ledger in whole kobo, with Paystack in test mode |
| WhatsApp | Passes and notices by message, in a dry-run mode for now |

USSD for plain phones is built and tested but not live yet. Votes, prepaid power, number plates and the phone apps come next, and those screens still show sample data. **50 server tests** run on a real PostgreSQL.

## Source code

The code lives in a private repository (`estinel-source`). I'm glad to walk an engineering team through it, live and in detail.

**[mrchidubem8@gmail.com](mailto:mrchidubem8@gmail.com)** · [Portfolio](https://portfolio.josephokafor.workers.dev) · [LinkedIn](https://www.linkedin.com/in/dubicventures)
