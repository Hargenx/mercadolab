# Reprodução do cenário de referência

[English](../en/reproducibility.md) | [Português (Brasil)](../pt-BR/reproducibilidade.md)

Use um clone novo e preferencialmente um ambiente virtual dedicado com Python 3.11 ou 3.12. Ative-o conforme seu sistema antes dos comandos. A referência histórica é a versão 0.2.0 no commit `14a14dd8afd06909a49476156c1ebe00d0c8df77`. O notebook original fixa no Colab o commit `6ab9db282acd9268ea1877bae04ab2d7f09eeee0`; a comparação entre revisões revela apenas mudanças no README, changelog e notebook, não no Python nem nas métricas. O notebook em inglês fixa a referência do manuscrito. Preserve ambos os hashes históricos.

## Execute as verificações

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

## Confira o CSV gerado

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

Repita `python -m mercadolab.scenarios.exemplo_coleta_metricas`, execute novamente a verificação e compare os valores SHA-256. Registre versão do Python, sistema operacional, commit, dependências (`python -m pip freeze`), ambos os hashes e saídas de console e testes. Preserve o registro junto ao experimento. O gerador sobrescreve o CSV de métricas no diretório de trabalho; use o clone dedicado, não uma cópia com dados de pesquisa não salvos.

## Cenário e interpretação

100 investidores, seed 42, um FII sintético identificado por XPML11, 252 ticks representando um ano de negociação hipotético. Política estocástica externa seleciona compra limitada, venda limitada ou inatividade conforme caixa e posições. O CSV contém tick, contagem de ordens, transações, volume financeiro, preço médio ponderado por quantidade e último preço. Os totais históricos são 16.400 ordens, 11.243 transações e R$ 2.031.928,00. O CSV não contém séries patrimoniais individuais nem spreads. O cenário verifica funcionamento e repetibilidade de resultados agregados, não comprova calibração empírica, fatos estilizados ou desempenho de investimentos.

O repositório relata igualdade entre execuções no Windows e Colab. Este guia não afirma que uma nova execução independente tenha sido realizada. Se desejar, compartilhe os registros de reprodução nas issues sem incluir informações sensíveis.

[Notebook original](../../notebooks/validacao_mercadolab.ipynb) | [Notebook em inglês](../../notebooks/validacao_mercadolab.en.ipynb)
