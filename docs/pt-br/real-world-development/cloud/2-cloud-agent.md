---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Quase todas as organizações enfrentam dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou funcionalidades no backlog sem tempo para serem implementadas. O cloud agent do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir, ele cria um pull request de rascunho para revisão humana, permitindo delegar tarefas repetitivas e focar em questões maiores.

Neste exercício, você explorará a personalização do ambiente de geração de código, operações seguras, issues com escopo claro e atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver dívidas técnicas. O código inicial não tem documentação; como primeiro passo, a equipe quer comentários TSDoc em todas as funções exportadas. A equipe de design também quer mostrar jogos relacionados — outros títulos da mesma categoria — nas páginas de detalhes, para experimentar a experiência do usuário e fazer testes de aceitação. Esse trabalho está bloqueado, mas tem prioridade inferior a outras issues.

Essas tarefas podem ser adiadas. O cloud agent trabalha nelas de forma assíncrona enquanto você cuida de outras atividades e, depois, revisa os resultados.

## Conheça o GitHub Copilot cloud agent

O [GitHub Copilot cloud agent][copilot-agents] executa tarefas em segundo plano de forma semelhante a um desenvolvedor. Você pode, por exemplo, [atribuir uma issue do GitHub ao Copilot][assign-issue]. O Copilot cria um pull request de rascunho, prepara um ambiente e começa a trabalhar. Você pode acompanhar a sessão durante ou depois da execução; quando a solução estiver pronta para revisão, o agente marcará você no PR.

## A importância de instruções bem delimitadas

Não há mágica: é preciso pensar no escopo das tarefas. Até operações aparentemente simples podem ter complexidade. [Defina o escopo do trabalho para o cloud agent][cloud-agent-best-practices] com cuidado e trate-o como um parceiro de programação: trabalhe em etapas, aprenda, experimente e adapte o processo.

## Instruções personalizadas neste repositório

Antes de atribuir trabalho, leia os arquivos de instruções incluídos no repositório. Abra no GitHub ou no Codespace:

- `.github/copilot-instructions.md`: revise **Code standards**, especialmente as convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que aplica as instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, observe nos PRs os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de arquivo definidos por essas instruções.

## Configure o ambiente de desenvolvimento do cloud agent

O cloud agent usa [GitHub Actions][github-actions] para configurar o ambiente de trabalho. Você pode personalizá-lo com um workflow de configuração em `.github/workflows/copilot-setup-steps.yml`, executado antes do trabalho para instalar ferramentas e dependências. O laboratório já o configurou para Node.js, dependências do projeto, navegadores para testes de ponta a ponta e o banco de dados SQLite migrado e preenchido.

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

O arquivo se parece com outros workflows do GitHub. Ele contém um job chamado `copilot-setup-steps`, executado antes do Copilot começar a trabalhar, e um gatilho `workflow_dispatch`, que permite testá-lo manualmente na guia **Actions**.

## Adicione documentação

A documentação costuma ficar desatualizada ou inexistente, o que dificulta a manutenção do código e a integração de novos desenvolvedores. A criação de documentação é uma boa tarefa para delegar ao cloud agent.

1. Acesse seu repositório no github.com em uma nova guia.
2. Selecione **Issues**, **New issue** e **Blank issue**.
3. Use o título `Code lacks documentation` e esta descrição:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. Crie a issue e selecione **Assign to Copilot** no painel à direita.
5. Selecione **Assign** e abra a guia **Pull Requests**.
6. Abra o PR recém-criado, com título semelhante a `[WIP]: Code lacks documentation`. Aguarde se ele ainda não aparecer.
7. Aguarde a lista de tarefas do Copilot; examine-a, percorra a linha do tempo do PR e selecione **View session**.
8. Acompanhe a sessão enquanto o Copilot explora o código, planeja e implementa as alterações.

> [!NOTE]
> A lista de tarefas pode levar alguns minutos para aparecer. O Copilot está preparando o ambiente, executando o workflow de configuração e analisando o projeto.

Enquanto o agente trabalha, você pode atribuir outra tarefa.

## Adicione uma seção de jogos relacionados

1. No repositório do GitHub, crie uma issue em branco com o título `Show related games on the game details page`.
2. Use esta descrição:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Crie a issue, selecione **Assign to Copilot** e depois **Assign**.

O emoji 👀 no primeiro comentário indica que o Copilot está trabalhando. Ele executará a tarefa em segundo plano; você não precisa acompanhá-la continuamente. Agora você pode criar e usar agentes personalizados.

## Resumo e próximas etapas

Você explorou o [GitHub Copilot cloud agent][copilot-agents], configurou o ambiente, definiu o escopo das tarefas e atribuiu issues para execução assíncrona. Com o agente trabalhando, agora você pode [criar e usar agentes personalizados][next-lesson]. O cloud agent também pode usar [servidores MCP][cloud-agent-mcp] e instruções personalizadas.

## Recursos

- [Sobre o Copilot cloud agent][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para configurar o ambiente do cloud agent][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
