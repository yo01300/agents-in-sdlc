---
title: "Exercício 3 - Teste sua funcionalidade com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar a funcionalidade de filtragem com o modo de agente. Antes de abrir um pull request, confirme que ela funciona no navegador. Em vez de navegar manualmente, conecte o **servidor Playwright MCP** e deixe o Copilot controlar um navegador real. Depois, publique a branch e abra o PR.

Nesta lição, você conhecerá o Model Context Protocol (MCP), adicionará o servidor Playwright MCP ao workspace, pedirá ao Copilot para testar a filtragem e publicará a branch.

## O que é Model Context Protocol (MCP)?

O Model Context Protocol (MCP) permite que o Copilot acesse ferramentas e serviços externos. Ele oferece acesso a informações atualizadas por meio de recursos e permite executar ações por meio de ferramentas.

![Diagrama do modo de agente e sua interação com contexto, LLM e ferramentas, incluindo ferramentas de servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

Um servidor MCP faz a ponte entre o agente de IA e as ferramentas e serviços externos. Entre os servidores disponíveis estão o **[GitHub MCP Server](https://github.com/github/github-mcp-server)**, que fornece APIs para gerenciar repositórios, issues e pull requests, e o **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**, que automatiza a navegação, o preenchimento de formulários e a seleção de botões.

> [!CAUTION]
> Trate servidores MCP como qualquer dependência. Revise o código-fonte, verifique o publicador e considere as implicações de segurança. Use apenas servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou operações confidenciais.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace.

1. Abra `.vscode/mcp.json` no Codespace.
2. Confirme que o servidor `github` já está configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

A entrada `github` vem do modelo do projeto e permite que o Copilot consulte o backlog. Ela usa o [servidor remoto do GitHub MCP][remote-github-mcp-server], sem instalação local.

## Adicione o servidor Playwright MCP

O [servidor Playwright MCP][playwright-mcp-server] fornece um navegador controlável pelo Copilot.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

O servidor `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível, necessário no Codespace.

> [!NOTE]
> O projeto já usa Playwright nos testes de ponta a ponta. Se o navegador não estiver instalado, peça ao Copilot para executar `npx playwright install chromium`.

## Inicie e confie no servidor

O VS Code inicia servidores MCP sob demanda e pode pedir confirmação para confiar neles.

1. No arquivo `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright` para iniciar e validar o servidor.
2. Se o VS Code perguntar se você confia no servidor, revise a configuração antes de autorizá-lo.

Se ignorar essa etapa, o VS Code inicia o servidor quando o Copilot precisar das ferramentas.

## Teste a funcionalidade de filtragem

O Playwright MCP permite que o Copilot abra páginas, navegue, aplique filtros e relate os resultados. Ele usa a árvore de acessibilidade da página, com elementos estruturados e rotulados, em vez de capturas de tela.

Com o servidor conectado e o aplicativo em execução, envie:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Leia o relatório comparando-o aos critérios de aceitação da issue. Se necessário, faça perguntas complementares ou peça ao Copilot para corrigir o código antes de abrir o PR.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se o servidor de desenvolvimento estiver parado, inicie-o novamente. O primeiro uso do Playwright MCP pode exigir a instalação do navegador.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publique a branch e crie um pull request

1. Abra o painel **Source Control** no Codespace e revise as alterações.
2. Selecione **+** para prepará-las.
3. Use **Sparkle** para gerar uma mensagem de commit.
4. Selecione **Publish** para enviar a branch ao repositório.

![Painel Source Control com as alterações](../../../_images/ex3-source-control-changes.png)

## Crie o pull request

Peça ao Copilot para localizar a issue correspondente e criar o PR associado:

1. No painel Copilot Chat, selecione **New Chat**.
2. Confirme que **Agent** está selecionado.
3. Envie:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** para permitir as ações necessárias. Na primeira utilização de uma ferramenta do GitHub, talvez seja necessário autenticar-se.
5. Abra o link do PR e revise-o, mas **não faça merge ainda**.

## Resumo e próximas etapas

Você conheceu o MCP, adicionou o Playwright MCP, testou a filtragem em um navegador, publicou a branch e abriu um pull request. Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Servidor GitHub MCP][github-mcp-server]
- [Registro do GitHub MCP][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
