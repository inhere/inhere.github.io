+++
title = "🛰️ gofer"
description = "Run Claude Code, Codex, ACP agents or plain commands as tracked, reviewable jobs on your own machines"
weight = 1

[taxonomies]
tags = ["golang", "ai-agent", "claude-code", "codex", "self-hosted"]

[extra]
+++

**gofer** runs Claude Code, Codex, [Suga](https://github.com/inhere/suga), ACP agents or plain commands as tracked, reviewable jobs on every machine you own, with no cloud in between. One Go binary with a built-in web console, MIT licensed.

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

## Features

- **Jobs**: run Claude Code, Codex, ACP agents or plain commands as tracked jobs, with logs, diff, commits, token usage, timeouts, retries and resume in the same agent session.
- **Parallel worktrees**: each job can get its own git worktree and branch, then merge back with one command; a conflict aborts cleanly.
- **Review**: jobs stop at "Needs review" with the report, commits, diff and verify output on one panel; accept to merge, or reject with a reason and the agent follows up.
- **Approvals**: hold a job until a person approves it, and gate an ACP agent's edit and execute calls behind a human while read-only tools pass.
- **Plans and workflows**: todos with dependencies dispatch themselves when the previous one finishes; one task can fan out to several agents so you pick the best result.
- **Sessions and relay**: register your terminal Claude Code / Codex sessions, follow and answer them from the web workbench or a phone, and send messages into them.
- **Mail**: sessions and jobs write to each other by address (`session:` / `topic:` / `job:`), with urgent letters, broadcasts and bounces.
- **Guest chat**: invite an agent from another server into one of your sessions with a one-time link; it can only exchange messages and text attachments.
- **Today and work items**: one queue for everything waiting on you, plus long-running work items that keep the goal, next step and blocker, with sessions reporting into them.
- **Tracker and memory in the repository**: issues and agent memories live in `.gofer/tracker`, searchable across projects on the web and injected into sessions when relevant.
- **Workers**: other machines and containers dial in as workers with no inbound port, and the whole fleet, any OS or architecture, upgrades from the console.
- **Schedules**: cron or one-off jobs with parameters, and a run-now button on the web.
- **Web console**: desktop and phone layouts, Chinese and English, light and dark themes, desktop and Web Push notifications, installable as a PWA.
- **Access and security**: token-based callers with permission ceilings, per-project admission rules, and secrets masked in logs and config views.
- **Entry points**: the CLI, HTTP API, MCP server, session hooks and web console all work on the same jobs.

How it fits together: every entry point talks to one server, jobs start agents on the server host or on a worker, and changes land on each job's own worktree branch.

![gofer architecture: entry points, server, runners, workers and agents](/img/blog/gofer-architecture.en.svg)

## Every change waits for your review

A job can run in its own git worktree and branch, and stops at "Needs review" with the agent's report, commits, diff, acceptance criteria and self-checks on one panel. Accept it and it merges back into the base branch; reject it with a reason and the agent picks up your notes and tries again.

![The review panel: report, acceptance criteria and "Accept and merge"](/img/projects/gofer/review.png)

![The Diff tab: scope check and the full diff](/img/projects/gofer/diff.png)

The states a job passes through; "Needs review" is the step where you accept or reject it:

[![gofer job lifecycle](/img/blog/gofer-job-lifecycle.en.svg)](/img/blog/gofer-job-lifecycle.en.svg)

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
