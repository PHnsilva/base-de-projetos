# C · Documentação por necessidade do leitor

**Exemplo fictício:** biblioteca de validação de formulários tem usuários aprendendo, integrando e consultando contratos. A equipe também precisa manter suas decisões internas.

Na raiz: `.github/`, `src/`, `documentacao/` e `operacao/`. Este exemplo distingue documentação de uso e registros de engenharia dentro de `documentacao/`.

## Hierarquia proposta

- `documentacao/`
  - `README.md` — escolha do percurso pelo objetivo do leitor.
  - `uso/`
    - `tutoriais/`
      - `primeiro-formulario.md` — exercício guiado com resultado verificável.
    - `guias/`
      - `integrar-validacao-assincrona.md` — tarefa concreta para quem já conhece o básico.
    - `referencia/`
      - `api.md` — operações, parâmetros, erros e versões.
      - `configuracao.md` — opções e valores.
    - `explicacoes/`
      - `modelo-de-validacao.md` — razões, conceitos e compromissos.
  - `engenharia/`
    - `visao.md`
    - `especificacao.md` — casos de uso, requisitos e RAS.
    - `arquitetura.md` — blocos e ligação com o código.
    - `decisoes/` — ADR.
    - `validacao.md` — estratégia e evidências ligadas à versão.

## Como separar

O tutorial conduz a um primeiro resultado. O guia resolve uma tarefa. A referência descreve o contrato. A explicação desenvolve o conceito. Um arquivo deve ter propósito dominante; use links quando precisar de outro modo.

Uma regra pública de API tem fonte na referência. Uma justificativa extensa fica na explicação ou no ADR pertinente. Requisitos e descobertas internas não precisam ser forçados a uma página de tutorial.

## Manutenção

Relacione exemplos de uso à versão e execute os trechos testáveis no CI. Defina quem revisa contratos públicos e como anunciar mudanças incompatíveis. Conteúdo interno e dados restritos precisam de controle de acesso em um destino apropriado.

**Fonte aplicada:** [Diátaxis](https://diataxis.fr/). A separação adicional entre `uso/` e `engenharia/` é uma escolha deste exemplo, sem atribuí-la ao framework.

[Comparar opções documentais](README.md)
