# 09 · Pipeline de dados reprodutível

**Exemplo fictício:** observatório comunitário publica estatísticas a partir de dados abertos de mobilidade. Precisa rastrear origem, transformação e versão do resultado.

**Escolha quando:** o principal fluxo é obter, validar e transformar conjuntos de dados; não substitui a organização de uma aplicação transacional.

## Hierarquia proposta

- `.github/` — validação de código e amostras pequenas.
- `pipeline/`
  - `src/`
    - `coleta/` — aquisição e metadados da fonte.
    - `validacao/` — schemas, completude e qualidade.
    - `transformacao/` — regras determinísticas.
    - `publicacao/` — geração dos produtos.
  - `tests/`
    - `fixtures/` — amostras mínimas, sintéticas ou redistribuíveis.
    - `integracao/` — execução reproduzível do fluxo.
  - `notebooks/` — exploração com ordem e propósito definidos.
  - `operacao/` — agendamento e reprocessamento.
- `dados/`
  - `README.md` — origem, licença, retenção e como obter.
  - `manifests/` — versão, URI, checksum e schema.
  - `raw/` — entradas originais locais.
  - `interim/` — saídas intermediárias locais.
  - `processed/` — produtos locais prontos para consumo.
- `documentacao/`
  - `README.md`
  - `metodologia.md` — critérios e limitações.
  - `linhagem.md` — fonte até produto publicado.
  - `qualidade.md` — regras e evidências.

## Fronteiras e alteração de exemplo

Preserve as entradas originais e gere saídas por código. O manifesto permite identificar qual entrada e versão do código geraram um resultado. Não dependa de execução manual oculta em notebook.

A alteração da regra de deduplicação modifica transformação, testes e metodologia. Reprocesse a entrada identificada e compare os resultados anteriores.

## Verificação e documentação

Teste schemas, regras de qualidade, determinismo e reexecução com a mesma entrada. Registre fuso, unidades, versões, rejeições e limitações dos dados.

Ignore em Git os conteúdos volumosos ou sensíveis de `raw/`, `interim/` e `processed/`; versione manifests e amostras permitidas. Diretórios vazios podem ser criados pelo bootstrap. Saídas publicadas precisam de procedência e condições de uso.

**Base consultada:** [DrivenData — Cookiecutter Data Science: Opinions](https://cookiecutter-data-science.drivendata.org/opinions/). Este arranjo adapta a ideia à raiz de quatro pastas, sem reproduzir o template oficial.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
