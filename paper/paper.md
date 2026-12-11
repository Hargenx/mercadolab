---
title: 'MercadoLab: A Python Framework for Agent-Based Artificial Financial Markets'
tags:
  - Python
  - agent-based modeling
  - artificial financial markets
  - market microstructure
  - limit order book
  - research software
authors:
  - given-names: Raphael
    surname: Mauricio Sanches de Jesus
    orcid: 0009-0003-3755-2423
    affiliation: 1
affiliations:
  - name: Independent Researcher, Rio de Janeiro, Brazil
    index: 1
date: 11 December 2026
bibliography: paper.bib
---

# Summary

MercadoLab is an open-source Python framework for constructing agent-based artificial financial market scenarios. It combines a discrete-time simulation interface with a central limit order book for each registered asset, price-time priority, partial trade execution, and explicit portfolio accounting. Its central design decision is to separate order-generation policies from market execution: researchers define how investors decide to trade, while the framework processes orders, records transactions, and updates cash and asset positions. This separation enables controlled experiments with alternative behavioral assumptions under a shared trading mechanism. MercadoLab targets computational economics, financial microstructure research, and research-oriented teaching. The software is distributed under the MIT license, requires Python 3.11 or later, and has no mandatory third-party runtime dependencies [@MauricioSanchesDeJesus2026].

# Statement of need

Agent-based financial market experiments combine behavioral hypotheses with rules governing order execution and financial state. Investigating the consequences of alternative decision policies requires a consistent environment in which orders, trades, positions, and cash are represented explicitly. When these responsibilities are implemented together in scenario-specific scripts, changing an investor strategy can also require modifying unrelated execution and accounting code. This makes the experimental configuration harder to isolate and reuse.

MercadoLab provides a domain-specific foundation for experiments in which the behavioral model belongs to the researcher. For example, a study could compare randomly acting investors, fundamental-value-based traders, and trend-following traders while preserving the same asset definitions, price increments, lot sizes, and settlement rules. Each policy would generate orders through the public interface instead of implementing its own exchange. Explicit portfolio state makes the financial consequences of executions inspectable, while scenario-controlled order submission and seeded random-number generation provide a basis for reproducible experimental protocols. These capabilities also make the framework suitable for teaching the interaction between order-book dynamics and portfolio accounting.

# State of the field

General-purpose agent-based modeling platforms such as Mesa [@mesa2025] and AgentPy [@agentpy2021] provide reusable facilities for defining agents, organizing models, and conducting computational experiments. MercadoLab provides a domain-specific counterpart to these platforms: reusable financial abstractions and explicit trading contracts for artificial financial markets.

ABIDES [@byrd2020] supports financial experiments through discrete-event simulation, with message-based communication and explicit timing between market participants and an exchange. MercadoLab uses a coarser discrete-time abstraction and serial trade execution, making scenario-defined order sequences and portfolio state central to its interface. Bristol Stock Exchange (BSE) [@cliff2018] provides a minimal limit-order-book exchange and a collection of trading algorithms for teaching and research. MercadoLab emphasizes separately reusable asset, portfolio, position, order, and simulation objects, with behavioral rules supplied by the scenario rather than embedded in its trading core.

PyMarket [@kiedanski2020] supports the construction and comparison of market mechanisms, including auction and peer-to-peer trading approaches. MercadoLab instead centers on an evolving financial state across simulation ticks, with an order book per asset and trade-by-trade updates of cash and positions. MercadoLab combines explicit financial bookkeeping, an order-driven execution mechanism, and externally defined behavioral policies in a lightweight Python package. Its domain API enables researchers to compose experiments around the same financial infrastructure while varying investor behavior.

# Software design

The public API organizes ten domain abstractions into financial state, trading execution, and temporal coordination. `Ativo` (asset), `Investidor` (investor), `Carteira` (portfolio), and `Posicao` (position) represent instruments and participants' holdings. `Ordem` (order), `Transacao` (transaction), `LivroDeOfertas` (order book), and `Mercado` (market) represent trading instructions, executions, and the matching environment. `Tempo` (time) and `Simulacao` (simulation) coordinate discrete steps. The Portuguese identifiers reflect the Brazilian academic context of the project; English equivalents are provided here to make the public interface accessible to international readers.

![Conceptual architecture of MercadoLab. External policies generate orders; the simulation submits them to the market, which matches orders, records trades and settles portfolios. The scenario can inspect the resulting state and collect experimental metrics.](figures/architecture.png){ width=80% }

An asset defines a ticker, currency, price increment, and standard lot size. The market maintains a separate order book for each registered asset. Orders are processed against the best available opposite-side resting order, with execution at the resting order's limit price. Matching supports partial executions. Active limit orders with a remaining quantity enter or remain in the book. When opposing liquidity is absent or insufficient, a market order executes against available compatible, settleable orders; any unfilled quantity expires and is never added to the book. Settlement checks available cash and asset holdings before a transaction is applied. Monetary values use Python's `Decimal` type, preserving explicit decimal arithmetic.

Within each tick, `Mercado` receives orders sequentially in the order supplied by `Simulacao`; the core does not shuffle submissions. The order book enforces price-time priority, ranking orders by price, submission tick, and arrival sequence within the same tick via Python's stable sorting. Time advances after the submitted list has been processed. The optional external order-collection interface supports serial collection or collection through a thread pool, but matching and settlement remain serial. The reference scenario uses serial execution. Concurrent policies that consume a shared pseudo-random generator require additional controls to preserve deterministic behavior.

The source package is configured through `pyproject.toml`; optional dependencies for data analysis, plotting, and development remain separate from the runtime core. Executable examples cover a minimal two-participant trade, an annual simulation, metrics collection, and visualization. Automated tests cover domain contracts, trading and settlement, temporal coordination, and the repeatability of the annual example's console output. Continuous integration runs tests, linting, and static type checking under Python 3.11 and 3.12 and validates package distributions.

# Research impact statement

MercadoLab was developed as the computational foundation of the author's master's research on agent-based artificial financial markets in the Graduate Program in Informatics (PPGI) at the Federal University of Rio de Janeiro (UFRJ), Brazil. The October 2026 master's qualification project [@MauricioSanchesDeJesusQualification2026] uses the implemented framework and analyzes its reference scenario to distinguish software verification, experimental repeatability, and subsequent empirical evaluation. The domain abstractions and external order-generation interface provide the common infrastructure for investigating alternative investor decision policies.

The reference scenario in version 0.2.0 (commit `14a14dd8afd06909a49476156c1ebe00d0c8df77`) represents a synthetic trading year through 252 discrete steps. It initializes 100 investors with heterogeneous randomly generated cash and holdings in a single example asset identified as XPML11, using pseudo-random seed 42. An external stochastic policy selects buying, selling, or inactivity subject to available cash and holdings; submitted orders are limit orders. The [archived metrics dataset](https://github.com/Hargenx/mercadolab/blob/14a14dd8afd06909a49476156c1ebe00d0c8df77/metricas_simulacao_anual.csv) records 16,400 submitted orders, 11,243 trade executions, and BRL 2,031,928 in simulated traded value. The per-tick CSV contains counts, traded value, volume-weighted mean execution price, and last execution price.

The module `mercadolab.scenarios.exemplo_coleta_metricas` generates the CSV, while `mercadolab.scenarios.exemplo_graficos_metricas` produces its visualizations. The [English validation notebook](https://github.com/Hargenx/mercadolab/blob/0d9ed4f5824bb600deab51c6788ed957b60a28ac/notebooks/validacao_mercadolab.en.ipynb) installs the exact reference revision and records a completed Windows execution with 19 passing tests, successful lint and type checks, the expected aggregate metrics, five generated plots, and identical SHA-256 digests across two regenerated CSV files. The [Portuguese notebook](https://github.com/Hargenx/mercadolab/blob/26768475a181154ff7274217ee4452bd155d773d/notebooks/validacao_mercadolab.ipynb) provides a complementary Colab entry point. Its Colab setup pins revision `6ab9db282acd9268ea1877bae04ab2d7f09eeee0`, which contains the same Python source and metrics as the reference commit. The repository documents earlier agreement between Windows and Google Colab; the saved English notebook demonstrates repeatability within its recorded environment.

The [bilingual API and reproduction guides](https://github.com/Hargenx/mercadolab/tree/26768475a181154ff7274217ee4452bd155d773d/docs) describe the public contracts and experimental procedure. [Continuous integration](https://github.com/Hargenx/mercadolab/actions/runs/48843887583) independently checks installation, linting, tests, type checking and distribution builds under the repository's configured Python versions. These artifacts make the research workflow inspectable and reusable. The reference scenario demonstrates software operation and repeatability rather than empirical calibration or confirmation of stylized facts.

# AI usage disclosure

During software development, the author used OpenAI ChatGPT to assist with testing and occasional targeted code corrections. OpenAI ChatGPT (GPT-6.2) also assisted in drafting, restructuring, and editing this manuscript, identifying and checking related literature, inspecting the public implementation, and verifying aggregate statistics from the archived CSV. It also assisted in preparing the conceptual architecture figure and submission audit, translating and revising the bilingual documentation and citation metadata, drafting the English validation notebook and its checks, and preparing the GitHub Actions workflow for the JOSS draft PDF. The author made the core design decisions, reviewed, edited, and validated all AI-assisted outputs, and assumes full responsibility for the software and manuscript content, including its accuracy, originality, licensing, and scientific integrity.

# Acknowledgements

The author acknowledges Eber Assis Schmitz and Sildenir Alves Ribeiro for their academic supervision and guidance during the master's research at the Federal University of Rio de Janeiro (UFRJ).

# References
