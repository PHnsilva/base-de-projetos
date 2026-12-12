# A · Documentação por responsabilidade de engenharia

**Exemplo fictício:** portal de cursos com equipe de produto, desenvolvimento e operação. Várias pessoas precisam distinguir o acordo sobre o problema, o comportamento e o desenho da solução.

Na raiz do projeto: `.github/`, `src/`, `documentacao/` e `operacao/`. Abaixo, detalha-se apenas `documentacao/`.

## Hierarquia proposta

- `documentacao/`
  - `README.md` — mapa, responsáveis, situação e links para as fontes principais.
  - `produto/`
    - `visao.md` — problema, objetivos, escopo, não escopo e partes interessadas.
    - `descoberta.md` — entrevistas, hipóteses e evidências permitidas.
    - `glossario.md` — linguagem do domínio.
  - `especificacao/`
    - `casos-de-uso.md` — atores, pré-condições, fluxos e exceções.
    - `requisitos.md` — RF, RNF, regras e RAS identificados.
    - `historias-e-cenarios.md` — incrementos e exemplos de comportamento.
    - `rastreabilidade.md` — IDs, artefatos, issues e testes.
  - `experiencia/`
    - `jornadas.md`
    - `wireframes/` — fontes e imagens com estados e navegação.
    - `perfis-e-acesso.md` — papéis, ações e limites de dados.
  - `arquitetura/`
    - `README.md` — contexto, restrições e mapa código/blocos.
    - `decisoes/` — ADRs.
    - `diagramas/` — contexto, containers, componentes, sequência e implantação pertinentes.
    - `dados/` — modelo conceitual, lógico, dicionário e decisões físicas pertinentes.
  - `validacao/`
    - `plano.md` — riscos, níveis de teste e ambientes.
    - `cenarios.md` — critérios e resultados esperados.
    - `evidencias/` — registros sanitizados com versão e ambiente.

## Onde fica a operação

Comandos, migrações e procedimentos executáveis ficam em `operacao/`, na raiz. A documentação aponta para eles, evitando um segundo procedimento de deploy divergente. Se não houver pasta operacional, reserve uma seção ou um endereço documental único.

## Como usar sem virar burocracia

Casos de uso e requisitos partem da conversa com os atores. Histórias e cenários refinam incrementos; RAS e wireframes ajudam a reduzir riscos antes de decisões custosas. Esses artefatos evoluem durante sprints; os diretórios não representam uma sequência obrigatória nem fases fechadas.

Comece com os arquivos que o risco e o público exigirem. Diagrama de classe, pacote, comunicação, estado ou dados só entra quando responder a uma necessidade do cenário. Guarde fontes editáveis e exportados juntos, com nomes correspondentes.

**Responsabilidade:** produto mantém visão e acordos; responsáveis pela implementação revisam contratos e desenho; validação e operação participam dos critérios. A equipe pode acumular papéis, preservando uma fonte por informação.

**Fonte aplicada:** [arc42, visão de blocos](https://docs.arc42.org/section-5/) ajuda a ligar arquitetura e código. Esta divisão documental é uma proposta própria, mais ampla que uma descrição de arquitetura.

[Comparar opções documentais](README.md)
