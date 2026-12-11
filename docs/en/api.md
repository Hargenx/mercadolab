# API reference

[English](../en/api.md) | [Português (Brasil)](../pt-BR/api.md)

Reference for the ten public domain classes in version 0.2.0, commit `14a14dd8afd06909a49476156c1ebe00d0c8df77`. Names and parameters are the actual Portuguese identifiers, not translations. This guide lists public operations, not private implementation details. See the [minimal example](../../README.md).

## `Ativo`

Tradable instrument; immutable dataclass.

**Fields:** `ticker`, `tipo`, `nome`, `moeda`, `tick_size`, `lote_padrao`, `negociavel`

**Operations:**

- `validar_quantidade(quantidade)`
- `validar_preco(preco)`

Validates positive lot multiples and price increments.

## `Tempo`

Discrete simulation time; immutable dataclass.

**Fields:** `tick`, `timestamp`, `sessao`

**Operations:**

- `proximo()`

Returns a new time with tick + 1 and the same session; timestamp is not propagated.

## `Investidor`

Market participant with portfolio and active flag.

**Fields:** `nome`, `carteira`, `ativo`, `id`

**Operations:**

- `ativar()`
- `desativar()`
- `emitir_ordem(ativo, lado, tipo, quantidade, tempo, preco_limite=None)`

An inactive participant cannot issue orders. No built-in trading strategy.

## `Carteira`

Cash and positions keyed by ticker.

**Fields:** `caixa`, `posicoes`

**Operations:**

- `obter_posicao(ativo)`
- `garantir_posicao(ativo)`
- `possui_ativo(ativo)`
- `aplicar_compra(ativo, quantidade, preco)`
- `aplicar_venda(ativo, quantidade, preco)`

Checks cash for purchases; sells existing holdings and removes zero positions.

## `Posicao`

Holding quantity and average acquisition price.

**Fields:** `ativo`, `quantidade`, `preco_medio`

**Operations:**

- `aplicar_compra(quantidade, preco)`
- `aplicar_venda(quantidade, preco)`
- `zerada()`

Purchases recompute weighted average acquisition price; sales cannot exceed holdings.

## `Ordem`

Order with side, type, remaining quantity and status.

**Fields:** `ativo`, `investidor`, `lado`, `tipo`, `quantidade`, `tempo`, `preco_limite`, `id`, `status`, `quantidade_executada`

**Operations:**

- `quantidade_restante (property)`
- `esta_ativa()`
- `registrar_execucao(quantidade)`
- `expirar()`
- `cancelar()`

Limit orders require a valid price; market orders cannot have a limit price. Terminal states cannot be changed by execution, expiration or cancellation.

## `Transacao`

Trade between distinct compatible buy and sell orders.

**Fields:** `ativo`, `quantidade`, `preco`, `ordem_compra`, `ordem_venda`, `tempo`, `id`

**Operations:**

- `valor_total (property)`

Total is price multiplied by quantity. Checks sides, asset, price and lot.

## `LivroDeOfertas`

Active resting limit orders for a single asset.

**Fields:** `ativo`, `ordens_compra`, `ordens_venda`

**Operations:**

- `adicionar_ordem(ordem)`
- `remover_ordem(ordem)`
- `listar_ordens_compra()`
- `listar_ordens_venda()`
- `melhor_compra()`
- `melhor_venda()`

Buy side ranks high prices first; sell side low prices first. Earlier ticks win, then insertion order for ties.

## `Mercado`

Asset registry, order books and trade history.

**Fields:** `nome`

**Operations:**

- `adicionar_ativo(ativo)`
- `remover_ativo(ticker)`
- `obter_ativo(ticker)`
- `obter_livro(ticker)`
- `listar_ativos()`
- `listar_livros()`
- `listar_transacoes()`
- `cancelar_ordem(ordem)`
- `submeter_ordem(ordem)`

Executes compatible orders at the resting price after checking cash and holdings. Unfilled active market orders expire.

## `Simulacao`

Time coordination and optional collection of external orders.

**Fields:** `mercado`, `tempo_atual`, `investidores`

**Operations:**

- `adicionar_investidor(investidor)`
- `listar_investidores()`
- `avancar_tempo()`
- `submeter_ordens(ordens)`
- `executar_tick(ordens)`
- `executar(ordens_por_tick)`
- `coletar_ordens(gerador_ordens, concorrente=False, max_workers=None)`
- `executar_tick_com_gerador(gerador_ordens, concorrente=False, max_workers=None)`

Submits in list order, advances time after a tick. Optional threads collect orders only; execution remains serial.

## Enumerations

- `TipoAtivo`: `ACAO`, `ETF`, `FII`, `FUTURO`, `CRIPTOATIVO`, `INDICE`, `OUTRO`.
- `LadoOrdem`: `COMPRA`, `VENDA`.
- `TipoOrdem`: `MERCADO`, `LIMITADA`.
- `StatusOrdem`: `PENDENTE`, `PARCIALMENTE_EXECUTADA`, `EXECUTADA`, `CANCELADA`, `EXPIRADA`.

## Extension contract

`gerador_ordens` receives `(Investidor, Mercado, Tempo)` and returns a list or tuple of orders or `None`. It must not mutate shared market state concurrently. The scenario controls the order sequence and random seeds. Use `Mercado.cancelar_ordem` to coordinate cancellation with removal from the book. The core does not provide a universal empirical market model; alternative microstructures require explicit extensions. Monetary values should use `Decimal` constructed from strings. Do not assume all generated UUIDs are deterministic merely because a random seed is fixed.

[Reproduction guide](reproducibility.md) | [Source code](https://github.com/Hargenx/mercadolab/tree/14a14dd8afd06909a49476156c1ebe00d0c8df77/src/mercadolab/api)
