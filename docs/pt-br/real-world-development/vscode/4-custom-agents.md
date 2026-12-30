---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios do fluxo de desenvolvimento. Arquivos Markdown na pasta `.github/agents` fornecem instruções, práticas recomendadas, padrões de código e conhecimento de domínio. As equipes podem registrar sua experiência em agentes reutilizáveis, como agentes de acessibilidade, segurança ou testes.

Cada arquivo pode ficar em `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Ele deve incluir frontmatter YAML com `name` e `description`, seguido de um prompt Markdown que define o comportamento.

### Agentes personalizados e skills de agente

Um agente personalizado é o trabalhador; [skills de agente][agent-skills-concept] são ferramentas. Agentes têm sua própria janela de contexto e coordenam skills ou outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes e poderá usar skills de fluxo de PR ou de testes.

> [!NOTE]
> Não há uma única forma correta de criar um agente. Teste e itere para encontrar o que funciona em seu ambiente.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer que sua plataforma seja acessível a todos. Usuários relataram que o tema escuro é difícil de ler devido ao contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado. Você usará um agente personalizado para implementar a funcionalidade.

Neste exercício, você revisará um agente de acessibilidade existente e o usará no Copilot Chat para implementar o modo de alto contraste.

## Revise o agente de acessibilidade

O agente já está criado. Retorne ao Codespace e, no terminal, crie uma branch a partir de `main` para manter o PR separado:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Observe `name` e `description` no frontmatter.

> [!CAUTION]
> `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Revise as responsabilidades, práticas recomendadas de acessibilidade, exemplos de HTML, CSS e JavaScript e os problemas comuns.

## Use o agente personalizado no Copilot Chat

O menu de agentes na parte inferior da vista Copilot Chat do VS Code mostra os agentes personalizados definidos em `.github/agents`. Você pode selecionar um agente para aplicar suas instruções e ferramentas à sessão.

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. No menu de agentes da vista Chat, selecione **Agent**, se ainda não estiver selecionado.
2. Abra o menu de agentes na parte inferior da conversa.
3. Selecione **Accessibility agent**.
4. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. O Copilot explorará o código, proporá alterações e editará os arquivos. Cada edição aparecerá na conversa com o caminho e um diff.
6. A indicação **Files changed** será atualizada à medida que o agente alterar arquivos.

> [!NOTE]
> O processo pode levar alguns minutos. O Copilot alterará componentes Astro, CSS e testes relacionados. Você revisará e orientará o trabalho na próxima lição.

## Resumo e próximas etapas

Você conheceu agentes personalizados e usou um no modo de agente do Copilot Chat. Em seguida, [monitore e oriente o trabalho do agente][next-lesson], revise as alterações e adicione um controle de modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar a funcionalidade com Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
