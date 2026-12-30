---
title: "Exercício 5: Iterando no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revise o trabalho

Durante este laboratório, você usou o GitHub Copilot para documentar o código, criar uma seção de jogos relacionados e implementar recursos de acessibilidade, incluindo modos de alto contraste e claro. Agora revise as alterações e, se necessário, dê feedback ao Copilot.

### Cenário

Os fundamentos de desenvolvimento de software e DevOps não mudam com a IA generativa. Sempre revise o código gerado e siga o processo normal de DevOps. Antes de habilitar a revisão da equipe, examinaremos as sugestões do Copilot para a documentação, os jogos relacionados e a acessibilidade.

## Segurança e GitHub Copilot cloud agent

Como o cloud agent trabalha de forma assíncrona e sem supervisão, há restrições para manter o ambiente seguro:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação somente à branch usada para o código.
- O agente trabalha no GitHub Actions em um ambiente separado e temporário.
- Workflows do GitHub Actions precisam de aprovação humana antes de serem executados.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revise a documentação gerada

Comece pelo primeiro pull request (PR), que adiciona documentação ao código.

> [!NOTE]
> O PR pode mostrar um aviso de que o Copilot está bloqueado por um firewall. Isso é esperado: por padrão, o acesso a recursos externos e servidores MCP é limitado. Se necessário, você pode [personalizar ou desabilitar o firewall do cloud agent][agent-firewall].

1. Acesse o repositório no github.com e selecione **Pull Requests**.
2. Abra o PR com um título semelhante a **Add missing documentation**. Se ainda estiver em andamento, haverá a indicação **[WIP]**; aguarde a conclusão.
3. Selecione **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

4. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de arquivos, definidos pelas instruções personalizadas.
5. Retorne à guia **Conversation**. Se algum workflow aguardar aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

6. Aguarde as verificações do projeto para o aplicativo Astro serem concluídas.

## Solicite alterações ao GitHub Copilot

Você pode mencionar o Copilot em comentários do PR ou comentários em linha do código. Ele usará esses comentários para iniciar outra sessão e atender às solicitações. Exemplos de mudanças:

- adicionar cabeçalhos que descrevam os arquivos de código;
- incluir comentários TSDoc em arquivos TypeScript e Astro;
- criar um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário mencionando **@copilot** e solicitando uma alteração.
2. Selecione **View Session** para acompanhar a nova sessão.
3. Selecione **Back to pull request** para retornar ao PR.
4. Quando o Copilot concluir, revise o novo commit na guia **Files changed**.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e faça o merge.

![Marcar PR como pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revise a funcionalidade de jogos relacionados

1. No github.com, abra o PR com título semelhante a **Show related games on the game details page**.
2. Selecione **Files changed** e revise o código.
3. Na guia **Conversation**, aprove os workflows quando necessário e aguarde as verificações.
4. **Opcional:** teste manualmente a funcionalidade no Codespace. Substitua `<branch-name>` pela branch criada pelo Copilot:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Você pode pedir ao cloud agent que ajuste a quantidade de jogos relacionados ou adicione cabeçalhos e comentários TSDoc. Faça isso comentando na guia **Conversation**.

## Revise os recursos de acessibilidade

Por fim, examine o PR do agente personalizado de acessibilidade, que deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro pedido no Exercício 4.

1. No github.com, abra o PR com título semelhante a **Add high contrast mode to website**.
2. Se ainda estiver em andamento, aguarde. Depois, revise os arquivos alterados.
3. Confira os controles para alternar os modos, o uso do armazenamento local, os estilos e atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado.
4. Na guia **Conversation**, aprove os workflows quando necessário e aguarde as verificações.
5. **Opcional:** obtenha a branch no Codespace e teste se os modos funcionam e persistem após recarregar a página:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Se encontrar problemas de acessibilidade, mencione **@copilot** em um comentário e solicite atualizações.

## Exercício opcional — continue delegando

O cloud agent funciona bem quando recebe tarefas reais do backlog. Crie issues e atribua-as ao Copilot, por exemplo:

- criar um formulário de interesse de apoiadores na página de detalhes;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o conjunto do cloud agent: inspecionou as instruções personalizadas, atribuiu issues ao agente e acompanhou a configuração e execução assíncronas, criou e usou um agente de acessibilidade, orientou uma sessão em andamento e revisou e iterou nos pull requests.

## Revisão e próximas etapas

Você concluiu o conjunto do cloud agent. Para continuar, explore:

- 🖥️ **[Conjunto do VS Code](../../vscode/)** — modo de agente do Copilot Chat e integração MCP no IDE.
- 💻 **[Conjunto de CLI](../../cli/)** — duas alterações revisadas no terminal, com Plan, Autopilot, skills, agente de QA, Playwright MCP, Agent Merge e a delegação opcional `/delegate`.

No próprio repositório, atribua uma issue de refatoração ou cobertura de testes, crie um agente personalizado para outro domínio ou configure `copilot-setup-steps.yml` para outra pilha.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para configurar o cloud agent][cloud-agent-best-practices]
- [Configurar o firewall do cloud agent][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
