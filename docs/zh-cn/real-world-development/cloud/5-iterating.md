---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你让 GitHub Copilot 执行了多项改进用户体验和添加功能的任务：为代码添加文档、实现供设计团队迭代的相关游戏功能，以及实现包括高对比度和浅色模式切换开关在内的无障碍功能。现在检查代码更改；必要时向 Copilot 提供反馈，进一步改进结果。

### 场景

如前所述，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们仍然需要审查生成的代码，并遵循正常的 DevOps 流程。接下来先审查 GitHub Copilot 创建的文档、相关游戏功能和无障碍功能，然后再为团队启用审查。

## GitHub Copilot 云智能体与安全

由于 Copilot 云智能体异步且无人监督地执行任务，因此会有一些安全限制，确保整个过程安全：

- Copilot 只有存储库的读取权限，并且仅对用于编写代码的分支具有写入权限。
- 云智能体在 GitHub Actions 中运行，并会创建独立、临时的工作环境。
- 任何 GitHub Actions 工作流在运行前都需要人工批准。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求 (PR)，即为代码添加文档。这里使用 GitHub.com 标准 PR 界面。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认无法访问大部分外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 在新浏览器标签页中打开 GitHub 上的存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题中会包含 **[WIP]**。此时先等待 Copilot 完成工作。这可能需要几分钟，可以休息一下或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新增的 TSDoc 文档注释和其他文档。具体更改会有所不同。审查时，检查 TSDoc 文档注释、TypeScript 约定和文件注释头；它们来自你在练习 2 开始时查看的自定义指令文件。
6. 审查完成且确认没有问题后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会在 PR 的检查部分排队运行。如果一切正常，单个 Astro 应用的项目检查将通过。此步骤可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。你可以像标记其他团队成员一样，在 PR 评论或代码行内评论中标记 Copilot。Copilot 会读取评论，并启动另一个会话来处理请求。由于结果具有非确定性，我们无法提供唯一固定的提示词。可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加评论并标记 **@copilot**，请求它修改生成的文档。可以使用上面的建议，也可以提出其他文档改进要求。
2. 选择 **View Session**，观察 Copilot 如何开始新会话并应用更改。选择 **Back to pull request** 可返回 PR。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

3. Copilot 完成后，PR 中会显示新提交。
4. 选择 **Files changed** 选项卡并审查更改。

可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿改为就绪状态，再合并到 `main` 分支。

![将 PR 转为就绪状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来返回 Copilot 创建的 PR，查看游戏详情页显示相关游戏的功能。

1. 在 GitHub.com 上打开存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 确认更改无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有等待批准的工作流。
7. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流会在 PR 的检查部分排队运行。如果一切正常，单个 Astro 应用的项目检查将通过。此步骤可能需要几分钟。
9. **可选：** 可以在 Codespace 中手动测试相关游戏功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称（例如 **copilot/fix-8**），然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经实现了相关游戏功能！和之前一样，可以通过新评论要求 Copilot 迭代改进。例如，可以调整显示的相关游戏数量，或要求添加注释头和 TSDoc 文档注释（请记住，分配该议题时你还没有更新自定义指令）。Copilot 会读取 **Conversation** 选项卡中的新评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的功能。这个 PR 应包含练习 3 中要求的高对比度模式，以及练习 4 在任务控制中心追加的浅色模式。

1. 在 GitHub.com 上打开存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 标题中会包含 **[WIP]**。此时先等待 Copilot 完成工作。这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现，重点检查：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 确认更改无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会在 PR 的检查部分排队运行。如果一切正常，单个 Astro 应用的项目检查将通过。此步骤可能需要几分钟。
10. **可选：** 可以在 Codespace 中手动测试无障碍功能。打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名称，然后运行：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    接着启动应用，并在浏览器中测试高对比度和浅色模式切换开关，确认功能正常，且页面重新加载后仍保留设置。

注意，无障碍自定义智能体引导 Copilot 按照无障碍最佳实践实现功能。如果发现无障碍问题或改进空间，可以像之前一样在评论中标记 **@copilot** 并请求修改。

## 可选练习 — 继续委派工作

云智能体适合处理待办事项，让你可以把精力放到其他工作上。可以创建一些新议题并分配给 Copilot，练习这一方式。示例：

- 在游戏详情页添加支持者兴趣表单。
- 为游戏列表页实现分页。
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成云智能体学习路径。本系列课程中，你：

- **检查了存储库中的自定义指令文件**，了解它们如何影响云智能体生成的内容。
- **向 Copilot 云智能体分配了议题**，并观察它如何设置环境、制定计划并异步执行。
- **创建并使用了自定义智能体**进行无障碍工作，添加高对比度和浅色模式切换开关。
- **使用 Copilot agents 页面作为任务控制中心**，监控并引导无障碍会话。
- **审查并迭代改进了云智能体的 PR**，通过标记 `@copilot` 请求修改并批准工作流。

## 审查和后续步骤

你已完成云智能体学习路径。想继续探索的话，以下学习路径可以补充本次实践：

- 🖥️ **[VS Code 学习路径](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
