# MercadoLab

[English](README.md) | [Português (Brasil)](README.pt-BR.md)

![MercadoLab](./assets/img/file.svg "MercadoLab")

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python >=3.11](https://img.shields.io/badge/python-%3E%3D3.11-blue.svg)](https://www.python.org/downloads/release/python-3110/)

**A Python framework for constructing agent-based artificial financial market scenarios.**

MercadoLab provides a lightweight domain core for modelling tradable instruments, participants, orders, trades, order books, markets and discrete-time simulation. The current implementation offers a basic price-time priority microstructure without imposing a behavioural theory or trading strategy on participants.

The purpose of the framework is to **provide the infrastructure for researchers and developers to construct their own artificial market scenarios**, including Brazilian real estate investment funds (FIIs), cryptoassets, equities or hybrid scenarios, while leaving agent behaviour, external order-generation policies and experimental hypotheses open.

## Highlights

- **Explicit domain core:** `Ativo`, `Tempo`, `Investidor`, `Carteira`, `Posicao`, `Ordem`, `Transacao`, `LivroDeOfertas`, `Mercado` and `Simulacao`.
- **Behaviour-neutral simulation:** coordinates time and order submission without prescribing decision policies.
- **Explicit microstructure:** a price-time priority order book, order processing and settlement integrated with portfolios.
- **Extensibility:** suitable for research, teaching, prototyping and experimentation.
- **Modular architecture:** separates domain objects, trading and temporal coordination.
- **Executable examples:** minimal and annual simulations demonstrate use of the framework.

## Installation

MercadoLab is not currently published on PyPI. Install it from the repository using Python 3.11 or later.

```bash
git clone https://github.com/Hargenx/mercadolab.git
cd mercadolab
python -m pip install .
```

### Local development

Install in editable mode with development tools:

```bash
python -m pip install -e ".[dev]"
```

## Framework core

The current core comprises ten public classes. Identifiers remain in Portuguese to preserve the existing API and experimental compatibility.

| Class | Responsibility |
|---|---|
| `Ativo` | Tradable instrument |
| `Tempo` | Discrete simulation time |
| `Investidor` | Market participant |
| `Carteira` | Cash and holdings of a participant |
| `Posicao` | Quantity held and average acquisition price |
| `Ordem` | Buy or sell instruction |
| `Transacao` | Execution between compatible orders |
| `LivroDeOfertas` | Active orders for an asset |
| `Mercado` | Registered assets, order books, trade history and order submission |
| `Simulacao` | Temporal coordination and controlled submission to the market |

These components provide a reusable basis for building scenarios without binding the core to a particular economic theory or agent strategy. See the [API guide](docs/en/api.md).

## Minimal example

```python
from decimal import Decimal

from mercadolab.api.ativo import Ativo, TipoAtivo
from mercadolab.api.carteira import Carteira
from mercadolab.api.investidor import Investidor
from mercadolab.api.mercado import Mercado
from mercadolab.api.ordem import LadoOrdem, TipoOrdem
from mercadolab.api.posicao import Posicao
from mercadolab.api.simulacao import Simulacao
from mercadolab.api.tempo import Tempo

# 1. Create an asset
fii = Ativo(
    ticker="XPML11",
    tipo=TipoAtivo.FII,
    nome="Example FII XPML11",
    moeda="BRL",
    tick_size=Decimal("0.01"),
    lote_padrao=1,
)

# 2. Create a market and register the asset
mercado = Mercado(nome="Example FII market")
mercado.adicionar_ativo(fii)

# 3. Create investors
comprador = Investidor(
    nome="Buyer",
    carteira=Carteira(caixa=Decimal("10000.00")),
)

vendedor = Investidor(
    nome="Seller",
    carteira=Carteira(caixa=Decimal("0.00")),
)

# 4. Assign the seller an initial position
vendedor.carteira.posicoes[fii.ticker] = Posicao(
    ativo=fii,
    quantidade=10,
    preco_medio=Decimal("100.00"),
)

# 5. Create a simulation
sim = Simulacao(mercado=mercado, tempo_atual=Tempo(tick=0))
sim.adicionar_investidor(comprador)
sim.adicionar_investidor(vendedor)

# 6. Create orders in the same tick
ordem_venda = vendedor.emitir_ordem(
    ativo=fii,
    lado=LadoOrdem.VENDA,
    tipo=TipoOrdem.LIMITADA,
    quantidade=5,
    tempo=sim.tempo_atual,
    preco_limite=Decimal("105.00"),
)

ordem_compra = comprador.emitir_ordem(
    ativo=fii,
    lado=LadoOrdem.COMPRA,
    tipo=TipoOrdem.LIMITADA,
    quantidade=5,
    tempo=sim.tempo_atual,
    preco_limite=Decimal("105.00"),
)

# 7. Execute one tick
transacoes = sim.executar_tick([ordem_venda, ordem_compra])

print("Current time after the tick:", sim.tempo_atual)
print("Number of trades:", len(transacoes))

for t in transacoes:
    print(
        t.ativo.ticker,
        t.quantidade,
        t.preco,
        t.valor_total,
    )

print("Buyer cash:", comprador.carteira.caixa)
print("Seller cash:", vendedor.carteira.caixa)
print("Buyer position:", comprador.carteira.obter_posicao(fii))
print("Seller position:", vendedor.carteira.obter_posicao(fii))
```

This example demonstrates the end-to-end flow: asset creation, market registration, order issuance, trade execution and portfolio updates. The buyer pays BRL 525.00 for five units, leaving BRL 9,475.00 in cash; the seller receives BRL 525.00 and retains five units.

## More complete example

The repository includes a simplified annual simulation with multiple investors in [`src/mercadolab/scenarios/exemplo_simulacao_anual.py`](src/mercadolab/scenarios/exemplo_simulacao_anual.py). It demonstrates multiple participants, external order generation, 252 simulation ticks, transactions, traded value and final portfolio state without prescribing internal strategies.

### Running the examples

After installing in editable mode, run the examples as package modules:

```bash
python -m mercadolab.scenarios.exemplo_minimo_fii
python -m mercadolab.scenarios.exemplo_simulacao_anual
python -m mercadolab.scenarios.exemplo_coleta_metricas
```

For plots, install the plotting dependencies and run:

```bash
python -m pip install -e ".[plot]"
python -m mercadolab.scenarios.exemplo_graficos_metricas
```

### Executable Google Colab notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hargenx/mercadolab/blob/main/notebooks/validacao_mercadolab.en.ipynb) (English) · [Original Portuguese notebook](notebooks/validacao_mercadolab.ipynb)

The notebook checks the public API, runs the automated suite and minimal example, generates annual metrics and plots, and compares SHA-256 hashes of two CSV-generation runs. Colab pins the reference source revision; local execution uses the checked-out revision and records it. The project previously documented matching results and CSV hashes on Windows and Colab: 11,243 trades and total simulated traded value of BRL 2,031,928.00. See the [reproduction guide](docs/en/reproducibility.md) for the exact revisions and scope of evidence.

## Design philosophy

MercadoLab is a **construction toolkit**, not a closed market model. It supplies infrastructure rather than ready-made strategies, coordinates simulation time without prescribing agent behaviour, processes orders and trades without fixing an economic theory, and permits different scenarios on a common conceptual foundation.

This core can be used for FII markets, cryptoasset markets, equity markets, synthetic academic scenarios and experimental prototypes with customised microstructures. The last may require extending or replacing the default execution rules.

## What the framework leaves open

The framework does not prescribe agent decision strategies, mandatory investor subclasses, a universal price-formation model, a single economic theory, a fixed set of scenarios or a mandatory concurrency policy. These choices belong to the researcher or developer. The supplied market mechanism itself uses the documented resting-order execution price and price-time rules.

## Concurrency and reproducibility

The default execution path is serial. `Simulacao` advances time; `Mercado` processes orders and settles trades. Within a tick, orders are submitted in list order. The book ranks orders by price and submission tick, preserving insertion order for ties through Python's stable sort. Active limit orders can remain in the book; unfilled market-order quantities expire.

In the annual reference scenario, the random seed is reset before each run. The same code, configuration and seed produce repeatable aggregate output in the documented setup; an automated test compares the console output of two runs. The optional `Simulacao.coletar_ordens` interface can collect orders through a thread pool, but matching and settlement remain serial. Concurrent use of a shared pseudo-random generator may change the order of random draws even with a fixed seed. Experiments should document how random streams and order sequences are controlled.

## Scientific motivation

Artificial market implementations often combine microstructure, execution policies, agent behaviour and experimental hypotheses in the same code. This coupling can limit reuse and controlled comparisons. MercadoLab provides a basic, explicit price-time priority mechanism while keeping behavioural choices in user-defined scenarios.

The architecture distinguishes trading and portfolio settlement, temporal coordination, external order generation, and behavioural and experimental hypotheses. This separation supports reproducibility, extensibility, architectural clarity, scenario comparisons, teaching and research. The software originated in master's research at the Graduate Program in Informatics (PPGI), Federal University of Rio de Janeiro (UFRJ), Brazil. The reference scenario demonstrates software operation; it is not a calibrated market model.

## Tests

Automated tests cover asset creation, order issuance and validation, order-book organisation, market submission, trade generation, portfolio updates, advancement of simulation time and repeatability of the annual example.

```bash
python -m pytest
```

## Development

- Lint: `ruff check .`
- Tests: `pytest`
- Static type checking of the core: `mypy`

## Roadmap

- [ ] Expand examples of framework use.
- [ ] Formalise extension contracts for strategies and agents.
- [ ] Add reference scenarios without coupling them to the core.
- [ ] Expand documentation for notebooks and Google Colab.
- [ ] Develop optional concurrent order collection further.
- [ ] Expand metrics collection for experimental analysis.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md) and [Security Policy](SECURITY.md). Open [GitHub Issues](https://github.com/Hargenx/mercadolab/issues) for ordinary questions, suggestions and reproducible bug reports. Report security concerns privately as described in the policy.

## License

Distributed under the MIT license. See [LICENSE](LICENSE).

## Citation

Citation metadata is available in [CITATION.cff](CITATION.cff). Use GitHub's **Cite this repository** feature to obtain citation formats such as BibTeX and APA. When citing experimental results, specify the exact version and commit. The [software paper](paper/paper.md) is a manuscript in preparation for submission, not a published article.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the version history and architectural changes.
