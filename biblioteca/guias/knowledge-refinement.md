# Encerramento da contribuição diária automatizada

Em **12/12/2026**, a revisão solicitada pelo mantenedor retirou a rotina que abria PRs diários. Ela repetia resultados de testes e selecionava artigos por metadados e palavras do título, sem entregar implementação, leitura crítica ou aplicação demonstrada no acervo.

O workflow diário e o código de publicação foram removidos. O CI continua verificando o exemplo de domínio em cada PR; seus logs registram os resultados sem criar arquivos ou novos PRs. Nenhum agendamento de substituição foi criado.

## Destino das propostas

- **#26, #28, #30, #31 e #38:** encerrados sem merge; continham somente relatórios de validação.
- **#23, #24, #25, #27 e #39:** encerrados sem merge; acrescentavam candidatas bibliográficas ainda sem leitura humana, além dos relatórios.
- **#22:** encerrado sem merge; indexava duas referências já existentes e acrescentava um relatório. O catálogo existente foi preservado na reorganização.

As fontes e os diffs permanecem nos [PRs fechados](https://github.com/PHnsilva/Triangulum/pulls?q=is%3Apr+is%3Aclosed+%5Bautomated%5D). Encerrar uma proposta não é um juízo sobre a qualidade científica de seu artigo. Uma referência poderá ser retomada quando houver uma necessidade concreta, leitura crítica e contribuição útil identificada.

## Critério para novas entregas

Abra PR por mudança revisável: problema, resultado concreto, arquivos necessários e evidência adequada. Testes devem acompanhar a implementação ou a alteração que verificam. Novas referências precisam explicar sua relação com os requisitos, as decisões ou os exemplos do acervo; uma data no calendário não justifica uma entrega.

O [catálogo preservado](../referencias/catalogo/README.md) distingue metadados de resenhas. As [evidências anteriores](knowledge-refinement-validation.md) são históricas. O [código e o guia antigos](https://github.com/PHnsilva/Triangulum/tree/e05ba6afa43e75e2a1552831d7a0792c27a912ee/tools/knowledge) continuam acessíveis por revisão imutável, sem instrução de reativação no fluxo atual.
