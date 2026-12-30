---
title: "Lição 6 - Valide a funcionalidade com Playwright MCP"
description: "Inspecione ou configure Playwright MCP no Copilot CLI e use-o para explorar a filtragem no navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como já vimos, desenvolver não é apenas escrever código. Também trabalhamos com dados, serviços externos e automações adicionais para o Copilot. Os servidores MCP permitem que o Copilot CLI vá além dos recursos integrados, oferecendo ferramentas e serviços adicionais.

Nesta lição, você vai conhecer o Model Context Protocol (MCP), adicionar o servidor Playwright MCP se necessário e pedir ao agente que controle um navegador para explorar a filtragem.

## Cenário

Testes unitários e de ponta a ponta são importantes, mas validar alterações na interface exige interagir com ela. Você permitirá que o Copilot use o site como uma pessoa usuária para automatizar a validação e aumentar a confiança de que as alterações funcionam como esperado.

## O que é Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real, acessem informações atualizadas e executem ações em seu nome.

Essas ferramentas e recursos são acessados por um servidor MCP, que funciona como uma ponte entre o agente de IA e as ferramentas e serviços externos. Cada servidor oferece um conjunto diferente de ferramentas e recursos.

- O **[GitHub MCP Server][github-mcp]** fornece acesso a APIs para gerenciar repositórios, issues e pull requests.
- O **[Playwright MCP Server][playwright-mcp-server]** oferece recursos de automação de navegador com Playwright.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP][mcp-registry] para facilitar a descoberta e as contribuições.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um, revise o código-fonte, verifique o publicador e considere as implicações de segurança.

## Adicione o servidor Playwright MCP

Se o Playwright MCP ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site.

> [!NOTE]
> Se o Playwright MCP já estiver configurado no Copilot CLI, ignore estas etapas e continue na próxima seção.

1. Retorne ao Codespace.
2. No Copilot CLI, abra a caixa de diálogo de adição de servidores MCP:

   ```plaintext
   /mcp add
   ```

3. Digite `playwright` como nome e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** com <kbd>Enter</kbd> e pressione <kbd>Tab</kbd>.
5. Cole no campo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar o servidor.
7. Pressione <kbd>Esc</kbd> para fechar a caixa de diálogo.

## Peça ao Copilot para explorar a funcionalidade com Playwright

Você já confirmou manualmente o comportamento. Agora peça ao servidor Playwright MCP disponível no Copilot para fazer o mesmo:

1. Envie este prompt:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Normalmente, não é necessário mencionar o servidor MCP: o Copilot tende a identificá-lo. Indicar a ferramenta pode ajudar a obter resultados mais consistentes.

2. Observe as etapas executadas no navegador.
3. Leia o relatório e confirme que tudo funciona como esperado.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, encerrará o servidor e apresentará um relatório.

## Resumo e próximas etapas

Você usou o servidor Playwright MCP para explorar a funcionalidade em um navegador real a partir do Copilot CLI. Em seguida, [crie um agente personalizado de QA][next-lesson] que combine a skill e as ferramentas do navegador.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
