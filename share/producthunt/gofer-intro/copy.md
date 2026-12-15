# Product Hunt copy — gofer (draft)

## Name
gofer

## Tagline (≤ 60 chars)
Run your coding agents as jobs you can review   (46)

Alternatives:
- A self-hosted control plane for your coding agents   (51)
- Track, review and merge what your coding agents do   (51)

## Links
- Website: https://inhere.github.io/en/projects/gofer/
- GitHub: https://github.com/inhere/gofer

## Topics
Developer Tools · Artificial Intelligence · Open Source · GitHub

## Description (≤ 500 chars)
gofer runs Claude Code, Codex, ACP agents or plain commands as tracked jobs inside your real projects, on your own machines. Each job works in its own git worktree and stops for your review: read the report and the diff, then accept and merge or reject with a reason. Live agent sessions register through hooks, so you can answer them from the browser or your phone. Plans chain todos and hand the next one to an agent on any worker. One Go binary, self-hosted, MIT.

## First comment (maker)
Hi Product Hunt!

gofer is a single Go binary that turns coding agents into jobs you can follow and review.

- **Jobs, not terminals**: submit work to Claude Code, Codex, an ACP agent or a shell command, on this machine or a remote worker. Logs, status and results stay in one place.
- **Review before merge**: every job runs in its own git worktree. You get the agent's report, the scope check and the diff, then accept and merge, or reject with a note and let it try again.
- **Today page**: approvals, reviews and blocked work that actually need you, on desktop or phone.
- **Live sessions**: hooks register your interactive Claude Code / Codex sessions, so you can see where each one is and reply when it stops.
- **Plans**: todos with dependencies; finishing one dispatches the next.

It is self-hosted: your code and your agent credentials stay on your machines. Install takes one command, `gofer init server`, `gofer serve`, and your first job.

Feedback on what feels rough is very welcome.

## Gallery (assets in this folder, 2540x1520 = 2x of 1270x760)
1. ph-1-today.png — Your coding agents, as jobs you can track
2. ph-2-review.png — Every change waits for your review
3. ph-3-diff.png — Read the diff, then accept and merge
4. ph-4-workbench.png — Live agent sessions, answered from anywhere
5. ph-5-plan-board.png — Plans that dispatch the next task for you (retake after gofer-x8lu)
