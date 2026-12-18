# ProofBasket — open methodology

How [proofbasket.com](https://proofbasket.com) selects discount codes, orders them and calculates what a shopper
actually pays for a basket in UK and US online stores.

- [METHODOLOGY.md](METHODOLOGY.md) — sources, rules for reading offer conditions, ordering, calculators.
- [examples/](examples/) — synthetic baskets with results computed by the site's calculator engine
  (`calculator-scenarios-gb.json`, `calculator-scenarios-us.json`).
- [CHANGELOG.md](CHANGELOG.md) — every change to the method, dated.

Key points:

- Offers come only from official affiliate-network feeds, from programmes whose terms allow coupon sites.
- Codes are **not** tested at checkout and are labelled that way.
- Commission has no effect on which offers are shown or their order.
- Calculators always compare against paying with no code, and never pick a winner when a condition is unknown.

This repository contains no offers, codes, store data or source code.

## Licence

[CC BY 4.0](LICENSE). Cite as described in [CITATION.cff](CITATION.cff):
"ProofBasket methodology, https://proofbasket.com".
