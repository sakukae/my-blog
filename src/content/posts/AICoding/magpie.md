---

title: Magpie 使用指南：把付费订阅池化，供任意 AI Agent 调用
published: 2026-12-18
image: ../images/AI/magpie/agents-zh-light.png
description: Magpie 是运行在本机的 LLM 网关与桌面应用，把 Claude、ChatGPT、Copilot、GLM、Kimi 等订阅和 API Key 统一池化，供 Claude Code、Codex、Gemini CLI、OpenCode 等 Agent 共享调用；本文介绍安装上手、核心亮点、常用命令，以及它与 CC Switch 的定位差异和热度观察。
tags: [AI Coding, Magpie, Claude Code, Codex, LLM 网关, 模型路由, 开源工具]
category: AI
draft: false
pinned: true
comment: true
---

## 一、Magpie 解决什么问题

同时用多个 AI 编程 Agent 时，常见的痛点是：

- 每个 Agent 各自维护一份配置文件，格式、Key、Base URL 都不一样，切换供应商要手动改 JSON / TOML；
- 付费订阅被锁在购买它的那个 Agent 里：Claude Code 用不了 ChatGPT 订阅，Codex 也用不上 Claude 的额度；
- 某个账号配额耗尽后只能停下来等重置，或手动换到另一个供应商；
- 密钥、邮箱等敏感值容易被 Agent 读进 Prompt 发给上游。

**Magpie** 把这些上游资源放到一个本机网关后面：所有 Agent 连接同一个网关，由 Magpie 统一选择模型、供应商和账号，配额不够时自动切换到下一个。一句话概括：**本地网关 + 桌面应用，把所有编码 Agent 的模型管理集中到一处，让订阅和 Key 在 Agent 之间复用。**

## 二、整体架构

![Magpie 架构：Agent 请求经过本机网关，再路由到供应商、订阅与本地模型](../images/AI/magpie/architecture-zh.svg)

网关默认运行在 `127.0.0.1:3425`，同时支持四种协议并在它们之间互译：OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Google Gemini；流式输出、工具调用和推理内容都会保留。

请求链路可以理解为：

1. Claude Code、Codex、Gemini CLI、OpenCode 等 Agent 把请求发给 Magpie 网关；
2. 网关按路由分组、意图策略和插件中间件选择上游；
3. 请求到达对应的 API Key、订阅账号或本地模型；
4. 响应沿原路返回，会话尽量粘在同一个账号上，以保留供应商侧的 Prompt 缓存。

## 三、安装

支持 macOS、Windows、Linux，提供菜单栏应用、窗口界面、TUI、Web UI 和 CLI，也可以跑在 Docker 或 Termux 上。

官网下载：<https://usemagpie.ai/>；命令行安装脚本：

```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
```

其他安装方式：

```bash
# Go 安装
go install github.com/yetone/magpie@latest

# Docker
# 镜像：ghcr.io/yetone/magpie，详见官网 Docker 文档

# Nix
nix profile install github:yetone/magpie-releases
```

卸载时运行同一脚本并加上 `--uninstall`：Magpie 会先把 Agent 配置恢复成安装前的状态，再移除脚本安装的内容；`~/.config/magpie` 下的设置默认保留，加 `--purge` 才会一并清除。

## 四、三步上手

### 1. 添加供应商（Provider）

打开 Magpie，进入 **Providers → Add provider**：选择预设后粘贴 API Key，或者直接用订阅账号登录。预设覆盖 Anthropic、OpenAI、Google Gemini、DeepSeek、Kimi、智谱 GLM、MiniMax、StepFun、Qwen、火山方舟、SiliconFlow、Ollama、LM Studio 等，也支持任意 OpenAI 或 Anthropic 兼容的自定义地址。

![添加供应商页面](../images/AI/magpie/add-zh-light.png)

### 2. 在 Agents 页面为每个 Agent 选择模型

进入 **Agents** 页面，给 Claude Code、Codex 等 Agent 指定模型；模型以 `provider/model` 的形式展示。选择后 Magpie 会原子改写对应 Agent 自己的配置文件，保留原有注释、顺序和格式；新开的会话即使用新模型。

![Agents 页面：为不同 Agent 选择模型](../images/AI/magpie/agents-zh-light.png)

### 3. 终端等价操作

图形界面能做的事，CLI 也可以完成：

```bash
# 添加一个 Key 类供应商（预设只需填 Key）
magpie provider add deepseek sk-…

# Claude Code 走 DeepSeek
magpie claude deepseek/deepseek-v4-pro

# Codex 走 Kimi
magpie codex moonshot/kimi-k2.5
```

如果某个工具不在官方支持列表里，但支持自定义 Base URL，可以通过环境变量接到网关：

```bash
export OPENAI_BASE_URL=http://127.0.0.1:3425/v1
export OPENAI_API_KEY=magpie

export ANTHROPIC_BASE_URL=http://127.0.0.1:3425
export ANTHROPIC_API_KEY=magpie

export GOOGLE_GEMINI_BASE_URL=http://127.0.0.1:3425
export GEMINI_API_KEY=magpie
```

## 五、核心亮点

### 1. 订阅池化：一个订阅，所有 Agent 复用

Magpie 会读取各 Agent 已登录的订阅（如 Claude、ChatGPT/Codex、GitHub Copilot、Gemini Code Assist、Grok 等），把它们统一暴露成 Provider，供其他 Agent 使用；同时也支持按量付费 Key、本地模型和编码计划类订阅（GLM、Kimi Code、火山方舟、百炼、StepFun 等）。

整个过程不需要把 Key 复制粘贴到别处：Magpie 复用 Agent 自己的登录流程，Token 刷新仍按原有方式进行。

### 2. 路由分组与自动故障转移

**路由分组（Routing Group）** 是把多个模型或账号合并成一个整体供 Agent 选择，例如 `group/daily-coding`。网关在成员之间分发请求，并按策略选择：

| 策略     | 行为                                                     |
| -------- | -------------------------------------------------------- |
| `smart`  | 在仍有额度的订阅中，优先选择最近重置的那个，减少额度浪费 |
| `order`  | 按顺序使用，第一个无法应答再切下一个                     |
| `rotate` | 每轮换到下一个成员                                       |
| `usage`  | 优先使用累计调用最少的成员                               |
| `pace`   | 优先选择本周单位小时剩余额度最充裕的账号                 |

同一个供应商有多个账号时，配额耗尽会自动轮换到下一个；分组内部还可以嵌套分组。一次对话在供应商缓存值得保留的前提下，会继续由应答它的那个账号处理。

![Routing 视图：多个 Agent 经过网关路由到各供应商](../images/AI/magpie/routing-zh-light.png)

### 3. 意图路由（Intent Routing）

可以指定一个小模型先读取每一轮请求：复杂任务、测试类请求发给强模型，简单问答走便宜模型。路由视图会展示每一次决策的依据，便于事后分析额度花在了哪里。

![意图路由追踪视图](../images/AI/magpie/intent-trace-zh-light.png)

### 4. 隐私脱敏（Masking）

Agent 读取 `.env`、配置文件或日志时，可能把 API Key、密码、邮箱带进 Prompt。开启 Masking 后，这些值在请求离开本机之前被替换成占位符（如 `{{API_KEY_k3v9x2mq}}`），回复里的占位符再还原成真实值；Agent 和本地工具拿到的仍是真实值，上游供应商看不到原始密钥。

要点：

- Masking **默认关闭**，在 **Settings → Privacy** 中手动开启；
- 敏感值只保存在内存中，不落磁盘；
- `Insights › Masking` 列出被改写的每一次请求，可对照查看供应商实际收到的内容；
- 规则级别分为 Mask（掩码）、Warn（仅提醒）、Block（拦截请求）；
- 如果任务本身需要分析某个密钥的值，可把它加入 Never mask 名单。

![隐私脱敏视图](../images/AI/magpie/masking-zh-light.png)

### 5. 用量、配额与成本视图

Usage 页面汇总 Token、缓存读写、推理调用、成本与订阅配额窗口；按账号和上游 Key 查看账单，也能查看每个会话的上下文占用和缓存命中率，并支持导出到自己的可观测性栈（OTLP）。

![用量与成本页面](../images/AI/magpie/usage-zh-light.png)

### 6. Profile、插件与网关中间件

- **Profile**：把所有 Agent 的模型设置存成一套快照（如“专注”“预算”），一键整体切换；每个 Agent 的模型短列表也会随 Profile 一起保存。
- **插件**：通过 npm 包、Git 仓库或本地文件夹加载，负责登录方式、模型列表和请求处理；可用 `magpie plugin add` 安装，`magpie plugin login` 走插件自己的登录流程。
- **网关中间件**：JavaScript 钩子可以看到每个 Agent 发出和收到的内容——`onRequest` 改写或拒绝请求，`onEvent` 查看流式事件，`onResponse` 处理完整回复；社区提供参数覆盖、模型映射、系统提示词、敏感词过滤、think 标签处理等现成中间件。

### 7. 其他能力

- **Library**：Instructions、MCP Server、Skills 和 Subagent 只写一次，由 Magpie 按各 Agent 的格式写入对应文件，卸载时只移除 Magpie 自己写入的内容；
- **Web 搜索**：本身不能联网的模型，可以通过 Magpie 的搜索 Provider 或搜索 API 获取网页结果，也能以 MCP Server 形式挂载 `web_search` / `web_fetch` 工具；
- **图片与视频工具**：通过 MCP 为任意 Agent 提供图像生成；视频能力依赖 Grok 订阅或 MiniMax API Key；
- **共享与部署**：局域网内共享网关并设置每日 / 每周 / 每月 Token 与成本上限；Remote magpie 让笔记本复用桌面端的供应商和分组；可跑在服务器或 NAS 的 Docker 里；配置支持文件备份、WebDAV、S3 或加密的 GitHub 仓库备份；
- **Agent 维护**：Agents 页面显示各 CLI 版本并按安装方式更新；Windows 下 WSL 发行版内的 Agent 也会被接入并计入会话统计。

## 六、常用命令速查

| 命令                                                | 作用                                     |
| --------------------------------------------------- | ---------------------------------------- |
| `magpie provider add <id> <key>`                    | 添加预设供应商或自定义供应商             |
| `magpie claude <provider/model>`                    | 为 Claude Code 指定模型                  |
| `magpie codex <provider/model>`                     | 为 Codex 指定模型                        |
| `magpie group add "<name>" models=… routing=smart`  | 创建路由分组并指定策略                   |
| `magpie claude group/<name>`                        | 让 Claude Code 使用某个分组              |
| `magpie save <name>` / `magpie use <name>`          | 保存 / 切换 Profile 快照                 |
| `magpie quota`                                      | 查看各计划与 Key 的剩余额度              |
| `magpie settings set theme dark`                    | 从终端修改设置项                         |
| `magpie plugin add <pkg>`                           | 安装插件或网关中间件                     |
| `magpie plugin login <name>`                        | 走插件自带的登录流程                     |
| `magpie tool generate_image "<prompt>" -o hero.png` | 直接调用 Magpie 的图像 / 视觉 / 搜索工具 |
| `magpie tui`                                        | 在终端打开完整界面                       |

隐私相关开关：

```bash
# 关闭订阅账号发现（也可在 Settings → Privacy → Subscription accounts 关闭）
magpie accounts discovery off

# 单次运行不读取系统钥匙串（macOS Keychain / Linux Secret Service / Windows Credential Manager）
MAGPIE_NO_KEYCHAIN=1 magpie

# 单次运行关闭账号发现，不修改已保存设置
MAGPIE_NO_ACCOUNTS=1 magpie
```

## 七、与 CC Switch 的定位差异（附 Star 数据核对）

### Star 数量先核对清楚

2026-12-18 从 GitHub 仓库页面抓取的公开数据：

| 仓库                                                            | Star 数 | 创建时间   |
| --------------------------------------------------------------- | ------- | ---------- |
| [yetone/magpie](https://github.com/yetone/magpie)               | 50,089  | 2026-09-23 |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 162,306 | 2025-08-04 |

按 Star 总量计算，**Magpie 目前并没有超过 CC Switch**；CC Switch 上线更早、积累的 Star 更多。Magpie 的特点是上线约三个月即达到 5 万 Star，增长斜率陡峭，社区讨论集中在“本地网关池化”这条路线上。Star 数会随时间变化，引用时请以仓库页面当日数据为准。

### 核心差异

| 维度       | CC Switch                                                                      | Magpie                                                                         |
| ---------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| 核心定位   | 桌面端配置管理台：把供应商 Key 和 Endpoint 写进各 Agent 的配置文件，点按钮切换 | 本机网关：所有 Agent 连接同一网关，由网关按模型、分组和策略路由上游            |
| 请求路径   | Direct 模式下 Agent 直连供应商；后续版本提供本地路由与聚合模式                 | 请求统一经过 `127.0.0.1:3425`，网关在 OpenAI / Anthropic / Gemini 协议之间互译 |
| 订阅复用   | 以单个工具内的供应商配置切换为主                                               | 跨 Agent 池化订阅与账号，配额耗尽自动故障转移                                  |
| 扩展方式   | 管理 MCP、Skills、Prompts 与会话                                               | 插件 + 网关中间件（请求改写、流式事件、响应钩子）                              |
| 成本与隐私 | 用量统计；配置与 Key 存本地 SQLite                                             | 用量成本与配额窗口视图；端上脱敏 + 可审计的 Masking 记录                       |
| 适合人群   | 主要在少量 CLI 之间切换供应商，偏好图形界面改配置                              | 同时使用多个 Agent、多个订阅或多个账号，需要统一路由和资源池化                 |

### Magpie 热度走高的主要原因

1. **从“改配置”升级为“网关基础设施”**：Agent 不再关心背后是哪个上游，Magpie 统一调度、路由和轮换，Agent 与供应商解耦。
2. **订阅跨工具复用**：一份 Claude、ChatGPT 或 Copilot 订阅可以供给多个 Agent，减少为每个工具重复购买额度。
3. **协议互译保留完整能力**：流式输出、工具调用和推理内容随协议翻译一起保留，不同协议的 Agent 可以共享同一批模型。
4. **故障转移对额度受限用户价值直接**：一个账号用尽后自动切到下一个供应商或账号，Agent 侧不感知 429 报错。
5. **网关层补齐安全与可观测能力**：脱敏审计、成本配额视图、路由决策追踪、插件中间件形成完整闭环。
6. **覆盖面广**：README 列出 Claude Code、Codex、Gemini CLI、OpenCode、Cline、Cursor CLI、GitHub Copilot、Kimi Code、Qwen Code 等 80 余个 Agent，并提供跨平台、Docker、Termux 部署。

需要注意：CC Switch 也在演进本地路由和聚合模式，二者并非只能二选一；Magpie 支持从 CC Switch、Claude Code、Codex 和 Alma 导入已有供应商配置。

## 八、适用与不适用场景

**适合使用 Magpie：**

- 同时运行两个及以上 Agent，希望共享订阅和 Key；
- 有多个供应商账号，需要配额耗尽时自动切换；
- 想按任务类型分配模型（复杂任务走强模型，简单问答走便宜模型）；
- 需要统一查看各会话的 Token、成本和配额占用；
- 希望在网关层做请求改写、模型映射或统一系统提示词。

**收益有限或需要权衡：**

- 只用一个 Agent、且一直使用官方订阅，没有跨工具复用需求；
- 不希望在本机常驻一个网关进程；
- 对读取 Agent 登录态比较敏感——可关闭订阅账号发现和钥匙串读取后再使用；
- 首次使用需要理解 Provider、路由分组、Profile 等概念，相比“点一下切换配置”存在一定学习成本。

## 九、注意事项

- Masking 默认关闭；开启前确认哪些字段需要掩码，需要分析密钥本身的任务把对应值加入 Never mask。
- 订阅发现关闭方式：**Settings → Privacy → Subscription accounts**，或执行 `magpie accounts discovery off`；`MAGPIE_NO_ACCOUNTS=1` 仅对单次运行生效，`MAGPIE_NO_KEYCHAIN=1` 只跳过系统钥匙串读取。
- 官方仓库不接收外部 Pull Request，问题与功能反馈通过 Discord 提交。
- 预设供应商、支持 Agent 列表和 CLI 参数会随版本更新，使用前以官方 README 与 Reference 文档为准。

## 参考来源

- GitHub 仓库与 README：<https://github.com/yetone/magpie>
- 官网与快速上手：<https://usemagpie.ai/> · <https://usemagpie.ai/docs/start>
- CLI 与 Agent 参考：<https://github.com/yetone/magpie/blob/main/docs/reference.md>
- CC Switch 官方文档：<https://ccswitch.io/>
- 对比分析：<https://qcode.cc/en/magpie-vs-cc-switch>
- 博客参考：<https://www.cnblogs.com/12lisu/p/23671038>
