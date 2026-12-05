# 06 · Frontend organizado por funcionalidades

**Exemplo fictício:** portal de cursos com busca, detalhe, inscrição e área da pessoa matriculada. A interface reutiliza cartões, botões e dados de curso.

**Escolha quando:** uma interface com várias jornadas precisa de fronteiras de reutilização. Para poucas telas, comece menor e crie camadas quando houver conteúdo.

## Hierarquia proposta

- `.github/` — CI e revisão.
- `src/`
  - `app/` — bootstrap, provedores, composição e roteamento.
  - `pages/`
    - `buscar-cursos/` — composição da página.
    - `detalhe-curso/` — composição da página.
  - `features/`
    - `inscrever-em-curso/`
      - `ui/` — formulário e estados visuais.
      - `model/` — comportamento da inscrição.
      - `api/` — chamadas específicas da funcionalidade.
      - `tests/` — comportamento e acessibilidade.
      - `index.ts` — API pública.
  - `entities/`
    - `curso/` — modelo e apresentação reutilizada do curso.
  - `shared/`
    - `ui/` — componentes visuais sem regra de inscrição.
    - `api/` — cliente HTTP e tratamento técnico comum.
- `documentacao/`
  - `README.md`
  - `experiencia/` — jornadas, wireframes e acessibilidade.
  - `contratos/` — API, erros e limites de autorização.
- `operacao/` — publicação, configuração pública e rollback.

## Fronteiras e alteração de exemplo

Nesta adoção, imports seguem `app`, `pages`, `features`, `entities`, `shared`, sempre em direção às camadas inferiores. Fatias da mesma camada não importam diretamente umas às outras. Componha-as acima e exponha API pública.

Alterar inscrição afeta a funcionalidade e seus cenários. A página coordena sua presença com o detalhe do curso; `shared/ui` não conhece a regra de matrícula. `widgets` pode ser introduzida entre páginas e funcionalidades quando existir composição reutilizada que a justifique.

## Verificação e documentação

Teste estados de carregamento, erro, vazio, sucesso, teclado e leitores de tela; confirme uma jornada com API de teste. Autorização de dados continua sendo verificada no backend.

Associe wireframes à página e critérios de aceite à funcionalidade. Siga primeiro as convenções obrigatórias do framework, registrando como elas se mapeiam para essa organização.

**Base consultada:** [Feature-Sliced Design — Layers](https://feature-sliced.design/docs/reference/layers). A camada `processes` do material histórico está descontinuada; não foi incluída.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
