# Contribuindo com o MercadoLab

[English](CONTRIBUTING.md) | [Português (Brasil)](CONTRIBUTING.pt-BR.md)

Obrigado por considerar contribuir com o **MercadoLab**. Este projeto busca oferecer uma base **clara**, **extensível** e **reproduzível** para a criação de cenários de mercados artificiais baseados em agentes. As contribuições precisam respeitar os princípios arquiteturais e de qualidade abaixo.

## Princípios fundamentais

1. O MercadoLab fornece uma microestrutura básica e explícita, atualmente baseada em livro de ofertas com prioridade preço-tempo.
2. O núcleo não deve impor estratégias de negociação ou comportamentos específicos aos participantes.
3. O núcleo deve permanecer pequeno, claro, extensível e independente dos cenários experimentais.
4. API pública, implementação interna e cenários devem manter responsabilidades separadas.
5. Mudanças experimentais devem preservar ou documentar suas condições de reprodutibilidade.

Estratégias específicas, regras comportamentais e hipóteses experimentais devem permanecer fora do núcleo: em `src/mercadolab/scenarios/`, exemplos acadêmicos identificados ou pacotes complementares construídos sobre a API pública.

## Estrutura do repositório

```text
mercadolab/
├── .github/workflows/    # integração contínua e publicação
├── assets/               # recursos visuais da documentação
├── docs/                 # guias em inglês e português
├── notebooks/            # notebooks executáveis de pesquisa
├── paper/                # manuscrito científico de software
├── src/mercadolab/
│   ├── api/              # componentes públicos do domínio
│   ├── scenarios/        # cenários e exemplos executáveis
│   └── tests/            # testes automatizados
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
└── pyproject.toml        # configuração do pacote e ferramentas
```

Se a contribuição alterar a estrutura, explique o motivo, o impacto arquitetural e sua relação com a identidade do MercadoLab.

## Tipos de contribuição aceitos

São especialmente bem-vindas contribuições que melhorem:

- clareza e consistência da API pública;
- contratos, validações e docstrings dos componentes de domínio;
- processamento de ordens, pareamento e liquidação patrimonial;
- coordenação temporal e reprodutibilidade;
- testes automatizados;
- documentação e exemplos executáveis;
- cenários de referência separados do núcleo;
- coleta e exportação opcional de métricas;
- desempenho, acompanhado de evidência objetiva.

## Mudanças que exigem mais cuidado

Atenção às classes e enumerações em `src/mercadolab/api/`, processamento de ordens e pareamento, caixa, posições e preço médio, avanço temporal, superfície pública exportada por `__init__.py`, estrutura do pacote e remoção de legado. Explique o que mudou, por que é necessário, impacto na API e comportamento, testes que demonstram a mudança e atualizações em exemplos, documentação ou changelog.

## Diretrizes de código

### Estilo geral

- Use Python moderno e legível.
- Prefira `snake_case` para funções e métodos e `PascalCase` para classes.
- Mantenha nomes claros e consistentes com o domínio; evite misturar estilos no mesmo módulo.
- Preserve os identificadores públicos existentes em português, salvo alteração incompatível intencional, justificada e documentada.

### Clareza e responsabilidade

Cada classe ou função deve ter uma responsabilidade clara. Evite acoplamento desnecessário. Comportamentos específicos de cenários normalmente ficam fora do núcleo.

### Docstrings

Mantenha docstrings curtas, objetivas e informativas em classes e métodos públicos, explicando a intenção em vez de repetir o nome. Na nova documentação internacional, use inglês claro e preserve o significado dos contratos.

### Tipagem

Use type hints sempre que possível. Prefira assinaturas explícitas e estáveis. Documente mudanças de tipagem que alterem a API pública.

## Regras para o núcleo e o fluxo de execução

Mudanças no processamento devem preservar ou documentar a prioridade preço-tempo; manter ordens, transações, caixa e posições consistentes; evitar efeitos colaterais não documentados; preservar condições de reprodutibilidade; e atualizar testes e exemplos quando o comportamento mudar. Otimizações não devem reduzir clareza sem justificativa técnica e medição objetiva.

## Testes e verificações de qualidade

Toda contribuição relevante deve incluir ou atualizar testes.

```bash
python -m pip install -e ".[dev]"
ruff check .
pytest
mypy
```

Priorize testes unitários dos contratos, testes de integração entre livro, mercado, carteiras e simulação, testes de regressão e testes de reprodutibilidade de cenários determinísticos. Mudanças observáveis devem demonstrar o novo resultado e os invariantes preservados.

## Desempenho e medições

Alegações de desempenho exigem evidências reproduzíveis: versões comparadas, configuração, tamanho do cenário, repetições, ambiente de execução e resultados antes/depois. Benchmarks não são necessários para toda contribuição, mas são necessários quando desempenho fundamenta a mudança.

## Exemplos e cenários

Exemplos devem ser curtos, executáveis, refletir a API atual e esclarecer o papel do núcleo e da camada de execução. Cenários específicos podem ser aceitos se opcionais, identificados, sem impor teoria ao núcleo nem desorganizar a superfície pública.

## API pública

A API de construção de cenários está concentrada em `src/mercadolab/api/` e nos símbolos exportados por `__init__.py`. Os módulos em `src/mercadolab/scenarios/` são cenários de referência, não fazem parte da API pública estável.

Adicionar, remover ou renomear classes, enumerações, métodos ou atributos públicos, alterar assinaturas, validações ou resultados observáveis ou modificar exportações exige justificativa, testes relacionados, documentação e exemplos atualizados, instruções de migração em caso de incompatibilidade e registro no `CHANGELOG.md`.

## CHANGELOG

Registre mudanças relevantes em API, processamento e pareamento, atualização patrimonial, coordenação temporal, reprodutibilidade, arquitetura e documentação. Preserve as entradas históricas.

## Como abrir uma contribuição

Inclua na PR resumo, motivação, arquivos afetados, impacto na API pública, testes, documentação e observações pertinentes. Para suporte e problemas comuns, abra uma [issue](https://github.com/Hargenx/mercadolab/issues) com commit, versão do Python, sistema operacional, comportamento esperado/observado e exemplo mínimo. Questões de segurança seguem [SECURITY.pt-BR.md](SECURITY.pt-BR.md).

## O que provavelmente será recusado

- estratégias ou comportamentos experimentais acoplados ao núcleo;
- mudanças no pareamento sem testes de comportamento;
- inconsistências em caixa, posições, ordens e transações;
- quebra de API sem justificativa e documentação de migração;
- abstrações prematuras sem caso de uso demonstrável;
- cenários pseudoaleatórios sem seed ou configuração explícita;
- alegações de desempenho sem evidência reproduzível;
- mudanças grandes sem documentação do impacto arquitetural.

## Discussões e sugestões

Para dúvidas sobre arquitetura, escopo do núcleo, cenário opcional versus componente central, nomeação ou impacto de refatoração, abra uma issue antes da PR. Isso ajuda a manter a coerência e evita retrabalho.

## Código de conduta

Siga também o [Código de Conduta](CODE_OF_CONDUCT.pt-BR.md). Obrigado por ajudar a tornar o MercadoLab mais claro, consistente e útil para pesquisa, ensino e experimentação.
