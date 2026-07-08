# Prompt — build the Aletheia price-oracle Pact module (StoaChain)

> **How to use this file:** copy everything under the line into a fresh conversation
> with a Pact-capable AI. It is self-contained. It produces the **on-chain** half of
> Aletheia (the oracle table + write/read logic). The **off-chain** half (the
> TypeScript Automaton that reads Chainlink and signs the publish txs) is specced
> separately in `ALETHEIA-MVP-PLAN.md` and is NOT part of this prompt.
>
> **Before pasting**, resolve two operator decisions and edit them into the prompt:
> 1. **Standalone vs existing table** — this prompt builds a *standalone* `aletheia`
>    module. If Aletheia should instead feed Ouronet's existing on-chain price
>    plumbing (`ouronet-core/interactions/ouroPriceFunctions.ts`), say so and hand
>    that module's source to the AI instead.
> 2. **Keyset names** — the two keysets below (`ouronet-ns.aletheia-gov`,
>    `ouronet-ns.aletheia-oracle`) are placeholders; use your real governance +
>    oracle-signer keyset names.

---

## ROLE

You are a senior Pact (Kadena / Chainweb) smart-contract engineer. Write a
production-quality **price-oracle module** for **StoaChain** (a Kadena-based
Pact chain). The module is called **`aletheia`** and is deployed in the
**`ouronet-ns`** namespace. It is the on-chain source of truth for asset prices:
an off-chain autonomous agent (the "Aletheia Automaton") reads prices from the
outside world and periodically submits signed transactions that write the current
price into this module's table; other on-chain modules and off-chain consumers read
the price back.

## CONTEXT YOU MUST RESPECT

- **Pact `decimal` is arbitrary-precision.** Store the price as a native `decimal`
  (e.g. `62345.12`). Do **not** use Solidity-style fixed-point scaling (no `1e8`).
- **Two authorities, strictly separated (this is the core security property):**
  - **Oracle-writer** (automation): an off-chain key held by the Automaton. It may
    do **exactly one thing — publish a price.** Placeholder keyset:
    `ouronet-ns.aletheia-oracle`.
  - **Governance** (human): a separate keyset for all administrative changes.
    Placeholder keyset: `ouronet-ns.aletheia-gov`. Also guards module upgrade.
  - A compromise of the oracle-writer key must be able to, at worst, publish a
    *wrong price* — never register assets, change the writer, pause the module, or
    bypass the deviation guard.

## DATA THE MODULE HOLDS

**`prices` table** — one row per asset symbol (the row key is the symbol, e.g.
`"BTC/USD"`). Each row:
- `price` : decimal — the current canonical price.
- `round` : integer — monotonically increasing per asset; +1 on every publish.
- `published-at` : time — chain block time when this row was written (`(at 'block-time (chain-data))`).
- `source-updated-at` : time — the *upstream source's* own timestamp (e.g. Chainlink `updatedAt`). Distinct from `published-at`: a value can be freshly written yet sourced from a stale feed.
- `publisher` : string — the account/principal that wrote it.
- `methodology` : string — provenance tag, e.g. `"chainlink:eth-mainnet:BTC/USD"` or `"vwapir-120@binance,coinbase,kraken"`.
- `num-sources` : integer — count of sources behind the value (1 for the Chainlink MVP).

**`assets` table** — the registry of authorized assets + per-asset policy (row key = symbol):
- `enabled` : bool — publishing allowed (governance can flip to pause a single asset).
- `writer-guard` : guard — the oracle-writer guard authorized to publish *this* asset.
- `max-deviation-bps` : integer — max allowed move per publish, in basis points (e.g. `2000` = 20%). A publish exceeding this vs the last price is **rejected** unless a governance override is present (fat-finger / compromised-source / compromised-key blast-radius limiter).
- `max-age-seconds` : integer — freshness SLA: reject a publish whose `source-updated-at` is older than this (don't relay a stale upstream round); also used by the read helper to flag staleness to consumers.

## CAPABILITIES

- `(defcap GOVERNANCE () ...)` — enforces `ouronet-ns.aletheia-gov`. Used as the
  module governance cap (upgrades) and to guard every admin function.
- `(defcap PUBLISH (asset:string) ...)` — enforces the asset's `writer-guard`
  (read from the `assets` row). Required by `publish-price`.
- `(defcap OVERRIDE (asset:string) ...)` — enforces `GOVERNANCE`; lets governance
  publish a value that legitimately exceeds `max-deviation-bps` (e.g. a real market
  gap) without disabling the guard for everyone.
- Emit a **`PRICE_PUBLISHED`** event capability `(asset price round published-at)`
  (`@event`) on every successful publish, so explorers and the Pantheon site can
  subscribe to oracle activity.

## FUNCTIONS

**Writes (guarded):**
- `(publish-price asset:string price:decimal source-updated-at:time methodology:string num-sources:integer)`
  - `with-capability (PUBLISH asset)`.
  - Enforce: asset exists and `enabled`; `price > 0.0`; `source-updated-at` not older than `max-age-seconds` vs block-time; deviation vs the current stored price within `max-deviation-bps` **OR** `(OVERRIDE asset)` capability is granted.
  - Effects: bump `round`, set `published-at` = block-time, upsert the row, `emit-event (PRICE_PUBLISHED ...)`.
- Governance ops, each `with-capability (GOVERNANCE)`:
  `register-asset` (symbol, writer-guard, max-deviation-bps, max-age-seconds, enabled),
  `set-writer` (symbol, guard), `set-max-deviation` (symbol, bps),
  `set-max-age` (symbol, seconds), `set-enabled` (symbol, bool) [pause/unpause],
  and a `publish-price-override` that wraps `publish-price` inside `(with-capability (OVERRIDE asset) ...)`.

**Reads (public, no cap):**
- `(get-price asset:string)` → `{ price, round, published-at, source-updated-at, methodology }` (fail on unknown asset).
- `(get-price-with-age asset:string)` → the above **plus** `age-seconds` (block-time − published-at), `source-age-seconds`, and `is-fresh` (`age <= max-age-seconds`). Consumers should gate on `is-fresh`.
- `(list-assets)` / `(asset-info asset)` for discovery.

## ALSO PRODUCE

1. An **interface** `price-oracle-v1` exposing `get-price` / `get-price-with-age`, so
   consumer modules depend on the interface, not the concrete `aletheia` module.
   Make `aletheia` `implement` it.
2. **Deploy/init transaction(s):** define/reference the two keysets, `create-table`
   for both tables, and `register-asset` for `"BTC/USD"` with sane defaults
   (e.g. `max-deviation-bps 3000`, `max-age-seconds 900`).
3. A **`.repl` test suite** proving: happy-path publish + event; unauthorized publish
   rejected (wrong key); deviation-guard reject, then the same publish succeeding via
   the governance override; stale `source-updated-at` rejected; `round` monotonicity;
   `get-price-with-age` freshness flag flips correctly; pause blocks publishing.
4. Short notes on **gas**, **upgradeability** (governed by `GOVERNANCE`), and any
   assumptions.

## STYLE

Idiomatic modern Pact: `defschema` + typed `deftable`; capabilities for all
authority; `enforce`/`enforce-guard` with clear failure messages; no unbounded
loops; reads are pure. Keep it minimal and auditable — this is security-critical
oracle infrastructure that on-chain value will trust.
