---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios específicos do fluxo de desenvolvimento. Arquivos Markdown na pasta `.github/agents` do repositório fornecem instruções focadas, práticas recomendadas, padrões de código e conhecimento de domínio. As equipes podem registrar sua experiência em agentes reutilizáveis, como agentes de acessibilidade, segurança ou testes.

Os agentes podem ser definidos em `.github/agents` no projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] são descritos principalmente em arquivos Markdown. Um agente personalizado é o trabalhador; skills são ferramentas. O agente tem sua própria janela de contexto e pode coordenar skills e outros agentes. Neste laboratório, um agente de acessibilidade revisará e atualizará o site conforme as diretrizes e poderá usar skills de fluxo de PR ou testes.

> [!NOTE]
> Não há uma única forma correta de criar um agente. Teste e itere para encontrar o que funciona no seu ambiente e cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você explorará como agentes personalizados são definidos e como atribuir uma tarefa a um deles.

## Cenário

A Tailspin Toys quer que sua plataforma de financiamento coletivo seja acessível a todas as pessoas. Usuários relataram que o tema escuro é difícil de ler por causa do contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado. Como acessibilidade é importante, você usará um agente personalizado para implementar a funcionalidade.

## Revise o agente de acessibilidade

Um agente de acessibilidade já está criado. Retorne ao Codespace e examine `.github/agents/accessibility.md`.

1. Observe os campos `name` e `description` no frontmatter.
2. Revise as responsabilidades, práticas de acessibilidade, exemplos de HTML, CSS e JavaScript e os problemas comuns.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

## Crie e atribua uma issue

O painel de agentes do GitHub permite atribuir tarefas ao cloud agent, monitorar o trabalho e fornecer orientação adicional.

1. Acesse seu repositório.
2. Selecione **Issues**, **New issue** e **Blank issue**.
3. Use o título `Add high contrast mode to website` e a descrição:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. Crie a issue. No painel à direita, selecione **Assign to Copilot**.
5. Escolha **Accessibility agent** e selecione **Assign**.

![Captura de tela da atribuição do cloud agent, com o agente personalizado e Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

O Copilot começará a trabalhar em segundo plano.

## Resumo e próximas etapas

Você conheceu os agentes personalizados do GitHub Copilot e atribuiu uma tarefa a um agente. Agora, [monitore e oriente a sessão do agente][next-lesson] no painel de agentes.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados na organização][org-custom-agents]
- [Preparar o uso de agentes personalizados na empresa][enterprise-custom-agents]

---

| [← Lição anterior: GitHub Copilot cloud agent][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
