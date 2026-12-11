# MercadoLab — Research evidence and reproducibility

Status: 11 December 2026. This record distinguishes research use, software verification and experimental repeatability.

## Research use

MercadoLab was developed in the context of the author's master's research in Informatics (PPGI/UFRJ). The October 2026 qualification research project, *Um Framework Baseado em Agentes para Simulação de Investimentos no Mercado Financeiro*, describes the ten domain abstractions, the separation of agent decisions from execution, and the analysis of the reference scenario. Its abstract reports 100 investors, 252 steps, seed 42, 16,400 submitted orders, 11,243 transactions and BRL 2,031,928.00 in simulated traded value. The project distinguishes the implemented framework from future empirical evaluation. The qualification manuscript is unpublished and is not distributed with this repository record.

## Public development history

According to the maintainer, MercadoLab has been public since its creation on 21 September 2025. The repository was publicly accessible at the 11 December 2026 audit, and its main-branch history contained 59 commits (September 2025: 4; November 2025: 2; March 2026: 5; April 2026: 11; August 2026: 17; December 2026: 20). Historical visibility is the maintainer’s statement, not an independently verified visibility log. The [commit history](https://github.com/Hargenx/mercadolab/commits/26768475a181154ff7274217ee4452bd155d773d/) documents the recorded development activity through the audited revision.

## Inspectable artifacts

| Artifact | Stable reference |
|---|---|
| Reference source, package version 0.2.0 | [Commit `14a14dd`](https://github.com/Hargenx/mercadolab/tree/14a14dd8afd06909a49476156c1ebe00d0c8df77) |
| Reference CSV | [Archived CSV](https://github.com/Hargenx/mercadolab/blob/14a14dd8afd06909a49476156c1ebe00d0c8df77/metricas_simulacao_anual.csv) |
| English notebook with recorded execution | [Notebook](https://github.com/Hargenx/mercadolab/blob/0d9ed4f5824bb600deab51c6788ed957b60a28ac/notebooks/validacao_mercadolab.en.ipynb) |
| Original Portuguese notebook | [Notebook](https://github.com/Hargenx/mercadolab/blob/26768475a181154ff7274217ee4452bd155d773d/notebooks/validacao_mercadolab.ipynb) |
| Bilingual API and reproduction documentation | [Guides](https://github.com/Hargenx/mercadolab/tree/26768475a181154ff7274217ee4452bd155d773d/docs) |
| CI for notebook update | [Run 48843887583](https://github.com/Hargenx/mercadolab/actions/runs/48843887583) |
| Latest CI at audit | [Run 48845233576](https://github.com/Hargenx/mercadolab/actions/runs/48845233576) |
| JOSS draft compilation (V4) | [Run 48845059539](https://github.com/Hargenx/mercadolab/actions/runs/48845059539) |

## Recorded results

The English notebook stores a completed Windows execution against the reference commit (Python 3.15.3 as recorded by the notebook). It reports 19 passing tests, successful Ruff and Mypy checks, the minimum scenario, the annual scenario, two CSV generations and five visualizations. The CI separately passed in Python 3.11 and 3.12 and validated distribution builds. These checks do not imply that CI executes the notebook.

| Metric | Recorded value |
|---|---:|
| Investors | 100 (scenario configuration) |
| Ticks | 252 |
| Seed | 42 |
| Submitted orders | 16,400 |
| Trades | 11,243 |
| Simulated traded value | BRL 2,031,928.00 |

Both generated CSV files in the English notebook had the following SHA-256 digest:

```
38a21c1ff1cc1d5ba1b7ee1185de73d413b240a515a567d738b404df8156ac83
```

The digest above was read from the stored outputs, not independently recomputed in this audit. The English notebook compares two regenerated files within one environment; it does not itself assert equality with the archived CSV. The repository also documents earlier Windows/Colab agreement. Use the [reproduction guide](https://github.com/Hargenx/mercadolab/blob/26768475a181154ff7274217ee4452bd155d773d/docs/en/reproducibility.md) to repeat the workflow.

## Scope

These artifacts document a research workflow and software verification. They do not demonstrate independent adoption, empirical calibration, investment performance, or validation of stylized facts. No third-party reproduction is claimed. The qualification manuscript may be supplied to the editorial team subject to author and institutional permissions.
