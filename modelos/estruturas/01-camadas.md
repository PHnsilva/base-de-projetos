# 01 · Aplicação por camadas

**Exemplo fictício:** consulta e atualização de um catálogo de oficinas, mantido por uma equipe pequena. Uma aplicação e uma implantação; regras curtas, sem processamento distribuído.

**Escolha quando:** a separação técnica é suficiente para localizar alterações. Reavalie se cada mudança de negócio começar a atravessar muitas pastas.

## Hierarquia proposta

- `.github/` — CI e modelos de contribuição.
- `src/`
  - `apresentacao/` — rotas, serialização e telas.
    - `oficinas-controller.ts`
  - `negocio/` — regras e operações do catálogo.
    - `atualizar-oficina.ts`
    - `atualizar-oficina.test.ts`
  - `dados/` — consultas e persistência.
    - `oficinas-repository.ts`
    - `oficinas-repository.integration.test.ts`
  - `bootstrap.ts` — configuração e composição.
- `documentacao/`
  - `README.md` — índice.
  - `visao.md` — objetivo, público e fronteiras.
  - `especificacao.md` — casos de uso, regras, RF, RNF e RAS identificados.
  - `arquitetura.md` — responsabilidades e acessos permitidos.
- `operacao/`
  - `migracoes/` — evolução do esquema.
  - `publicar.md` — implantação e recuperação.

## Fronteiras e alteração de exemplo

A apresentação chama operações de negócio; o negócio acessa dados pelo contrato do repositório. Nesta variante simples, esse contrato fica em `dados/`. Persistência não chama a apresentação. A composição conecta as implementações.

Para adicionar o horário de atendimento, altere o caso de uso e a validação, a apresentação do campo e a migração pertinente. É esperado atravessar camadas; por isso este modelo perde conveniência quando o domínio cresce.

## Verificação e documentação

Teste regras sem rede, persistência no banco de teste e uma jornada de atualização pela interface. Verifique os acessos permitidos por lint ou análise de imports.

A especificação guarda o comportamento; `arquitetura.md` liga camadas a pastas e mostra uma sequência de atualização. Use a [opção documental D](documentacao/04-enxuta.md) como ponto inicial.

**Base consultada:** [Microsoft — arquiteturas web comuns](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures). Os nomes e o recorte acima são uma proposta didática.
Os arquivos são ilustrativos. Mantenha README, licença e configuração de build na raiz quando necessário. Acrescente apenas pastas com responsabilidade concreta.

[Comparar opções](README.md) · [Escolher documentação](documentacao/README.md) · [Fontes](fontes.md)
