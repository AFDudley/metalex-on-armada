# MetaLeX on Armada

Armada's proposals for integrating MetaLeX with Armada, published at [afdudley.github.io/metalex-on-armada](https://afdudley.github.io/metalex-on-armada/).

- **[`index.html`](index.html)** — *Ethereum L1 integration plan (pre-L2).* Opens directly on the clean per-engagement EVM address integration for MetaLeX on Ethereum L1 (funded and returned via Armada's shielded pool and `armada-nitro`), with a link to the later private-chain proposal. Authoritative Markdown source: [`AFDudley/armada-laconic/armada-metalex-plan.md`](https://github.com/AFDudley/armada-laconic/blob/main/armada-metalex-plan.md).
- **[`private-chain.html`](private-chain.html)** — *Private-chain / watcher-party proposal (draft for review, 2026-11-09).* Holds all of the documents below as one self-contained page, with a link back to `index.html`.

| File | Content |
|---|---|
| [`summary.md`](summary.md) | The proposal on one page: what MetaLeX gets, how it differs from Prividium, what it costs, what MetaLeX must trust and decide. Read this first. |
| [`invariants.md`](invariants.md) | The requirements of the system for MetaLeX to accept. 65 come from MetaLeX's plan, each with its quotation. 46 come from Armada's design, each with the mechanism that holds it. |
| [`guarantees.md`](guarantees.md) | For each party: what it can check, what it must trust, and what happens to it when another party fails |
| [`system-design.md`](system-design.md) | How MetaLeX's unchanged Cybercorps contracts run on Armada. Watcher parties run the issuer states and anchor them to Ethereum L1. Payments are armada-nitro Nitro payments, and scrip is armada-nitro notes. It also covers holder proofs, self-help, and what holds without a zkEVM. |
| [`cost-comparison.md`](cost-comparison.md) | The monthly cost of MetaLeX's Prividium plan and of this design, on the basis of MetaLeX's own cost tables. It also compares their operational complexity. |
| [`invariant-review.md`](invariant-review.md) | Armada's review of MetaLeX's private-chain plan: no contradictions among its requirements, three open points |
| [`glossary.md`](glossary.md) | The terms these documents use |

## Fonts

`index.html` and `private-chain.html` embed two fonts:

| Font | License |
|---|---|
| [Figtree](https://github.com/erikdkennedy/figtree), weights 400 and 600, as static instances | SIL Open Font License 1.1. The license text is in [`OFL-Figtree.txt`](OFL-Figtree.txt). |
| [Pixel Operator Mono](https://www.dafont.com/pixel-operator.font), by Jayvee Enaguas | Public domain |
