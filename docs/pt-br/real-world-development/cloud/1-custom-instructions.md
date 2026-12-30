---
title: "Exercício 1 - Instruções personalizadas (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Copilot cloud agent →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa deve ser feita de uma maneira específica — ou se o Copilot precisa conhecer informações de contexto — torne-as acessíveis. [Arquivos de instruções][instruction-files] fornecem essa orientação para que o Copilot entenda não só *o que* fazer, mas *como* fazer.

Neste exercício, você explorará como contexto do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos com escopo de caminho. Você também adicionará um padrão global a `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos fluxos de VS Code e CLI, você não fará uma comparação de prompt antes/depois. O cloud agent trabalha de forma assíncrona em issues do GitHub, então é mais difícil demonstrar o efeito em tempo real. Você verá a influência das instruções ao revisar os PRs que ele criar.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem práticas de desenvolvimento definidas:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar modo escuro e ter aparência moderna.
- O código deve incluir documentação em comentários TSDoc.
- Cada arquivo deve começar com um bloco de comentários que descreva sua finalidade.

Os arquivos de instruções fornecem ao Copilot as informações necessárias para seguir essas práticas.

### Instruções personalizadas

Instruções personalizadas compartilham contexto e preferências, como convenções de código, bibliotecas e comentários. Você pode criar instruções para o repositório inteiro ou para tipos específicos de arquivos e tarefas.

Há dois tipos de arquivos:

- `.github/copilot-instructions.md`, um arquivo único enviado ao Copilot em todas as solicitações. Inclua contexto relevante para a maioria das tarefas, como a pilha de tecnologia, o projeto, as práticas recomendadas e orientações gerais.
- `.github/instructions/*.instructions.md`, arquivos para linguagens, tipos de arquivo ou tarefas específicas, como criar componentes de interface ou testes unitários.

> [!NOTE]
> No IDE, os arquivos de instruções orientam a geração de código no Copilot Chat, não as conclusões de código nem as sugestões de próxima edição. O Copilot Chat, o Copilot CLI e o cloud agent usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`. O Copilot também aceita outros padrões, como AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar instruções

- Mantenha `copilot-instructions.md` focado nas orientações do projeto, sua estrutura e padrões globais.
- Use `*.instructions.md` para instruções específicas de tipos de arquivo ou tarefas.
- Escreva em linguagem natural e clara e inclua exemplos do que fazer e evitar.

Não há uma única forma correta de criar instruções. Experimente para descobrir o que funciona para seu projeto.

> [!TIP]
> Projetos com GitHub Copilot devem ter um conjunto sólido de instruções. Este projeto inclui orientações para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode ajudar a gerar instruções. Para modelos, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções do projeto

Abra no editor ou na interface Web do GitHub o arquivo `copilot-instructions.md` e os arquivos `*.instructions.md`.

1. Abra `.github/copilot-instructions.md` e observe a descrição e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação de GitHub Actions.
2. Explore `.github/instructions` e encontre instruções para Astro, a camada Drizzle, testes e outros tópicos.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe `applyTo`, que define um glob relativo à raiz do repositório. Por exemplo, ele pode corresponder a `**/*.test.ts`.
4. Observe as instruções específicas para testes unitários.
5. Abra `.github/instructions/drizzle.instructions.md` e veja os links para instruções e exemplos relacionados. Os caminhos são relativos ao próprio arquivo de instruções.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` descreve os padrões atuais, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará comentários TSDoc e cabeçalhos nos arquivos.

## Adicione um padrão ao repositório

Adicione uma regra global para comentários TSDoc e cabeçalhos de arquivo, que o cloud agent usará nas issues dos próximos exercícios.

1. No terminal do Codespace, crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md` e localize a seção **Code formatting requirements**, próxima da linha 27.
3. Logo abaixo dos padrões existentes, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> Instruções globais do repositório são o lugar certo para padrões aplicáveis ao projeto inteiro. Use `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Confirme, envie e faça merge da atualização

O cloud agent lê as instruções da branch de destino da issue. Como as issues serão atribuídas a partir de `main`, as novas instruções precisam chegar a `main`.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. No github.com, abra um pull request de `custom-instructions-cloud` para `main` e faça o merge.

> [!TIP]
> Para este workshop, você também pode trabalhar diretamente em `main` e ignorar a criação da branch.

## Resumo e próximas etapas

Você explorou como o Copilot obtém contexto dos arquivos de instruções e adicionou um padrão ao repositório. Você verá esse padrão nos pull requests criados pelo cloud agent. Em seguida, [atribua sua primeira issue ao Copilot cloud agent][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de instruções e recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
