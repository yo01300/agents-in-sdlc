---
title: "Lição 7 - Crie e use um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a filtragem no navegador. Agora reunirá esses recursos em um agente personalizado com um processo claro de QA.

Nesta lição, você vai explorar como um agente personalizado usa instruções, skills e ferramentas MCP; criar e inspecionar um perfil reutilizável de garantia de qualidade; e selecionar o agente de QA para revisar a issue de filtragem.

## Cenário

A Tailspin Toys quer revisar requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir um pull request (PR). Um agente personalizado pode coordenar esse processo e gerar um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve a finalidade, as instruções e as ferramentas disponíveis. Neste workshop, você definirá a função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

Cada personalização tem uma função: as instruções do repositório descrevem os padrões da equipe; a skill `quality-checks` reúne verificações repetíveis; o Playwright MCP fornece ferramentas de navegador; e o perfil de QA orienta o Copilot a avaliar requisitos e relatar descobertas.

## Crie o perfil de QA

Antes de abrir o PR da funcionalidade, peça ao Copilot para criar um perfil reutilizável com verificações e limites definidos.

1. Retorne ao Codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Peça ao agente padrão para criar o agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecione o perfil

Revise o perfil antes de usar o novo agente para confirmar que o fluxo e os limites estão corretos.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. `description` é obrigatório; `name` é opcional, mas fornece um nome claro.
3. Confirme que o QA começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa Playwright MCP.
4. Confirme que o agente apresenta evidências, pede autorização antes de alterar código de implementação e não confirma alterações nem abre PRs.
5. Se o perfil não incluir alguma responsabilidade ou limite, peça ao agente padrão para revisá-lo.

## Execute o QA na issue

O Copilot CLI carrega os agentes do projeto no início de uma conversa. Retome a conversa de filtragem e selecione QA para manter o contexto da issue e do plano.

1. Ative o agente:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como o agente acabou de ser criado, talvez ele não apareça na lista. O comando acima o ativa mesmo assim.

2. Peça ao agente de QA para revisar a funcionalidade:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Leia o relatório quando o agente terminar.

## Resumo e próximas etapas

Você adicionou uma função especializada reutilizável e revisou seu trabalho. Agora a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação estão prontos para revisão. Em seguida, [reúna-os em um PR de funcionalidade e use o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
