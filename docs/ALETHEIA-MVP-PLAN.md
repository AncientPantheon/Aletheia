# Aletheia — MVP Build Plan (the first Automaton)

**Status:** design/plan. Ready to become a bee spec once the three Constructors
land (Codex `@ancientpantheon/codex-core`, Pythia `pythia-client`, Khronoton
`@ancientpantheon/khronoton-core@0.1.1` — published). Aletheia is **Pantheon
kickstart Phase 6** — the *first real Automaton*, whose build establishes the
composition pattern every later Automaton (incl. the Caduceus-Automaton) follows.

**Two sides, two authors (the scope-split invariant):**
- **This doc** specs the **off-chain TypeScript Automaton** (the AncientPantheon team writes it).
- **The on-chain Pact module** (the oracle table, deployed on StoaChain in `ouronet-ns`) is **operator-authored** — see the companion `ALETHEIA-PACT-PROMPT.md`, a self-contained prompt to feed another AI.

---

## 0. What Aletheia is

Aletheia is the **price-oracle Automaton**: it reads a price from the outside
world, decides the canonical value, and publishes it on-chain on a schedule. It is
an **Automaton** because it composes all three Constructors and is triggered by
Khronoton (no human in the loop):

```
Aletheia = Pythia (read the price)
         + Codex  (hold the oracle-signer key, sign the publish tx)
         + Khronoton (fire the publish loop on a schedule)
         + business logic (validate → decide the price → publish)
```

It pairs semantically with Pythia: **Pythia gives knowledge, Aletheia gives truth**
(ἀλήθεια = unconcealment). Deployed at `aletheia.ancientholdings.eu` (public price
dashboard + consumable API + the `/automaton/status` endpoint).

---

## 1. MVP scope (deliberately simplistic)

Get a **minimum viable oracle** publishing **one asset from one trusted source**:

- **Asset:** `BTC/USD` (one asset; more later).
- **Source:** **Chainlink** — read the on-chain BTC/USD aggregator on Ethereum
  (one decentralized, battle-tested source instead of polling+aggregating many).
- **Publish:** a Codex-signed Pact tx to the **Aletheia module in `ouronet-ns`** on
  StoaChain, writing the price to its table.
- **Schedule:** Khronoton fires the publish loop on a fixed heartbeat (e.g. every
  60–120 s) **plus** a deviation trigger (publish immediately if the price moved
  more than a threshold since the last publish — fresh when it matters, quiet when
  it doesn't).
- **Surface:** `/automaton/status` (the Pantheon contract) + a minimal public price
  page.

The **multi-source, DIA-style aggregation** (below) is the growth path, allowed by
the design but explicitly *not* the MVP.

---

## 2. Architecture — the publish cycle

Every Khronoton tick runs one cycle:

1. **Read** the price via Pythia (MVP: the Chainlink BTC/USD aggregator, §3).
2. **Validate** — reject a stale reading (Chainlink `updatedAt` older than a
   `maxAge`), a non-positive answer, or one that fails a sanity band.
3. **Decide** the canonical price — MVP: the Chainlink answer as-is; fuller: the
   IQR-filtered VWAP/median across sources (§3.2).
4. **Gate** — publish only if the price deviated > `deviationThreshold` from the
   last on-chain value **or** the `heartbeat` interval elapsed (avoids spamming
   identical prices / wasting gas).
5. **Sign** — Codex signs a Pact tx: `(ouronet-ns.aletheia.publish-price "BTC/USD"
   <price> <source-updated-at> <methodology>)` with the oracle-signer key.
6. **Submit** — send the signed tx to StoaChain (via Pythia's RPC relay, or a
   direct chainweb `/send`).
7. **Record** — the Pact module upserts the price (§5); Aletheia updates
   `/automaton/status` (last publish, next scheduled, health) and its dashboard.

Per-cycle failures are isolated and surfaced (health goes `degraded`), never crash
the loop — the same discipline as the Constructors.

---

## 3. Price sourcing

### 3.1 MVP — Chainlink (single source, the relay pattern)

Chainlink price feeds live **on-chain on EVM chains**, so Aletheia (off-chain TS)
reads Ethereum and relays the value to StoaChain:

- **Feed:** BTC/USD aggregator proxy `0xf4030086522a5beea4988f8ca5b36dbc97bee88c`
  (Ethereum mainnet), **8 decimals**.
- **Call:** `latestRoundData()` (AggregatorV3Interface) → `(roundId, answer,
  startedAt, updatedAt, answeredInRound)`. Price = `answer / 1e8`.
- **Staleness:** reject if `now − updatedAt > maxAge` (set per the feed heartbeat).
- **How:** an `eth_call` to the aggregator over a public Ethereum RPC (viem/ethers,
  or the raw JSON-RPC + a 4-byte selector). Lightweight — no full EVM client needed.

Chainlink is one trusted decentralized source → the simplest correct MVP.

### 3.2 Growth path — multi-source, DIA-style aggregation

When one source isn't enough, poll many and compute the price with Aletheia's own
logic, mirroring **DIA's methodology** (research, 2026-07):

- **Collect** granular price/volume data from N sources (CEX REST APIs — Binance,
  Coinbase, Kraken — and/or DEX/Chainlink).
- **Filter outliers** with an **Interquartile Range (IQR)** filter (drop points
  outside `[Q1 − 1.5·IQR, Q3 + 1.5·IQR]`) — removes a bad/manipulated feed before it
  can move the result.
- **Aggregate** the cleaned set via **VWAP** (volume-weighted average:
  `Σ(price·volume) / Σ(volume)`) or a **moving average** over a short window
  (DIA's `MAIR-120` = IQR + moving average over 120 s). `VWAPIR` = IQR + VWAP.
- Optionally report **confidence/deviation** and the **source count** alongside the
  price.

This is config-selectable per asset (`methodology: "chainlink" | "vwapir" | "median"`),
so the MVP ships on `chainlink` and graduates to `vwapir` without a rewrite.

---

## 4. The Pythia update this needs

Pythia MVP is **StoaChain chain-reads only**. Aletheia needs Pythia's *other*
truth-domain — **external world + other chains**:

- **MVP:** an **EVM read** for the Chainlink aggregator — either a small Pythia EVM
  adapter (`getPrice({ source: "chainlink", asset: "BTC/USD" })` → `eth_call`), **or**,
  to unblock the very first version, Aletheia reads Chainlink directly (a tiny viem
  `eth_call`) and the read migrates into Pythia afterward.
- **Fuller:** a Pythia **external-world price adapter** (REST CEX APIs) feeding §3.2.

Architecturally the read belongs in Pythia (`pythia-client.getPrice(...)`) so every
consumer shares one price surface — but the MVP can start with a direct read to keep
Phase 6 unblocked. **Recommendation:** ship the direct read first, land the Pythia
`getPrice` adapter as a fast-follow.

---

## 5. The on-chain side (see `ALETHEIA-PACT-PROMPT.md`)

The **Aletheia Pact module** (operator-authored) lives in `ouronet-ns` on StoaChain
and is the source of truth. In brief, it **holds a price table** keyed by asset,
each row carrying: the **price** (a native Pact decimal — arbitrary precision, no
fixed-point needed), the **chain publish time**, the **upstream source timestamp**
(for staleness of the underlying data), a **monotonic round/sequence**, the
**publisher** account, and the **methodology** tag. It exposes a guarded
`publish-price` (oracle-writer only) and public `get-price` / `get-price-with-age`
reads, plus governance ops behind a *separate* keyset (§7). Full schema + function +
safety requirements are in the companion prompt.

> **Open question for the operator:** Ouronet already has on-chain price plumbing
> (`ouronet-core/interactions/ouroPriceFunctions.ts`). Decide whether Aletheia
> deploys a **standalone** oracle module or **feeds the existing Ouronet price
> table**. The prompt is written for a standalone module; adjust if it should write
> into the existing one.

---

## 6. The `/automaton/status` contract (first implementation)

Aletheia is the **first entity to implement the `/automaton/status` wire contract**
the Pantheon site (Phase 7) defines — so building Aletheia *validates* that contract.
It exposes at least:

- `health` — `ok | degraded | down`
- `lastAction` — last successful publish `{ asset, price, txId, at }`
- `nextScheduledAction` — next publish time (from Khronoton)
- `pauseState` — `running | paused`
- `recentActivity` — last N publishes

The Pantheon site reads this to render Aletheia's tile live (turning its stub green).

---

## 7. Automation vs governance (the safety split — non-negotiable)

The Codex-held **oracle-signer key can ONLY `publish-price`** — write a price. It
**cannot** register assets, change the authorized writer, or pause the module. Those
are **governance** ops behind a *separate human-signed keyset* (ideally timelocked).

Consequence: a compromise of Aletheia's automaton key can at worst **publish a wrong
price** (bounded, and immediately visible on `pantheon.ancientholdings.eu`) — it
cannot seize the module, redirect the writer, or brick the oracle. The Pact module
**also** guards against a fat-fingered/compromised publish with an on-chain
**max-deviation reject** (§ prompt) — a price jumping > X% vs the last is refused
unless governance overrides. Automation authority ≠ governance authority.

---

## 8. Deploy

- Container on the AncientHoldings hub fleet (like the other Automatons), DNS
  `aletheia.ancientholdings.eu`.
- The site serves: a **public price dashboard** (current BTC/USD + history +
  methodology + last-update age), a **consumable API** (`GET /price/BTC-USD`), and
  **`/automaton/status`**.
- Config-driven: asset list, source(s) + methodology, schedule/heartbeat, deviation
  threshold, `maxAge`, the target module + oracle account.

---

## 9. Phased plan (input to the eventual bee spec)

- **P1 — Bootstrap.** Service skeleton composing `pythia-client` + `codex-core` +
  `khronoton-core`; config schema (asset, source, methodology, schedule, thresholds,
  module/account); CI. No publishing yet.
- **P2 — Read + decide (MVP).** Chainlink BTC/USD read (EVM `eth_call`) + validation
  (staleness, sanity) + the decide step (MVP passthrough). TDD against a mocked feed.
- **P3 — Publish loop.** Codex-signed `publish-price` + submit to StoaChain +
  deviation/heartbeat gate + per-cycle isolation. (Requires the operator's Pact
  module deployed to a testnet from the prompt.)
- **P4 — Surface + deploy.** `/automaton/status` (the contract) + the minimal price
  dashboard + `aletheia.ancientholdings.eu` run-readiness.
- **P5 — (later) Multi-source aggregation.** Pythia external-world adapter + IQR +
  VWAP/median (DIA-style) + confidence, config-selectable per asset.

---

## 10. Open decisions
1. **Existing Ouronet oracle table** — standalone Aletheia module vs feed
   `ouroPriceFunctions`' table (§5). Operator call.
2. **Chainlink read location** — direct in Aletheia (fast MVP) vs Pythia `getPrice`
   adapter (correct home). Recommendation: direct first, migrate.
3. **Ethereum RPC** — which public/own EVM RPC to `eth_call` Chainlink through
   (a Pythia EVM adapter would pool these with failover, like its StoaChain dial).
4. **Deviation + heartbeat + maxAge** values per asset (sane defaults in config).

## Sources
- DIA methodology — [VWAPIR](https://docs.diadata.org/products/token-price-feeds/exchangeprices/vwapir-volume-weighted-average-price-with-interquartile-range-filter), [MAIR](https://docs.diadata.org/documentation/methodology/digital-assets/exchangeprices/mair-moving-average-with-interquartile-range-filter), [IQR filter](https://docs.diadata.org/documentation/methodology/exchangeprices/ir-interquartile-range-filter), [VWAP](https://docs.diadata.org/documentation/methodology/digital-assets/exchangeprices/vwap-volume-weighted-average-price).
- Chainlink — [Consuming Data Feeds](https://docs.chain.link/data-feeds/getting-started), [API reference](https://docs.chain.link/data-feeds/api-reference), [BTC/USD aggregator (Etherscan)](https://etherscan.io/address/0xf4030086522a5beea4988f8ca5b36dbc97bee88c), [staleness best practices](https://www.7blocklabs.com/blog/chainlink-oracle-security-best-practices-for-price-feeds-staleness-deviation-and-circuit-breakers).
