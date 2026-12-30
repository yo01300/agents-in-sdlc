---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务问题，例如未解决的安全问题、需要更新的旧代码，或因时间不足而长期搁置的功能请求。GitHub Copilot 云智能体可以自主执行更新代码和添加功能等任务。智能体完成工作后，会创建一个草稿 PR，供开发人员审查。这样可以把繁琐任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

本课将探索以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下完善的文档，事实上项目几乎完全没有文档。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队正准备改进游戏发现体验。他们希望每款游戏的详情页都显示相关游戏（同一类别中的其他游戏），让用户可以继续浏览。团队目前不需要完善的实现，只需要一个可用于 UX 验收测试的版本。此功能目前受到其他更高优先级议题的阻塞。

这两项任务都可能被推迟，因此很适合交给 Copilot 云智能体异步处理。开发人员可以继续处理其他工作，之后再返回审查 Copilot 的成果。

## 认识 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。可以通过多种方式开始工作，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求跟踪进度、设置工作环境并开始处理。你可以在 Copilot 会话运行期间或完成后查看其中的工作。提议的解决方案准备好接受审查时，Copilot 会在拉取请求中标记你。

## 明确界定指令范围的重要性

GitHub Copilot 并非魔法，不能替代思考。即使看似简单的操作，也可能包含复杂细节，因此[应谨慎界定云智能体任务范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段工作、持续学习和试验，并根据结果不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其作用。如果你已完成自定义指令实践，应已看到 `.github/copilot-instructions.md` 的效果；如果还没有，现在可以快速查看。将任务分配给 Copilot 云智能体之前，先以只读方式检查存储库中的指令文件，稍后就能看到它们的影响。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：检查 **Code standards** 部分，重点关注 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` 议题分配给云智能体时，留意它创建的 PR 中是否包含 TSDoc 文档注释、TypeScript 约定和注释头。这些内容来自上述指令文件。后续练习审查 PR 时还会再次检查。

## 为 GitHub Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要准备特定环境并运行设置脚本，确保环境就绪。将任务分配给 Copilot 时也是如此，因为它会像软件工程师一样工作。

云智能体在 GitHub Actions 中运行。可以创建[专用设置工作流][setup-workflow]，并在 `.github/workflows/copilot-setup-steps.yml` 中配置，让它在 Copilot 开始工作前执行，为智能体准备所需的开发工具和依赖项。示例项目已预先配置此工作流，以便课程顺利进行并展示设置方式。它会为单体 Astro 应用准备 Node.js、项目依赖、端到端测试所需的浏览器二进制文件，以及已迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流文件类似，但有几个关键点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 PR 前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，以验证其是否成功，而不必等待 Copilot 启动。

## 添加文档

人人都知道文档很重要，但多数项目的文档要么已过时，要么根本不存在。这类技术债务很容易长期无人处理，降低效率、增加代码库维护难度，也不利于新成员加入。Copilot 很擅长生成文档，因此非常适合将这项议题分配给云智能体。它会在后台生成所需文档，之后你可以在后续练习中审查结果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

    ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的 PR，标题可能类似 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项清单。

> [!NOTE]
> Copilot 可能需要几分钟才能在 PR 中显示待办事项清单。此时它正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 审查任务清单和 Copilot 即将执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

    ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到最新状态指示器。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码和理解项目状态、暂停思考并确定合适计划，以及编写代码。

这可能需要几分钟。Copilot 云智能体的主要优势之一是能够异步执行任务，让我们继续处理其他工作。现在就利用这一点：再分配一项任务给云智能体，同时开始为应用编写其他功能代码。

## 为游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云智能体的优势之一是可以拆分工作：你处理一组任务，它处理另一组。为设计团队添加相关游戏部分可能不会花很长时间，但这段时间仍可用于其他工作。现在将任务分配给云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

    ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后你会在议题的第一条评论旁看到一组 👀，表示 Copilot 已开始处理。

![Copilot 使用 eyes 表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在认真处理第二项请求！云智能体的工作方式类似软件工程师，因此无需一直监控，完成后再审查即可。接下来开始创建和使用自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给云智能体，让 Copilot 异步处理技术债务、创建新功能，或协助将代码从一种框架迁移到另一种框架。

你探索了以下概念：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

云智能体正在后台处理任务。现在开始创建和使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用前面模块介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
