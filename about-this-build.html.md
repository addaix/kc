# About this build

This documentation was built on **2026-12-24 01:05 UTC** from commit 7eab8ac on branch main, for **kc 0.0.8** (from pyproject.toml).

#### WARNING
The documentation and the package may be misaligned:

- The documented version (0.0.8) is ahead of the latest release on PyPI (0.0.7): these docs describe unreleased code.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | 7eab8acd1ca5ee785352e95fb1e96b73e19ae935 |
| Branch              | main                                     |
| Tags at this commit | none                                     |
| Working tree        | clean                                    |
| Remote              | https://github.com/addaix/kc             |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | addaix/kc                                                                     |
| Run          | 51478868655                                                                   |
| Ref          | refs/heads/main                                                               |
| Event commit | 7eab8acd1ca5ee785352e95fb1e96b73e19ae935 (in the history of the built commit) |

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
git checkout 7eab8acd1ca5ee785352e95fb1e96b73e19ae935
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).
