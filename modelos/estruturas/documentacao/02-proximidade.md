# B · Documentação próxima da capacidade ou do processo

**Exemplo fictício:** associação mantém inscrições e reembolsos. Mudanças nos dois fluxos têm responsáveis e regras diferentes.

Na raiz: `.github/`, `src/`, `documentacao/` e `operacao/`. A fonte global fica em `documentacao/`; o detalhe de cada capacidade fica com seu código.

## Hierarquia proposta

- `documentacao/`
  - `README.md` — índice por capacidade/processo e responsáveis.
  - `visao.md` — objetivos e escopo comum.
  - `glossario.md` — termos compartilhados.
  - `arquitetura/` — contexto, containers, dependências e ADR transversais.
  - `rastreabilidade.md` — índice de IDs e links para seus donos.
- `src/`
  - `processos/`
    - `reembolsar/`
      - `orquestracao.ts`
      - `tests/`
      - `documentacao/`
        - `README.md` — propósito e índice do processo.
        - `processo.md` — papéis, entrada, fim, espera e exceções.
        - `especificacao.md` — casos de uso, RF, RNF, RAS e cenários.
        - `interface.md` — perfis, histórias e wireframes.
        - `diagramas/` — atividades, estado, sequência e dados pertinentes.
        - `decisoes/` — ADR locais.
    - `inscrever-participante/` — código e documentação de seu processo.

## Regras de localização

Uma regra exclusiva de reembolso é mantida no processo. Política comum a todos os processos ganha endereço global e é referenciada. A visão geral não replica requisitos locais.

Para monólito modular, troque `processos/reembolsar/` por `modulos/financeiro/` e mantenha o mesmo princípio de proximidade. O processo pode atravessar módulos; nesse caso seu responsável mantém a coordenação e liga aos contratos de cada módulo.

## Mudança de exemplo

Novo limite de aprovação: atualize a regra na fonte responsável, o cenário, a transição se necessária, os testes e o documento de acesso. Atualize o índice global apenas se sua referência mudar.

## Custo e manutenção

Proximidade facilita revisão conjunta com código, mas exige um índice global bom para quem ainda não conhece os módulos. Gere um portal ou busca quando necessário, mantendo os arquivos originais como fonte. A exportação deve resolver dependências de links externos ao recorte escolhido.

**Fonte aplicada:** [arc42, mapeamento entre blocos e código](https://docs.arc42.org/section-5/). A escolha de colocar especificação junto do processo é uma adaptação editorial deste exemplo.

[Ver estrutura orientada a processos](../04-processos.md) · [Comparar opções documentais](README.md)
