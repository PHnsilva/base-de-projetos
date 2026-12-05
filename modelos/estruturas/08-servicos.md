# 08 · Serviços com implantação independente

**Exemplo fictício:** rede de bibliotecas tem catálogo e notificações mantidos por equipes com cadências e requisitos operacionais diferentes. A separação já foi justificada; este layout não é recomendação automática de microserviços.

**Escolha quando:** autonomia de implantação, dados e operação compensa custos de rede, consistência e observabilidade.

## Hierarquia proposta em um repositório

- `.github/` — pipelines com seleção por serviço.
- `servicos/`
  - `catalogo/`
    - `src/` — organização interna escolhida pela equipe.
    - `contratos/` — OpenAPI e eventos publicados.
    - `migracoes/` — dados de propriedade do catálogo.
    - `tests/` — domínio, integração e contratos.
    - `operacao/` — deploy, alertas e runbooks.
    - `README.md` — execução, dono e documentação.
  - `notificacoes/` — código, contratos, dados, testes e operação próprios.
- `plataforma/`
  - `ambiente-local/` — composição para desenvolvimento.
  - `observabilidade/` — convenções de logs, métricas e traces.
  - `tests-jornada/` — poucas jornadas transversais de alto valor.
- `documentacao/`
  - `README.md` — catálogo de serviços e responsáveis.
  - `arquitetura/` — contexto, containers, implantação e ADR.
  - `integracoes/` — eventos, versões, ordenação e falhas.
  - `operacao/` — resposta a incidentes que cruzam serviços.

## Variante com vários repositórios

Cada serviço pode ter raiz `.github/`, `src/`, `documentacao/` e `operacao/`. Contratos e testes ficam em `src/contratos/` e `src/tests/`, com migrações em `operacao/`. O README liga ao catálogo central e às versões de contrato. Não duplique o código de todos os serviços em um repositório de documentação.

## Fronteiras e alteração de exemplo

Um serviço não lê nem altera tabelas do outro. Comunicação usa contratos versionados; cada equipe responde por seu release, dados e recuperação. Evite uma biblioteca compartilhada que obrigue todos a publicar juntos.

Uma nova notificação consome um evento compatível do catálogo. Registre como tratar repetição, atraso, perda de disponibilidade e dados pessoais. Serviços separados em pastas sem essas responsabilidades ainda não demonstram autonomia.

## Verificação e documentação

Teste cada serviço isoladamente, contratos entre produtores e consumidores, migrações e uma jornada crítica. O diagrama de implantação mostra processos executáveis, serviços gerenciados e redes reais do exemplo, distinguindo-os de módulos lógicos.

**Base consultada:** [James Lewis e Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html). As fronteiras e os nomes do exemplo são próprios.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
