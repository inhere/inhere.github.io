+++
title = "🛰️ gofer"
description = "把 Claude Code、Codex、ACP agent 或普通命令变成可追踪、可验收的任务，跑在你自己的机器上"
weight = 1

[taxonomies]
tags = ["golang", "ai-agent", "claude-code", "codex", "self-hosted"]

[extra]
+++

**gofer** 把 Claude Code、Codex、[Suga](https://github.com/inhere/suga)、ACP agent 或普通命令变成可追踪、可验收的任务（job），跑在你自己的每一台机器上，中间不经过任何云服务。一个 Go 二进制，自带 Web 控制台，MIT 协议。

> [!TIP]
> - GitHub 仓库：[github.com/inhere/gofer](https://github.com/inhere/gofer)
> - 使用指南：[docs/guide](https://github.com/inhere/gofer/blob/main/docs/guide/README.md)
> - 更新记录：[CHANGELOG](https://github.com/inhere/gofer/blob/main/CHANGELOG.md)

![Today：所有等你决定的事在一个队列里](/img/projects/gofer/today.png)

## 安装

```bash
eget install inhere/gofer      # 或下载 GitHub Releases 压缩包
gofer init server              # 生成 ~/.config/gofer/config.yaml
export GOFER_TOKEN=change-me   # 配置从这里读 token
gofer serve                    # 控制台 http://<server>:8765/
```

登记项目、跑第一个 job、加第二台机器做 worker，见 [README 的完整上手流程](https://github.com/inhere/gofer/blob/main/README.zh-CN.md)。

## 功能特性

- **任务（job）**：Claude Code、Codex、ACP agent 或普通命令都作为任务运行，日志、diff、提交、token 用量、超时、重试都有记录，还能接着同一个 agent 会话续跑。
- **并行 worktree**：每个任务可以有自己的 git worktree 和分支，一条命令合并回来；有冲突就干净地中止。
- **验收**：任务停在「待验收」，汇报、提交、diff、验证输出在一个面板；通过即合并，打回时写明原因，agent 自动接着改。
- **审批**：任务可以先挂起等人批准再执行；ACP agent 改文件、执行命令这类调用要人点头，只读工具直接放行。
- **计划与工作流**：待办之间设依赖，前一项完成自动派发下一项；一份任务可以扇出给几个 agent，对比后择优。
- **会话与传话**：登记终端里的 Claude Code / Codex 会话，在 Web 工作台和手机上跟进、回复，也能往会话里发消息。
- **信箱**：会话和任务之间按地址互相写信（`session:` / `topic:` / `job:`），支持加急、广播和退信。
- **访客对话**：用一次性链接邀请别的 server 上的 agent 进到你的会话，只能收发消息和文本附件。
- **今天与工作项**：所有等你决定的事收成一个队列；长期工作项记录目标、下一步和卡点，会话往里汇报进度。
- **仓库里的 tracker 与记忆**：issue 和 agent 的经验存在仓库的 `.gofer/tracker`，Web 上跨项目搜索，相关时注入会话。
- **多机 worker**：其他机器和容器作为 worker 主动连入，不用开入站端口；任意系统、架构的整组 worker 在控制台一键升级。
- **定时任务**：cron 或一次性，带参数，也能在 Web 上立即跑一次。
- **Web 控制台**：桌面和手机布局，中英文，浅色 / 深色，桌面通知与 Web Push，可装成 PWA。
- **访问与安全**：基于 token 的调用方和权限上限，按项目设准入规则，日志和配置页里的密钥自动打码。
- **多种入口**：CLI、HTTP API、MCP server、会话 hook 和 Web 控制台操作的是同一批任务。

整体结构：入口都连到同一个 server，任务在本机或 worker 上启动 agent，改动落在各自的 worktree 分支里。

![gofer 架构：入口、server、runner、worker 与 agent](/img/blog/gofer-architecture.svg)

## 每个改动先过你这一关

job 可以跑在独立的 git worktree 和分支里，结束后停在「待验收」：agent 的汇报、提交、diff、验收标准和自检结果放在同一个面板。通过就合并回基线；拒绝时写明原因，agent 带着意见接着改。

![验收面板：汇报、验收标准与「通过并合并」](/img/projects/gofer/review.png)

![Diff 页签：范围检查与完整 diff](/img/projects/gofer/diff.png)

一个任务从提交到结束的状态流转，「待验收」就是你决定通过还是打回的那一步：

[![gofer 任务状态流转](/img/blog/gofer-job-lifecycle.svg)](/img/blog/gofer-job-lifecycle.svg)

## 一台 server，多台 worker

其他机器和容器上的 worker 主动连到 server，不用开入站端口。job 可以指定在哪台机器上跑，整组 worker 能在控制台一键升级，Windows、Linux、macOS 都行。

## 终端里的会话，手机上也能回

通过 hook 登记你正在用的 Claude Code / Codex 会话：在 Web 工作台里看每个会话进行到哪、停在哪，agent 停下来等你时，在浏览器或手机上直接回复。

![工作台：会话列表与对话](/img/projects/gofer/workbench.png)

## 计划自己往下派

把一件事拆成带依赖的待办，前一项完成，下一项自动派给指定的 agent 和机器。看板上能看到每一项走到哪一步。

![计划看板](/img/projects/gofer/plan-board.png)

## 等你的事只看一个地方

「今天」页把待批准、待验收、等你回复的会话、被卡住的工作项收成一个队列，桌面和手机都能处理。长期的工作项记录目标、下一步和卡点，会话会往里汇报进度。

![工作项](/img/projects/gofer/work.png)

<img src="/img/projects/gofer/today-phone.png" alt="手机上的今天页" width="300">

## 不绑模型，不绑厂商

gofer 不内置 agent，也不绑定任何模型服务商，只负责启动和看管你已经装好的 CLI。CLI、HTTP API、MCP、会话 hook 和 Web 控制台访问的是同一批 job。

适用场景是一个人或互相信任的小团队：访问基于 token，job 以运行它的 gofer 进程的权限执行。它不是托管服务、不是 CI/CD、不是沙箱，也不是多租户平台。

## 当前状态

0.x 版本，作者每天在用。次版本之间接口仍可能调整，哪些能力已经稳定见 [stability](https://github.com/inhere/gofer/blob/main/docs/guide/stability.md)。
