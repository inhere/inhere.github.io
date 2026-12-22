---
title: 不必手敲一堆 / 命令：idevstd，一套自动路由、自带 Lint 的 AI 编程规范基础设施
date: 2026-12-22T16:20:00
taxonomies:
  tags: [idevstd, ai-agent, claude-code, codex, cursor, lint, workflow, open-source]
slug: idevstd-intro
extra:
  social_media_card: "img/blog/idevstd-intro-poster.png"
---

`idevstd`（`inhere-dev-standards`）是一套面向 AI 编码 Agent 的中央开发规范基础设施：**用单一真源维护规则与场景工作流，按任务语义增量加载上下文，将规则直接变成可执行的 Lint 与 Git 门禁，并通过单个 Go 二进制同步到 8 大主流 Agent 目录**。

- **无需手动 `/命令`，按场景自动路由**：工作区绑定后，Agent 按任务类型和改动规模自动加载规则并路由对应的场景 Skill。小改动直接修完验证，复杂需求自动进入前置澄清、设计、计划与人工 Gate，不必记一堆斜杠命令。
- **语义 `FULL | REUSED | DELTA` 加载**：规则正文只存在中央 runtime 里，会话首次加载后通过 `payload_sha256` 与 `session_fingerprint` 复用或按差集补读，不再每轮对话重灌全文。
- **规则即 Lint 与 Git 自动门禁**：Markdown 规则下方直接写声明式 `idevstd-check` JSON 块，覆盖 Go 文件规模、入口薄、写入错误处理、Commit 风格、文档结构与高置信私钥/密钥扫描，经 `idevstd hooks install --git` 接到提交前检查。
- **单版本直装 8 大 Agent 与外部规则包**：本机只留一份 `~/.idevstd/runtime/`，Go 原生把 4 个自包含 Skill 同步到 `.agents`、`.claude`、`.codex`、`.cursor`、`.kimi-code`、`.suga`、`.pi`、`.gemini`；领域与团队规范放独立规则包，按 `<pack>:<profile>` 组合。

![idevstd：单一规则真源、语义 DELTA 加载、自动路由 Skill 与规则即 Lint，一键同步至 8 大 AI Agent](/img/blog/idevstd-intro-poster.png)

<!-- more -->

`idevstd` 以带内嵌 runtime 的单个 Go 二进制分发，运行依赖 `git` 与 Python 3.11+，MIT 协议，支持 Linux（amd64 / arm64）、macOS（amd64 / arm64）与 Windows（amd64），当前版本 `v2.1.1`。

- 仓库：[github.com/inhere/idev-standards](https://github.com/inhere/idev-standards)
- 发布页：[releases/latest](https://github.com/inhere/idev-standards/releases/latest)
- 文档：[README.md](https://github.com/inhere/idev-standards/blob/main/README.md) · [English README](https://github.com/inhere/idev-standards/blob/main/README.en.md) · [CHANGELOG.md](https://github.com/inhere/idev-standards/blob/main/CHANGELOG.md)

## 快速安装

从 [GitHub Releases](https://github.com/inhere/idev-standards/releases) 下载对应平台的压缩包（附 `checksums.txt`），或用 [`inherelab/eget`](https://github.com/inherelab/eget) 安装：

```bash
eget i --add inhere/idev-standards
idevstd version
# 输出示例：idevstd 2.1.1 (d343aef) embedded=2.1.1@d343aef9
```

`go install github.com/inhere/idev-standards/cmd/idevstd@latest` 只会编出不含内嵌 runtime 的路由壳（`embedded=none`），日常使用选 Release 压缩包即可。

## 快速开始

把 `idevstd` 放到 `PATH` 里之后，可以直接在 Claude Code、Codex、Cursor 等会话里让 Agent 自己初始化并配置 `idevstd`，不用手工逐条敲命令。

手工跑也只有四步：

```bash
# 1. 每台机器一次：初始化 ~/.idevstd、解压内嵌 runtime、同步 4 个 Skill 到各 Agent 目录
idevstd setup

# 2. 进入目标仓库，绑定 Profile（默认预览，加 --yes 直接写入无版本 pin 的 standards.json）
cd <workspace>
idevstd init --profile go-tools --yes

# 3. 接入 Git pre-commit / commit-msg 规则门禁（可选）
idevstd hooks install --git

# 4. 逐项自检环境、runtime、规则包、各 Agent Skills 与当前工作区
idevstd check --workspace .
```

出错时，单行 JSON 输出里的 `next` 字段直接给出下一步恢复命令。

## 演示

在已绑定的仓库里跑一次语义加载和自检：

```bash
idevstd load --workspace . --task implement --agent claude --consumer-mode --delivery semantic
idevstd check --workspace .
```

`idevstd load` 返回不超过 1,024 UTF-8 字节的短 receipt 和单一 `payload.md` 路径；同会话带上 `delivery_id` 再次请求时返回 `REUSED`（重读 0 字节）或 `DELTA`（只读增删差集）：

```json
{"binding_status":"BOUND","delivery_id":"s2:...","payload_path":"tmp/idev-std/d/.../payload.md","payload_sha256":"sha256:...","session_fingerprint":"s2:...","status":"FULL"}
```

`idevstd check` 逐项输出 `OK` / `WARN` / `FAIL`：

```text
[OK  ] idevstd          idevstd 2.1.1 (d343aef) embedded=2.1.1@d343aef9
[OK  ] git              git is on PATH
[OK  ] config           ~/.idevstd/config.json
[OK  ] python           Python 3.12+
[OK  ] runtime          ~/.idevstd/runtime
[OK  ] skill:agents     ~/.agents/skills
[OK  ] skill:claude     ~/.claude/skills
[OK  ] skill:codex      ~/.codex/skills
[OK  ] workspace        <workspace>/standards.json
check: OK
```

## 按场景自动路由的 4 个工作流 Skill

`idevstd init` 只在仓库的 `AGENTS.md` 与 `CLAUDE.md` 里写一段很短的受管引导块，不把长篇规则或模板塞进常驻上下文。对话过程中，Agent 按任务类型和规模自动触发对应的自包含 Skill，不用手动敲 `/命令`：

| Skill | 自动触发场景 | 核心职责 |
|---|---|---|
| `inhere-load-standards` | 进入工作区、初始化、诊断 | 绑定探测（`BOUND` / `UNBOUND`）、严格解析、语义 DELTA 加载与环境排障 |
| `inhere-doc-workflow` | 设计、计划、评审、Runbook | 需求模糊时先做 2–3 轮选择题式 **前置澄清（Pre-design Grill）**；生成精简模板并跑文档 validator，停在人工 Gate |
| `inhere-run-supmode` | 明确请求执行已批准的多阶段计划 | 推荐 `SUPERVISED_DELEGATION`（Supervisor 拆派干净上下文子 Agent 逐任务隔离执行、独立验收与原子提交），并在标记完成前强制 **完成前黑盒核对** |
| `inhere-create-handoff` | 暂停、换会话或交接 | 生成已脱敏、可恢复的精简交接记录 |

小改动（不超过 3 个文件、100 行业务代码且不触及接口、Schema、安全或外部动作）走 Quick 路径直接修改并验证，不建设计或计划文档；中大型改动自动进入设计 → 人工 Gate → 计划 → 人工 Gate → 分阶段实施。

## 规则单一真源与语义增量加载

规则正文只在 `~/.idevstd/runtime/plugins/inhere-dev-standards/references/` 维护。业务仓库的 `standards.json` 只写选用哪些 Profile，不复制正文，也不 pin 版本号：

```json
{
  "$schema": "inhere-dev-standards://workspace-manifest/v1",
  "profiles": ["go-tools"],
  "local_context": ["workspace.md"],
  "exceptions": []
}
```

解析器按 `--task`（`explain`、`diagnose`、`bugfix`、`design`、`plan`、`implement`、`test`、`review`、`git`、`database`、`deploy`、`hardware`、`handoff`、`unknown`）只挑出对应模块；每个改动阶段前通过 `idevstd resolve --response verify` 核对 `session_fingerprint` 与 `resolution_scope_digest`，避免规则中途漂移。

## 规则即 Lint 与 Git 自动门禁

在 IDEV-STD 的规则文档里，Markdown 章节下面可以直接附带声明式 `idevstd-check` JSON 块，规则正文和 Lint 定义写在一起。引擎内置 `max_lines`、`forbid_pattern`、`commit_message`、`command` 四种检查，不依赖外部 linter：

以 `GR104`（单个 Go 文件不超过 1000 行）为例，规则章节下直接写一个 `json idevstd-check` 代码块：

```json
{"kind":"max_lines","files":["**/*.go"],"params":{"max":1000},"level":"error","fix":"按职责拆分文件"}
```

核心规则自带几类低误报检查：

- `GR104` / `GR107` / `GR109`：Go 单文件行数上限、`cmd/*/main.go` 入口薄、禁止 `_ =` 吞掉写入错误。
- `SR1206`：Conventional Commits 提交信息格式校验。
- `SR1103`：设计/计划文档修订表、结构与相对链接检查。
- `SR1301`：高置信 PEM 私钥头与云/GitHub 密钥前缀拦截（自动排除测试与文档目录）。

每条检查自带 `examples.pass` / `examples.fail` 样例，运行 `idevstd lint --self-test` 就能验证规则本身。业务仓库还能通过 `.idevstd/local-rules.md` 追加仓库专属 `LR` 规则，或在 `standards.json` 中写带 `review_after` 到期日的 `exceptions` 豁免。

## 单版本直装 8 大 Agent 与外部规则包

本机全局目录在 `~/.idevstd/`（可用 `IDEV_STD_HOME` 覆盖）：

- `runtime/`：单一最新核心副本，更新时整目录原子替换。
- `packs/<name>/`：每个外部规则包一份最新副本。
- `config.json`：保存 `runtime_root`、`python`、`core.source`、`packs.<name>.source`、`skills.targets`。

`idevstd skills sync` 把 4 个自包含 Skill 物理复制到目标 Agent 目录（默认必装 `.agents/skills`、`.claude/skills`、`.codex/skills`，目录已存在时自动纳入 `.cursor/skills`、`.kimi-code/skills`、`.suga/skills`、`.pi/skills`、`.gemini/skills`），并用 `.idevstd-skills.json` 记录受管文件与 `sha256`，不碰用户自己的其他 Skill。日常更新一条命令就行：

```bash
idevstd update          # 一次更新 runtime、已登记规则包与全部 Agent Skills
idevstd skills verify   # 逐文件核对 hash 一致性
```

领域或团队规范（后端服务、数据库、中间件、部署等）不进核心仓库，放在独立的规则包 Git 仓库里（包含 `rule-pack.json` 与 `references/`），按 `<pack>:<profile>` 组合使用：

```bash
idevstd setup --pack <rule-pack-git-url>
idevstd init --profile go-tools --profile <pack>:<profile> --yes
```

容器环境只要把宿主 `~/.idevstd/runtime`（以及可选的 `packs`）只读挂载进容器并设 `IDEV_STD_RUNTIME_ROOT` 就能用，更新统一在宿主机执行。

## 和同类工具比

同类工具各有长处：

| 工具 / 类别 | 主要长处 | 与 `idevstd` 的差异与取舍 |
|---|---|---|
| [`rulesync`](https://github.com/dyoshikawa/rulesync) / `ai-rules-sync` / `agentsync` | 擅长把同一份规则文本同步到 20+ 种编码工具的配置文件，上手轻 | 偏静态文件分发，不带按任务语义 DELTA 加载、规则即 Lint 或工作流门禁 |
| `SKM` / `gh skill` | 擅长跨多 Agent 安装与同步社区第三方 `SKILL.md` | 定位是通用 Skill 包管理，不内置规范体系、工作区 Profile 绑定或代码 Lint |
| [`GitHub Spec Kit`](https://github.com/github/spec-kit) / [`OpenSpec`](https://github.com/Fission-AI/OpenSpec) | 围绕单个变更的 `spec / proposal / design / tasks` 生命周期做得很细 | 多靠手工 `/命令` 逐阶段驱动；`idevstd` 侧重跨仓规则真源、自动路由与硬性 Lint，两者可互补 |
| [`Superpowers`](https://github.com/obra/superpowers) / `GSD` / `grill-me` | 头脑风暴、TDD、子 Agent 编排和需求澄清的方法论清晰 | 约束偏 Prompt 约定且常需手动调用命令；`idevstd` 吸收了前置澄清、干净上下文委派与完成前黑盒核对，并用 schema 和 Lint 落地 |
| **`idevstd`** | 单一规则真源 + 语义 DELTA 加载 + 自动触发的 4 个场景 Skill（不必手敲 `/命令`）+ 声明式 Lint 与 Git 门禁 + 外部规则包 + 8 大 Agent 直装 | 代价是本机需要 `git` 与 Python 3.11+，更适合愿意把团队规范沉淀到版本库里的开发者与小团队 |
