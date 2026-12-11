+++
title = "🛰️ gofer"
description = "Run Claude Code, Codex, ACP agents or plain commands as tracked, reviewable jobs on your own machines"
weight = 1

[taxonomies]
tags = ["golang", "ai-agent", "claude-code", "codex", "self-hosted"]

[extra]
+++

**gofer** runs Claude Code, Codex, ACP agents or plain commands as tracked, reviewable jobs on every machine you own, with no cloud in between. One Go binary with a built-in web console, MIT licensed.

> [!TIP]
> - GitHub: [github.com/inhere/gofer](https://github.com/inhere/gofer)
> - Getting started: [docs/guide/en/getting-started.md](https://github.com/inhere/gofer/blob/main/docs/guide/en/getting-started.md)
> - Changelog (Chinese): [CHANGELOG](https://github.com/inhere/gofer/blob/main/CHANGELOG.md)

![Today: everything waiting for your decision in one queue](/img/projects/gofer/today.png)

## Install

```bash
eget install inhere/gofer      # or a GitHub Releases archive
gofer init server              # writes ~/.config/gofer/config.yaml
export GOFER_TOKEN=change-me   # the config reads the token from here
gofer serve                    # console at http://<server>:8765/
```

Adding a project, running your first job and joining a second machine as a worker are in [getting started](https://github.com/inhere/gofer/blob/main/docs/guide/en/getting-started.md).

## Every change waits for your review

A job can run in its own git worktree and branch, and stops at "Needs review" with the agent's report, commits, diff, acceptance criteria and self-checks on one panel. Accept it and it merges back into the base branch; reject it with a reason and the agent picks up your notes and tries again.

![The review panel: report, acceptance criteria and "Accept and merge"](/img/projects/gofer/review.png)

![The Diff tab: scope check and the full diff](/img/projects/gofer/diff.png)

## One server, many workers

Workers on your other machines and containers dial in to the server, so you never open an inbound port. A job can target a specific machine, and the whole fleet upgrades from the console, on Windows, Linux or macOS.

## Terminal sessions, answered from your phone

Hooks register the Claude Code and Codex sessions you already work in. The web workbench shows where each one is and where it stopped; when an agent waits for you, reply from the browser or your phone.

![The workbench: sessions and their conversation](/img/projects/gofer/workbench.png)

## Plans that dispatch the next step

Break work into todos with dependencies. When one finishes, the next is handed to the agent and machine you assigned. The board shows where every item is.

![Plan board](/img/projects/gofer/plan-board.png)

## One place for what needs you

The Today page gathers pending approvals, reviews, sessions waiting for a reply and blocked work items into one queue, on desktop and phone. Long-running work items keep the goal, the next step and the blocker, and sessions report progress into them.

![Work items](/img/projects/gofer/work.png)

<img src="/img/projects/gofer/today-phone.png" alt="Today on a phone" width="300">

## No model, no vendor lock-in

gofer embeds no agent and binds no model provider; it launches and supervises the CLIs you already have. The CLI, HTTP API, MCP server, session hooks and web console all reach the same jobs.

It is built for one developer or a small team that trusts each other: access is token based, and a job runs with the permissions of the gofer process that executes it. It is not a hosted service, a CI/CD system, a sandbox or a multi-tenant platform.

## Status

0.x, in daily use by its author. Minor versions may still change interfaces; [stability](https://github.com/inhere/gofer/blob/main/docs/guide/en/stability.md) lists what you can rely on.
