# Catálogo inicial de ferramentas e integrações

Inventário de fontes públicas para revisão de Pedro, não uma homologação de uso. A consulta do README comprova documentação disponível; não comprova release, licença adequada, instalação local, integração real ou gratuidade de provedores externos. A [sprint T04](https://github.com/PHnsilva/Triangulum/issues/46) deve completar cada ficha antes de recomendá-la.

| Projeto | Uso possível no acervo | Estado observado no README público | Próximo passo |
| --- | --- | --- | --- |
| [Nodiagramn](https://github.com/PHnsilva/Nodiagramn) | Fontes concisas e PNG de diagramas | Main documenta MVP 0.1 de implantação, sem release; a cópia local usada neste plano é 0.2 e tem atividades | Confirmar revisão, licença, nomes de comandos e notações disponíveis; seguir o README da cópia instalada |
| [SlothEngineer](https://github.com/PHnsilva/SlothEngineer) | Planos e handoffs de especialistas, integração MCP opcional | README distingue planos de implementação e descreve caminho local sem inferência | Conferir comandos e versão atuais; avaliar qualidade e custo da inferência separadamente |
| [SlothBridge](https://github.com/PHnsilva/SlothBridge) | Exemplo de API e conectores isolados por tenant | README documenta API/worker e testes com respostas simuladas; uso real depende de permissões das plataformas | Revisar licença e contratos; demonstrar com dados fictícios e conferir custos antes de integrações |
| [SlothSignal](https://github.com/PHnsilva/SlothSignal) | Exemplo de serviço Web Push e isolamento entre aplicativos | README descreve API e dependência de hospedagem/banco; menções a cotas Free são históricas | Conferir licença, implantação, permissões e cotas oficiais atuais; não reutilizar ambiente de outro produto |
| [SlothGeo](https://github.com/PHnsilva/SlothGeo) | Caso futuro de geometria e dados especializados | README declara planejamento, sem API implementada | Referência de preparação; não oferecer instalação como ferramenta funcional |
| [Sofiee](https://github.com/PHnsilva/Sofiee) | Caso de produto consumidor de agentes e interfaces | README contém planos e descrição anterior de MVP | Usar como candidato a estudo, após conciliar o estado atual; não tratar o produto como dependência universal |

## Ficha obrigatória antes de indicar uso

- Problema atendido, módulo do Triangulum, quando usar e quando escolher uma alternativa.
- Repositório canônico, mantenedor, licença, versão/revisão e estado: planejado, desenvolvimento, publicado ou validado.
- Pré-requisitos, instalação conforme README dono, entradas/saídas e exemplo mínimo com dados fictícios.
- Permissões, credenciais, dependências, limitações e procedimento de remoção ou recuperação.
- Custo separado de código, execução local, hospedagem e APIs; fonte oficial, data de conferência e caminho gratuito quando disponível.
- Evidência de execução e pendências. Um README público não garante permissão irrestrita de uso ou distribuição.

Ferramentas ainda privadas serão avaliadas por Pedro antes de divulgação. O organizador já possui um [exemplo declarativo](exemplo-organizador.md); seus dados públicos não tornam o código privado instalável. A relação é extensível: acrescentar ferramentas por utilidade demonstrada, mantendo código e instruções de instalação no repositório dono. Nenhum projeto deve ser obrigado a instalar todas as ferramentas.
