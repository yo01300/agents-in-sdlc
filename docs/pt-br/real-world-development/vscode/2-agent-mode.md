---
title: "Exercício 2 - Adicione funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até atualizações simples de um aplicativo podem exigir alterações em vários arquivos e execução de testes. O modo de agente do Copilot foi criado para atuar com mais autonomia no IDE: explora a estrutura do projeto, faz atualizações, executa testes e corrige problemas encontrados. Vamos usá-lo para adicionar funcionalidades ao site.

> [!NOTE]
> Embora os nomes sejam parecidos, o modo de agente e o cloud agent oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback. O cloud agent trabalha de forma assíncrona no GitHub, usando issues e pull requests.

Neste exercício, você verá como o Copilot explora o projeto, identifica arquivos e faz alterações coordenadas na interface e na camada de dados. Você também revisará o código e os testes antes do merge.

## Cenário

À medida que a lista de jogos cresce, os usuários precisam filtrar por categoria e editora. Você criou um helper de editoras no exercício anterior e agora concluirá o trabalho restante na camada de dados, na interface e nos testes.

## Execute o site Tailspin Toys

Antes das alterações, explore o site. Ele é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. O aplicativo Astro gera HTML estático; as páginas consultam um banco SQLite local usando Drizzle ORM. Helpers reutilizáveis ficam em `src/lib/`, e a interatividade usa scripts Astro pequenos com APIs DOM.

1. Retorne ao Codespace e confirme que está em `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

5. Quando o servidor Astro estiver pronto, abra o endereço `http://localhost:4321` no navegador. No Codespace, a URL local será encaminhada para uma URL privada `https://<your-codespace-name>-4321.app.github.dev/`.

> [!NOTE]
> Se aparecer uma caixa de diálogo oferecendo abrir `http://localhost:4321`, feche-a selecionando **x**.

Na página inicial, veja a lista de jogos, seus títulos, imagens e descrições. Selecione um jogo para abrir a página de detalhes, que inclui editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> No Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. No menu de agentes da vista Chat, selecione **Agent**.
2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> A inclusão de Claude Sonnet 4.5 documenta o modelo usado ao criar este workshop, não uma preferência dos autores. Como os LLMs são probabilísticos, os resultados podem variar.

3. Peça ao Copilot para mostrar o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para permitir que o comando liste as issues e revise o resultado.

## Revise os arquivos de instruções

Antes de gerar código, leia `.github/instructions/ui.instructions.md`, que explica como implementar funcionalidades no site. Observe a arquitetura, a capacidade de teste, a acessibilidade e os links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem referenciar outros arquivos e exemplos. Os caminhos são relativos ao arquivo de instruções.

## Implemente a filtragem

A filtragem exige alterações na lógica de dados em `src/lib/`, nos testes e na interface da lista de jogos. O modo de agente pode executar essas tarefas.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.
3. Confirme que **Agent** e **Claude Sonnet 4.5** estão selecionados.
4. Envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Acompanhe a exploração do projeto, as alterações e a execução dos testes.
6. Se solicitado, selecione **Continue** para executar os testes. O Copilot pode iterar entre código e testes e talvez encontrar falhas durante o processo.
7. Revise o código e os resultados das verificações.
8. No navegador, explore a nova funcionalidade. Quando confirmar que funciona, selecione **Keep** no Copilot Chat.

> [!CAUTION]
> Revise sempre o código gerado pelo Copilot ou por qualquer ferramenta de IA.

## Resumo e próximas etapas

Você usou o modo de agente para explorar o projeto, identificar arquivos e implementar alterações coordenadas na interface e na camada de dados. Revise os testes e o código antes do merge. Em seguida, [teste a funcionalidade com Playwright MCP][next-lesson] e abra um pull request.

### Exploração bônus — implemente paginação

Como a lista de jogos pode crescer, experimente pedir ao Copilot que adicione paginação. Siga as instruções existentes, decida se o usuário escolherá o tamanho da página, forneça contexto claro e itere sobre o resultado.

## Recursos

- [Copilot: modos ask, edit e agent][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
