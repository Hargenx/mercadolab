# Referência da API

[English](../en/api.md) | [Português (Brasil)](../pt-BR/api.md)

Referência das dez classes públicas de domínio da versão 0.2.0, commit `14a14dd8afd06909a49476156c1ebe00d0c8df77`. Os nomes e parâmetros são os identificadores reais, não traduções. O guia lista operações públicas, não detalhes privados. Consulte o [exemplo mínimo](../../README.pt-BR.md).

## `Ativo`

Instrumento negociável; dataclass imutável.

**Campos:** `ticker`, `tipo`, `nome`, `moeda`, `tick_size`, `lote_padrao`, `negociavel`

**Operações:**

- `validar_quantidade(quantidade)`
- `validar_preco(preco)`

Valida múltiplos positivos do lote e incrementos de preço.

## `Tempo`

Tempo discreto da simulação; dataclass imutável.

**Campos:** `tick`, `timestamp`, `sessao`

**Operações:**

- `proximo()`

Retorna novo tempo com tick + 1 e a mesma sessão; timestamp não é propagado.

## `Investidor`

Participante com carteira e indicador de atividade.

**Campos:** `nome`, `carteira`, `ativo`, `id`

**Operações:**

- `ativar()`
- `desativar()`
- `emitir_ordem(ativo, lado, tipo, quantidade, tempo, preco_limite=None)`

Participante inativo não emite ordens. Não há estratégia embutida.

## `Carteira`

Caixa e posições indexadas por ticker.

**Campos:** `caixa`, `posicoes`

**Operações:**

- `obter_posicao(ativo)`
- `garantir_posicao(ativo)`
- `possui_ativo(ativo)`
- `aplicar_compra(ativo, quantidade, preco)`
- `aplicar_venda(ativo, quantidade, preco)`

Verifica caixa nas compras; vende posições existentes e remove posições zeradas.

## `Posicao`

Quantidade mantida e preço médio de aquisição.

**Campos:** `ativo`, `quantidade`, `preco_medio`

**Operações:**

- `aplicar_compra(quantidade, preco)`
- `aplicar_venda(quantidade, preco)`
- `zerada()`

Compras recalculam preço médio ponderado; vendas não podem exceder a posição.

## `Ordem`

Ordem com lado, tipo, quantidade restante e estado.

**Campos:** `ativo`, `investidor`, `lado`, `tipo`, `quantidade`, `tempo`, `preco_limite`, `id`, `status`, `quantidade_executada`

**Operações:**

- `quantidade_restante (property)`
- `esta_ativa()`
- `registrar_execucao(quantidade)`
- `expirar()`
- `cancelar()`

Ordens limitadas exigem preço válido; ordens a mercado não têm preço limite. Estados terminais não podem ser alterados por execução, expiração ou cancelamento.

## `Transacao`

Negociação entre ordens distintas de compra e venda compatíveis.

**Campos:** `ativo`, `quantidade`, `preco`, `ordem_compra`, `ordem_venda`, `tempo`, `id`

**Operações:**

- `valor_total (property)`

Total é preço multiplicado pela quantidade. Verifica lados, ativo, preço e lote.

## `LivroDeOfertas`

Ordens limitadas ativas em repouso de um único ativo.

**Campos:** `ativo`, `ordens_compra`, `ordens_venda`

**Operações:**

- `adicionar_ordem(ordem)`
- `remover_ordem(ordem)`
- `listar_ordens_compra()`
- `listar_ordens_venda()`
- `melhor_compra()`
- `melhor_venda()`

Compra prioriza maior preço; venda, menor preço. Ticks anteriores têm prioridade e empates preservam a inserção.

## `Mercado`

Cadastro de ativos, livros e histórico de transações.

**Campos:** `nome`

**Operações:**

- `adicionar_ativo(ativo)`
- `remover_ativo(ticker)`
- `obter_ativo(ticker)`
- `obter_livro(ticker)`
- `listar_ativos()`
- `listar_livros()`
- `listar_transacoes()`
- `cancelar_ordem(ordem)`
- `submeter_ordem(ordem)`

Executa ordens compatíveis ao preço em repouso após verificar caixa e posições. Saldos ativos de ordens a mercado expiram.

## `Simulacao`

Coordenação temporal e coleta opcional de ordens externas.

**Campos:** `mercado`, `tempo_atual`, `investidores`

**Operações:**

- `adicionar_investidor(investidor)`
- `listar_investidores()`
- `avancar_tempo()`
- `submeter_ordens(ordens)`
- `executar_tick(ordens)`
- `executar(ordens_por_tick)`
- `coletar_ordens(gerador_ordens, concorrente=False, max_workers=None)`
- `executar_tick_com_gerador(gerador_ordens, concorrente=False, max_workers=None)`

Submete na sequência da lista e avança o tempo após o tick. Threads opcionais coletam ordens; execução permanece serial.

## Enumerações

- `TipoAtivo`: `ACAO`, `ETF`, `FII`, `FUTURO`, `CRIPTOATIVO`, `INDICE`, `OUTRO`.
- `LadoOrdem`: `COMPRA`, `VENDA`.
- `TipoOrdem`: `MERCADO`, `LIMITADA`.
- `StatusOrdem`: `PENDENTE`, `PARCIALMENTE_EXECUTADA`, `EXECUTADA`, `CANCELADA`, `EXPIRADA`.

## Contrato de extensão

`gerador_ordens` recebe `(Investidor, Mercado, Tempo)` e retorna lista ou tupla de ordens ou `None`. Não deve modificar estado compartilhado do mercado de forma concorrente. O cenário controla a sequência de ordens e sementes. Use `Mercado.cancelar_ordem` para coordenar cancelamento e remoção do livro. O núcleo não oferece um modelo empírico universal; microestruturas alternativas exigem extensões explícitas. Valores monetários devem usar `Decimal` construído a partir de strings. Fixar a seed não torna necessariamente os UUIDs gerados determinísticos.

[Guia de reprodução](reproducibilidade.md) | [Código-fonte](https://github.com/Hargenx/mercadolab/tree/14a14dd8afd06909a49476156c1ebe00d0c8df77/src/mercadolab/api)
