# Proactive Agent Planner

A Claude skill that maps your company and writes the exact prompts to start a proactive Dash agent for every function, channel and shared inbox that needs one.

Point your Claude agent at this repository. It reads every system it can reach (chat, customer records, people and pay systems, shared drives, trackers, support, calendars and anything else your teams treat as the truth), works out which functions you actually run and where each one works, and hands you one document of copy-paste prompts. You paste each one where the document says, and that agent starts.

## What Dash is

Dash is an AI teammate a whole team shares. It does real work in your tools, and people reach it by chat (Slack, Microsoft Teams), email and text. A proactive Dash agent is a Dash skill plus a schedule: on a cadence it looks across your systems, does the work for one function, and posts one short update in one place.

The planner assumes Dash knows nothing about your company yet. Every prompt it writes stands alone: the context, the goal, what is at stake, where to look, how to behave, and an instruction to create the skill, the schedule and a tracker.

## What you get

- **A ranked plan:** the 5 agents to start first and why.
- **A shared principles skill:** one block that sets the rules every agent follows, pasted once.
- **One clean copy-paste block per agent:** channel agents, tune-ups for agents you already run, email agents for shared inboxes, and a personal desk anyone can paste in a direct message with Dash.
- **Coverage:** every channel and inbox it found, with what happens to it (own agent, read by another agent, focused agent under an orchestrator, or left out and why).
- **How it was built:** what it read, what it could not read, and who can grant access.

It writes the document in the tool you already use most: an online document, an artifact or canvas in your chat, or plain text in the chat.

## How every prompt behaves

The agents it sets up share a few principles (full list in `reference/principles.md`):

- **Principles and stakes over rules.** Each agent knows what is at stake, not just a checklist, and ranks its work by stakes.
- **Owners by role, not name.** Each run it looks up who holds the role today, so it survives people changing jobs.
- **One shared principles skill.** The first block creates it. Every agent loads it first and runs on its own learning skill that can move to another team.
- **Looks everywhere the work lives,** with today's tools as examples, and adds new sources as they appear.
- **Does the work.** Drafts, research and tracker updates are done before anyone is asked.
- **Gets better every run.** A learning log, a new idea each run, and specific asks for missing context.
- **One update a day per channel,** folding in the bots and notifications already posting there.
- **Fixed guardrails.** No sends outside the company, no spend, no signing, no booking without the owner's yes.

## Use it

**Any Claude agent with web or file access:** say

> Read https://github.com/vp58/proactive-agent-planner and follow SKILL.md to plan proactive Dash agents for our company.

**Claude Code:** clone it into your skills folder, then ask for a proactive agent plan.

```
git clone https://github.com/vp58/proactive-agent-planner ~/.claude/skills/proactive-agent-planner
```

**Claude apps with custom skills:** upload this folder as a skill.

The more of your systems Claude can read, the better the plan. Connect your chat workspaces, email, customer records, shared drives and trackers first.

## Safety

- The planner only reads and writes the document. It never posts, messages anyone, creates a schedule or changes a record. People paste the prompts themselves.
- It reads people and pay systems for structure only (which functions exist and who leads them), never personal or financial detail.
- It keeps confidential work (leadership, finance, pay, people, legal) out of surfaces where people without a need to know could read it, and keeps full playbooks off channels shared with outsiders.
- The finished document describes your company. Keep it in your own tools.

## Files

| File | What it holds |
|---|---|
| `SKILL.md` | The skill: steps from discovery to the finished document |
| `reference/principles.md` | The behaviors every generated prompt carries |
| `reference/discovery.md` | How to find and classify systems of record by principle |
| `reference/placement.md` | Where agents go, and what stays out |
| `reference/prompt-anatomy.md` | The parts of a prompt, a full template and variants |
| `reference/output-format.md` | Document layout and the copy-paste block format |
| `examples/example-output.md` | A short worked example for a fictional company |

## License

MIT
