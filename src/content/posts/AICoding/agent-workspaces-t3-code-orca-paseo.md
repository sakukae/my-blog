---

title: T3 Code、Orca、Paseo 对比：三种 AI 编程 Agent 工作台怎么选
published: 2026-12-19
image: ../images/AI/agent-clients/overview-zh-light.png
description: T3 Code、Orca、Paseo 都是运行本机 CLI Agent 的开源工作台；本文对比三者定位、客户端、Git Worktree、远程访问、团队自动化、隐私策略与适用场景，帮助按工作流选择。
tags: [AI Coding, T3 Code, Orca, Paseo, Claude Code, Codex, Agent 工作台, Git Worktree, 开源工具]
category: AI
draft: false
pinned: true
comment: true
---

## 一、它们解决什么问题

Claude Code、Codex、OpenCode 这类 CLI Agent 解决的是“单条命令里写完任务”，但多 Agent 使用时会出现三个常见问题：

- **线程太多**：一个写代码、一个审查、一个查资料，终端窗口和上下文不断切换；
- **等待人工审批**：任务停在权限确认或命令审批处，离开电脑后就无法继续推进；
- **远程和设备割裂**：桌面端、手机端、服务器之间缺少统一的会话视图。

T3 Code、Orca、Paseo 都是在这些官方 CLI 之上提供一层工作台界面。**Agent 仍运行在你自己的机器上，使用你已经登录的订阅或 API Key，工作台不转售 Token。** 三者的差异不在“能不能跑 Agent”，而在更偏界面流程、并行编排、还是自托管可编程。

## 二、三者概览

![T3 Code、Orca、Paseo 对比概览：共同底座是本机 CLI Agent、自有订阅和 Git Worktree](../images/AI/agent-clients/overview-zh.svg)

## 三、分别介绍

### 1. T3 Code：偏速度与 Git 流程的 Agent 控制平面

T3 Code 把本机已安装并登录的编码 Agent 收拢到同一界面，官方 README 列出 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx 以及任意 ACP Agent。

它的核心特点是：

- **桌面、Web、手机共享同一组线程**：在桌面发起任务，手机端继续查看进度或审批下一步；
- **线程内切换模型或转交任务**：可以在对话中途更换 Provider，也能把任务从一个 Agent 交给另一个 Agent；
- **Git 流程内置**：每个线程可以使用独立 Worktree，审查 Diff 后完成提交、推送和一键 PR；
- **远程连接方式完整**：支持局域网、Tailscale 和 T3 Connect；
- **性能是明确目标**：README 把丢帧视为需要修复的问题，界面响应是它的主打方向之一。

适合主要围绕 Claude Code、Codex 工作，希望界面轻快、分支隔离清晰、审查和提交 PR 流程短的开发者。安装入口包括桌面应用、`npx t3@latest` 或官方包管理器命令；使用前仍需要先登录至少一个 CLI Agent。

### 2. Orca：偏并行任务与团队集成的 Agent 开发环境

Orca 的核心思路是**并行工作区隔离**：每个任务分配独立 Git Worktree，多个 Agent 在同一仓库中并行修改，避免文件互相覆盖。

官方 README 显示，Orca 可以接入 Claude Code、Codex、Grok、Cursor、GitHub Copilot、OpenCode、Pi、Antigravity、DeepSeek Harness 等 CLI Agent，也支持其他自定义 CLI。能力侧重在：

- **并行 Worktree**：多个 Worker Agent 各自运行在独立工作区，主线程汇总结果；
- **完整开发界面**：编辑器、终端、浏览器、Diff 以分栏方式组织，支持把对 AI 修改的批注反馈回 Agent；
- **Orca Bots**：可以从 Slack、Linear 或 GitHub 发起任务，让 Bot 修复问题并带回经过测试的 Pull Request；
- **多种运行位置**：本地机器、SSH 主机、自托管 Orca Server，或为 Worktree 分配独立云端 VM；电脑休眠时，远程主机上的 Agent 仍可继续运行；
- **CLI 与自动化**：命令行可创建 Worktree、启动 Worker、驱动浏览器和桌面应用，也支持定时自动化。

适合一个仓库里同时推进多条任务，团队已经使用 Slack、Linear、GitHub，需要把任务跟踪、分支、审查和远程执行串起来的工程场景。手机 App 主要作为桌面端会话的远程控制与通知入口。

### 3. Paseo：守护进程架构，偏自托管、隐私和脚本编排

Paseo 采用 **Daemon + 多端客户端** 架构：本机或服务器运行 Paseo 守护进程，桌面应用、手机应用、Web 应用和 CLI 都连接这个 Daemon。

README 列出的 Provider 包括 Claude Code、Codex、Copilot、OpenCode、Pi、Antigravity、Muse Code。它的主要特点是：

- **跨端完整覆盖**：iOS、Android、桌面、Web 和 CLI 都作为客户端接入；
- **并行 Agent 与 Worktree**：多个 Agent 同时运行，各自在独立 Worktree 中工作；
- **可编程能力**：提供 `paseo run`、`paseo ls`、`paseo attach` 等 CLI 命令，以及 TypeScript SDK，便于自建集成、看板或编排服务；
- **Docker 部署**：守护进程和自托管 Web UI 可以容器化运行；
- **插件体系**：插件运行在 Daemon 侧，同一套 UI 可以出现在桌面、Web、iOS 和 Android 客户端；
- **隐私立场明确**：README 写明无遥测、无追踪、不强制登录；远程访问使用可选的端到端加密 Relay，也可以关闭 Relay，通过直连、Tailscale 或 VPN 接入。

适合希望 Agent 服务跑在自己机器、家庭服务器或 VPS 上，重视数据自主、不依赖第三方账号，并愿意用 CLI / SDK 编排工作流的开发者。

## 四、核心对比表

| 维度         | T3 Code                                                                                      | Orca                                                                                          | Paseo                                                                |
| ------------ | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 核心定位     | Agent 控制平面，强调轻快界面与 Git 流程                                                      | 并行 Agent 开发环境，强调多任务工作区与团队集成                                               | Daemon 架构的多端工作台，强调自托管、隐私和可编程                    |
| 开源许可     | MIT；商标、名称和图标不随源码许可开放                                                        | MIT                                                                                           | Apache-2.0                                                           |
| 客户端       | 桌面、Web、iOS、Android                                                                      | 桌面、iOS、Android；手机端偏远程控制                                                          | 桌面、iOS、Android、Web、CLI                                         |
| Agent 接入   | Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx、ACP Agent 等 | Claude Code、Codex、Grok、Cursor、Copilot、OpenCode、Pi、Antigravity、DeepSeek Harness 等 CLI | Claude Code、Codex、Copilot、OpenCode、Pi、Antigravity、Muse Code 等 |
| 并行隔离     | 线程可使用独立 Worktree                                                                      | 每个任务独立 Worktree，Worker 并行运行                                                        | 多个 Agent 各自运行在独立 Worktree                                   |
| 远程访问     | 局域网、Tailscale、T3 Connect                                                                | 本地机器、Remote Orca Server、SSH 主机、云端 VM                                               | 可选端到端加密 Relay；也支持直连 TCP、Tailscale、VPN                 |
| 自动化与协作 | 线程内模型切换、任务转交、Diff 与一键 PR                                                     | Slack / Linear / GitHub Bot、定时自动化、CLI、远程运行环境                                    | CLI、TypeScript SDK、Docker、插件、跨客户端编排                      |
| 隐私策略     | 以官方 README 和远程访问文档为准                                                             | 提供匿名用量数据，可在隐私与遥测文档中查看退出方式                                            | 明确无遥测、无追踪、不强制登录                                       |
| 最适合       | 速度优先、Git 流程紧凑、常用 Claude Code / Codex                                             | 多任务并行、团队工具链集成、远程 Agent 编排                                                   | 自托管、隐私优先、需要 CLI / SDK 脚本化                              |

## 五、关键维度拆解

### 1. Agent 支持深度

“支持某个 Agent”还要区分两种形态：一种是直接渲染官方 CLI 原始终端，另一种是包装成聊天视图并展示审批、文件附件、模型选择和用量状态。选型时建议拿一个真实任务测试：Agent 的权限提示、后续追问、图片或文件传递是否顺畅，而不是只看 Provider 名单长度。

### 2. 并行 Worktree

三者都围绕 Git Worktree 隔离任务，但侧重点不同：

- **T3 Code** 把 Worktree 服务于单线程的分支隔离和 PR 流程；
- **Orca** 把 Worktree 作为多 Worker 并行开发的基础，更强调任务拆分与结果汇总；
- **Paseo** 同样支持并行 Worktree，并把 Daemon、CLI、SDK 和插件纳入同一套编排体系。

如果日常只是一次处理一个功能，Worktree 隔离已经足够；如果经常同时跑重构、修 Bug、写文档和审查任务，Orca 或 Paseo 的并行价值会更明显。

### 3. 远程访问方式

远程连接大致分四类：平台 Relay、可选加密 Relay、私有网络（Tailscale / VPN）、自建服务器或 SSH 主机。Relay 配置最简单，但会经过第三方服务；私有网络和自建链路可控性更高，需要自己维护网络。手机端是否是完整应用、还是桌面端的远程控制，也会影响离开工位后的使用体验。

### 4. 自动化与团队协作

Orca 的强项是把外部协作工具接入 Agent 工作流：Slack、Linear、GitHub 中的任务可以启动 Worktree，Bot 完成后带回 PR；定时自动化适合依赖升级、测试清理、问题分诊等周期性任务。

Paseo 的强项是程序接口：CLI 和 TypeScript SDK 适合自建仪表盘、任务编排、内部工具或多 Agent 流程；插件一次编写即可在多端客户端出现。

T3 Code 更聚焦开发者本人的桌面到手机流程：线程、模型切换、Diff、提交和 PR 路径短，适合个人开发节奏。

### 5. 许可与合规注意

- T3 Code 源码为 MIT，但 README 明确说明商标、名称、Logo 和应用图标不在源码许可范围内；公开 Fork 需要更换自己的品牌并标明非官方。
- Orca 采用 MIT。
- Paseo 采用 Apache-2.0，相比 MIT 增加了明确的专利授权条款；对多数个人使用者，实际差异不大。

三者都驱动本机已登录的官方 CLI，但 Agent 厂商对第三方客户端的规则可能变化；正式团队使用前，应再核对各 Agent 当前服务条款。

### 6. 上手成本

- **想最快进入工作流**：先看 T3 Code，界面和 Git 流程最直接；
- **需要并行任务和团队工具集成**：优先试 Orca，功能面更大，配置概念也更多；
- **愿意命令行和 SDK 编排，重视自主可控**：优先试 Paseo。

## 六、怎么选

![按场景选择 T3 Code、Orca 或 Paseo：速度与 Git 选 T3，并行与团队选 Orca，自托管与脚本编排选 Paseo](../images/AI/agent-clients/selection-zh.svg)

可以按下面的场景对号入座：

- **选 T3 Code**：主要使用 Claude Code 或 Codex，重视界面响应、线程切换、Diff 审查和一键 PR；
- **选 Orca**：同一仓库有多个任务并行推进，需要接入 Slack、Linear、GitHub，或让 Agent 在远程主机、服务器、云端 VM 上持续运行；
- **选 Paseo**：希望 Daemon 跑在自己的机器或服务器上，不希望强制登录，需要 CLI、SDK、Docker 和插件来编排 Agent；
- **只用一个官方 Agent**：如果没有多 Agent 切换、并行 Worktree 或远程团队协作需求，该 Agent 官方提供的远程能力可能已经足够，不必额外引入工作台。

## 七、使用前注意事项

1. **宿主机器需要保持运行**：Agent 跑在本机或指定主机上，电脑休眠、关机或断网会中断任务；常驻场景应使用 Mac mini、家庭服务器、VPS 或云端 VM。
2. **先验证真实任务**：Provider 名单不等于集成深度，建议用一个包含文件修改、命令审批、Diff 审查的完整任务测试。
3. **远程网络按风险选择**：Relay 省事，私有网络或自建链路更可控；涉及公司代码时，先遵守企业设备和网络规范。
4. **插件与第三方 Provider 保持最小信任**：Paseo 插件运行在 Daemon 机器上，只安装来源可信的插件；CLI Agent 的 Key、配置和权限也应按最小权限管理。
5. **版本迭代很快**：这些项目更新频繁，支持列表、远程方式、自动化能力和隐私策略以官方 README、文档和 Release Notes 为准。

## 参考来源

- T3 Code 仓库：<https://github.com/pingdotgg/t3code>
- T3 Code 官网与下载：<https://t3.codes>
- Orca 仓库：<https://github.com/stablyai/orca>
- Orca 官网：<https://orca.dev>
- Paseo 仓库：<https://github.com/getpaseo/paseo>
- Paseo 文档：<https://paseo.sh/docs>
- 交叉对比参考：<https://dev.to/cloveric/looking-for-a-t3-code-alternative-t3-code-orca-paseo-and-tarobird-compared-november-2026-9bf>
