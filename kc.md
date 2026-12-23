> built 2026-12-23 17:39 UTC from 4b3a8f0 (main) · kc 0.0.8. Details: build_info.json

# index.html.md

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


# api.html.md

# API reference

| [`kc`](_autosummary/kc.html.md#module-kc)   | Knowledge Context.   |
|-----------------------------------------------------------------|----------------------|


# _autosummary/kc.html.md

# kc

Knowledge Context.

Machinery for making what an organisation knows — scattered across documents,
trackers, chat logs, code and people’s heads — retrievable, attributable and
usable by both humans and agents.

This package is in the design phase. Nothing is implemented yet: the scope,
the seams and the open decisions are being worked out in `docs/` first
(`docs/plan.md` is the entry point). The public surface lands only once
that plan is approved, so treat anything here as provisional.


# about-this-build.html.md

# About this build

This documentation was built on **2026-12-23 17:39 UTC** from commit 4b3a8f0 on branch main, for **kc 0.0.8** (from pyproject.toml).

#### WARNING
The documentation and the package may be misaligned:

- The documented version (0.0.8) is ahead of the latest release on PyPI (0.0.7): these docs describe unreleased code.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | 4b3a8f095fb59fa0f40e9109e8ff4d640274fb03 |
| Branch              | main                                     |
| Tags at this commit | none                                     |
| Working tree        | clean                                    |
| Remote              | https://github.com/addaix/kc             |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | addaix/kc                                                                     |
| Run          | 51396326465                                                                   |
| Ref          | refs/heads/main                                                               |
| Event commit | 4b3a8f095fb59fa0f40e9109e8ff4d640274fb03 (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                             |
|---------------|-----------------------------|
| theme         | auto (Sphinx theme shibuya) |
| accent        | #006d6c                     |
| api_generator | autosummary                 |
| ignore        | tests/, scrap/, examples/   |
| agent_outputs | true                        |
| aggregates    | md                          |
| ai_artifacts  | true                        |

## Package on PyPI

Latest release: 0.0.7, older than the documented version (0.0.8).

## Reproduce

```bash
git clone https://github.com/addaix/kc && cd kc
git checkout 4b3a8f095fb59fa0f40e9109e8ff4d640274fb03
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).


