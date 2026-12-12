# 07 · Monorepo com aplicações e pacotes

**Exemplo fictício:** plataforma de eventos com site público, painel interno e API. Equipe quer revisar mudanças de contrato com seus consumidores no mesmo PR.

**Escolha quando:** coordenação e ferramentas comuns compensam a manutenção de um workspace. Monorepo é uma escolha de repositório; aplicações ainda podem ter implantações distintas.

## Hierarquia proposta

- `.github/` — CI por aplicações afetadas e regras de revisão.
- `apps/`
  - `site/` — aplicação pública, testes e configuração de publicação.
  - `painel/` — aplicação interna, testes e configuração de publicação.
  - `api/`
    - `src/` — módulos ou fatias da API.
    - `tests/` — integração e jornada.
    - `migracoes/` — esquema pertencente à API.
    - `operacao/` — runbooks da API.
- `packages/`
  - `contratos/` — schemas públicos e política de compatibilidade.
  - `ui/` — componentes sem regras internas da API.
  - `configuracao/` — configurações de lint e testes.
- `documentacao/`
  - `README.md` — aplicações, responsáveis e entregas.
  - `produto/` — visão e requisitos transversais.
  - `arquitetura/` — contexto, containers, contratos e ADR.
  - `operacao/` — ambientes e coordenação de releases.

## Fronteiras e alteração de exemplo

Aplicações consomem pacotes pelas APIs públicas. Pacotes não importam internos das aplicações. Compartilhe schemas ou clientes com compatibilidade explícita; mantenha entidades de persistência e regras privadas na API.

Ao adicionar um campo opcional no contrato de evento, teste API e consumidores afetados. Defina ordem de publicação e compatibilidade, mesmo que os arquivos estejam no mesmo commit.

## Verificação e documentação

Mapeie dependências para executar build, testes e revisão de todos os afetados. Configure owners por aplicação/pacote e barreiras de importação.

Configurações de deploy ficam na aplicação correspondente; arquivos que a plataforma exigir na raiz podem permanecer nela. Dependências, credenciais e dados reais não entram no versionamento.

**Base consultada:** [Nx — Monorepo Folder Structure](https://nx.dev/docs/kb/folder-structure). `packages/` é a convenção escolhida neste exemplo, sem obrigar Nx.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
