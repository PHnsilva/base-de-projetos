# 05 · Portas e adaptadores

**Exemplo fictício:** cálculo de frete usa regras próprias e consulta transportadoras. A equipe precisa testar cotações sem internet e trocar um provedor.

**Escolha quando:** há uma fronteira externa relevante para isolar. Também pode ser o interior de um módulo ou de uma fatia.

## Hierarquia proposta

- `.github/` — CI e revisão.
- `src/`
  - `nucleo/`
    - `dominio/` — política de frete e valores.
    - `aplicacao/` — cotar entrega.
    - `portas/`
      - `cotar-entrega.ts` — operação oferecida pela aplicação.
      - `consultar-transportadora.ts` — capacidade externa necessária.
    - `tests/` — regras e operação com adaptadores de teste.
  - `adaptadores/`
    - `entrada/`
      - `http/` — validação e tradução da requisição.
    - `saida/`
      - `transportadora-http/` — protocolo do provedor.
      - `em-memoria/` — implementação para desenvolvimento e testes.
    - `tests/` — contratos e integração.
  - `bootstrap.ts` — composição de portas e adaptadores.
- `documentacao/`
  - `README.md`
  - `contratos.md` — operações, erros, unidades e limites.
  - `arquitetura.md` — fronteiras e direção das dependências.
- `operacao/` — configuração, segredos referenciados e recuperação.

## Fronteiras e alteração de exemplo

O núcleo define o que precisa e não importa o SDK de uma transportadora. Adaptadores dependem dos contratos do núcleo; a composição escolhe implementações. A requisição HTTP é convertida em tipos da aplicação.

Trocar o provedor deve afetar o adaptador e a composição, além da documentação de configuração. Mudanças no significado de uma cotação podem exigir alterar o contrato e o núcleo.

## Verificação e documentação

Teste o núcleo sem servidor ou banco e os adaptadores contra contratos e ambiente de teste do provedor. Um fake não comprova compatibilidade com a API real.

Registre limites de timeout, erros e comportamento de indisponibilidade. Não crie interfaces para todo arquivo: a porta representa uma conversa ou capacidade relevante.

**Base consultada:** [Alistair Cockburn — artigo original de arquitetura hexagonal](https://alistair.cockburn.us/hexagonal-architecture). A árvore não pretende ser um layout obrigatório do padrão.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
