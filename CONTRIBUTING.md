# Contributing to MercadoLab

[English](CONTRIBUTING.md) | [Português (Brasil)](CONTRIBUTING.pt-BR.md)

Thank you for considering a contribution to **MercadoLab**. The project aims to provide a clear, extensible and reproducible foundation for agent-based artificial market scenarios. Contributions should respect the architectural and quality principles below.

## Fundamental principles

1. MercadoLab provides a basic, explicit microstructure, currently based on a price-time priority order book.
2. The core must not prescribe trading strategies or participant behaviour.
3. The core should remain small, clear, extensible and independent of experimental scenarios.
4. The public API, internal implementation and scenarios should retain distinct responsibilities.
5. Experimental changes must preserve or document their reproducibility conditions.

Specific strategies, behavioural rules and experimental hypotheses belong outside the core: in `src/mercadolab/scenarios/`, clearly identified academic examples or complementary packages built on the public API.

## Repository structure

```text
mercadolab/
├── .github/workflows/    # continuous integration and publishing
├── assets/               # documentation assets
├── docs/                 # English and Brazilian Portuguese guides
├── notebooks/            # executable research notebooks
├── paper/                # software paper manuscript
├── src/mercadolab/
│   ├── api/              # public domain components
│   ├── scenarios/        # executable scenarios and examples
│   └── tests/            # automated tests
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
└── pyproject.toml        # packaging and tool configuration
```

Explain the motivation, architectural impact and relationship to MercadoLab's design whenever changing this structure.

## Accepted contributions

Contributions are especially welcome in the following areas:

- clarity and consistency of the public API;
- domain contracts, validation and docstrings;
- order processing, matching and financial settlement;
- temporal coordination and reproducibility;
- automated tests;
- documentation and executable examples;
- reference scenarios separate from the core;
- optional metrics collection and export;
- performance improvements supported by objective evidence.

## Changes requiring special care

Pay particular attention to classes and enumerations in `src/mercadolab/api/`, order processing and matching, cash and positions and average acquisition prices, simulation time, public exports in `__init__.py`, and package restructuring or removal of legacy code. Explain what changed, why it was necessary, its effect on API and behaviour, the tests demonstrating it and any accompanying example, documentation or changelog changes.

## Coding guidelines

### General style

- Write modern, readable Python.
- Use `snake_case` for functions and methods, `PascalCase` for classes.
- Choose clear, consistent domain names; avoid mixed naming styles in a module.
- Preserve existing Portuguese public identifiers unless an intentional breaking change is justified and documented.

### Clarity and responsibility

Each class or function should have a clear responsibility. Avoid unnecessary coupling between layers. Scenario-specific behaviour normally belongs outside the core.

### Docstrings

Document public classes and methods. Prefer concise, informative docstrings explaining intent rather than restating names. For new international documentation, use clear English and preserve the meaning of existing contracts.

### Typing

Use type hints whenever possible. Prefer explicit, stable signatures. Document typing changes that affect the public API.

## Core and execution rules

Changes to market processing must preserve or document price-time priority; maintain consistent orders, trades, cash and positions; avoid undocumented side effects; preserve documented reproducibility conditions; and update tests and examples when behaviour changes. Optimisations must not reduce clarity without technical justification and objective evidence of benefit.

## Tests and quality checks

Install the project in editable mode with development dependencies:

```bash
python -m pip install -e ".[dev]"
ruff check .
pytest
mypy
```

Relevant contributions must add or update tests. Priorities are unit tests of domain contracts, integration tests across books, market, portfolios and simulation, regression tests for fixed bugs, and reproducibility tests for deterministic scenarios. A changed observable behaviour must be tested alongside the invariants that should remain valid.

## Performance and measurement

Performance claims require reproducible evidence: compared revisions, configuration, scenario size, number of repetitions, execution environment, and before/after results. Benchmarks are not required for every contribution, but are needed when performance is part of the justification.

## Examples and scenarios

Examples should be short, executable, consistent with the current API, and illustrate the role of the core and execution layer. More specific scenarios may be accepted if optional, clearly identified, separate from the core's economic assumptions and not disruptive to the public package interface.

## Public API

The scenario-building API is concentrated in `src/mercadolab/api/` and explicitly exported symbols in `__init__.py`. Modules in `src/mercadolab/scenarios/` are reference scenarios, not part of the stable public interface.

Adding, removing or renaming public classes, enums, methods or attributes, changing signatures, validation or observable outcomes, or modifying exports requires justification, associated tests, updated examples and documentation, migration instructions for incompatibilities and a `CHANGELOG.md` entry.

## Changelog

Record meaningful changes, particularly to the public API, matching rules, portfolio updates, temporal coordination, reproducibility, architecture and usage documentation. Preserve existing historical entries.

## Submitting a contribution

Include a summary, motivation, affected files, public API impact, test impact, documentation impact and relevant additional notes in the pull request. For support or ordinary bug reports, open a [GitHub issue](https://github.com/Hargenx/mercadolab/issues) with the commit, Python version, operating system, expected/observed behaviour and a minimal example. Security reports must follow [SECURITY.md](SECURITY.md).

## Contributions likely to be declined

- experimental strategies or behaviours coupled to the core;
- matching changes without behavioural tests;
- changes that leave cash, positions, orders and trades inconsistent;
- public API breakage without justification and migration documentation;
- premature abstractions without a demonstrable use case;
- pseudo-random scenarios without a documented seed or configuration;
- unsupported performance claims;
- large changes without architectural impact documentation.

## Discussions and suggestions

For questions about architecture, core scope, optional scenarios versus core components, naming or refactoring impact, open an issue before a pull request. This helps maintain consistency and avoid rework.

## Code of conduct

Follow the [Code of Conduct](CODE_OF_CONDUCT.md). Thank you for helping make MercadoLab clearer, more consistent and useful for research, teaching and experimentation.
