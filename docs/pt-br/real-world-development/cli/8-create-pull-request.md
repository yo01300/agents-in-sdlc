---
title: "Lição 8 - Crie e faça merge do PR da funcionalidade"
description: "Revise a filtragem, as instruções, a skill, o perfil de QA e os testes; depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções e da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma branch. Agora você os revisará em conjunto e abrirá um pull request. Você fez o merge do PR de avaliações por estrelas manualmente; desta vez, usará o **Agent Merge** para gerenciar o processo.

> [!NOTE]
> Normalmente, separaríamos a funcionalidade, as instruções, a skill e o agente de QA em alguns PRs. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma conversa e branch.

Nesta lição, você conhecerá o Agent Merge, inspecionará as alterações e evidências, criará o PR da filtragem e só habilitará o Agent Merge depois de revisar o trabalho.

## Cenário

Você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização do merge sob o controle do desenvolvedor.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho necessário para integrar um pull request. Quando habilitado, o Copilot resolve impedimentos do PR — corrige falhas de integração contínua (CI), responde a comentários de revisão e faz rebase quando necessário — e então habilita o auto-merge do GitHub, se o repositório permitir.

Até aqui, você selecionou **Merge pull request** manualmente. Revise o trabalho e confirme que está pronto antes de habilitar o Agent Merge.

## Use o Agent Merge para gerenciar o PR

1. Retorne ao Codespace.
2. Abra a caixa de diálogo do agente com `/agent`.
3. Selecione **Default** e pressione <kbd>Enter</kbd>.
4. Crie um PR com `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará a integração contínua no PR e fará o merge quando tudo passar.
7. Confirme que aparece uma mensagem semelhante a “PR #14 was squash-merged successfully”.

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteção de branch, filas de merge, configurações do repositório ou permissões ausentes. Se houver um impedimento, leia o motivo e conclua manualmente o merge revisado quando o repositório permitir.

## Resumo e próximas etapas

Você automatizou várias etapas do desenvolvimento: geração, teste e validação de código e, agora, o processo do pull request. Em seguida, [explore outros comandos slash úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## Recursos

- [Gerenciar pull requests com Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
