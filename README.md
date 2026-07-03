# Aletheia

> *Truth, unconcealed.* (Ἀλήθεια — the Greek goddess and philosophical
> concept of truth as un-hiddenness.)

The **price oracle of the Ouronet ecosystem** — an Automaton that:

1. **Reads markets through Pythia** — exchange APIs, price
   aggregators, order-book data from the external-world truth domain.
2. **Aggregates honestly** — median across N independent sources,
   TWAP smoothing, outlier rejection. No single source can lie to the
   chain.
3. **Signs with its Codex** — an oracle-signer key registered as an
   authorised writer to Ouronet's on-chain oracle table. Automation
   authority only: the key can publish prices and nothing else.
4. **Publishes on a Khronoton schedule** — per-asset intervals with
   staleness caps; every publish is a signed, auditable transaction.

Public dashboard at **aletheia.ancientholdings.eu** shows current
prices, feed sources, aggregation method, and full publish history.

## Role in the Pantheon architecture

Aletheia is the **first Automaton** — a self-moving mechanism composed
from the three Constructors plus business logic:

```
Pythia (data) + Codex (keys) + Khronoton (heartbeat) + aggregation logic
                        = Aletheia
```

There is deliberately **no framework package** between Aletheia and
the Constructors — Aletheia pins `@ancientpantheon/pythia-client`,
`@ancientpantheon/codex-core`, and `@ancientpantheon/khronoton-core`
directly. As the first real Automaton, Aletheia's implementation
*establishes* the composition pattern that later Automatons
(Caduceus-Automaton, Dalos-Automaton, Mnemosyne-Automaton) follow.

Aletheia also exposes the **Automaton status endpoint**
(`/automaton/status`: health, last action, next scheduled action,
pause state) — the wire contract that lets the
[Pantheon](https://github.com/AncientPantheon/Pantheon) observability
site display every Automaton uniformly.

## Status

**Scaffold.** No code yet. Building Aletheia is Phase 6 of the
AncientPantheon kickstart plan — it requires the three Constructors
(Phases 3–5) to exist first.

## License

See [LICENSE](LICENSE) — all rights reserved pending a final
(expected permissive) license decision before first release.
