---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] oferecem orientações para a geração de código e informam ao Copilot como executar tarefas, além de dizer o que fazer.

Neste exercício, você explorará como contexto do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos com escopo de caminho. Você também gerará um helper de editoras com as instruções atuais, adicionará um padrão ao `.github/copilot-instructions.md`, repetirá o prompt e observará a diferença e, por fim, confirmará as alterações em `main`.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões: o Copilot é não determinístico. O objetivo é observar a tendência após atualizar as instruções, não obter resultados idênticos.

## Arquivos de instruções

### Cenário

A Tailspin Toys segue estas práticas:

- A camada de dados precisa de testes unitários.
- A interface deve usar modo escuro e ter aparência moderna.
- O código deve incluir documentação TSDoc.
- Cada arquivo deve começar com comentários que expliquem sua finalidade.

### Instruções personalizadas

Instruções personalizadas fornecem contexto e preferências ao Copilot, como convenções de código, bibliotecas e comentários desejados. Você pode criar instruções para o repositório inteiro ou para tipos específicos de arquivos e tarefas.

- `.github/copilot-instructions.md` é enviado ao Copilot em todas as solicitações do repositório e deve conter contexto global do projeto.
- `.github/instructions/*.instructions.md` contém orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> No IDE, os arquivos de instruções orientam a geração de código no Copilot Chat, não as conclusões de código ou sugestões de próxima edição. O Copilot Chat, CLI e cloud agent usam instruções globais e arquivos `*.instructions.md` com frontmatter `applyTo`. Outros formatos compatíveis incluem AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar instruções

- Mantenha `copilot-instructions.md` focado nas informações globais do projeto.
- Use `*.instructions.md` para tipos de arquivo e tarefas específicas.
- Escreva instruções claras em linguagem natural e mostre exemplos do que fazer e evitar.

> [!TIP]
> Explore as instruções de [interface][ui-instructions] e [Astro][astro-instructions] deste projeto. O Copilot também pode ajudar a gerar instruções. Para modelos, visite [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizados

Abra os arquivos de instruções no editor ou na interface Web do GitHub:

1. Abra `.github/copilot-instructions.md` e observe a descrição e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação de GitHub Actions.
2. Explore `.github/instructions` e encontre instruções para Astro, a camada Drizzle, testes e outros tópicos.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe `applyTo`, que define um glob relativo à raiz do repositório, por exemplo, `**/*.test.ts`.
4. Observe as instruções específicas para testes unitários.
5. Abra `.github/instructions/drizzle.instructions.md` e examine os links para instruções e exemplos. Esses caminhos são relativos ao próprio arquivo.

> [!NOTE]
> **Code formatting requirements** documenta os padrões atuais, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará comentários TSDoc e cabeçalhos.

## Crie uma branch

1. Retorne ao Codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

Primeiro, envie um prompt com as instruções atuais. Depois, atualize as instruções e reenvie o mesmo prompt para comparar.

1. Feche as guias do editor de exercícios anteriores.
2. Abra `src/lib/publishers.ts` para indicar onde o helper deve ficar.
3. No menu de agentes da vista Chat, selecione **Agent**.
4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e poderá alterar o helper e os testes.
6. Observe que a função tipada aceita o cliente `db` como primeiro argumento e retorna uma matriz tipada de editoras, conforme as convenções da camada de dados em `.github/instructions/drizzle.instructions.md`.
7. Observe se faltam comentários TSDoc e um comentário no início do arquivo.

> [!CAUTION]
> O Copilot pode adicionar comentários mesmo sem a instrução explícita. O objetivo é observar a melhoria de consistência após a atualização.

## Adicione um padrão ao repositório

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**, próxima da linha 27.
3. Logo abaixo dos padrões existentes, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> O arquivo `.github/copilot-instructions.md` é o lugar certo para padrões globais. Use `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Repita o prompt e observe a diferença

1. No Copilot Chat, selecione **New Chat**.
2. Volte para `src/lib/publishers.ts`.
3. Envie o mesmo prompt anterior.
4. Observe que o arquivo proposto começa com um comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. A função também deve incluir um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um padrão do projeto que servirá de base para o exercício seguinte.

## Confirme as instruções e envie a branch

1. Abra um terminal e verifique as alterações:

   ```bash
   git status
   ```

2. Adicione e confirme a atualização das instruções e todos os arquivos que o Copilot alterou:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Crie e faça merge de um pull request

Peça ao Copilot para localizar a issue, criar um PR que a encerre e mesclar o PR.

1. Abra um novo chat e selecione **Agent**.
2. Envie:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. Revise os comandos e selecione **Allow** quando apropriado.
4. Quando o PR for criado, peça ao Copilot:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

5. Revise as ações do GitHub e os comandos de shell e selecione **Allow** quando apropriado.

## Resumo e próximas etapas

Você observou o código gerado com as instruções atuais, adicionou um padrão ao `.github/copilot-instructions.md`, repetiu o prompt e confirmou as instruções e o helper em `main`. Em seguida, use essas orientações no [modo de agente][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [Cinco dicas para instruções melhores][copilot-instructions-five-tips]
- [Instruções pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
