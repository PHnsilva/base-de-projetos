# 04 · Organização orientada a processos de negócio

**Exemplo fictício:** reembolso de uma associação: receber solicitação, analisar evidências, aprovar ou rejeitar, pagar e conciliar. Há espera humana, repetição de chamadas e falha do provedor de pagamento.

**Escolha quando:** a unidade que muda e precisa ser acompanhada é um fluxo com estado, responsáveis e exceções. Diferencie processo de negócio de pastas por análise, desenvolvimento e testes.

## Hierarquia proposta

- `.github/` — CI e revisão.
- `src/`
  - `processos/`
    - `reembolsar/`
      - `orquestracao.ts` — coordenação e transições.
      - `estado.ts` — estados e transições permitidas.
      - `etapas/`
        - `receber.ts`
        - `analisar.ts`
        - `autorizar.ts`
        - `pagar.ts`
        - `conciliar.ts`
      - `contratos/` — comandos e resultados das etapas.
      - `tests/` — sucesso, rejeição, espera, retomada e duplicidade.
    - `cancelar-solicitacao/` — outro processo, se tiver responsabilidade própria.
  - `dominio/`
    - `financeiro/` — política de valores e invariantes do pagamento.
  - `adaptadores/` — entrada, persistência do fluxo e provedor.
  - `bootstrap.ts`
- `documentacao/`
  - `README.md` — índice de processos e responsáveis.
  - `reembolsar/`
    - `processo.md` — início, fim, papéis, tempos e exceções.
    - `casos-de-uso.md`
    - `requisitos.md` — RF, RNF e RAS ligados ao processo.
    - `diagramas.md` — atividades ou BPMN, estado e sequência.
- `operacao/`
  - `runbooks/` — reprocessar e conciliar sem pagar duas vezes.
  - `migracoes/` — estado persistido do fluxo.

## Fronteiras e alteração de exemplo

A orquestração decide a próxima etapa e trata espera, timeout e repetição. As regras monetárias pertencem ao domínio, não ao controlador do fluxo. Etapas não saltam diretamente para internos de outros processos.

Aprovação não equivale a pagamento concluído. Uma retomada após timeout deve consultar ou repetir usando a mesma chave idempotente e preservar o estado para conciliação. A forma de persistir e executar o workflow depende dos RAS e da plataforma.

## Verificação e documentação

Teste transições inválidas, rejeição, expiração de análise, retomada após reinício e resposta incerta do provedor. Relacione cada exceção a um cenário, um teste e uma ação operacional.

Use a [opção documental B](documentacao/02-proximidade.md) para aproximar os documentos do processo. O diagrama de atividades descreve o trabalho; o de estado descreve o ciclo da solicitação.

**Fundamentação:** a [discussão de Comartin sobre processos e capacidades](https://codeopinion.com/vertical-slice-architecture-isnt-technical/) motivou o eixo de agrupamento. As etapas e decisões de execução são propostas deste exemplo. Não é a camada `processes` descontinuada do Feature-Sliced Design.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
