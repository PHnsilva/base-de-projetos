# Opções para organizar documentação

A documentação deve ter responsáveis, índice e relação com o código. Escolha uma opção conforme quem consulta e mantém os documentos; o nome `documentacao/` ou `docs/` sozinho não organiza o conteúdo.

| Base | Melhor encaixe | Como evitar dispersão |
| --- | --- | --- |
| [A · Responsabilidades de engenharia](01-responsabilidades.md) | Produto com artefatos distintos de descoberta, especificação, desenho e operação | Uma fonte principal por artefato e rastreabilidade por ID |
| [B · Proximidade com capacidade ou processo](02-proximidade.md) | Equipes ou partes do domínio com evolução própria | Visão global central, detalhe junto do responsável |
| [C · Necessidade do leitor](03-leitor.md) | Produto, SDK ou ferramenta com documentação de uso | Separar aprender, executar, consultar e compreender |
| [D · Projeto pequeno](04-enxuta.md) | Equipe pequena e poucas decisões | Começar com arquivos substantivos e desmembrar quando houver motivo |

## Regra de localização

| Artefato | Fonte principal |
| --- | --- |
| Apresentação do projeto | README: propósito, situação, execução, mapa de conteúdo, tecnologias, responsáveis e licença |
| Objetivos, escopo e limites | Documento de visão |
| Casos de uso e cenários | Especificação ou documentação da capacidade/processo |
| RF, RNF e RAS | Requisitos identificados, ligados aos casos de uso e cenários de qualidade |
| Histórias, wireframes e perfis | Documentos de experiência e acesso, ligados ao comportamento |
| Decisão arquitetural | ADR com alternativas, razões e consequências |
| Diagrama | Perto da explicação ou capacidade; fonte editável junto do exportado |
| Critério de teste | Plano ou cenário de teste; evidência ligada a versão e ambiente |
| Sprint, prioridade e dependência de entrega | Issue e Project; linke, evite copiar o quadro para pastas por sprint |

**Exemplo de rastreabilidade:** UC-03 → RF-07 → HU-04 → cenário CT-08 → issue → teste e evidência. Um cenário de qualidade RNF-02 pode ser RAS e motivar ADR-001 e um teste de concorrência.

Não crie todas as pastas antes de ter conteúdo. Não mantenha dois documentos editáveis com o mesmo propósito. Ao mover um arquivo, ajuste links, referências nas ferramentas e índices.

## Escolha rápida

Uma API pequena pode começar por D. Um produto com várias capacidades pode evoluir para B. Um projeto com prestação de contas documental pode preferir A. A documentação de uso de qualquer um deles pode adotar C sem duplicar os artefatos de engenharia.

[Voltar ao catálogo de estruturas](../README.md) · [Modelos preenchíveis](../../documentacao/projeto/README.md)
