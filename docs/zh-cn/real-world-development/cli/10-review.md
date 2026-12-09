---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现功能，并在 Interactive 模式下审查。
- 使用自定义指令引导智能体，随后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，评估要求、覆盖率、技能结果和浏览器验证证据。
- 审查了完整的筛选功能更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 交付的内容

研讨会有两个 PR 阶段，每个阶段都基于更新后的 `main` 分支，并使用各自的分支：

1. **星级评分：**在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：**实现筛选功能、更新指令并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件并添加相关测试。

从规划筛选功能到创建 PR，你一直使用同一个对话和分支。为了简化研讨会流程，我们将所有工作合并为一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中查看，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在 PR 创建之前，将这些结果与需求审查和测试覆盖率一并整理。

新增测试应解决实际缺口；如果 QA 检查后认为无需添加测试，也可能是合理结果。授权合并之前，请审查代码和证据；更改代码后，应重新生成受影响的验证证据。

## 最佳实践

向 Copilot 提供的上下文和工具会影响它的工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可以在多个会话中重复使用这些自定义项，并根据团队需求调整。指令定义标准，技能描述可重复执行的任务，自定义智能体定义专业角色，MCP 服务器则连接外部工具。请审查实际更改和工具结果，而不只是智能体的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 先考虑方案，使用 **Interactive** 持续参与重点更改，使用 **Autopilot** 执行范围明确的任务。日常编辑可以选择速度更快的模型，复杂工作则选择能力更强的模型。

上下文依然和基础设施同样重要。清晰说明要构建**什么**、**为什么**需要，以及**如何**构建，会显著影响输出结果。

## 更多探索

你已经完成核心工作流。还有一些值得了解的 CLI 功能：

- `/review`：让代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行协调互不依赖的子任务。
- `/worktree`：隔离单独任务。
- `/delegate`：将任务发送给 GitHub Copilot 云智能体。

## 后续步骤

要熟练使用工具，最好的方式就是持续使用！将它用于生产代码、个人项目，或者多年来一直想构建却还没动手的小应用。与团队分享经验，也向团队学习。最后，别忘了继续探索文档。

如果要从终端扩展 Tailspin Toys，可以继续选修 [Foundry Backer Concierge 系列][foundry]。若想比较其他工作环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
