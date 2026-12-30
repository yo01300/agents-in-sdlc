---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使对应用进行最简单的更新，通常也需要修改多个文件并执行一些操作，例如运行测试。开发人员的工作流程往往包括查找所有相关文件、修改代码、运行测试、调试、发现遗漏的文件并继续修改……工作清单可能很长。

Copilot 智能体模式正是为此而设计的。

Copilot 智能体模式可以更自主地在 IDE 中工作。它会像开发人员一样探索现有项目结构、执行必要更新、运行测试等任务，并自动修复发现的问题。接下来看看如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和云智能体名称相似，但用于不同的体验。智能体模式在 IDE 中执行任务，支持快速反馈和交互。云智能体则像团队成员一样异步工作，通过议题和拉取请求与你协作。

本练习将学习如何：

- 让 Copilot 智能体模式探索项目、识别相关文件并协调多文件更改。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 在将更改合并到代码库之前，审查智能体模式生成的代码和测试。

## 场景

随着游戏列表不断扩大，你希望允许用户按类别和发行商筛选。上一练习已添加发行商 helper，现在将使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

在修改代码前，先查看 Tailspin Toys 网站，了解它目前的功能。

这个网站是带有开发者主题的桌游众筹平台。它允许用户浏览游戏列表和详情。网站是一个单独的 Astro 应用，页面在构建时渲染为静态 HTML。页面通过 frontmatter 使用 Drizzle ORM 直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能由范围较小的 Astro `<script>` 和标准 DOM API 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。可以通过以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。上一课结束后，你应该在 `main` 分支上。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) 或 <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux)，打开新终端。
3. 创建并切换到筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，会显示类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd> (Mac) 或 <kbd>Ctrl</kbd> (Windows/Linux)，然后在终端中选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择终端里的 localhost 链接时，会自动将其转发到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 网站的专用隧道。

### 浏览网站

网站运行后，可以查看其功能：

- **主页**：显示桌游列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后会打开详情页，显示标题、说明、发行商和类别等信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。不同练习所需的模式和模型可能不同；需要时会在相应步骤中说明。

网站的初始实现已经可以正常使用，但还需要添加更多功能。先查看待办事项。使用模板创建项目时，系统会自动添加一组议题；让 GitHub Copilot 列出这些议题。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。该智能体可以自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某个模型。编写研讨会时使用的是 Claude Sonnet 4.5，因此本指南选择该模型，希望获得相对一致的体验。不过，大语言模型具有概率性，你可能会看到与研讨会不同的建议。这很正常。

> [!NOTE]
> 由于大语言模型具有概率性，Copilot 可能会使用其他 MCP 命令，但仍应能完成任务。

3. 发送以下提示词，让 Copilot 查看议题待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 运行列出所有议题的命令。
5. 审查生成的议题列表。

注意 Copilot 还根据它认为对用户最有用的内容对议题进行了优先级排序。

## 审查指令文件

让智能体生成代码前，先审查将为 Copilot 提供工作上下文的指令文件。项目中有一个[用户界面 (UI) 指令文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，说明如何为网站添加功能。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 注意其中添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件类型指令的链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目文件。路径相对于指令文件所在位置，因此可以复用内容、拆分复杂指导，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要对应用进行三项独立更新：

- 在数据层 (`src/lib/`) 添加或完善剩余筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页面以添加筛选 UI。

合并前还必须运行并通过测试。Copilot 智能体模式可以完成这些任务。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 指令文件。

   ![选择 UI 指令文件的示例屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉菜单中仍选中 **Agent**。
4. 确认模型仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示词，让 Copilot 根据待办议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何探索项目并查找相关的数据层 helper、UI 和测试文件，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件并运行测试。根据任务和代码库的复杂度，这可能需要几分钟。过程中代码编辑器可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会显示这两个按钮；不必在工作进行期间选择它们。

7. Copilot 提示时，选择 **Continue** 运行测试。

   ![Copilot Chat 面板提示用户确认运行测试的屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，甚至出现测试失败。这没有关系！Copilot 会在代码生成和测试之间不断迭代，直到任务完成且未发现错误。

   ![完整的 Copilot 智能体模式聊天会话屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请始终审查 Copilot 或其他 AI 工具生成的代码。

10. 返回运行网站的浏览器，试用新功能。
11. 确认功能正常且代码审查完成后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜你使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加了新功能。你了解到如何：

- 使用智能体模式跨 UI 和数据层实现新功能。
- 让智能体模式探索项目、识别相关文件并协调多文件更改。
- 在将更改合并到代码库前审查 Copilot 智能体模式生成的代码和测试。

接下来，让我们[使用 Playwright MCP 服务器测试功能][next-lesson]并为其创建拉取请求。

### 额外探索练习 — 实现分页

游戏列表增加后，需要启用分页。使用本练习中学到的技能，提示 Copilot 更新网站并实现分页。编写代码时可以考虑：

- 遵循现有最佳实践，包括使用已有指令文件。
- 决定分页实现方式，例如是否允许用户选择每页大小，或将其固定。
- 编写提示词时提供 Copilot 所需的指导，帮助它按预期实现功能。
- 可能需要与 GitHub Copilot 迭代，要求修改并补充上下文。这是正常的协作流程。

## 资源

- [Copilot ask、edit 和 agent 模式：功能和适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
