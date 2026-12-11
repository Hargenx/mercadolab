# Política de Segurança — MercadoLab

[English](SECURITY.md) | [Português (Brasil)](SECURITY.pt-BR.md)

## Versões suportadas

O MercadoLab requer Python 3.11 ou superior. O projeto ainda não possui uma versão publicada no PyPI. Durante esta fase de desenvolvimento, o suporte de segurança considera apenas o estado atual da branch `main` do repositório oficial. Instalações baseadas em commits antigos, forks, versões experimentais ou ramos descontinuados não recebem correções de segurança.

## Modelo de ameaça

O MercadoLab é voltado principalmente a pesquisa, ensino e experimentação computacional. O núcleo não realiza automaticamente comunicação de rede, persistência externa, carregamento remoto de código, chamadas privilegiadas ao sistema ou leitura de arquivos fornecidos pelo usuário. Cenários e extensões podem utilizar arquivos, bibliotecas opcionais ou integrações externas; nesses casos, a segurança depende também do código e das dependências adicionadas pelo usuário. A superfície de risco mais relevante está relacionada à validação de entradas, consistência do estado da simulação e consumo de recursos.

## Vulnerabilidades possíveis neste contexto

Devem ser reportados: aceitação de ordens ou valores inválidos que comprometam a simulação; inconsistências entre ordens, transações, caixa e posições; possibilidade de contornar validações patrimoniais ou de negociação; consumo descontrolado de memória ou processamento causado por entradas especialmente construídas; exposição involuntária de dados; vulnerabilidades em dependências obrigatórias ou opcionais distribuídas; contratos públicos ambíguos que permitam comportamentos inseguros não documentados.

Problemas causados exclusivamente por estratégias, cenários ou integrações externas escritos pelo usuário não são, por si só, vulnerabilidades do núcleo. Falhas provocadas por validações ausentes ou contratos públicos incorretos devem ser reportadas.

## Como reportar vulnerabilidades

Não publique detalhes em uma issue pública. Use preferencialmente o canal privado <https://github.com/Hargenx/mercadolab/security/advisories>. Se o botão **Report a vulnerability** não estiver disponível, envie o relato por e-mail: <raphael.mauricio@gmail.com>.

Inclua, quando possível:

- descrição e possível impacto;
- versão declarada (`pip show mercadolab`);
- commit utilizado (`git rev-parse HEAD`);
- versão do Python e sistema operacional;
- exemplo mínimo ou passos para reprodução;
- condições necessárias e medidas de mitigação identificadas.

Não inclua credenciais, tokens, dados pessoais ou informações confidenciais desnecessárias.

## Política de divulgação

O mantenedor seguirá o fluxo: confirmação inicial do recebimento em até 14 dias úteis; análise do impacto e tentativa de reprodução; solicitação de informações adicionais, quando necessária; preparação e validação de correção ou mitigação; divulgação coordenada após a disponibilização da correção.

Quando o problema for reproduzido e exigir alteração, a meta é disponibilizar correção ou mitigação entre 15 e 45 dias úteis, conforme complexidade, impacto e disponibilidade do mantenedor. Até a divulgação coordenada, não publique detalhes técnicos em canais abertos. Vulnerabilidades confirmadas poderão ser documentadas no GitHub Security Advisories, `CHANGELOG.md` e notas da versão corrigida.

## Notas finais

MercadoLab não é um sistema crítico de produção. É uma ferramenta voltada principalmente à pesquisa, ensino e experimentação computacional. Clareza contratual, previsibilidade e rastreabilidade continuam importantes. Obrigado por colaborar para manter o projeto seguro e confiável.
