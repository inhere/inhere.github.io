---
title: "gofer: run Claude Code and Codex as reviewable jobs on your own machines"
published: false
tags: go, ai, selfhosted, opensource
canonical_url: https://inhere.github.io/en/blog/2026/gofer-intro/
cover_image: https://inhere.github.io/img/blog/gofer-intro-poster.png
---

*Originally published on [my blog](https://inhere.github.io/en/blog/2026/gofer-intro/). I'm the author of gofer, an MIT-licensed control plane for coding agents.*

`gofer` is a self-hosted control plane for coding agents: **it runs Claude Code, Codex, ACP agents or plain commands as tracked, reviewable jobs on every machine you own**, with no cloud in between.

- **Reviewable jobs**: a job works in its own git worktree and branch, then stops at "Needs review" with the report, commits, diff and acceptance criteria on one panel. Accept it to merge, or reject it with a reason.
- **One server, many workers**: workers on your other machines and containers dial in to the server, so no inbound port is needed; `--runner` picks the machine a job runs on.
- **Terminal sessions, answered from your phone**: hooks register the Claude Code and Codex sessions you already work in; when one stops and waits, reply from the browser or your phone.
- **Plans that dispatch the next step**: todos can depend on each other, and finishing one hands the next to the agent you assigned.

![Open a job that needs review, read the diff, accept and merge it](https://inhere.github.io/img/blog/gofer-intro-review-merge.en.gif)

gofer is a single Go binary with a built-in web console, MIT licensed, for Linux, macOS and Windows. It is at `0.x` (v0.232), and minor versions may still change interfaces; the CHANGELOG is the authority.

- Repository: [github.com/inhere/gofer](https://github.com/inhere/gofer)
- Releases: [releases/latest](https://github.com/inhere/gofer/releases/latest)
- Project page: [inhere.github.io/en/projects/gofer/](https://inhere.github.io/en/projects/gofer/)

## Install

```bash
eget install inhere/gofer      # or the archive for your platform from Releases
gofer init server              # writes ~/.config/gofer/config.yaml
export GOFER_TOKEN=change-me   # Windows: $env:GOFER_TOKEN = "change-me"
gofer serve                    # console at http://<server>:8765/
```

## Quick start

Add a project and run your first command:

```bash
gofer project add <project> --host-path /abs/path/to/<project> \
  --default-agent codex --allow-agent codex --allow-agent claude --allow-agent exec \
  --allow-runner server --allow-exec
gofer job run -p <project> -a exec --title "hello" --sync -- git --version
gofer job logs <id>
```

Open `http://<server>:8765/` and paste the token. The home page, Today, lists everything waiting for your decision.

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

![gofer architecture: entry points, server, runners, workers and agents](https://inhere.github.io/img/blog/gofer-architecture.en.svg)

## Hand work to an agent, review it like a pull request

The usual way is to give the work to an agent and ask it to stop for review when it is done:

```bash
gofer job run -p <project> -a claude --title "Fix the flaky test" \
  --worktree --review --prompt "Find why TestFoo fails intermittently, fix it and run the related tests"
```

- `--worktree`: the job changes code in its own git worktree and branch. Your main checkout stays untouched, and several agents can work on the same repository at once.
- `--review`: when the agent finishes, the job stops at "Needs review" instead of counting as done.

The states a job passes through; "Needs review" is the step where you accept or reject it:

[![gofer job lifecycle](https://inhere.github.io/img/blog/gofer-job-lifecycle.en.svg)](https://inhere.github.io/img/blog/gofer-job-lifecycle.en.svg)

The report, commits, diff, verify output and token usage are on one panel:

```bash
gofer job review <id>                     # everything on one terminal screen
gofer job accept <id>                     # or: gofer job reject <id> --note "…" --resume
```

`reject --resume` lets the agent continue in its original session with your notes. The web console does the same, and "Accept and merge into base" merges in one click.

## Many machines, one console

A worker is a remote executor that dials in to the server over WebSocket, so containers, NAT and home broadband all work:

```bash
# on the server: register the worker and get its one-time token
gofer worker add <worker-id> --project <project>
# on that machine: infer directories, probe agents, write the config, self-check, run in the background
gofer worker init --server http://<server>:8765 --id <worker-id> --token <one-time token>
gofer worker -d
```

From then on `--runner <worker-id>` sends jobs there. Upgrades are one click in the console: the server waits for its running jobs, restarts, then upgrades the workers one by one, each fetching the build for its own OS and architecture.

## Terminal sessions you can answer from your phone

![The gofer workbench: registered sessions on the left, one session's conversation and reply box on the right](https://inhere.github.io/img/blog/gofer-intro-workbench.en.png)

A lot of work happens in a terminal with Claude Code open, not as a job. gofer can register those sessions:

```bash
gofer init hooks --agent all      # write gofer's hooks into Claude Code, Codex and others
gofer session relay on            # when a session stops, wait for a reply on the web
```

When a session stops for a decision, the browser or your phone shows what it asked, and you can reply right there or wake a session that has already stopped. The Today page gathers jobs waiting for approval, open questions, results waiting for review and sessions waiting for a reply into one queue.

ACP agents can also require approval: tool calls that edit files or run commands wait for a person, while read-only tools pass.

<img src="https://inhere.github.io/img/blog/gofer-intro-today-phone.en.png" alt="Today on a phone: jobs waiting for approval and review" width="320">

## Plans, mail and the tracker in your repository

There are a few layers above a single job:

- **Plans**: break a batch of work into todos with dependencies, and each finished item dispatches the next; one task can also fan out to several agents so you compare the results and merge the best.
- **Mail**: sessions and jobs write to each other by address (`session:` / `topic:` / `job:`), even when they are different agents on different machines.
- **Tracker and memory in the repository**: issues and what agents learned live in the repository (`.gofer/tracker`), travel with the code, are searchable across projects on the web, and are injected into sessions when relevant.
- **Schedules**: cron or one-off jobs with parameters, and you can run one now from the web.

The CLI, HTTP API, MCP server, session hooks and web console all work on the same jobs.

## What it is and what it is not

gofer has three parts:

- **server** (`gofer serve`): the single source of truth. Projects and admission rules, the job store, scheduling, the HTTP API and the web console live here, one per machine.
- **worker** (`gofer worker`): an executor on another machine or container. It dials in to the server, reports its directories and installed agents, and runs jobs locally.
- **agent**: the program that does the work. gofer embeds no model; it launches and supervises the CLIs you already have: `claude`, `codex`, ACP agents, or a plain command.

It is **not** an agent, a hosted service, a CI system or a sandbox, and it is not multi-tenant. Access is token based and a job runs with the permissions of the gofer process that executes it. It suits one developer or a small team that trusts each other; keep the server on localhost, your LAN or a VPN rather than the open internet.

## Compared with similar tools

Similar tools each have real strengths:

- Claude Code's built-in Remote Control needs no setup and has an official phone app, but it covers Claude only, one process per machine.
- Conductor feels great on a Mac; it is closed source, and the cloud and phone features are paid.
- Superset is the closest to gofer: a desktop app, several hosts, iPhone and iPad apps, licensed under ELv2.

gofer's trade-offs: MIT, with the control plane in your own hands; no tie to an agent vendor; a server plus web console rather than a desktop app; and a fairly complete flow for handing work out and taking it back: review, approvals, plans and mail. The cost is running a server yourself.
