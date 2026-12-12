# Pesquisa de estruturas: fontes e vídeos

Consulta em **4 de dezembro de 2026**. Seleção de fontes primárias: autores dos padrões, documentação oficial e implementação pública usada para comparação. Os exemplos deste catálogo são sínteses próprias em domínios fictícios, sem copiar código ou documentos de outros repositórios do mantenedor.

## Vídeos localizados

| Material | Por que consultar | Como foi verificado nesta pesquisa |
| --- | --- | --- |
| [Modular Monoliths — Simon Brown, GOTO 2018](https://www.youtube.com/watch?v=5OjqD-ow8GE) | Compara organização por camada, funcionalidade e componente | Página e descrição indexada da palestra; marcações 7:56, 8:33, 12:42 e 27:08. O vídeo integral não foi transcrito nesta pesquisa |
| [Vertical Slice Architecture isn't technical — Derek Comartin](https://www.youtube.com/watch?v=MWHZBWhITUo) | Ajuda a discutir agrupamento por capacidade e processo | Vídeo incorporado e identificado no [artigo do próprio autor](https://codeopinion.com/vertical-slice-architecture-isnt-technical/), cujo texto foi consultado |

As descrições de vídeo servem para localizar o conteúdo. As regras detalhadas abaixo foram confrontadas com textos públicos; não se presume ter assistido ou validado cada demonstração da gravação.

## Comparação das bases consultadas

| Fonte primária | Critério aproveitado | Limite de aplicação neste acervo |
| --- | --- | --- |
| [Microsoft — Common web application architectures](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) | Camadas têm responsabilidades e restrições de acesso | Camada lógica e unidade física de implantação são decisões diferentes; exemplo 01 usa uma implantação |
| [Kamil Grzybek — Modular Monolith with DDD](https://github.com/kgrzybek/modular-monolith-with-ddd) | Comparação com módulos e contratos explícitos em uma implementação pública | O exemplo 02 não copia sua quantidade de projetos, infraestrutura ou DDD tático |
| [Derek Comartin — Vertical Slice Architecture isn't technical](https://codeopinion.com/vertical-slice-architecture-isnt-technical/) | Coesão por capacidade e processos, distinguindo-a de implantação | Exemplos 03 e 04 usam agrupamentos próprios e explicitam suas dependências |
| [Alistair Cockburn — Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture) | Isolar aplicação e testar por portas com adaptadores substituíveis | Exemplo 05 não exige seis lados nem uma interface por classe |
| [Feature-Sliced Design — Layers](https://feature-sliced.design/docs/reference/layers) | Importações respeitam camadas; fatias na mesma camada não se acoplam diretamente | Exemplo 06 é específico de frontend; a camada `processes` está descontinuada e não fundamenta o exemplo 04 |
| [Nx — Monorepo Folder Structure](https://nx.dev/docs/kb/folder-structure) | Comparação entre agrupamento plano e por aplicações/bibliotecas | Exemplo 07 escolhe `apps/` e `packages/`; não depende da adoção de Nx |
| [Lewis e Fowler — Microservices](https://martinfowler.com/articles/microservices.html) | Fronteiras por capacidade, implantação independente e propriedade dos dados | Exemplo 08 exige contratos, migrações e operação por serviço |
| [DrivenData — Cookiecutter Data Science: Opinions](https://cookiecutter-data-science.drivendata.org/opinions/) | Distinguir estágios de dados e preservar reprodutibilidade | Exemplo 09 reorganiza os diretórios para a raiz compacta; não é o template oficial |
| [arc42 — Building block view](https://docs.arc42.org/section-5/) | Relacionar blocos arquiteturais ao código | Opções documentais A e B ligam diagramas a pastas; não impõem todos os capítulos do arc42 |
| [Diátaxis](https://diataxis.fr/) | Separar tutorial, guia prático, referência e explicação | Opção C atende documentação de uso; visão, requisitos e decisões de engenharia continuam com endereço próprio |

## Decisão para este acervo

A raiz atual usa três entradas: `.github/`, `biblioteca/` e `modelos/`. O critério editorial é separar **consulta** e **adaptação**, preservando a configuração exigida pelo GitHub.

Essa composição é uma decisão do acervo, não uma estrutura oficial atribuída a uma das fontes. O limite visual de quatro pastas é uma preferência do mantenedor, sem alegação de superioridade estatística. Reveja o arranjo quando os índices deixarem de ajudar a localizar conteúdo.
