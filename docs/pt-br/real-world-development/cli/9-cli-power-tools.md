---
title: "Lição 9 - Comandos slash do GitHub Copilot CLI"
description: "Explore comandos slash para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar tarefas opcionalmente à nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como toda boa ferramenta de CLI, o GitHub Copilot CLI inclui vários comandos slash. Eles oferecem funcionalidades avançadas, informações internas e opções de configuração. Você já usou comandos como `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Vamos explorar outros comandos úteis.

Nesta lição, use `/context` e `/compact` para entender o contexto da conversa, explore os modelos disponíveis com `/model`, aprenda como `/share` exporta ou compartilha sessões e conheça comandos opcionais para trabalho paralelo, worktrees e delegação para o cloud agent.

## Cenário

O fluxo principal do CLI foi concluído. Agora você conhecerá recursos adicionais: gerenciamento de contexto, troca de modelos, compartilhamento de sessões e delegação opcional para o [Copilot cloud agent][about-cloud-agent].

## Explore o contexto do Copilot CLI

Em tarefas grandes ou complexas, você pode atingir o limite de contexto do modelo. O Copilot CLI compacta a conversa automaticamente quando necessário, e você também pode inspecioná-la ou compactá-la usando comandos slash.

1. Retorne ao Codespace e inicie o Copilot CLI na raiz do repositório, se ainda não estiver aberto.
2. Digite `/context` e observe o modelo, o uso atual de tokens e a divisão do contexto entre instruções do sistema, ferramentas, mensagens e espaço livre.
3. Compacte a conversa com `/compact`.
4. Digite `/context` novamente e compare. A diferença pode ser pequena se a conversa já for curta.

> [!NOTE]
> O Copilot CLI compacta o contexto automaticamente quando a janela fica cheia. Use `/compact` para escolher o momento. Use `/clear` ou `/new` ao iniciar uma tarefa não relacionada e quiser uma conversa nova.

## Escolha um modelo

Os modelos têm pontos fortes diferentes e os desenvolvedores têm preferências próprias. O Copilot CLI permite listar e selecionar o modelo.

1. Digite `/model`.
2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhe uma sessão

Compartilhar aprendizados ajuda a equipe a usar melhor as ferramentas de IA. O comando `/share` exporta uma sessão para Markdown ou HTML, cria um link compartilhável ou publica um gist do GitHub.

1. Digite `/help` e revise as opções de `/share` na versão instalada.
2. Se quiser compartilhar a sessão, escolha o destino adequado, como `/share file` para exportar um arquivo Markdown local.
3. Revise o conteúdo exportado antes de enviá-lo ou publicá-lo. A exportação pode incluir prompts, respostas e detalhes do projeto.

Publicar um link ou gist é opcional. Não publique conteúdo do repositório ou da conversa que a equipe não pretenda compartilhar.

## Opcional: amplie ou delegue o trabalho

O workshop principal terminou. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` divide subtarefas independentes entre subagentes e as executa em paralelo.
- `/worktree` cria um worktree isolado para outra tarefa.
- `/delegate` envia uma tarefa ao Copilot cloud agent, que trabalha de forma assíncrona e pode abrir um pull request.

Esses comandos são opcionais, pois podem criar worktrees adicionais ou trabalho remoto. Comece uma tarefa nova e bem delimitada e revise o resultado pelo fluxo normal. Para saber mais sobre trabalho assíncrono, continue com o [workshop do cloud agent][cloud-workshop].

## Resumo e próximas etapas

Os comandos slash permitem configurar o Copilot CLI, compartilhar sessões e entender o que acontece nos bastidores. Há muitos outros comandos para explorar! Vamos concluir a jornada [revisando o que aprendemos][next-lesson] e as próximas etapas.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
