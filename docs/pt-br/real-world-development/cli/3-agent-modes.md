---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use Plan para concordar com uma abordagem, Autopilot para criar a filtragem a partir de uma issue e Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando uma pequena funcionalidade ao projeto. Alterações maiores exigem um processo mais robusto. O GitHub Copilot CLI foi criado para funcionar com o fluxo existente da organização e ajudar a criar o que é necessário da maneira adequada. Nesta lição e nas próximas, você seguirá um processo comum de desenvolvimento com agentes: usará uma issue para criar uma funcionalidade, validará o código e o comportamento e, por fim, fará o merge.

> [!NOTE]
> Você continuará o fluxo de trabalho da funcionalidade na mesma conversa e branch. Normalmente, haveria branches ou PRs diferentes para cada tipo de arquivo, mas vamos simplificar para focar nos conceitos principais.

Nesta lição, você vai iniciar uma conversa a partir de uma issue do GitHub, definir requisitos no modo Plan, implementar a funcionalidade no modo Autopilot, revisar o código e validá-lo manualmente em um navegador encaminhado. Ao longo do fluxo, também atualizará as instruções do repositório, personalizará a skill `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá o PR da funcionalidade.

## Cenário

O catálogo da Tailspin Toys está crescendo e os visitantes precisam filtrar jogos por categoria e editora. A issue do backlog descreve a funcionalidade, mas detalhes como combinar categorias precisam ser definidos antes da programação. Use o modo Plan para resolver essas decisões e, em seguida, autorize uma implementação delimitada com Autopilot.

## Contexto

A introdução de agentes de programação de IA não muda os fundamentos do desenvolvimento. A maioria dos desenvolvedores segue um fluxo semelhante:

1. Começar por uma issue registrada que descreva o trabalho.
2. Planejar o que precisa ser criado.
3. Desenvolver e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar um pull request (PR).
7. Depois da revisão e da integração contínua, fazer o merge.

> [!NOTE]
> Os detalhes variam de acordo com a equipe e a organização, mas a maioria dos fluxos segue uma variação dessas etapas.

Seguir esse processo ajuda a garantir que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de revisão do código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: você e o agente trabalham em conjunto; o agente sugere alterações e aguarda sua orientação.
- **Plan**: o agente cria um plano e não pode editar os arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e depois use Autopilot para implementá-lo.

## Comece pela issue

Antes do trabalho de filtragem, retorne ao Codespace e prepare o repositório e o terminal.

1. Retorne ao Codespace e reinicie-o se estiver parado.
2. Confirme que o PR de avaliações por estrelas foi mesclado.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todas as issues.
8. Use as setas para selecionar **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e retornar à guia **Session**.

Observe que o prompt começa com `#7` (ou um número semelhante). O caractere `#` adiciona uma issue ou um pull request do GitHub ao contexto.

## Planeje a filtragem

O planejamento permite definir a abordagem antes de delegar a implementação. Para tarefas complexas, vale a pena dedicar algum tempo a isso. Mude para o modo Plan e peça que o Copilot crie o plano.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para mudar para Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência à issue, envie:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot explora o projeto e define uma abordagem. Responda às perguntas sobre o comportamento da filtragem conforme suas preferências. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo, revise-o e solicite ajustes que não reflitam suas decisões.

## Aprove o Autopilot

Com o plano escrito e revisado, implemente-o:

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção equivalente na sua versão.
2. Confirme que o indicador abaixo do prompt mostra **Autopilot**.
3. Acompanhe o Copilot seguindo o plano, gerando código e executando testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente; revise o plano primeiro. Se o Copilot relatar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revise e verifique a implementação

Como qualquer código, o código gerado precisa ser revisado antes do merge.

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive e confirme que o indicador não mostra **Plan** nem **Autopilot**.
2. Digite `/diff` e inspecione a implementação da filtragem e os testes.
3. Compare o resultado com a issue e as decisões do planejamento.
4. Pressione <kbd>Esc</kbd> para sair da visualização do diff.
5. Revise as verificações do projeto e peça ao Copilot para corrigir falhas.

## Explore a nova funcionalidade

Inicie o aplicativo e abra o site pela porta encaminhada do Codespaces.

1. Peça ao Copilot para iniciar o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Experimente os filtros de categoria e editora, incluindo as combinações definidas no plano.
4. Confirme que a redefinição e os resultados vazios correspondem à issue e às suas decisões.
5. Retorne ao Codespace e peça ao Copilot para parar o servidor iniciado.

## Resumo e próximas etapas

Você usou diferentes modos de conversa para criar e revisar uma funcionalidade: começou por uma issue, definiu requisitos em Plan, implementou com Autopilot, revisou o código e validou o comportamento no navegador encaminhado.

Em seguida, vamos aprofundar como o código é gerado e garantir que siga as práticas documentadas usando [instruções personalizadas][next-lesson].

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
