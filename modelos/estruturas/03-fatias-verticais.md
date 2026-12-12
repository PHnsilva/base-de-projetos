# 03 · Fatias por caso de uso

**Exemplo fictício:** biblioteca de bairro precisa emprestar, devolver e renovar materiais. Uma entrega costuma alterar um desses comportamentos completos.

**Escolha quando:** localizar a regra, a entrada e os testes do mesmo comportamento juntos reduz dispersão. Pode existir dentro de um monólito modular ou de um serviço.

## Hierarquia proposta

- `.github/` — CI e revisão.
- `src/`
  - `circulacao/` — capacidade de negócio.
    - `emprestar-material/`
      - `entrada.ts` — contrato HTTP ou comando.
      - `executar.ts` — coordenação do caso de uso.
      - `validacao.ts`
      - `executar.test.ts`
    - `devolver-material/` — entrada, execução e testes locais.
    - `renovar-emprestimo/` — entrada, execução e testes locais.
    - `dominio/` — invariantes compartilhadas de empréstimo.
    - `contratos/` — portas e eventos usados pelas fatias.
    - `adaptadores/` — implementações de persistência e integração.
  - `bootstrap.ts` — registro das entradas e implementações.
- `documentacao/`
  - `README.md`
  - `circulacao/` — casos de uso, cenários e rastreabilidade.
  - `decisoes/` — fronteiras e consistência.
- `operacao/` — migrações e procedimentos de entrega.

## Fronteiras e alteração de exemplo

Uma fatia não importa o handler privado de outra. Invariantes comuns ficam no domínio da capacidade; detalhes de uma operação ficam nela. Compartilhe por responsabilidade comprovada, sem transformar `shared/` em destino automático.

Para mudar a renovação, abra sua fatia, o caso de uso e os cenários correspondentes. Se a alteração afetar a duração máxima de todo empréstimo, ajuste o domínio e os testes das fatias afetadas.

## Verificação e documentação

Teste o comportamento da fatia, autorização da entrada, adaptadores e invariantes comuns. Registre imports permitidos entre fatias e domínio.

Ligue UC-RENOVAR, RF e testes à pasta `renovar-emprestimo/`; sequência e cenários ficam com a documentação da capacidade. Sprints são metadados de planejamento, não nomes dessas pastas.

**Base consultada:** [Derek Comartin — Vertical Slice Architecture isn't technical](https://codeopinion.com/vertical-slice-architecture-isnt-technical/). O agrupamento concreto acima é autoral.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
