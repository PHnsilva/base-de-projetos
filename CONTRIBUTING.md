# Contribuir

1. Consulte as [issues](https://github.com/PHnsilva/base-de-projetos/issues). Registre público, objetivo, artefato afetado e critério observável.
2. Faça a mudança com dados fictícios e preserve a autoria de fontes externas. Registre se a mudança é uma proposta ou resultado executado.
3. Na revisão, percorra os links, compare os diagramas à especificação e execute os testes e ferramentas aplicáveis. Informe ambiente, comando e resultado.
4. Envie material que possa ser disponibilizado sob os [termos do acervo](LICENSE). Para trabalhos de terceiros, prefira link, atribuição e análise própria.

## Organização e navegação

Mantenha no máximo quatro pastas na raiz, contando `.github/`. Use `biblioteca/` para consulta, `modelos/` para bases de adaptação e exemplos; ferramentas ficam em repositórios próprios. Atualize o índice da área e o [mapa do acervo](biblioteca/referencias/estrutura.md) ao acrescentar conteúdo.

Ao mover arquivos, ajuste links, comandos, caminhos de catálogo e filtros de CI. Preserve os PDFs e o conteúdo autoral das resenhas. Consulte as [opções de organização](modelos/estruturas/README.md) para novos projetos.

## Verificação

Execute `node --test modelos/exemplos/reservas-de-recursos/codigo/regras.test.mjs`, confira links, diagramas e a rastreabilidade dos artefatos alterados.

A ferramenta de diagramas fica em [PHnsilva/nodiagranm](https://github.com/PHnsilva/nodiagranm). O catálogo bibliográfico e as evidências anteriores permanecem para consulta; a rotina executável e seu agendamento foram retirados junto de `tools/`. Revisão científica e merge continuam com o mantenedor.
