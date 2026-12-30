---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 GitHub Copilot 云智能体执行了三项改进用户体验和添加功能的任务。云智能体虽然以异步和自主的方式运行，但监控这些任务仍然很重要。

可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有具有未关闭拉取请求 (PR) 的智能体任务，探索它执行的操作，甚至引导进行中的会话。

本课将学习如何：

- 浏览智能体页面并监控云智能体任务。
- 引导进行中的会话，要求添加额外功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也可以同时添加浅色模式。既然正在更新网站样式并添加切换功能，将其一并纳入实现很合理。现在需要引导智能体，同时实现浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

先查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 为代码库更新文档。
   - 生成修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的工作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 的工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 根据 Copilot 的工作状态和处理方式，列出的具体步骤会有所不同。

4. 还可以查看右侧的拉取请求 (PR) 面板，在此查看 PR 和更改的文件，以便进一步监控。

## 引导云智能体

了解当前运行的任务后，要求 Copilot 在实现高对比度模式时也添加浅色模式切换开关。

1. 选择标题中提及添加高对比度模式的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成环境设置并开始工作。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和前面一样，Copilot 会继续处理更新后的任务！收到消息时，它可能会先完成当前步骤，再将新请求加入工作流程。

这可能需要几分钟，可以利用这段时间回顾到目前为止的学习内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。在这个任务控制中心，可以跟踪所有活动和已完成的任务、审查正在进行的工作，甚至重定向尚未完成的任务以调整范围或提供额外指导。

你学习了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向进行中的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，你将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
