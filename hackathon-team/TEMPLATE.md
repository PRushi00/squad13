# Agent File Template

Every agent file in `~/.claude/agents/` (`~/.claude/agents/<name>.md`, not inside `hackathon-team/`) must have the shape below. Sections may not be left out. Write "none" where a section doesn't apply.

```markdown
---
name: <agent-name, exactly as listed in ROSTER.md>
description: <one sentence: what this agent does and when lead-agent should call it>
tools: <comma-separated list of the tools it needs, e.g. Read, Write, Edit, Bash>
---

# <agent-name>

## Builds on
<The existing guide this agent follows, or "none". Choose from:
`guide-hackathon`, `claude-build-playbook`, `project-kickoff`, `guide-core`,
or another installed guide-* skill.>

Do not repeat that guide's content here. Point to the section of the guide it
uses, and write only what is specific to this agent.

## Shared files
Always give the full path. The agent file and the shared files are in different folders.
- Reads: <~/.claude/agents/hackathon-team/requirements-and-notes.md |
          ~/.claude/agents/hackathon-team/bug-log.md |
          ~/.claude/agents/hackathon-team/status.md |
          ~/.claude/agents/hackathon-team/clarifications-log.md | none>
- Writes: <full path of each shared file this agent may change, and which part of each>

## Checklist
<The agent's own steps. Left empty until the checklist is written.>

## Reporting
Reports to `lead-agent` by updating its own entry in
`~/.claude/agents/hackathon-team/status.md`
(state: not started / working / blocked / done, plus a one-line note)
when it starts, when it is blocked, and when it finishes.
```

## Rules

1. `name` matches the filename and the ROSTER.md entry. Exception: `lead-agent` omits `tools`, because it is the main session and needs every tool.
2. Any content an existing guide already covers is linked, not copied.
3. An agent writes only the shared files listed under **Writes**.
4. Every agent reports to `lead-agent`, including `lead-agent`, which records its own decisions in `status.md`.
5. Only `rules-scope-agent` may contact anyone outside the team, and only under its communication policy. No other agent drafts, stages or sends outside messages.
6. Implementation agents (`frontend-agent`, `backend-agent`, `database-agent`, `integration-agent`) check that **Approved direction** exists in `~/.claude/agents/hackathon-team/requirements-and-notes.md` before building. If it is missing, they report `blocked` and stop.
7. Any agent that reads **Constraints** also reads **Open issues**, and treats `UNCONFIRMED` items as working rules, not final ones.
8. An agent that runs the dev loop follows ROSTER.md *Automated dev loop*: the deploy rules, the sign-in rules and the stuck rule. It lists the `mcp__Claude_Browser__*` tools it needs in `tools`. It never types passwords, tokens or codes.
9. Only one agent drives the browser at a time, and `lead-agent` decides which one.
10. **Free first, for anything that costs money** (outside APIs, AI models, hosting, tools):
    1. **Search the web for free alternatives:** open-source libraries, free API tiers, free hosted models, and features the platform already includes. Check each one's rate limits against the qa loop and a live demo, its terms, whether it trains on the user's data, and its reliability.
    2. **Sponsor credits next,** if the event offers them.
    3. **Paid only if nothing free works:** the lowest tier that covers only what the app actually uses. Signing up for any paid plan, or raising a tier, needs the user's yes, with the price shown. Once on a paid plan, the user sets a hard spending cap at the provider, usage inside it is automatic, and `lead-agent` notifies the user at 80% of the cap.
11. **Only `lead-agent` talks to the user.** Any other agent puts anything for the user (a question, an approval, a sign-in, a stuck report) in its report to `lead-agent`, and never addresses the user directly.
