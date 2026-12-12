# Estruturas de pastas para novos projetos

Opções de base para comparar antes de criar diretórios. Cada página mostra um contexto fictício pequeno, uma hierarquia navegável, responsabilidades, dependências, testes e documentação. As hierarquias são exemplos autorais; as [fontes e vídeos](fontes.md) sustentam os critérios de organização.

## Escolha pelo problema

| Opção | Contexto que favorece a escolha | Unidade principal de organização |
| --- | --- | --- |
| [01 · Camadas](01-camadas.md) | Aplicação pequena com fluxo técnico simples | Responsabilidade técnica |
| [02 · Monólito modular](02-monolito-modular.md) | Produto com capacidades distintas e uma implantação | Módulo de negócio |
| [03 · Fatias por caso de uso](03-fatias-verticais.md) | Mudanças entregues por comportamento observável | Caso de uso dentro de uma capacidade |
| [04 · Orientada a processos](04-processos.md) | Trabalho com etapas, espera, retomada e exceções | Processo de negócio e suas transições |
| [05 · Portas e adaptadores](05-portas-adaptadores.md) | Regras que precisam ser testadas sem provedores externos | Núcleo, portas e adaptadores |
| [06 · Frontend por funcionalidades](06-frontend.md) | Interface com jornadas e recursos reutilizados | Camadas, fatias e API pública |
| [07 · Monorepo de aplicações](07-monorepo.md) | Web, API e bibliotecas com revisão coordenada | Aplicações e pacotes com donos explícitos |
| [08 · Serviços independentes](08-servicos.md) | Autonomia de entrega e operação justificadas | Serviço, contrato e dados próprios |
| [09 · Pipeline de dados](09-pipeline-dados.md) | Coleta e transformação reprodutíveis | Fluxo de dados, código e metadados |

## A documentação também tem alternativas

| Opção | Onde ajuda |
| --- | --- |
| [A · Por responsabilidade de engenharia](documentacao/01-responsabilidades.md) | Descoberta, especificação, desenho e operação com uma fonte por artefato |
| [B · Por capacidade ou processo](documentacao/02-proximidade.md) | Documentos perto de quem mantém cada parte |
| [C · Por necessidade do leitor](documentacao/03-leitor.md) | Produto, SDK, biblioteca ou ferramenta com documentação de uso |
| [D · Projeto pequeno](documentacao/04-enxuta.md) | Poucos documentos substantivos, com crescimento gradual |

## Como combinar

1. Entenda atores, casos de uso, regras, RF, RNF e RAS. Identifique o que tende a mudar junto e quem responde por cada parte.
2. Escolha o eixo de organização: técnica, capacidade, comportamento ou processo. Registre por que ele facilita as mudanças previstas.
3. Escolha limites de implantação e de repositório separadamente. Monorepo não determina monólito; um módulo não vira serviço por ganhar uma pasta.
4. Escolha uma opção de documentação e indique no README onde cada artefato vive. Use os [modelos preenchíveis](../documentacao/projeto/README.md) só quando necessários.
5. Defina imports permitidos, contratos, responsáveis e como verificar fronteiras. Uma pasta sozinha não impõe arquitetura.

É possível combinar opções em escalas diferentes: monorepo por fora, módulos na API, fatias em cada módulo e portas para integrações que precisem de isolamento. Registre a combinação em um [ADR](../documentacao/projeto/adr.md), sem replicar todas as hierarquias.

## Convenções destes exemplos

Cada raiz apresentada tem até **quatro pastas, contando `.github/`**. README, licença e arquivos de configuração continuam na raiz quando ferramentas exigirem. Esse limite atende à apresentação deste acervo e destes modelos; adapte-o às convenções do framework e à realidade do projeto.

As listas aninhadas representam diretórios e arquivos. Nomes com extensão representam arquivos ilustrativos, sem prometer implementação. Os nomes do código são exemplos; ajuste à linguagem. As quatro opções documentais se encaixam no diretório `documentacao/` indicado em cada estrutura.

Não organize código por sprint: sprints mudam no planejamento, enquanto fronteiras de código precisam acompanhar responsabilidades estáveis. Processo de negócio também não é etapa do ciclo de desenvolvimento.

Leia primeiro [a comparação das fontes](fontes.md). Para entender a organização do próprio Triangulum, consulte [Estrutura do acervo](../../biblioteca/referencias/estrutura.md).
