---
name: handoff
description: Compacts the current session into a handoff document a fresh agent can resume from, capturing state, decisions, dead ends and the next action while referencing durable artifacts instead of duplicating them. Use when the user says handoff, hand off, wrap up this session, write a handoff, context is running out, or before starting a new session on the same work.
argument-hint: "what the next session should focus on"
disable-model-invocation: true
---

# Handoff

Write the document a fresh agent needs to continue this work without re-deriving it.

The reader has none of this conversation. They have the repository, and whatever you write.

## The one rule

**Carry only what exists nowhere else.** Code, commits, ADRs, plans, issues and PRs are already
durable — reference them by path or URL. A handoff that restates them is a transcript with extra
steps, and it goes stale the moment the artifact changes.

What exists nowhere else: why decisions were made, what was tried and failed, what is verified
versus assumed, and what to do next.

## Handoff vs memory

Both carry knowledge across sessions, so keep the boundary sharp:

- **Memory** holds what stays true — preferences, decisions, corrections. It loads in every
  session, so a wrong claim there is believed by default and never questioned.
- **A handoff** holds what expires — half-done work, unverified claims, uncommitted paths, a
  pending deploy. It is dated and expected to be superseded.

Never put in-flight state into memory: a phrase like "undeployed at time of writing" decays
silently and nobody goes back to fix it. And do not restate durable memory in a handoff.

Before finishing, check whether this session made any memory claim wrong — above all a "fixed"
that was written but never actually exercised.

## Before writing

Gather facts rather than recalling them:

```bash
git -C <repo> status --short          # uncommitted work — the most commonly lost state
git -C <repo> log --oneline -5
git -C <repo> branch --show-current
```

Then check whether a live progress file already exists (a plan file, `todo.md`, a tracking
issue). If one does, link it and do not restate it — two copies of the same state will
disagree, and the reader cannot tell which is current.

## What must not go in

- **Secrets.** This becomes a file on disk. No tokens, keys, connection strings, passwords or
  personal data. Reference the variable name, never the value.
- **The diff.** If it is committed, cite the sha. If it is uncommitted, cite the paths.
- **Invented certainty.** If something was never run, say so. A wrong "this works" costs the
  next session more than an honest "untested".

## Writing it

Save to `.claude/handoffs/YYYY-MM-DD-HHmm-<slug>.md` in the project. Check whether `.claude/` is
gitignored and say which it is — the user should know whether this file is about to be
committed. If the workspace must stay clean, write to the OS temp directory instead and give
the user the full path.

### Make it discoverable — otherwise the handoff is write-only

**A fresh agent will not go looking in `.claude/handoffs/`.** Nothing points it there. Writing
the file is half the job; the other half is putting a pointer where context loads automatically.

That means the file the harness reads on every session start — `CLAUDE.md`, `AGENTS.md`, or
whatever this project uses. Check the global config first: if a rule there already tells every
session to look in `.claude/handoffs/`, you are done, and a per-project copy would just be a
second thing to keep in sync. Add a pointer only when nothing upstream covers it:

```markdown
## Handoffs — read first

Work in progress lives in `.claude/handoffs/`. **Read the newest file there before doing
anything else** — it carries state, open questions, and the dead ends worth not repeating.
```

Point at the **directory, newest-first**, never at a specific filename: a pointer naming one
file goes stale at the next handoff and starts actively misleading.

While in that file, check whether anything it asserts was disproved this session. A stale
hypothesis sitting in auto-loaded context is worse than no handoff at all — the next agent
inherits it as fact and re-derives a dead end you already paid for.

Use the argument, if given, as the successor's brief: it tells you which threads matter and
which can be compressed to one line. Without it, weight toward whatever was in flight.

### Template

Adapt the sections — drop what is empty, add what this session actually needs. A fixed schema
traps the next agent in the old frame when the work has moved on.

````markdown
# Handoff — <topic>

<date> · <repo> · branch `<branch>` · at `<sha>`

## Next action
<One imperative sentence. The single thing to do first.>

## Objective
<Why this work started and what done looks like. Two or three sentences.>

## State
- **Verified:** <what was actually run or observed, and how>
- **Written, not verified:** <what exists but was never exercised>
- **Uncommitted:** <paths — flag anything not authored this session>
- **Deployed:** <yes/no, where, what is still pending>

## Decisions
<Choices not recorded in any ADR, commit or issue — each with its reason.>

## Dead ends
<What was tried and did not work, and why. This is the highest-value section:
it is the only thing here the next agent cannot rediscover cheaply.>

## Open questions
<Genuinely unresolved. Mark which need the user rather than the agent.>

## Gotchas
<Traps that cost time this session, with the workaround.>

## Resume with
```bash
<exact commands that are known to work — build, test, run>
```

## References
- `<path or URL>` — <what it holds>

## Suggested skills
- `<skill>` — <why this session will need it>
````

## After writing

Re-read it as the receiving agent: with no memory of this conversation, is the next action
unambiguous, and is every claim about state either verified or marked as unverified? Fix what
fails that test, then give the user the path.

## Anti-patterns

- **Transcript drift.** Summarising the conversation turn by turn instead of its outcome. If a
  section could be replaced by a link, replace it.
- **Duplicated state.** Restating a plan file or issue that is still being updated.
- **Salience misprediction.** Dropping detail that felt incidental to you but is load-bearing
  for the reader — dead ends and gotchas are the usual casualties. When unsure, keep it: an
  omission is permanent, a spare line is cheap.
- **Skipping short sessions.** Twenty minutes of context still beats rediscovering it.
- **Optimistic state.** Reporting intent as outcome. "Fixed" means observed working.
