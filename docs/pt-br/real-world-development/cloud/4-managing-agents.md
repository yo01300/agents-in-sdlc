---
title: "Exercício 4 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você atribuiu três tarefas ao Copilot cloud agent para aprimorar a experiência do usuário e adicionar funcionalidades. Embora o agente trabalhe de forma assíncrona e autônoma, é importante acompanhar essas tarefas.

Há várias ferramentas para gerenciar tarefas atribuídas ao cloud agent, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse painel, você vê as tarefas com pull requests abertos, explora as operações executadas e orienta sessões em andamento.

Nesta lição, você explorará a página de agentes e orientará uma sessão ativa para solicitar uma funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o agente já está trabalhando nos estilos do site e nos controles de alternância, você pedirá que inclua os dois modos.

## Revise as tarefas do Copilot cloud agent

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Examine as tarefas nas áreas principal e lateral. Você deve encontrar as tarefas de documentação, APIs para modificar jogos e modo de alto contraste.
3. Selecione uma tarefa em andamento e revise as operações feitas, como obter o código, preparar o ambiente, configurar servidores MCP e executar etapas da tarefa.
4. Examine o painel de pull request à direita, que mostra o PR e os arquivos alterados.

> [!NOTE]
> As etapas listadas variam conforme o estado do trabalho e a abordagem do Copilot.

## Oriente o cloud agent

Peça que o Copilot inclua um modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão do modo de alto contraste. O título depende do nome escolhido pelo Copilot e do estado do trabalho.

   ![Sessão de acessibilidade no painel de agentes](../../../_images/ex6-accessibility-session.png)

2. Aguarde até que a configuração esteja concluída e o agente tenha iniciado o trabalho.
3. Na caixa de diálogo **Steer active session while Copilot is working**, envie:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarefa do cloud agent com a caixa de diálogo de orientação destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece a solicitação e a incorpora ao trabalho.

## Deixe o Copilot trabalhar

O Copilot incorporará a solicitação à tarefa depois de concluir a etapa em andamento. Isso pode levar alguns minutos; aproveite para refletir sobre o que aprendeu.

## Resumo e próximas etapas

Você explorou a página de agentes, o painel central para monitorar e orientar tarefas do cloud agent. É possível acompanhar tarefas ativas e concluídas, revisar o trabalho e redirecionar sessões em andamento. Em seguida, [itere sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
