# ▲ Triangulum

Triangulum é um acervo brasileiro de engenharia de software para transformar uma ideia em escopo, decisões de arquitetura e entregas verificáveis. Reúne modelos, um projeto fictício com código e diagramas, leituras para estudantes, equipes e assistentes de IA.

[Começar](#comece-por-aqui) · [Exemplo](#exemplo-de-ponta-a-ponta) · [Estrutura](#estrutura) · [Executar](#executar-e-verificar) · [Contribuir](#contribuir) · [Autoria](#autoria) · [Licença](#licença)

## Comece por aqui

A organização do próprio acervo está no [plano de 15 módulos e 10 sprints sem datas](biblioteca/guias/plano-modulos-sprints.md). Comece pela revisão do mapa e da navegação (T01), seguida de regras, requisitos e RAS (T02). O plano identifica conteúdo existente, lacunas e critérios para Pedro revisar antes da execução.

| Quero | Percurso |
| --- | --- |
| Planejar a evolução do Triangulum | [Módulos e sprints](biblioteca/guias/plano-modulos-sprints.md) · [PDF](biblioteca/guias/plano-modulos-sprints.pdf) |
| Encontrar ferramentas e avaliar sua adoção | [Catálogo inicial e limites](biblioteca/guias/catalogo-ferramentas.md) |
| Escolher como organizar código e documentação | [Estruturas por contexto](modelos/estruturas/README.md) |
| Iniciar ou revisar um projeto | [Guia de início](biblioteca/guias/iniciar-projeto.md) → [modelos](modelos/documentacao/projeto/README.md) |
| Fazer uma escolha de arquitetura | [Guia de decisões por cenário](biblioteca/arquitetura/README.md) → [ADR](modelos/documentacao/projeto/adr.md) |
| Definir o que desenhar | [Catálogo de diagramas](biblioteca/diagramas/README.md) → [diagramas preenchidos](modelos/exemplos/reservas-de-recursos/diagramas.md) |
| Estruturar issues e acompanhar trabalho | [Guia do Project](biblioteca/guias/github-project.md) → [modelos de issue](https://github.com/PHnsilva/Triangulum/issues/new/choose) |
| Buscar uma referência | [Referências](biblioteca/referencias/README.md) · [Livros](biblioteca/referencias/livros.md) · [Resenhas](biblioteca/resenhas/README.md) |

## Exemplo de ponta a ponta

Um laboratório comunitário quer substituir um formulário avulso por um portal de reservas. O [caso fictício](modelos/exemplos/reservas-de-recursos/README.md) acompanha o trabalho da descoberta à entrega e ao feedback.

1. **Entenda o problema.** Observe o fluxo atual, identifique partes interessadas e defina o resultado a melhorar.
2. **Delimite o MVP.** Escolha a primeira jornada de valor, explicite o que fica para depois e registre hipóteses.
3. **Elabore casos de uso e requisitos.** Inclua pré-condições, fluxo principal, alternativas, RF, RNF, regras e critérios de aceite.
4. **Identifique os RAS.** Priorize os requisitos arquiteturalmente significativos. No exemplo, concorrência, autorização e recuperação afetam fronteiras e persistência.
5. **Prototipe e reduza riscos.** Revise a jornada e seus erros. Faça uma investigação técnica quando um requisito decisivo estiver incerto.
6. **Desenhe apenas o necessário.** Escolha diagramas e compare alternativas. Registre no ADR decisões que têm consequência duradoura.
7. **Refine e organize o backlog.** Fatie incrementos, explicite dependências e critérios e selecione o próximo objetivo de entrega.
8. **Implemente e verifique.** Entregue em fatias pequenas, revise código e execute os testes de domínio, integração e jornada pertinentes.
9. **Demonstre, publique e observe.** Valide com quem usa, faça o piloto com condições de recuperação e acompanhe evidências.
10. **Aprenda e replaneje.** Use feedback e resultados para revisar requisitos, decisões, prioridade e o modo de trabalhar.

Consulte a [visão](modelos/exemplos/reservas-de-recursos/visao.md), os [perfis de acesso](modelos/exemplos/reservas-de-recursos/perfis-de-acesso.md) e os [wireframes](modelos/exemplos/reservas-de-recursos/wireframes.md) para ver os artefatos preenchidos. A ordem ajuda a entender o exemplo. Descoberta, refinamento, desenho e validação podem se repetir ou ocorrer em paralelo. Veja [como cada etapa aparece no caso](modelos/exemplos/reservas-de-recursos/README.md#percurso-iterativo).

## Estrutura

A raiz tem **três pastas**, contando a configuração do GitHub. Escolha pelo que quer fazer:

| Pasta | Finalidade | Entradas |
| --- | --- | --- |
| [biblioteca/](biblioteca/README.md) | Consultar e aprender | Guias, arquitetura, diagramas, referências e resenhas |
| [modelos/](modelos/README.md) | Escolher e adaptar | Estruturas de pastas, documentos preenchíveis e exemplos completos |
| [.github/](.github/) | Integrar ao GitHub | Templates de issue e workflows |

README, AGENTS, contribuição e licença ficam como arquivos na raiz. Cada área tem um índice; a [organização do acervo](biblioteca/referencias/estrutura.md) explica onde acrescentar conteúdo.

### Escolher a estrutura de um novo projeto

Compare **[nove estruturas de código](modelos/estruturas/README.md)**: camadas, monólito modular, fatias por caso de uso, processos de negócio, portas e adaptadores, frontend, monorepo, serviços independentes e pipeline de dados. Cada opção traz contexto, hierarquia, fronteiras, testes e documentação.

Escolha também uma das **[quatro organizações documentais](modelos/estruturas/documentacao/README.md)**: por responsabilidade, próxima da capacidade/processo, pela necessidade do leitor ou enxuta. A [pesquisa com fontes primárias e vídeos](modelos/estruturas/fontes.md) explica os critérios e seus limites. As opções são bases de adaptação, não um padrão único para todo projeto.

## Tecnologias

| Tecnologia | Uso no acervo |
| --- | --- |
| Markdown | Documentos, especificações e templates |
| Mermaid e SVG | Diagramas que acompanham os exemplos e wireframe de baixa fidelidade |
| Node.js | Testes do código de domínio |
| GitHub | Versionamento, revisão, issues e Project |

Os serviços sugeridos na arquitetura pertencem aos cenários fictícios. A [página do exemplo de reservas](modelos/exemplos/reservas-de-recursos/README.md) indica quais partes são executáveis.

## Executar e verificar

Para executar o exemplo de domínio, use **Node.js 22.2 ou superior**. A consulta aos documentos funciona diretamente pelo GitHub.

```sh
git clone https://github.com/PHnsilva/Triangulum.git
cd Triangulum
node --test modelos/exemplos/reservas-de-recursos/codigo/regras.test.mjs
```

A ferramenta de diagramas tem repositório próprio: [PHnsilva/nodiagranm](https://github.com/PHnsilva/nodiagranm). Consulte nele as instruções e a disponibilidade da ferramenta. O Triangulum mantém exemplos, fontes de diagramas e documentação.

## Usar com um assistente de IA

Informe o escopo e o destino. Passe a URL pública, o caminho do clone ou os arquivos, de acordo com o acesso do assistente.

> Leia o AGENTS.md de PHnsilva/Triangulum e as instruções aplicáveis no projeto de destino. Selecione os modelos que respondem ao escopo abaixo. Adapte os artefatos, mostre a rastreabilidade e indique como verificar cada entrega.

Alguns ambientes leem `AGENTS.md` quando ele está no projeto ativo. Nos demais, informe o arquivo no pedido. As issues públicas e o [guia do Project](biblioteca/guias/github-project.md) servem de referência mesmo sem acesso ao quadro.

## Contribuir

Descreva o problema, para quem ele importa e como a mudança pode ser revisada. O [guia de contribuição](CONTRIBUTING.md) apresenta o fluxo e a validação. Acompanhe as [issues do acervo](https://github.com/PHnsilva/Triangulum/issues) e o [Project](https://github.com/users/PHnsilva/projects/13).

## Autoria

O acervo é mantido por [Pedro Henrique Silva Vargas](https://github.com/PHnsilva). O [guia de contribuição](CONTRIBUTING.md) explica como participar e preservar a autoria de fontes.

## Licença

© 2026 **Pedro Henrique Silva Vargas**. A documentação e os materiais autorais são disponibilizados sob **CC BY-NC 4.0**. O código autoral tem uma licença própria para uso não comercial. Uso comercial fora das permissões legais requer autorização do titular. Consulte o [arquivo de licença](LICENSE) para escopo e condições.
