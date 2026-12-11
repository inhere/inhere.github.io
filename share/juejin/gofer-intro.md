---
title: 把 Claude Code、Codex 当成可验收的任务来跑：gofer，一个自托管的 agent 控制面
tags: [Go, AI编程, 开源]
published: false
---

这篇是我博客上的 gofer 介绍，原文在 https://inhere.github.io/blog/2026/gofer-intro/ ，这里同步全文。我是 gofer 的作者。

`gofer` 是一个自托管的 agent 控制面：**把 Claude Code、Codex、ACP agent 或普通命令，作为可追踪、可验收的任务，跑在你自己的每一台机器上**，中间不经过任何云服务。

- **任务可验收**：任务跑在独立的 git worktree 和分支里，结束后停在「待验收」，汇报、提交、diff、验收标准在一个面板里看完，通过就合并，不行就写明原因打回。
- **一台 server，多台 worker**：其他机器和容器上的 worker 主动连到 server，不用开入站端口；任务用 `--runner` 指定在哪台机器上跑。
- **终端会话在手机上接**：通过 hook 登记正在用的 Claude Code / Codex 会话，它停下来等人时，在浏览器或手机上直接回复。
- **计划自动往下派**：待办之间可以设依赖，前一项完成，下一项自动派给指定的 agent。

![从待验收打开任务，看 diff，通过并合并到基线](https://inhere.github.io/img/blog/gofer-intro-review-merge.gif)

gofer 是单个 Go 二进制，自带 Web 控制台，MIT 协议，支持 Linux、macOS、Windows。当前是 `0.x`（v0.232），次版本之间接口还可能调整，以 CHANGELOG 为准。

- 仓库：[github.com/inhere/gofer](https://github.com/inhere/gofer)
- 发布页：[releases/latest](https://github.com/inhere/gofer/releases/latest)
- 项目介绍页：[inhere.github.io/projects/gofer/](https://inhere.github.io/projects/gofer/)

## 快速安装

```bash
eget install inhere/gofer      # 或从 Releases 下载对应平台的压缩包
gofer init server              # 生成 ~/.config/gofer/config.yaml
export GOFER_TOKEN=change-me   # Windows：$env:GOFER_TOKEN = "change-me"
gofer serve                    # 控制台 http://<server>:8765/
```

## 快速开始

登记一个项目，跑第一条命令：

```bash
gofer project add <project> --host-path /abs/path/to/<project> \
  --default-agent codex --allow-agent codex --allow-agent claude --allow-agent exec \
  --allow-runner server --allow-exec
gofer job run -p <project> -a exec --title "hello" --sync -- git --version
gofer job logs <id>
```

浏览器打开 `http://<server>:8765/`，粘贴 token，首页「今天」就是所有等你决定的事。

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

![gofer 架构：入口、server、runner、worker 与 agent](https://inhere.github.io/img/blog/gofer-architecture.svg)

## 派给 agent，再像审 PR 一样收回来

常用的方式是把活派给 agent，并要求它做完停下来等验收：

```bash
gofer job run -p <project> -a claude --title "修掉 flaky 测试" \
  --worktree --review --prompt "找出 TestFoo 偶发失败的原因并修复，跑通相关测试"
```

- `--worktree`：任务在独立的 git worktree 和分支里改代码，主 checkout 不动，几个 agent 同时改同一个仓库也不会互相踩。
- `--review`：agent 正常结束后，任务停在「待验收」，不直接算完成。

一个任务从提交到结束的状态流转，「待验收」就是你决定通过还是打回的那一步：

[![gofer 任务状态流转](https://inhere.github.io/img/blog/gofer-job-lifecycle.svg)](https://inhere.github.io/img/blog/gofer-job-lifecycle.svg)

验收时，汇报、提交、diff、验证输出和 token 用量在一个面板里看完：

```bash
gofer job review <id>                     # 终端里一屏看完
gofer job accept <id>                     # 或：gofer job reject <id> --note "…" --resume
```

`reject --resume` 会让 agent 带着原来的会话和你的意见接着改。Web 控制台上同样能做这些操作，「通过并合并到基线」一键完成合并。

## 多台机器，一个控制台

worker 是远程执行器，主动用 WebSocket 连到 server，容器、NAT、家里宽带后面的机器都能接：

```bash
# server 上：登记 worker，拿一次性 token
gofer worker add <worker-id> --project <project>
# 那台机器上：推断目录、探测 agent、写配置、自检，然后后台运行
gofer worker init --server http://<server>:8765 --id <worker-id> --token <一次性 token>
gofer worker -d
```

之后 `--runner <worker-id>` 就能把任务派过去。升级在控制台里一键完成：server 等手上的任务跑完再重启，然后逐台升级 worker，不同系统和架构各取各的包。

## 终端会话也能在手机上接

![gofer 工作台：左边是登记的会话，右边是一个会话的对话和输入框](https://inhere.github.io/img/blog/gofer-intro-workbench.png)

很多活是直接在终端里开着 Claude Code 做的，不派成任务。gofer 可以把这些会话登记起来：

```bash
gofer init hooks --agent all      # 给 Claude Code / Codex 等写入 gofer 的 hook
gofer session relay on            # 会话停下来时，在 Web 上等人回复
```

会话停下来等人拍板时，在浏览器或手机上就能看到它问了什么、直接回复，也能唤醒一个已经停掉的会话。「今天」页把待批准的任务、待回答的问题、待验收的结果、等回复的会话收成一个队列。

对 ACP agent 还可以开审批：改文件、执行命令这类调用要人点头，只读工具直接放行。

<img src="https://inhere.github.io/img/blog/gofer-intro-today-phone.png" alt="手机上的「今天」页：待批准和待验收的任务" width="320">

## 计划、信箱、仓库里的 tracker

单个任务之上还有几层：

- **计划**：把一批活拆成带依赖的待办，前一项完成后一项自动派发；一份任务也可以扇出给几个 agent，对比结果再择优合并。
- **信箱**：会话和任务之间按地址互相写信（`session:` / `topic:` / `job:`），收发双方可以是不同的 agent，也可以在不同的机器上。
- **仓库里的 tracker 与记忆**：issue 和 agent 记下的经验存在仓库里（`.gofer/tracker`），跟着代码走，Web 上可以跨项目搜索，相关时自动注入会话。
- **定时任务**：cron 或一次性，带参数，也能在 Web 上立即跑一次。

CLI、HTTP API、MCP server、会话 hook 和 Web 控制台，操作的是同一批任务。

## 它是什么，不是什么

gofer 由三部分组成：

- **server**（`gofer serve`）：唯一的事实来源。项目和准入规则、任务存储、调度、HTTP API、Web 控制台都在这里，一台机器一个。
- **worker**（`gofer worker`）：其他机器或容器上的执行器，主动连到 server，报告自己有哪些目录、装了哪些 agent，然后在本地跑任务。
- **agent**：真正干活的程序。gofer 不带模型，只启动和监管已经装好的 CLI：`claude`、`codex`、ACP agent，或者一条普通命令。

它**不是** agent，也不是托管服务、CI 系统或沙箱，不做多租户。访问基于 token，任务以执行它的 gofer 进程的权限运行，适合一个人或互相信任的小团队；server 请放在本机、内网或 VPN 里，不要直接暴露到公网。

## 和同类工具比

同类工具各有长处：

- Claude Code 自带的 Remote Control 零配置、有官方手机应用，但只管 Claude，一个进程对应一台机器。
- Conductor 在 Mac 上体验很好，闭源，云端和手机功能收费。
- Superset 和 gofer 最像：桌面应用、多主机、有 iPhone / iPad 应用，许可证是 ELv2。

gofer 的取舍是：MIT，控制面也在自己手里；不绑定 agent 厂商；用 server 加 Web 控制台而不是桌面应用；围绕「把活交出去、再收回来」的验收、审批、计划和信箱做得比较完整。代价是要自己部署一个 server。
