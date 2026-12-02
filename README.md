# .workflow

A structured method for building software with humans and AI agents working
together. Born from practice, not theory.

---

## What this is

A workflow document that defines how a unit of work moves from observation to
completion. It was developed during real project work — refined through the
friction of actually shipping software with AI agents as participants alongside
humans.

The method treats every participant the same: human or agent, you observe the
current state, declare what needs to change, define how you'll know it's done,
and work in small verifiable steps. No special rules for AI. No special rules
for humans. The discipline is the same because the failure modes are the same.

## What's in the box

| File | Purpose |
|---|---|
| [WORKFLOW.md](WORKFLOW.md) | The complete workflow document |
| [LICENSE.md](LICENSE.md) | CC BY-SA 4.0 — use it, adapt it, credit it |

## The method at a glance

Fourteen steps, five phases:

| Phase | Question it answers |
|---|---|
| **Establish** | What is actually true right now? |
| **Determine** | What needs to become true? |
| **Authorize** | Is this the work we intend to do? |
| **Execute** | Make it true and prove it. |
| **Conclude** | Preserve what happened so the next step starts from evidence. |

The full method is in [WORKFLOW.md](WORKFLOW.md). It covers the step-by-step
process, parking (how to pause and resume work cleanly), the distinction between
implementation and experimentation, and architectural discipline with layered
responsibility boundaries.

## Why it works for human + agent collaboration

Most workflow documents assume a single type of participant. This one was
designed for the case where a human and an AI agent pass work back and forth,
or where an agent resumes from a cold start with only the project record to
go on.

Key properties that make this possible:

- **State is declared, not remembered.** Every unit of work begins by reading
  and stating what is true. No reliance on context windows, memory, or what
  someone said three hours ago.
- **Stop conditions are checkable.** Not "it should feel right" — a command, a
  test, or direct observation. An agent can verify these without judgment calls.
- **Parking captures everything needed to resume.** When work is interrupted —
  by a context limit, a session boundary, or a coffee break — the parked record
  contains enough to continue without asking "where were we?"
- **Scope is defined before work begins.** Agents are eager to help. That
  eagerness becomes scope creep without explicit boundaries. The method requires
  declaring what is out of scope before implementation starts.
- **The plan serves the project.** When evidence contradicts the plan, the plan
  changes. This prevents both humans and agents from stubbornly following a path
  that new information has invalidated.

## Reference patterns

The workflow document includes an appendix with a concrete, proven
implementation pattern using Python and Tkinter as the desktop surface. This
isn't prescriptive — it's a worked example that demonstrates how the abstract
architecture maps to real code.

A translation table shows how the same structural relationships map to web
and CLI contexts, so the pattern transfers across technologies without
starting from scratch.

## How to use this

**Starting a new project:** Copy `WORKFLOW.md` into your project's root or a
`.workflow/` directory. Read it. Follow it. The reference patterns in the
appendix are starting points — adapt or replace them for your stack.

**With AI agents:** Point the agent at `WORKFLOW.md` as part of its project
context. The document is written to be read by any participant. Agents that
follow it produce work that is parkable, resumable, and verifiable — which
means you can trust the handoff.

**Making it your own:** The core method (the fourteen steps) is the load-bearing
structure. The architectural discipline and reference patterns are where you
should adapt, extend, or replace to fit your domain. Add your own appendices
with patterns you've proven in practice.

## Making derivatives

This is released under [CC BY-SA 4.0](LICENSE.md). You are encouraged to fork
it, adapt it, and build your own workflow from it. The only requirements:

1. **Credit the original.** A link back is enough.
2. **Share alike.** If you publish your version, use the same license.

The goal is a ecosystem of proven workflows, not a single doctrine. If you
build something useful from this, that's the point.

---

*Developed by Jacob Lambert. Licensed under [CC BY-SA 4.0](LICENSE.md).*
