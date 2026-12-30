---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接通过模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款面向智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道开箱即用。它适用于由你指挥多个智能体并行工作的流程，每个智能体都在独立工作区中运行；你无需亲自完成所有工作，也可以自动化重复任务。Node.js 已安装、项目副本也已准备就绪，接下来安装 app 并连接存储库。

本课将学习如何：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到 app。
- 熟悉工作区，包括模板自动创建的待办事项。
- 尝试快速聊天，了解 app 本身。

## 场景

团队正使用 AI 智能体处理不断增加的待办事项。Copilot app 提供了一个统一位置，用于指派工作、运行智能体、审查更改和合并拉取请求。本课将完成安装和连接，并让你熟悉如何围绕项目开始对话。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略启用。

## 安装并配置 GitHub Copilot app

要使用 GitHub Copilot app，第一步当然是安装。Windows、macOS 和 Linux 都提供相应版本。下面将安装 app、完成身份验证并将 Tailspin Toys 存储库添加到 app。

1. 在浏览器中打开 [GitHub Copilot app 登录页][download-app]。
2. 下载适用于你平台的 app，并按照登录页上的说明进行安装。
3. 安装完成后打开 app。
4. 选择 **Sign in to GitHub**，并按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用带数据驻留的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云帐户完成引导设置。然后打开 **Settings**，选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照[企业服务器登录指南][ghes-sign-in]中的说明，在浏览器中授权 app。

5. 如果引导设置中提供存储库选择，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，并在完成引导设置后再添加项目。
6. 按提示选择主题，然后完成引导设置。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已经列出，就不需要再次添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧边栏中。此处采用的布局会将 `tailspin-toys` 等存储库文件夹分组在 **Sessions** 下，每个存储库下方再列出各个会话。

## 熟悉工作区

项目连接后，先熟悉一下界面。app 的侧边栏包含以下几个区域：

- **New**：从这里开始与 Copilot 的新聊天会话。
- **Pull requests**：通过 app 的 GitHub 原生集成显示拉取请求。你可以浏览和筛选 PR、检查 CI 状态并审查 PR，全程无需离开 app。
- **Issues**：同样通过 app 集成显示议题。你可以浏览和筛选议题，并从议题启动会话。
- **Automations**：保存的智能体任务，可按计划或按需运行。它们适合管理待办列表、定期项目维护或其他希望委派的重复性工作。总结课程会将其作为后续学习资源，不是本研讨会的另一项练习。
- **Customize**：向 Copilot app 添加 MCP 服务器、插件、技能和其他组件。之后会在这里配置 Playwright MCP。
- **Chats**：用于提问和头脑风暴的轻量对话，不需要独立分支或工作区。开始第一个聊天后，此区域才会显示。如果未显示，请选择 **Sessions** 旁的 **+** 开始第一次聊天。
- **Sessions**：按存储库文件夹对智能体会话分组。选择 `tailspin-toys` 等存储库名称可打开存储库视图；选择存储库下的会话可返回相应对话。每个会话都在隔离工作区中运行，因此可以同时运行多个会话而不会互相影响。添加星级评分时会创建第一个会话。

完成研讨会时，你会逐步了解这些工作区区域。

> [!TIP]
> 不确定如何操作时，可以直接询问 Copilot！如果不清楚某项功能的用法或是否支持某项操作，让 Copilot 为你提供指导。

### 查找模板自动创建的待办事项

几乎每个项目都有待办事项，Tailspin Toys 也不例外。现在查看从模板创建项目时自动生成的待办事项。

1. 在侧边栏的 **Sessions** 下，选择 Tailspin Toys 存储库文件夹，而不是其下方的单个会话。然后在存储库顶部导航中选择 **Issues**。
2. 根据标题查找以下议题，不要假设它们的编号固定：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个议题阅读详情。每个议题也都可以作为启动智能体会话的入口。完成快速的第一项更改后，将从筛选议题启动会话。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示已添加到 Copilot app 的存储库中的项目。若要查看其他存储库中的工作项，请将这些存储库添加到 app。

## 尝试快速聊天

熟悉 app 的一个好方法是直接询问 app 本身的问题。**快速聊天**正适合此用途。快速聊天可以提问或头脑风暴，不会创建分支或工作树，因此适合临时快速提问，不需要创建会话。

1. 在侧边栏中选择 **Chats** 旁的 **+**，开始新聊天。如果尚未显示 **Chats**，先选择 **Sessions** 旁的 **+** 开始第一次聊天；之后 **Chats** 会显示出来。
2. 询问 app 自身的会话工作方式：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 阅读对话视图中的回复。你会了解到，每个会话都运行在独立的 Git 工作树中，因此可以并行运行多个智能体而不互相影响。随时可以继续对话或开始新聊天。

## 总结和后续步骤

恭喜你！你已安装 GitHub Copilot app、连接项目并熟悉工作区。你学习了如何：

- 安装 app 并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区，并在 **Issues** 中查找模板创建的待办事项。
- 使用快速聊天提出临时问题。

接下来，你将[启动第一个智能体会话][next-lesson]，并在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
