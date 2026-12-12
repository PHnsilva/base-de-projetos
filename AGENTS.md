# Guia para pessoas e assistentes de IA

Este é o acervo **▲ Triangulum**, mantido em `PHnsilva/Triangulum`.

Use o escopo aprovado e as instruções do projeto de destino como ponto de partida. Consulte o material do acervo conforme a necessidade.

| Objetivo | Ponto de entrada |
| --- | --- |
| Organizar pastas | [Estruturas por contexto](modelos/estruturas/README.md) e [organização documental](modelos/estruturas/documentacao/README.md) |
| Planejar | [Guia de início](biblioteca/guias/iniciar-projeto.md) e [modelos](modelos/documentacao/projeto/README.md) |
| Comparar abordagens | [Arquitetura](biblioteca/arquitetura/README.md) e [diagramas](biblioteca/diagramas/README.md) |
| Ligar requisitos, issues e testes | [Exemplo de reservas](modelos/exemplos/reservas-de-recursos/README.md) e [guia do Project](biblioteca/guias/github-project.md) |
| Fundamentar uma decisão | [Referências](biblioteca/referencias/README.md) e fontes originais |
| Verificar exemplos | [Contribuição](CONTRIBUTING.md); ferramenta de diagramas em [PHnsilva/nodiagranm](https://github.com/PHnsilva/nodiagranm) |

Mantenha no máximo quatro pastas na raiz deste acervo, incluindo `.github/`: `biblioteca/`, `modelos/` e `.github/`. O Triangulum não mantém ferramentas executáveis em `tools/`; elas têm repositórios próprios. Consulte os índices antes de criar conteúdo. Esse arranjo organiza o acervo; a estrutura de cada projeto de destino deve ser escolhida pelo seu contexto.

1. Identifique problema, atores, fronteiras, fase atual, restrições e decisões pendentes.
2. Escolha artefatos conforme público, risco e custo de manutenção. Use o README para apresentar e navegar. Registre objetivos, escopo e fronteiras no documento de visão quando precisarem de acordo próprio.
3. Consulte os casos de uso com os atores, derive RF e RNF, destaque os RAS e refine histórias, cenários, wireframes e perfis de acesso. Adapte termos, dados, riscos, critérios e tecnologia ao destino. Separe evidência, proposta e hipótese. Preserve autoria e consulte a [licença](LICENSE).
4. Vincule a entrega ao requisito, caso de uso, risco ou decisão. Use checklist para etapas com um aceite e sub-issues quando a coordenação de entregas verificáveis justificar.
5. Informe o que foi validado, o método e o que ainda depende de ambiente ou dados. Leia os efeitos e pré-requisitos antes de executar ferramentas. Escrita, execução com efeito externo e publicação seguem o escopo autorizado no destino.

Se o quadro exigir permissões adicionais, use o guia e os links públicos das issues.

## Autoria e revisão deste acervo

As alterações são propostas em branch e PR focados. Use a identidade Git do mantenedor, Pedro Henrique Silva Vargas (`PHnsilva`), ao executar o trabalho solicitado por ele. Confira autor e committer antes de enviar commits; não acrescente identidade de bot como autor ou coautor.

Atualize o PR com a mudança e a evidência verificável. Comentários e reviews em nome do mantenedor exigem pedido explícito. Aguarde sua avaliação antes de fazer merge. A revisão automática do Codex está desativada neste repositório.
