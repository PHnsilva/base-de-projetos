# D · Documentação para projeto pequeno

**Exemplo fictício:** uma equipe de duas pessoas entrega uma aplicação simples de catálogo, com poucas integrações e implantação única.

Na raiz: `.github/`, `src/`, `documentacao/` e `operacao/`. A documentação começa por poucos arquivos com conteúdo real.

## Hierarquia proposta

- `documentacao/`
  - `README.md` — índice e responsável por cada documento.
  - `visao.md` — problema, usuários, objetivo, escopo e limites.
  - `especificacao.md` — casos de uso, RF, RNF, regras, RAS e cenários.
  - `experiencia.md` — histórias, perfis, jornada e links para wireframes.
  - `arquitetura.md` — contexto, organização do código, dados e decisões pertinentes.
  - `validacao.md` — critérios, como testar e links para evidências.
  - `decisoes/` — ADR quando houver uma decisão que mereça histórico próprio.
  - `assets/` — fontes de diagramas, exportados e wireframes referenciados.

## O que fica no README principal

Apresente o que o projeto faz, seu estado e público, como executar, tecnologias, visão geral da solução, onde encontrar documentos, responsáveis, contribuição e licença. Objetivos e fronteiras detalhados pertencem à visão; o README liga a ela.

## Como crescer

Se especificação ficar difícil de navegar, separe casos de uso e requisitos sem duplicar IDs. Se surgir uma capacidade com manutenção própria, migre para [B](02-proximidade.md). Se aumentarem papéis e artefatos, considere [A](01-responsabilidades.md). Se houver usuários externos da ferramenta, acrescente [C](03-leitor.md).

Em todo movimento, preserve histórico e ajuste links, diagramas, comandos e navegação. Não adicione diretórios vazios para simular maturidade.

**Critério editorial:** esta opção é uma síntese do acervo para equipes pequenas, sem pretensão de template universal. Use os [modelos preenchíveis](../../documentacao/projeto/README.md) conforme necessidade.

[Comparar opções documentais](README.md)
