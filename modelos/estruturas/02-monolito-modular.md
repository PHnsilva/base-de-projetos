# 02 · Monólito modular por capacidade

**Exemplo fictício:** uma escola oferece cursos livres. Catálogo, matrículas e cobrança têm regras próprias, mas a equipe publica uma aplicação.

**Escolha quando:** capacidades precisam evoluir com limites claros e a operação conjunta ainda é adequada.

## Hierarquia proposta

- `.github/` — CI e revisão.
- `src/`
  - `modulos/`
    - `matriculas/`
      - `api-publica.ts` — operações e tipos oferecidos a outros módulos.
      - `dominio/` — vagas e regras de matrícula.
      - `aplicacao/` — matricular e cancelar.
      - `infraestrutura/` — persistência e integrações.
      - `tests/` — regras, integração e fronteiras.
    - `catalogo/` — cursos, ofertas e sua API pública.
    - `cobranca/` — débitos, recebimentos e sua API pública.
  - `plataforma/` — logging e primitivas técnicas estáveis.
  - `bootstrap.ts` — composição dos módulos.
- `documentacao/`
  - `README.md` — mapa dos módulos e responsáveis.
  - `produto/` — visão e especificação transversal.
  - `arquitetura/` — componentes, dependências, dados e ADR.
- `operacao/`
  - `migracoes/`
    - `matriculas/`
    - `cobranca/`
  - `runbooks/` — publicar e restaurar a aplicação.

## Fronteiras e alteração de exemplo

Módulos só acessam operações ou eventos publicados por outro módulo. Não importe seus repositórios nem escreva em suas tabelas. Um banco físico pode hospedar os esquemas; a responsabilidade pelos dados continua definida.

Matricular valida a oferta pelo contrato do catálogo, preserva a regra de vagas em matrículas e comunica a cobrança por contrato explícito. Escolha conscientemente a transação e o tratamento de falha; uma pasta não resolve consistência.

## Verificação e documentação

Teste domínio por módulo, contratos entre módulos e jornada completa. Uma verificação de imports deve rejeitar acesso aos internos de outro módulo.

Mostre no diagrama de componentes o endereço de cada módulo. Documentos específicos podem ficar junto do módulo conforme a [opção B](documentacao/02-proximidade.md).

**Base comparada:** [Modular Monolith with DDD](https://github.com/kgrzybek/modular-monolith-with-ddd), de Kamil Grzybek. Este exemplo simplifica o recorte e não reproduz seu template.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
