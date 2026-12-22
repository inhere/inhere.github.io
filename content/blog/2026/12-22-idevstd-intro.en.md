---
title: "Stop memorizing slash commands: idevstd, auto-routed standards and lint for AI coding agents"
date: 2026-12-22T16:20:00
taxonomies:
  tags: [idevstd, ai-agent, claude-code, codex, cursor, lint, workflow, open-source]
slug: idevstd-intro
extra:
  social_media_card: "img/blog/idevstd-intro-poster.png"
---

`idevstd` (`inhere-dev-standards`) is central development-standards infrastructure for AI coding agents: **it keeps rules and workflow skills in one source of truth, loads only the delta needed for each task, turns rules into executable lint and Git gates, and syncs across 8 major agent directories from a single Go binary**.

- **Auto-routed workflows with no manual `/commands`**: once a workspace is bound, the agent loads the matching rules and triggers the right skill based on task type and scope. Small fixes go straight to code and tests, while larger changes enter pre-design grilling, design, planning and human gates without asking you to memorize slash commands.
- **Semantic `FULL | REUSED | DELTA` loading**: rule bodies stay in the central runtime. Follow-up calls in the same session reuse the loaded snapshot (`REUSED`, 0 bytes re-read) or read only the changed sections (`DELTA`), verified by `payload_sha256` and `session_fingerprint`.
- **Rules as lint and Git hooks**: declarative `idevstd-check` JSON blocks sit directly under Markdown rules, covering Go file limits, thin entrypoints, dropped write errors, commit style, document structure and high-confidence private-key or secret prefixes, wired into `pre-commit` and `commit-msg` via `idevstd hooks install --git`.
- **Single-version sync across 8 agents and external rule packs**: one `~/.idevstd/runtime/` lives on disk while the Go installer syncs 4 self-contained skills to `.agents`, `.claude`, `.codex`, `.cursor`, `.kimi-code`, `.suga`, `.pi` and `.gemini`. Domain and team rules stay in separate rule-pack repositories composed as `<pack>:<profile>`.

![idevstd: single source of rules, semantic DELTA load, auto-routed skills and rules-as-lint synced to 8 AI agents](/img/blog/idevstd-intro-poster.png)

<!-- more -->

`idevstd` ships as a single Go binary with an embedded runtime. It requires `git` and Python 3.11+, is MIT licensed, and supports Linux (amd64 / arm64), macOS (amd64 / arm64) and Windows (amd64). Current release: `v2.1.1`.

- Repository: [github.com/inhere/idev-standards](https://github.com/inhere/idev-standards)
- Releases: [releases/latest](https://github.com/inhere/idev-standards/releases/latest)
- Docs: [README.en.md](https://github.com/inhere/idev-standards/blob/main/README.en.md) · [中文 README](https://github.com/inhere/idev-standards/blob/main/README.md) · [CHANGELOG.md](https://github.com/inhere/idev-standards/blob/main/CHANGELOG.md)

## Install

Download the archive for your platform (with `checksums.txt`) from [GitHub Releases](https://github.com/inhere/idev-standards/releases), or install with [`inherelab/eget`](https://github.com/inherelab/eget):

```bash
eget i --add inhere/idev-standards
idevstd version
# Example output: idevstd 2.1.1 (d343aef) embedded=2.1.1@d343aef9
```

`go install github.com/inhere/idev-standards/cmd/idevstd@latest` builds a router-only binary without the embedded runtime (`embedded=none`). For daily use, download the prebuilt Release archive.

## Quick start

Once `idevstd` is on `PATH`, you can ask Claude Code, Codex or Cursor directly to initialize and configure `idevstd` for the workspace instead of running setup commands by hand.

Running setup manually takes four commands:

```bash
# 1. Once per machine: create ~/.idevstd, unpack the embedded runtime, sync 4 skills to agent dirs
idevstd setup

# 2. Inside a repository: bind a profile (previews by default; --yes writes a versionless standards.json)
cd <workspace>
idevstd init --profile go-tools --yes

# 3. Install Git pre-commit / commit-msg rule gates (optional)
idevstd hooks install --git

# 4. Run diagnostics across environment, runtime, rule packs, agent skills and the workspace
idevstd check --workspace .
```

When a command fails, the single-line JSON error includes a `next` field with the recovery command to run.

## Demo

Run a semantic load and diagnostics inside a bound repository:

```bash
idevstd load --workspace . --task implement --agent claude --consumer-mode --delivery semantic
idevstd check --workspace .
```

`idevstd load` returns a short receipt (at most 1,024 UTF-8 bytes) and a single `payload.md` path. Reusing `delivery_id` later in the same session returns `REUSED` (0 bytes re-read) or `DELTA` (only added and removed sections):

```json
{"binding_status":"BOUND","delivery_id":"s2:...","payload_path":"tmp/idev-std/d/.../payload.md","payload_sha256":"sha256:...","session_fingerprint":"s2:...","status":"FULL"}
```

`idevstd check` reports `OK`, `WARN` or `FAIL` item by item:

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

## Four auto-routed workflow skills

`idevstd init` writes a short managed bootstrap block into `AGENTS.md` and `CLAUDE.md` instead of pasting long rulebooks or templates into base context. During normal conversation, the agent triggers the matching self-contained skill automatically without manual `/commands`:

| Skill | Auto-trigger scenario | Responsibilities |
|---|---|---|
| `inhere-load-standards` | Entering a workspace, init, diagnostics | Binding probe (`BOUND` / `UNBOUND`), strict resolution, semantic DELTA loading and troubleshooting |
| `inhere-doc-workflow` | Design, plan, review, runbook | Runs 2 to 3 rounds of focused multiple-choice **Pre-design Grill** when requirements are unclear; uses lean templates, runs document validators and stops at human gates |
| `inhere-run-supmode` | Explicit request to execute an approved multi-stage plan | Prefers `SUPERVISED_DELEGATION` (supervisor dispatches isolated clean-context subagents per task, verifies independently and commits atomically) with **Verification Before Completion** |
| `inhere-create-handoff` | Pausing, switching sessions or handoff | Writes a redacted, compact recovery handoff |

Small edits (at most 3 files, 100 business logic lines, and no interface, schema, security or external action changes) take the Quick path directly to fix and test without creating design or plan files. Larger changes flow through design, human gate, plan, human gate and staged execution.

## Single source of truth and semantic delta loading

Rule bodies live only under `~/.idevstd/runtime/plugins/inhere-dev-standards/references/`. A repository's `standards.json` declares intent without duplicating rule text or pinning versions:

```json
{
  "$schema": "inhere-dev-standards://workspace-manifest/v1",
  "profiles": ["go-tools"],
  "local_context": ["workspace.md"],
  "exceptions": []
}
```

The resolver selects modules by `--task` (`explain`, `diagnose`, `bugfix`, `design`, `plan`, `implement`, `test`, `review`, `git`, `database`, `deploy`, `hardware`, `handoff`, `unknown`). Before each mutating stage, `idevstd resolve --response verify` checks `session_fingerprint` and `resolution_scope_digest` to catch rule drift.

## Rules as lint and Git gates

Inside IDEV-STD rule files, any Markdown rule can include a declarative `idevstd-check` JSON block so the rule text and its lint definition live together. The engine supports `max_lines`, `forbid_pattern`, `commit_message` and `command` checks with no external linter required.

For `GR104` (keep a single Go file within 1,000 lines), the rule section carries a `json idevstd-check` block:

```json
{"kind":"max_lines","files":["**/*.go"],"params":{"max":1000},"level":"error","fix":"Split the file by responsibility"}
```

Built-in core checks include:

- `GR104` / `GR107` / `GR109`: Go file line limit, thin `cmd/*/main.go` entrypoints, and flagging `_ =` calls that discard write errors.
- `SR1206`: Conventional Commits message format check.
- `SR1103`: Design and plan document revision table, required sections and relative link checks.
- `SR1301`: High-confidence PEM private-key headers and cloud or GitHub token prefixes (excludes tests and docs by default).

Each check carries `examples.pass` and `examples.fail` fixtures verified by `idevstd lint --self-test`. Repositories can add project-specific `LR` rules in `.idevstd/local-rules.md` or record time-bounded `exceptions` with a `review_after` date in `standards.json`.

## Single-version sync to 8 agents and external rule packs

Global state lives under `~/.idevstd/` (overridable via `IDEV_STD_HOME`):

- `runtime/`: one latest core copy, replaced atomically on update.
- `packs/<name>/`: one latest copy per registered rule pack.
- `config.json`: stores `runtime_root`, `python`, `core.source`, `packs.<name>.source` and `skills.targets`.

`idevstd skills sync` copies the 4 self-contained skills into target agent directories (`.agents/skills`, `.claude/skills` and `.codex/skills` by default, plus `.cursor/skills`, `.kimi-code/skills`, `.suga/skills`, `.pi/skills` and `.gemini/skills` whenever those agent directories exist). Each target tracks managed files and `sha256` hashes in `.idevstd-skills.json` and leaves unrelated user skills untouched. Updating takes one command:

```bash
idevstd update          # update runtime, registered rule packs and all agent skills at once
idevstd skills verify   # verify per-file hashes across every target directory
```

Domain and team rules (backend services, databases, middleware, deployment) stay out of the core repository in separate Git rule packs (`rule-pack.json` plus `references/`) and compose as `<pack>:<profile>`:

```bash
idevstd setup --pack <rule-pack-git-url>
idevstd init --profile go-tools --profile <pack>:<profile> --yes
```

In containers, mount host `~/.idevstd/runtime` (and optionally `packs`) read-only and set `IDEV_STD_RUNTIME_ROOT`; run updates on the host.

## Comparison with similar tools

Existing open-source tools on GitHub focus on different parts of the problem:

| Tool / Category | Strengths | Trade-offs vs. `idevstd` |
|---|---|---|
| [`rulesync`](https://github.com/dyoshikawa/rulesync) / `ai-rules-sync` / `agentsync` | Sync a single rule file into configs for 20+ coding tools with minimal setup | Static file distribution; no task-scoped DELTA loading, rules-as-lint or workflow gates |
| `SKM` / `gh skill` | Install and sync community `SKILL.md` packages across multiple agents | General skill package managers; do not ship a standards framework, workspace profiles or code lint |
| [`GitHub Spec Kit`](https://github.com/github/spec-kit) / [`OpenSpec`](https://github.com/Fission-AI/OpenSpec) | Detailed `spec / proposal / design / tasks` lifecycle for individual changes | Driven mostly by manual `/commands` per phase; `idevstd` focuses on cross-repo rule truth, automatic routing and lint gates, so they complement each other |
| [`Superpowers`](https://github.com/obra/superpowers) / `GSD` / `grill-me` | Clear methodologies for brainstorming, TDD, subagent orchestration and requirement grilling | Prompt-level conventions that often require manual invocation; `idevstd` adopts pre-design grilling, clean-context delegation and verification before completion backed by schemas and lint |
| **`idevstd`** | Single rule source + semantic DELTA loading + 4 auto-routed workflow skills (no manual `/commands`) + declarative lint and Git gates + external rule packs + native 8-agent sync | Requires local `git` and Python 3.11+; best suited for developers and small teams who want shared standards checked into version control |
