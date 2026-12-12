# Plano de módulos e sprints do Triangulum

Proposta para revisão de Pedro. Base inspecionada: revisão 42a9c8d; planejamento ligado à [issue #42](https://github.com/PHnsilva/Triangulum/issues/42). O objetivo é tornar o acervo uma base generalista de engenharia, adaptável a produtos, bibliotecas, APIs, CLIs, integrações e projetos de dados, sem impor um framework ou fornecedor.

**Começar por T01 e T02.** Primeiro tornar o material localizável e definir suas responsabilidades; depois garantir que regras, requisitos e RAS sustentem as decisões. A implantação dos módulos ainda é trabalho planejado, a ser executado por Pedro em PRs focados.

## Como usar este plano

Módulos são áreas permanentes de conhecimento. Sprints T01–T10 são rodadas ordenadas por entrega, **sem datas, timebox, estimativa de duração ou prazo final**; o termo sprint é usado no sentido solicitado pelo mantenedor, sem declarar adoção formal de Scrum. A ordem pode ser revista por evidência. As sprints S1–S4 do caso fictício de reservas permanecem independentes.

As três pastas atuais continuam sendo os contêineres editoriais: biblioteca/ para consulta, modelos/ para adaptação e .github/ para configuração do GitHub. T01 decidirá onde cada módulo aparecerá dentro delas. Não criar pastas por sprint, duplicar uma fonte em vários módulos ou copiar ferramentas para dentro do acervo. Um módulo pode ser um índice que encaminha para os artefatos donos da informação.

## Diagnóstico do material atual

A navegação atual separa consulta e adaptação, mas frontend/backend estão em arquitetura, regras e requisitos estão misturados entre templates e reservas, e não existe catálogo único de tecnologias ou ferramentas. Há nove estruturas de código e quatro organizações documentais. O único exemplo completo é fictício e só suas funções puras de domínio são executáveis; isso não demonstra uma API, interface ou banco integrado. Há oito testes do domínio e dez PDFs de resenhas preservados. A rotina diária de PRs foi retirada: novas fontes devem responder a lacunas e decisões concretas.

## Módulos permanentes

Cada linha identifica escopo, ponto de partida real e lacuna; não declara cobertura concluída.

### M01 — Produto, domínio e requisitos

Problema, atores, casos de uso, regras de negócio, RF, RNF, restrições, RAS e rastreabilidade.

**Hoje:** [material existente](../../modelos/documentacao/projeto/especificacao.md). **A organizar:** Falta um percurso generalista com exemplos de RAS além de reservas e regras com origem, exceções e aceite.

### M02 — Organização do projeto

Backlog, prioridades, dependências, riscos, issues, revisões, contribuição e planejamento por entrega.

**Hoje:** [material existente](../../biblioteca/guias/github-project.md). **A organizar:** O guia está fortemente ligado ao Project didático; falta separar manutenção real de demonstração.

### M03 — Documentação de engenharia

Visão, especificação, ADR, contratos, diagramas, guias de uso e operação; fonte única por informação.

**Hoje:** [material existente](../../modelos/documentacao/projeto/README.md). **A organizar:** Há templates e opções documentais; falta um índice por necessidade e critério de preenchimento suficiente.

### M04 — Arquitetura de software

Contexto, decomposição, dependências, implantação e evolução: camadas, modular, hexagonal, fatias, orientada a eventos, serviços e sistemas distribuídos.

**Hoje:** [material existente](../../biblioteca/arquitetura/README.md). **A organizar:** Ampliar os cenários e trade-offs; distinguir organização do código, estilo arquitetural e topologia de execução.

### M05 — Tecnologias e decisões de stack

Linguagens, runtimes, frameworks, bancos, mensageria e hospedagem por contexto, compatibilidade, custo e manutenção.

**Hoje:** [material existente](../../biblioteca/arquitetura/atributos-de-qualidade.md). **A organizar:** Falta matriz de comparação por requisito; evitar eleger uma stack obrigatória para todo projeto.

### M06 — Estrutura e governança do repositório

Pastas, monorepo/multirepo, limites, ownership, convenções, licenças, versionamento e instruções para agentes.

**Hoje:** [material existente](../../modelos/estruturas/README.md). **A organizar:** Existem nove estruturas; falta decidir a taxonomia do próprio acervo e a migração sem duplicação.

### M07 — Catálogo de ferramentas

Ferramentas do mantenedor e externas: finalidade, pré-requisitos, instalação, licença, acesso, custos, estado e exemplo seguro.

**Hoje:** [material existente](../../biblioteca/guias/exemplo-organizador.md). **A organizar:** Não há catálogo único; disponibilidade pública e implementação precisam ser verificadas por ferramenta.

### M08 — Frontend, UX e acessibilidade

Web, mobile e desktop quando pertinentes; jornadas, design system, estado, renderização, formulários, desempenho e acessibilidade.

**Hoje:** [material existente](../../biblioteca/arquitetura/frontend.md). **A organizar:** O guia cobre decisões iniciais; faltam percursos e exemplos de interfaces por contexto.

### M09 — Backend e integrações

Domínio e aplicação, APIs, contratos, autenticação, autorização, tarefas, filas, idempotência e compatibilidade.

**Hoje:** [material existente](../../biblioteca/arquitetura/backend-servicos.md). **A organizar:** Faltam exemplos de contratos e erros, integrações substituíveis e prova de concorrência com persistência real.

### M10 — Dados e persistência

Modelagem, invariantes, transações, migrações, índices, cache, ciclo de vida e consistência entre componentes.

**Hoje:** [material existente](../../biblioteca/diagramas/modelagem-de-dados.md). **A organizar:** Há modelagem documental; falta roteiro de decisão e teste de evolução do esquema.

### M11 — Segurança e privacidade

Ameaças, abuso, menor privilégio, segredos, dados pessoais, dependências e cadeia de fornecimento.

**Hoje:** [material existente](../../modelos/exemplos/reservas-de-recursos/perfis-de-acesso.md). **A organizar:** Permissões aparecem no exemplo; falta base transversal e critérios por risco.

### M12 — Testes e qualidade

Testes por risco: unidade, contrato, integração, jornada, acessibilidade, desempenho, análise estática e revisão.

**Hoje:** [material existente](../../modelos/documentacao/projeto/plano-testes.md). **A organizar:** Há oito testes de domínio; não são evidência de frontend, API ou banco funcionando.

### M13 — Entrega, operação e observabilidade

CI/CD, ambientes, configuração, logs, métricas, SLO, deploy, rollback, backup, restauração e incidentes.

**Hoje:** [material existente](../../modelos/exemplos/reservas-de-recursos/README.md). **A organizar:** Operação é sobretudo planejada; faltam percursos independentes de um provedor e custos verificados.

### M14 — IA, agentes e automação

Uso opcional de assistentes, MCP, limites de ferramentas, dados não confiáveis, avaliação, orçamento e revisão humana.

**Hoje:** [material existente](../../AGENTS.md). **A organizar:** Há instruções de consulta; falta guia de integração e avaliação que não confunda plano com execução.

### M15 — Exemplos, referências e curadoria

Percursos adaptáveis, resenhas, fontes primárias, licença, evidência, atualização e comparação entre domínios.

**Hoje:** [material existente](../../modelos/exemplos/README.md). **A organizar:** Um único domínio fictício não comprova generalidade; a curadoria deve partir de necessidades concretas.

## Política comum aos módulos

Cada área terá objetivo, público, pré-requisitos, entradas/saídas, índice, exemplos, referências com limites e pendências. Uma proposta deverá distinguir conteúdo publicado, implementação testada e hipótese. A escolha técnica registra requisitos, alternativas, consequências, compatibilidade, manutenção, licença e custo; disponibilidade de plano gratuito precisa ser verificada no momento do uso. Os guias devem funcionar com conceitos gerais e oferecer variantes de stack apenas onde houver motivo.

RAS significa **requisito arquiteturalmente significativo**: não é sinônimo de todo RNF. Registrar origem, cenário, estímulo, ambiente, resposta, medida, decisão afetada e forma de verificar. Regra → requisito → RAS → ADR → teste deve ser rastreável, sem forçar todos os requisitos a passarem por um ADR.

## Sprints sem calendário

| Rodada | Foco | Módulos | Depende de |
| --- | --- | --- | --- |
| [T01 · #43](https://github.com/PHnsilva/Triangulum/issues/43) | Mapa editorial e navegação | M03, M06, M15 | — |
| [T02 · #44](https://github.com/PHnsilva/Triangulum/issues/44) | Domínio, regras, requisitos e RAS | M01, M03 | T01 |
| [T03 · #45](https://github.com/PHnsilva/Triangulum/issues/45) | Arquiteturas e tecnologias por contexto | M04, M05 | T02 |
| [T04 · #46](https://github.com/PHnsilva/Triangulum/issues/46) | Projeto, repositórios e ferramentas | M02, M06, M07 | T01 |
| [T05 · #47](https://github.com/PHnsilva/Triangulum/issues/47) | Frontend e experiência | M08 | T02, T03 |
| [T06 · #48](https://github.com/PHnsilva/Triangulum/issues/48) | Backend, contratos e dados | M09, M10 | T02, T03 |
| [T07 · #49](https://github.com/PHnsilva/Triangulum/issues/49) | Segurança e qualidade verificáveis | M11, M12 | T05, T06 |
| [T08 · #50](https://github.com/PHnsilva/Triangulum/issues/50) | Entrega e operação | M13 | T06, T07 |
| [T09 · #51](https://github.com/PHnsilva/Triangulum/issues/51) | IA e automação com avaliação | M14, M07 | T04, T07 |
| [T10 · #52](https://github.com/PHnsilva/Triangulum/issues/52) | Generalidade e curadoria final | M15 e revisão dos demais | T05, T06, T07, T08, T09 |

T04 pode avançar em paralelo ao trabalho que parte de T02. T05 e T06 compartilham contratos e precisam trocar decisões. Segurança, custo, qualidade e acessibilidade entram desde o refinamento; T07 consolida sua verificação. T10 depende dos percursos técnicos que forem efetivamente escolhidos; uma integração opcional excluída do escopo não deve bloquear todo o acervo.

![Ordem proposta para as rodadas de organização](../diagramas/organizacao-sprints.png)

Fluxo proposto, sem datas. [Fonte editável do Nodiagranm](../diagramas/organizacao-sprints.json). Os ramos indicam trabalho que pode avançar em paralelo; não representam equipes ou duração obrigatórias.

### T01 — Mapa editorial e navegação

**Issue:** [T01 · #43](https://github.com/PHnsilva/Triangulum/issues/43). **Prioridade:** P0 — começar aqui. **Módulos:** M03, M06, M15.

- [ ] Pedro revisar os 15 módulos, seus limites e os nomes que serão usados nos índices.
- [ ] Inventariar cada documento como manter, revisar, mover, consolidar ou arquivar; indicar seu módulo principal.
- [ ] Escolher taxonomia dentro de biblioteca/ e modelos/; registrar um destino por artefato e mapa de redirecionamento.
- [ ] Atualizar navegação e verificar links antes de mover conteúdo em lote.

**Aceite:** Uma pessoa localiza frontend, backend, requisitos/RAS, arquitetura, tecnologias e ferramentas a partir do README; cada artefato tem destino definido e não há cópias concorrentes.

**Revisão de Pedro:** Aprovar nomes, fronteiras e ordem da migração. A estrutura atual é inventário; as novas áreas ainda não estão implementadas.

### T02 — Domínio, regras, requisitos e RAS

**Issue:** [T02 · #44](https://github.com/PHnsilva/Triangulum/issues/44). **Prioridade:** P0 — fundamento. **Módulos:** M01, M03.

- [ ] Separar regras de negócio, RF, RNF, restrições técnicas e critérios de aceite.
- [ ] Criar exemplos de RAS de concorrência, segurança, desempenho e recuperação com estímulo, ambiente, resposta e medida.
- [ ] Ligar objetivo, caso de uso, regra, requisito, RAS, ADR e teste em uma matriz pequena.
- [ ] Revisar com Pedro termos, hipóteses e critérios de suficiência documental.

**Aceite:** Um recorte demonstra a cadeia regra → requisito → RAS → decisão → teste; o critério para um requisito ser arquiteturalmente significativo está explícito.

**Revisão de Pedro:** Validar os exemplos e as medidas. Não inventar metas de desempenho nem obrigar todos os projetos a preencher documentos sem utilidade.

### T03 — Arquiteturas e tecnologias por contexto

**Issue:** [T03 · #45](https://github.com/PHnsilva/Triangulum/issues/45). **Prioridade:** P1 — orientar escolhas. **Módulos:** M04, M05.

- [ ] Comparar camadas, monólito modular, portas e adaptadores, fatias verticais, eventos, serviços e integração de legado por cenário.
- [ ] Tratar separadamente organização de código, modelo de dados, unidades de execução e implantação.
- [ ] Montar ficha de stack: requisitos atendidos, alternativas, licenças, maturidade, suporte, custo, limites e critério de revisão.
- [ ] Usar fontes primárias e registrar quando uma prova técnica ainda é necessária.

**Aceite:** Ao menos três contextos distintos possuem alternativas, trade-offs, RAS e decisão revisável; a stack não é prescrita apenas por preferência.

**Revisão de Pedro:** Escolher quais contextos e stacks terão exemplos mantidos. O catálogo é expansível, sem promessa de cobrir toda arquitetura existente.

### T04 — Projeto, repositórios e ferramentas

**Issue:** [T04 · #46](https://github.com/PHnsilva/Triangulum/issues/46). **Prioridade:** P1 — pode avançar após T01. **Módulos:** M02, M06, M07.

- [ ] Separar a organização do acervo dos templates para projetos consumidores.
- [ ] Revisar convenções, branches, PRs, ownership, licenças e backlog por entrega.
- [ ] Validar o catálogo das ferramentas de Pedro: estado publicado, instalação, licença, acesso e custo por modo de uso.
- [ ] Criar ficha reutilizável e exemplo mínimo seguro; manter implementação de cada tool no repositório dono.

**Aceite:** Cada ferramenta apresentada como utilizável tem fonte pública, pré-requisitos e limitações conferidos. Projetos privados ou apenas planejados não aparecem como instalação disponível.

**Revisão de Pedro:** Pedro indicar ferramentas adicionais e autorizar eventual divulgação de projetos ainda privados. Verificar os READMEs e versões antes de recomendar.

### T05 — Frontend e experiência

**Issue:** [T05 · #47](https://github.com/PHnsilva/Triangulum/issues/47). **Prioridade:** P1 — primeira jornada. **Módulos:** M08.

- [ ] Separar princípios comuns de guias específicos de web, mobile e desktop.
- [ ] Comparar renderização, estado, navegação, componentes e design system pelos RAS.
- [ ] Documentar formulário e seus estados de erro, sessão expirada, vazio e recuperação.
- [ ] Definir avaliação com teclado, acessibilidade, rede lenta e contrato de API.

**Aceite:** Uma jornada fictícia possui wireframe, estados, regras e roteiro de testes; fica claro o que é desenho e o que é executável.

**Revisão de Pedro:** Escolher a jornada e os clientes que receberão implementação depois, evitando criar exemplos vazios de todas as tecnologias.

### T06 — Backend, contratos e dados

**Issue:** [T06 · #48](https://github.com/PHnsilva/Triangulum/issues/48). **Prioridade:** P1 — consistência e integração. **Módulos:** M09, M10.

- [ ] Revisar fronteiras de domínio, contratos, validação, erros e autorização.
- [ ] Exemplificar persistência, concorrência, migrações, idempotência e propriedade dos dados.
- [ ] Explicitar quando usar fila, outbox, cache e processamento síncrono ou assíncrono.
- [ ] Planejar e executar uma prova de contrato e transação quando houver implementação autorizada.

**Aceite:** Um fluxo liga API, regra, modelo de dados, falhas e teste. Propostas de persistência não são declaradas validadas por funções puras.

**Revisão de Pedro:** Escolher banco e stack do exemplo a partir dos requisitos; aprovar contratos e limites de consistência.

### T07 — Segurança e qualidade verificáveis

**Issue:** [T07 · #49](https://github.com/PHnsilva/Triangulum/issues/49). **Prioridade:** P1 — validação transversal. **Módulos:** M11, M12.

- [ ] Revisar ameaças, privacidade, papéis e isolamento na jornada escolhida.
- [ ] Mapear riscos a testes de unidade, integração, contrato, jornada, acessibilidade e carga quando cabíveis.
- [ ] Definir evidências e ambiente de execução; distinguir teste executado de cenário planejado.
- [ ] Revisar segredos, dependências, licenças e práticas de CI.

**Aceite:** Riscos prioritários têm controle e evidência ou pendência explícita; a matriz de RAS não possui aceite sem verificação correspondente.

**Revisão de Pedro:** Segurança e qualidade entram desde T02/T03; esta sprint consolida a avaliação, não autoriza adiá-las até aqui.

### T08 — Entrega e operação

**Issue:** [T08 · #50](https://github.com/PHnsilva/Triangulum/issues/50). **Prioridade:** P2 — operacionalizar. **Módulos:** M13.

- [ ] Documentar ambientes, configuração, CI e critérios de release por contexto.
- [ ] Definir logs sem dados sensíveis, métricas, objetivos de serviço e diagnóstico.
- [ ] Preparar rollback, backup e roteiro de restauração com critérios de sucesso.
- [ ] Conferir custos e cotas oficiais antes de executar qualquer serviço; oferecer caminho local gratuito.

**Aceite:** Existe roteiro demonstrável de publicar, observar e recuperar a jornada, com estado real e limitações registrados.

**Revisão de Pedro:** Aprovar o ambiente e qualquer execução externa. Não há deploy ou cobrança autorizado por este planejamento.

### T09 — IA e automação com avaliação

**Issue:** [T09 · #51](https://github.com/PHnsilva/Triangulum/issues/51). **Prioridade:** P2 — integração opcional. **Módulos:** M14, M07.

- [ ] Documentar instruções para agentes, interfaces de tools, MCP e limites de ação.
- [ ] Tratar conteúdo não confiável, segredos, permissões e intervenção humana.
- [ ] Definir avaliação de qualidade e custo por tarefa, incluindo execução manual como comparação.
- [ ] Vincular integrações a capacidades verificadas; evitar PRs automáticos sem mudança útil.

**Aceite:** Um percurso opcional possui entradas, saídas, limites, custo conhecido e critério de aprovação; alegações de economia têm método e evidência ou permanecem hipótese.

**Revisão de Pedro:** Escolher quais integrações realmente facilitam o uso do acervo e quais ainda não devem ser divulgadas.

### T10 — Generalidade e curadoria final

**Issue:** [T10 · #52](https://github.com/PHnsilva/Triangulum/issues/52). **Prioridade:** P2 — consolidar e replanejar. **Módulos:** M15 e revisão dos demais.

- [ ] Aplicar o percurso a dois contextos contrastantes além de revisar reservas, por exemplo biblioteca/CLI e produto com API/interface.
- [ ] Selecionar referências para decisões concretas e escrever limites de aplicação.
- [ ] Eliminar duplicações e verificar licenças, links, versões e exemplos executáveis.
- [ ] Pedro revisar o que deve continuar, aprofundar ou sair; abrir novas entregas apenas por lacuna demonstrada.

**Aceite:** O acervo permite adaptar o método a contextos diferentes sem exigir a stack, a ferramenta ou a cerimônia do exemplo original.

**Revisão de Pedro:** Não existe data final. Esta rodada termina por aceite do escopo e gera nova priorização se necessário.

## Primeira sessão de revisão manual

1. Abrir T01 e aceitar, renomear ou juntar módulos; conferir se cada assunto tem dono e se algum limite é artificial.
2. Escolher um recorte pequeno de conteúdo para migrar e uma jornada para revisar em T02; evitar reescrever o acervo inteiro de uma vez.
3. Conferir ferramentas que deseja divulgar no [catálogo inicial](catalogo-ferramentas.md); completar instalação, licença, versão e custos antes de recomendar uso.
4. Selecionar as fontes abaixo para leitura crítica e marcar aceitação, adaptação ou descarte com motivo.
5. Só iniciar a execução da próxima entrega quando seu escopo e aceite estiverem claros. Datas e estimativas podem continuar ausentes.

## Referências para revisão

A seleção foi conferida nas páginas oficiais, mas não substitui leitura integral, avaliação metodológica ou decisão de adoção. Nenhum serviço ou API das referências foi executado. Materiais pagos não são pré-requisito deste plano.

- **R01 · Requisitos:** [IREB CPRE](https://cpre.ireb.org/en/downloads-and-resources/downloads). Revisar syllabus e handbook para elicitação, documentação e validação. O centro pode exigir conta gratuita para download.
- **R02 · RAS e qualidade:** [SEI — Quality Attribute Workshops, Third Edition](https://sei.cmu.edu/library/quality-attribute-workshops-qaws-third-edition/). Usar cenários refinados e priorizados; adaptar o método ao risco, sem copiar cerimônias indiscriminadamente.
- **R03 · Arquitetura:** [arc42 — Quality Requirements](https://docs.arc42.org/section-10/). Relacionar atributos e cenários às decisões; arc42 é referência documental, não uma stack.
- **R04 · Frontend:** [MDN Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development). Base de fundamentos web; selecionar tópicos que correspondam à jornada.
- **R05 · Acessibilidade:** [W3C — WCAG Overview](https://www.w3.org/WAI/standards-guidelines/wcag/). Escolher critérios aplicáveis e método de avaliação; um checklist não demonstra conformidade.
- **R06 · Contratos:** [OpenAPI Specification](https://spec.openapis.org/oas/latest.html). Descrever interfaces HTTP e validar compatibilidade das ferramentas com a versão escolhida.
- **R07 · Segurança:** [OWASP ASVS](https://asvs.owasp.org/). Selecionar requisitos de segurança e verificação conforme risco; não declarar certificação pelo uso do documento.
- **R08 · Operação:** [Google SRE Book](https://sre.google/sre-book/table-of-contents/). Consultar objetivos de serviço, observação e recuperação. Adaptar a escala e as práticas ao contexto.
- **R09 · Estrutura e documentação:** [Pesquisa já existente no acervo](../../modelos/estruturas/fontes.md). Comparar fontes primárias, atribuição e limites; revisar relevância antes de incorporar recomendações.

## Critério de conclusão de cada entrega

Pedro revisa utilidade, clareza, fontes e licença. O PR deve informar o que mudou e como foi verificado, com links locais válidos, diagramas coerentes e teste pertinente quando houver código. Conteúdo planejado permanece identificado. Qualquer alteração de stack, deploy, custo ou acesso depende do escopo aprovado para aquela execução. A versão em [PDF](plano-modulos-sprints.pdf) acompanha este Markdown; este arquivo é a fonte editável.
