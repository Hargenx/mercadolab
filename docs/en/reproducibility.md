# Reproducing the reference scenario

[English](../en/reproducibility.md) | [Português (Brasil)](../pt-BR/reproducibilidade.md)

Use a fresh clone and preferably a dedicated virtual environment with Python 3.11 or 3.12. Activate it according to your operating system before the following commands. The historical reference is package version 0.2.0 at `14a14dd8afd06909a49476156c1ebe00d0c8df77`. The original notebook pins `6ab9db282acd9268ea1877bae04ab2d7f09eeee0` in Colab; the comparison between these revisions shows only README, changelog and notebook changes, not Python or metrics changes. The English notebook pins the manuscript reference. Preserve both historical hashes.

## Run the checks

```bash
git clone https://github.com/Hargenx/mercadolab.git mercadolab-reference
cd mercadolab-reference
git checkout --detach 14a14dd8afd06909a49476156c1ebe00d0c8df77
python -m pip install -e ".[dev,data,plot]"
ruff check .
python -m pytest
mypy
python -m mercadolab.scenarios.exemplo_minimo_fii
python -m mercadolab.scenarios.exemplo_simulacao_anual
python -m mercadolab.scenarios.exemplo_coleta_metricas
python -m mercadolab.scenarios.exemplo_graficos_metricas
```

## Check the generated CSV

```python
import csv
from decimal import Decimal
from hashlib import sha256
from pathlib import Path

path = Path("metricas_simulacao_anual.csv")
with path.open(encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f))
assert [int(r["tick"]) for r in rows] == list(range(252))
assert sum(int(r["ordens"]) for r in rows) == 16400
assert sum(int(r["transacoes"]) for r in rows) == 11243
assert sum((Decimal(r["volume"]) for r in rows), Decimal(0)) == Decimal("2031928.00")
print(sha256(path.read_bytes()).hexdigest())
```

Repeat `python -m mercadolab.scenarios.exemplo_coleta_metricas`, then run the same verification again and compare SHA-256 values. Record Python version, OS, commit, dependency versions (`python -m pip freeze`), both hashes and console/test output. Keep this record with the experiment. The source generator overwrites the metrics CSV in the working directory; use the dedicated clone, not a working copy with unsaved research data.

## Scenario and interpretation

100 investors, seed 42, one synthetic FII labelled XPML11, 252 ticks representing a notional trading year. An external stochastic policy chooses limit buy, limit sell or inactivity, constrained by available cash and holdings. The CSV records tick, order count, transaction count, traded monetary value, volume-weighted execution price and last execution price. The historical totals are 16,400 orders, 11,243 trades and BRL 2,031,928.00. The CSV does not contain individual portfolio histories or bid-ask spreads. This scenario verifies software behaviour and repeatability of aggregate results; it does not establish empirical calibration, stylised facts or investment performance.

The repository reports matching Windows/Colab runs. This guide does not claim that a new independent run was performed. Share reproducibility records via the project's issue tracker if you wish, without posting sensitive information.

[Original notebook](../../notebooks/validacao_mercadolab.ipynb) | [English notebook](../../notebooks/validacao_mercadolab.en.ipynb)
