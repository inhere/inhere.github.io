# Product Hunt forum thread — gofer (draft, before launch on Dec 16)

## Title
How do you review what your coding agents changed before it lands?

Alternative:
- Running several coding agents at once — how do you keep track?

## Body
Hi everyone! I'm the maker of gofer, launching here on Dec 16.

I built it because running several coding agents (Claude Code, Codex, ACP agents) at once got messy for me: sessions in different terminals, changes mixed into my working copy, and no clear point where I decided "yes, keep this".

gofer runs each agent task as a job in its own git worktree. When it finishes you get the agent's report, a scope check and the diff, then you accept and merge, or reject it with a note and let the agent try again. It's self-hosted and a single Go binary.

I'm curious how others handle this today:
- Do you let agents commit directly, or review every change first?
- What's the most annoying part of running more than one agent at a time?
- Anything you'd expect from a tool like this that I should look at?

Happy to answer questions about how it works. Feedback on rough edges is very welcome.

## Notes (not part of the post)
- Mention the launch date once; no vote links, no "please upvote".
- Reply to every comment within an hour or two after posting.
