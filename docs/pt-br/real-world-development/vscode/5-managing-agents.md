---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como o trabalho acontece em tempo real na sua máquina, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição de arquivo. Você pode revisar diffs, aceitar ou rejeitar alterações e orientar a conversa sem sair do editor.

Nesta lição, você acompanhará o trabalho do agente de acessibilidade em tempo real, revisará e aceitará as edições propostas e pedirá que ele adicione um controle de modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho acontece, a equipe de design solicita também um modo claro para usuários que consideram o tema padrão escuro demais. Em vez de começar uma nova conversa, amplie a sessão existente.

## Acompanhe o progresso do Copilot

A vista Copilot Chat mostra as etapas do agente: arquivos explorados, comandos executados e edições propostas. Cada alteração aparece com um diff e controles **Keep** e **Undo**.

1. Retorne à vista Copilot Chat do Exercício 4.
2. Acompanhe as chamadas de ferramentas, leituras e edições de arquivos e os comandos de terminal solicitados.
3. Para cada edição, selecione **Keep** para aceitá-la ou **Undo** para revertê-la e pedir outra tentativa.
4. Abra **Files changed** na parte superior do chat para revisar todos os arquivos alterados.

> [!NOTE]
> Se uma chamada solicitar permissão, por exemplo para executar um comando de terminal, o agente pausará e mostrará **Allow**. Aprove apenas comandos que você considera seguros.

5. Aguarde a conclusão do modo de alto contraste e leia o resumo do agente.

## Oriente o agente para adicionar o modo claro

Como a sessão mantém o contexto do trabalho, o agente sabe quais componentes e estilos alterou e qual padrão de armazenamento local usou.

1. Envie este prompt complementar:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. Revise as novas edições à medida que forem propostas. Se o agente seguir uma direção indesejada, interrompa-o com **Stop** e envie uma orientação mais clara.

> [!TIP]
> Orientar uma sessão ativa é mais rápido do que recomeçar. Use prompts complementares para pedir ajustes, corrigir o rumo ou ampliar o escopo.

## Revise o conjunto de alterações

Antes de confirmar o trabalho:

1. Abra **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados, incluindo componentes Astro, estilos e testes.
3. Examine os diffs e confirme os atributos ARIA, a navegação pelo teclado, o HTML semântico e a persistência via armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximas etapas

Você monitorou e orientou uma sessão em andamento, revisou edições de arquivos, aceitou ou rejeitou alterações e usou prompts complementares para ampliar o trabalho sem perder contexto.

Na [próxima lição][next-lesson], publique o trabalho de acessibilidade como pull request e revise as alterações produzidas pelo agente local durante o laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
