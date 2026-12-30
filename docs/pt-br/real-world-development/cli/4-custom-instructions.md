---
title: "Lição 4 - Oriente o Copilot com instruções personalizadas"
description: "Explore as instruções do repositório, adicione um padrão de documentação e aplique-o ao código de filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser feita de uma maneira específica, disponibilize essa orientação ao Copilot. [Arquivos de instruções][instruction-files] descrevem não apenas *o que* você quer, mas também *como* o código deve ser estruturado. Agora que você criou a filtragem, explore as instruções usadas pelo Copilot, adicione um padrão de documentação e aplique-o ao código.

Nesta lição, você vai explorar instruções do repositório e arquivos de instruções com escopo de caminho, atualizar o arquivo de instruções para incluir padrões de código e observar o impacto das instruções no código.

## Cenário

A Tailspin Toys mantém orientações de desenvolvimento. Entre elas:

- Comentários devem explicar a intenção e decisões não óbvias, sem apenas repetir o código.
- Funções exportadas em `db/` e `src/lib/` devem documentar finalidade, parâmetros e valores retornados com TSDoc/JSDoc, incluindo um argumento `db` injetável quando houver.
- Componentes Astro reutilizáveis devem documentar seus contratos `Props`, e os comentários devem continuar atualizados quando o código relacionado mudar.
- As orientações existentes de formatação e lint devem ser preservadas.

Os arquivos de instruções ajudarão a garantir que o Copilot siga essas práticas.

## Arquivos de instruções

Instruções personalizadas fornecem contexto e preferências ao Copilot, como convenções de código, bibliotecas e comentários desejados. Você pode criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos de arquivos:

- `.github/copilot-instructions.md`, um arquivo único enviado ao Copilot em todas as solicitações do repositório. Use-o para informações relevantes à maioria das tarefas.
- `.github/instructions/*.instructions.md`, arquivos com orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Os formatos de instrução aceitos variam entre ambientes. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support].

## Explore as instruções do projeto

1. Retorne ao Codespace.
2. No editor do Codespaces, abra `.github/copilot-instructions.md`.
3. Observe a descrição do projeto e as orientações aplicáveis a todas as interações.
4. Explore a pasta `.github/instructions`, que contém instruções para Astro, a camada Drizzle, testes e outros tópicos.
5. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que define os arquivos aos quais as instruções se aplicam.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e exemplos do projeto.

## Atualize as instruções da equipe

Vamos adicionar uma regra para documentar o TypeScript recém-gerado.

1. Em `.github/copilot-instructions.md`, localize **Code formatting guidance**, por volta da linha 35.
2. Adicione como último item:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente.

## Aplique a orientação atualizada

O Copilot CLI carrega as instruções do repositório quando uma conversa começa. Depois de salvar as instruções, feche e retome a conversa de filtragem para carregá-las sem perder o contexto da funcionalidade.

1. Se a conversa ainda estiver aberta, digite `/exit`. As conversas são salvas automaticamente.
2. Na raiz do repositório, na branch `game-filters-cli`, retome a conversa salva:

   ```bash
   copilot --resume
   ```

3. Se necessário, selecione a conversa de filtragem e confirme que a branch `game-filters-cli` está ativa.
4. Peça ao Copilot para aplicar a orientação atualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

5. Digite `/diff` e revise os arquivos TypeScript alterados. Confirme que os comentários TSDoc recém-gerados descrevem o código corretamente.

## Resumo e próximas etapas

Você explorou como o Copilot carrega instruções do repositório e aplicou um novo padrão à funcionalidade. Em seguida, [personalize e execute a skill reutilizável `quality-checks`][next-lesson] para executar testes e lint de forma consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — coleção de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
