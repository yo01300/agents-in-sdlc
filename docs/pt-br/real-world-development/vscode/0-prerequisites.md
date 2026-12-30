---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do VS Code, prepare tudo. Você criará uma cópia própria do repositório Tailspin Toys, iniciará um [Codespace][codespaces] e confirmará que o GitHub Copilot Chat está funcionando no editor.

## Configure o repositório do laboratório

Crie uma instância a partir do [repositório de modelo][template-repository]. Ela conterá os arquivos necessários para os exercícios.

1. Em uma nova janela do navegador, acesse o [modelo da Tailspin Toys][tailspin-template].
2. Na página do repositório, selecione **Use this template** e depois **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento do GitHub ou da Microsoft, siga as orientações dos mentores. Caso contrário, crie o repositório em uma organização na qual você tenha acesso ao GitHub Copilot.

    ![Configurações do repositório de modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho criado (**organization-or-user-name/repository-name**), pois você o usará durante o laboratório.

> [!NOTE]
> **O backlog está pronto**
>
> Ao criar o repositório com base no modelo, um backlog de issues do GitHub é criado automaticamente. Você usará essas issues no workshop; não precisa criar issues manualmente.

## Crie um Codespace

Você usará um Codespace para concluir os exercícios. O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento na nuvem que permite escrever, executar e depurar código no navegador, com suporte a várias linguagens, extensões e ferramentas.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Botão Code](../../../_images/ex0-code-button.png)

3. Selecione a guia **Codespaces** e o botão **+** para criar um Codespace.

    ![Criar um Codespace](../../../_images/ex0-create-codespace.png)

A criação leva alguns minutos, mas ainda é mais rápida do que instalar os serviços manualmente.

> [!CAUTION]
> Você voltará ao Codespace em um exercício futuro. Por enquanto, mantenha-o aberto em uma guia do navegador.

> [!NOTE]
> O workshop funciona em um Codespace ou em um [contêiner de desenvolvimento][dev-containers] local. Para executá-lo localmente, abra o repositório clonado no VS Code e selecione **Reopen in Container** quando solicitado.

## Use o GitHub Copilot Chat e o modo de agente

Para usar o modo de agente do Copilot Chat, instale a extensão GitHub Copilot Chat no IDE. Ela já deve estar disponível no Codespace.

> [!TIP]
> Se a extensão não estiver instalada, [instale-a pelo Marketplace do Visual Studio Code][copilot-chat-extension] ou abra **Extensions**, procure **GitHub Copilot Chat** e selecione **Install**.

Talvez seja necessário autenticar sua conta do GitHub:

1. Retorne ao Codespace.
2. Se o Copilot Chat não aparecer à direita, selecione o ícone **Copilot Chat** na parte superior do Codespace.
3. Envie uma mensagem, como “Hello world”, e pressione <kbd>Enter</kbd>.
4. Se solicitado, autentique-se na sua conta do GitHub.
5. Depois da autenticação, o painel do Copilot Chat aparecerá.

![Exemplo de solicitação de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumo

Parabéns, você criou uma cópia do repositório e começou a configurar o Codespace que usará para desenvolver.

## Próxima etapa

Vamos começar a usar o Copilot. Continue para [Exercício 1 - Instruções personalizadas][next-lesson] e ensine ao Copilot as convenções do projeto.

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Introdução ao Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
