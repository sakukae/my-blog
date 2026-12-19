---

title: T3 Code 使用指南：安装配置、线程工作流与效率技巧
published: 2026-12-19
image: ../images/AI/t3-code/architecture-zh-light.png
description: T3 Code 是运行在本机的开源 Agent 控制平面，统一管理 Claude Code、Codex、OpenCode 等 CLI Agent 的线程、Worktree、Diff、PR 和远程访问；本文介绍安装上手、标准工作流、常用命令快捷键，以及并行隔离、权限控制、远程审批和交付复盘等使用技巧。
tags: [AI Coding, T3 Code, Claude Code, Codex, OpenCode, Agent 工作台, Git Worktree, 远程开发]
category: AI
draft: false
pinned: false
comment: true
---

## 一、T3 Code 是什么

T3 Code 自称是 **coding agents 的开源控制平面（control plane）**。它本身不是模型，也不是替代 Claude Code、Codex 的 Agent 框架；它驱动你已经安装并登录到本机的 CLI Agent，把线程、终端、文件改动、Diff、Git 分支和 PR 收进同一个桌面、网页或手机界面。

![T3 Code 架构：主机上的 Agent CLI 由 T3 Code 服务统一调度，桌面、网页和手机连接同一批线程](../images/AI/t3-code/architecture-zh.svg)

![T3 Code 桌面端与手机端：桌面线程查看 Diff 和测试结果，手机审批主机发出的命令](../images/AI/t3-code/hero-desktop-mobile.webp)

理解边界很重要：

- **Agent CLI 负责调用模型、执行工具和读写代码**，例如 Claude Code、Codex、OpenCode、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx，以及 ACP Registry 接入的其他 Agent；
- **T3 Code 负责组织会话和工作流**：选择 Provider、启动线程、隔离 Worktree、查看 Diff、管理提交和 PR、从手机或其他设备审批；
- **代码和会话状态留在主机机器上**，T3 Code 的手机或网页客户端只是连接主机，不会替你在云端运行代码。

官方 README 同时说明：T3 Code 不转售 Token，也不额外售卖订阅；你继续使用自己已有的 Agent 订阅或 API Key。

## 二、安装前准备

### 1. 先安装并登录至少一个 Agent

T3 Code 启动线程前，主机上必须有一个可用且已登录的 Agent。常见命令如下：

```bash
# Claude Code
claude auth login

# Codex CLI
codex login

# OpenCode
opencode auth login

# Kiro
kiro-cli login

# Muse Code
muse login

# fx
fx login
```

其他 Provider 的登录方式略有区别：Pi 在 `pi` 内执行 `/login`；Grok Build 可在设置中登录，或配置 `CURSOR_API_KEY`；Antigravity 通过 Google 账号登录。如果 CLI 不在主机的 `PATH` 中，可以在 T3 Code 的 Provider 设置里填写 Binary path。

![Providers 设置：查看已接入 Agent、认证状态、版本号、Usage access 和 Binary path](../images/AI/t3-code/provider-settings.webp)

### 2. 安装 T3 Code

桌面应用可以从官网下载，也可以用包管理器安装：

```bash
# macOS
brew install --cask t3-code

# Windows
winget install T3Tools.T3Code

# Windows Scoop（先添加 Extras bucket）
scoop install extras/t3code

# Arch Linux
yay -S t3code-bin
```

命令行安装方式：

```bash
# macOS / Linux
curl -fsSL https://t3.codes/install.sh | sh

# Windows PowerShell
irm https://t3.codes/install.ps1 | iex

# 不安装，先试一次（需要 Node.js）
npx t3@latest
```

常用 `t3` 命令：

| 命令                 | 作用                           |
| -------------------- | ------------------------------ |
| `t3`                 | 启动服务并打开网页应用         |
| `t3 ./my-project`    | 启动服务并打开指定项目         |
| `t3 serve`           | 后台启动服务，不自动打开浏览器 |
| `t3 up`              | 配置远程访问并启动后台服务     |
| `t3 service install` | 安装后台常驻服务               |
| `t3 update`          | 更新 T3 Code                   |
| `t3 doctor`          | 诊断问题并回收数据库空间       |
| `t3 uninstall`       | 卸载 T3 Code                   |

### 3. 添加项目并启动第一条线程

打开 T3 Code 后，可以通过 **Add Project** 添加本地文件夹、粘贴 Git URL，或从主机已有的环境中选择项目。没有项目时也可以启动临时线程（No project / scratch thread），适合写 Prompt、整理思路或做不依赖仓库的小任务。

## 三、核心概念

| 概念                    | 说明                                                                            |
| ----------------------- | ------------------------------------------------------------------------------- |
| 主机环境（Environment） | 运行代码、Git 仓库和 Agent CLI 的机器，可以是笔记本、台式机、工作站或远程服务器 |
| Provider                | 一个已接入的 Agent CLI，例如 Claude Code、Codex、OpenCode                       |
| 线程（Thread）          | 一个任务对应的会话；每条线程可以有自己的模型、权限模式、工作目录和分支          |
| Worktree                | 独立 Git 工作目录和分支；多个 Agent 并行修改同一仓库时，用它避免文件互相覆盖    |
| 权限模式                | 控制 Agent 在执行命令、编辑文件前是否需要人工审批                               |
| Diff 面板               | 查看本轮改动、分支整体对比、提交记录和文件差异                                  |
| PR 流程                 | 在线程内完成 Commit、Push、Create PR，并在应用内查看评论、检查和合并状态        |

## 四、标准使用流程

![T3 Code 线程工作流：新建线程、选择配置、Agent 执行、Diff 审查，最后提交推送并创建 PR](../images/AI/t3-code/thread-flow-zh.svg)

### 第 1 步：新建线程并选择项目

一个任务开一条线程，不要把重构、修 Bug、查资料、写文档全部塞进同一条会话。线程太多时，可以用置顶、分组、归档和休眠来整理侧边栏。

### 第 2 步：选择 Provider、模型、权限和 Worktree

发送 Prompt 前，先确认输入框附近的几项配置：

- **Provider / 模型**：当前线程使用哪个 Agent 和模型；
- **权限模式**：Agent 改文件、跑命令前是否询问；
- **Workspace mode**：使用当前检出目录，还是新建 Worktree；
- **Git 分支**：线程对应的分支名称或分支策略。

需要并行开发多个任务时，优先为每个任务新建 Worktree。共享同一个检出目录的线程会共享分支，T3 Code 会在一个线程运行时阻止切换分支。

### 第 3 步：观察 Agent 执行过程

Agent 工作时，不要只看最后一段结论。可以在右侧面板查看：

- 终端命令和输出；
- 被读取、修改或新建的文件；
- 子代理（Subagent）的任务进度；
- 本地开发服务器、浏览器预览和端口；
- 需要审批的命令或权限请求。

![右侧面板：Browser、Terminal、Files、Diff、Pull request、Linked items、Device 和 Side chat](../images/AI/t3-code/right-panel.webp)

手机连接主机后，也可以在外出时查看进度、回答审批问题或审查改动。

### 第 4 步：审查 Diff，再进入 Git 交付

T3 Code 的 Diff 区分两种视角：

- **本轮改动（Turn diff）**：只展示当前这一轮 Agent 自己做的编辑、提交和冲突修复，排除 PR、合并或 rebase 带入的无关文件；
- **分支对比**：查看当前分支相对基准分支的全部改动。

Web 和桌面端还可以切换到 Commits 视图，逐条检查本地提交。确认测试、类型检查和改动范围都没问题后，再执行 Commit、Push 和创建 PR。

### 第 5 步：提交、推送并创建 PR

线程内的 Git 操作可以把提交信息、推送和 PR 创建串起来。PR 页面支持查看 Diff、评论、检查结果、提交记录和请求评审；移动端也能离线查看缓存的 PR 列表和详情。

## 五、权限模式怎么选

权限模式按线程设置，快捷键是 `mod+shift+a`，也可以在模型选择器的 Permissions 菜单中切换。`mod` 在 macOS 上是 `Cmd`，在 Windows / Linux 上是 `Ctrl`。

| 模式              | 行为                                                 | 适用场景                                             |
| ----------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| Supervised        | 命令和文件改动都需要审批                             | 新项目、不熟悉的仓库、首次让 Agent 改代码            |
| Auto-accept edits | 文件编辑自动批准；命令和其他操作仍可能询问           | 已了解改动范围，主要是 UI、文案或局部代码修改        |
| Auto              | 由 Provider 的自动审查批准常规操作，高风险操作再询问 | 信任当前 Agent 的审查能力，同时保留风险拦截          |
| Full access       | 不再弹出审批提示，直接运行命令和编辑文件             | 隔离良好的沙箱、明确可控的自动化任务；生产仓库需谨慎 |

官方文档提示：新线程默认是 Full access。正式仓库建议先到 **Settings → Threads → New threads → Permissions** 修改默认权限，或在每条重要线程开始前手动切到 Supervised。

不同 Provider 对权限模式的支持不完全相同：例如 OpenCode 没有 Auto 模式，Kiro 主要支持 Supervised 和 Full access；具体限制以对应 Provider 文档为准。

## 六、高频使用技巧

![T3 Code 使用技巧矩阵：任务隔离、权限分层、并行接力、交付复盘四类实践](../images/AI/t3-code/tips-matrix-zh.svg)

### 1. 先只读探查，再开写代码

第一条 Prompt 不要直接让 Agent 修改文件。先让它阅读项目结构、依赖、路由、测试和关键配置：

```text
请阅读 README、package.json、主要目录和测试文件，解释一个请求从入口到数据库的流程。暂时不要修改任何文件，也不要运行写入命令。
```

确认 Agent 理解了架构、依赖关系和测试方式后，再切换到 Worktree 开始小范围修改。

### 2. 每个任务使用独立 Worktree

适合拆分到独立 Worktree 的情况：

- 两条线程同时修改前端、后端或共享包；
- 一个线程修 Bug，另一个线程做重构；
- 想对比不同模型或不同方案；
- 任务可能需要回退，不想污染主检出目录。

Worktree 会占用磁盘空间。可以在 **Settings → Worktrees** 中配置自动清理规则：按闲置天数、PR 是否合并、线程是否归档等条件回收；有未提交改动的工作目录会按规则保留。

### 3. 用后台线程并行推进

在新线程中用后台启动方式提交任务，然后立刻打开下一条草稿；也可以在模型选择器中按住 `Shift` 选择多个模型，让同一 Prompt 分别启动独立线程和 Worktree 做方案对比。

临时小问题可以用侧边聊天（Side chat）处理，避免打断主线程上下文：

```text
/side 这个函数为什么返回空数组？先不要修改代码。
```

### 4. 子代理拆分调研、实现和审查

T3 Code 的委派子代理可以选择其他 Provider、模型、独立 Worktree 或已链接的机器；Provider 原生子代理则由 Claude、Codex 等 Agent 内部启动。父线程停止时，委派出去的子代理也会停止。

在 Prompt 中输入 `@` 和模型名称，可以指定委派给哪个模型，而不必切换当前线程的模型。子代理的权限不会超过父线程当前的权限模式。

### 5. 规划和执行可以使用不同模型

常见分工方式：

- **规划、排查复杂问题、审查架构**：交给推理能力更强的模型；
- **机械性修改、补测试、改文案、格式化代码**：切换到更轻量或成本更低的模型；
- **代码审查**：另起一条线程或子代理，基于当前 Diff 独立检查边界条件、测试遗漏和潜在回归。

T3 Code 支持在线程中途切换模型；切换时尽量保留已确认的上下文和约束，避免新模型重复推翻前面的方案。

### 6. 审查时先看本轮 Diff，再看分支全貌

如果 Agent 只改了一个小组件，先看 Turn diff，确认这一轮没有顺手改无关文件；准备提交前再看分支对比，确认所有改动都属于本次任务。提交记录较多时，打开 Commits 视图检查每个提交是否清晰、是否混入调试代码。

### 7. 让 Agent 关注 PR 状态

把线程链接到 PR 后，可以让 Agent Watch 这个 PR。服务端会定期检查失败检查、必需检查通过、新评论、冲突、合并队列变化以及 PR 合并或关闭等事件；PR 合并或关闭后，关注会自动停止。

子代理不能直接 Watch PR，需要由父线程负责关注。

### 8. 远程访问：主机保持运行，客户端只负责连接

官方推荐 T3 Connect：不需要在路由器上做端口转发，主机和其他设备登录同一账号后即可看到环境。其他连接方式包括：

- **局域网配对**：同一网络下用 `t3 pair` 生成二维码或配对链接；
- **Tailscale HTTPS**：两台设备加入同一 tailnet，适合私有网络远程访问；
- **桌面端 SSH 环境**：在桌面应用的 Settings → Environments → Add environment 中填写 `user@host`，由 T3 Code 在远程 Linux 或 Apple Silicon macOS 主机上启动服务并管理端口转发。

无人值守远程使用时，建议安装后台服务并保持主机唤醒。主机关机、休眠或服务停止后，手机和网页客户端就无法继续驱动 Agent。

### 9. 线程完成后及时收口

- **Pin（置顶）**：正在跟进或经常需要回看的线程；
- **Settle（归档到完成区）**：任务暂时结束，保留搜索记录，新消息会重新激活；
- **Snooze（休眠）**：等待额度重置、外部反馈或延迟处理的线程；
- **Archive（彻底归档）**：短期内不再参与工作的线程；归档线程不能接收新消息。

![线程整理：从一条线程的 Settle 按钮向下拖动，可把下方线程批量归档到完成区](../images/AI/t3-code/thread-settle.webp)

如果定时任务会向某条线程发消息，应使用 Settle 而不是 Archive，否则定时运行可能失败。

### 10. 查看用量、缓存和订阅配额

通过侧边栏的 Usage，或快捷键 `mod+u` 打开用量视图。Web 和桌面端还可以用 `C` 查看成本、`T` 查看 Token、`L` 查看配额，并切换 24 小时、7 天、30 天、90 天范围。

主机命令行也可以读取本地环境的用量：

```bash
t3 usage limits
t3 usage tokens
t3 usage cost --since 2026-12-01 --until 2026-12-19
```

用量成本是按 API 价格折算的估算值，不等于你实际订阅账单。默认扫描历史保留 92 天；在 Usage access 中可以选择允许 T3 Code 读取哪些 Agent 的本地历史。

## 七、常用快捷键

| 快捷键          | 作用                                             |
| --------------- | ------------------------------------------------ |
| `mod+shift+m`   | 选择模型                                         |
| `mod+shift+a`   | 选择权限模式                                     |
| `mod+shift+x`   | 选择 Workspace 模式                              |
| `mod+shift+l`   | 复用上一个 Worktree                              |
| `mod+shift+g`   | 选择 Git 分支                                    |
| `mod+alt+n`     | 新建无项目线程                                   |
| `mod+u`         | 打开 Usage 用量视图                              |
| `mod+enter`     | 根据线程状态执行队列、引导或发送后跳到下一条线程 |
| `mod+alt+enter` | 在新线程中后台启动任务                           |

快捷键定义可以在 Settings → Keybindings 中调整；终端输入时，部分浏览器或终端会保留自己的快捷键行为。

## 八、常见问题和避坑

### Provider 不显示或无法启动

优先检查四件事：

1. Agent CLI 是否安装在主机上；
2. 是否已经完成对应登录；
3. CLI 是否在非交互登录 Shell 的 `PATH` 中；
4. 是否需要在 Provider 设置里填写 Binary path。

如果 CLI 能正常运行但 T3 Code 的就绪检查超时，可以按官方文档调整对应 Probe timeout 环境变量后重启服务。

### Git 推送失败，和源码管理登录是两回事

GitHub、GitLab、Bitbucket 等平台的 API 授权，用于读取 PR、评论、检查状态和创建评审；Git 的 Clone、Fetch、Push 仍然使用 Git 自己的 SSH 或 HTTPS 凭据。两者分开配置，不要混用。

### 远程客户端连不上主机

先确认主机没有休眠、后台服务仍在运行，再检查 T3 Connect、局域网、Tailscale 或 SSH 路由是否可用。T3 Code 会为一台主机学习多条路由，并在可用路线之间选择较快的一条。

### 并行任务互相覆盖

如果两条线程都在主检出目录工作，改动可能挤在同一分支和工作目录。遇到这种情况，把后续任务迁移到独立 Worktree；已经产生冲突时，先备份未提交改动，再在对应分支或 Worktree 中整理。

### 不适合放到 T3 Code 里做的事

T3 Code 不提供云端托管主机。如果你希望完全不启动自己的电脑或服务器，由平台在云端分配机器运行 Agent，需要选择其他云端 Agent 环境；T3 Code 的定位是连接并编排你自己机器上的 Agent。

## 九、什么时候适合使用 T3 Code

- 同时使用 Claude Code、Codex、OpenCode 等多个 CLI Agent，想在一个界面管理线程；
- 需要在桌面、网页和手机之间继续查看会话、审批命令或审查 Diff；
- 习惯用 Git Worktree 隔离多个并行任务，并在线程内完成 PR；
- 希望查看 Token、成本估算和订阅配额，按模型或线程控制使用节奏；
- 团队或个人工作流已经依赖 Git、PR、Issue 和 CI 检查，需要把 Agent 改动纳入正式代码评审。

## 参考资料

- [pingdotgg/t3code GitHub 仓库](https://github.com/pingdotgg/t3code)
- [Install and first run 官方文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md)
- [Remote access 远程访问文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md)
- [Permission modes 权限模式文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md)
- [Source control 源码管理文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md)
- [Working with threads 线程文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md)
- [Subagents and delegation 子代理文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/subagents.md)
- [Usage and limits 用量与配额文档](https://github.com/pingdotgg/t3code/blob/main/docs/user/usage.md)
