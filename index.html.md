# kc

**Knowledge Context** — machinery for making what an organisation knows retrievable, attributable and usable by both humans and agents.

> **Status: design phase — and the design concluded this should probably not be a package.**

> No implementation, and none is planned here yet. The research (below) found that the local package ecosystem already ships every component a knowledge-context layer implies, leaving one unclaimed gap: **access control at the retrieval boundary**. A design panel then argued that this contract belongs *inside* the retrieval substrate that already owns the pre-filter it depends on, rather than in a new distribution wrapped around it. See [`docs/plan.md`]() for the decision and the one condition that would reverse it.

> The PyPI name `kc` previously carried unrelated filtering utilities (≤ 0.0.7). Publishing is held closed in `pyproject.toml` so that 0.0.8 is not burned on a placeholder.

## Where to start

| Document                       | What it holds                                                                                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`docs/notes-whitepaper.md`]() | Notes mined from a vendor whitepaper on the category, with every claim tagged by evidential status                                                                    |
| [`docs/research.md`]()         | Literature review — organisational memory, knowledge management outcomes, ontology engineering, retrieval evaluation — including *what the evidence does not support* |
| [`docs/ecosystem.md`]()        | Prior art, external and internal: what to depend on, wrap, study, or avoid                                                                                            |
| [`docs/plan.md`]()             | The minimal first version — scope, non-scope, and the seams                                                                                                           |
| [`docs/open-decisions.md`]()   | What is still undecided, and what evidence would settle each question                                                                                                 |

## Install

```bash
pip install kc
```

## License

MIT
