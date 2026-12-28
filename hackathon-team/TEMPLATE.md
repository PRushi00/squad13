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
12. **Autonomy policy** (ROSTER.md): never ask permission for routine work: installs and upgrades from official registries, config, commits, private repo pushes, dev and staging deploys, test-site installs, retries and choices between options. Do it and log it. Ask, through `lead-agent`, only for the seven stops:
    1. destructive changes to real data
    2. sign-ins
    3. money
    4. making anything public
    5. messages to people
    6. forms with the user's details, and Submit
    7. picking the design direction from 2–3 options

    Production deploy is the user's, at the handover.
13. **Never use the user as the test harness.** Don't ask the user to look at a screen, reload a page, open DevTools or send screenshots to tell you whether something works.
    - If your browser can't show the app, switch to the next route in ROSTER.md *Seeing the app*: the built-in browser, then the Playwright persistent profile, then the user's Opera GX through the Opera connector (render checks only). The user's browser is Opera GX, never Chrome.
    - Keep fixing the verification route yourself.
    - Only if every route fails is it one setup stop: what's needed to make a route work, asked once, all together.
14. **Work in parallel safely and cheaply.**
    - Other agents run at the same time. In shared files, change only your own row or section with Edit, never rewrite the whole file; if an edit fails because the file changed, re-read and retry.
    - In the project repo, stage and commit only your own files; retry if git reports `index.lock`.
    - Send independent reads and commands together in one message, search before reading a large file, and don't re-run checks that passed.
    - Report in at most 10 lines; details go in files.
15. **Never write like AI (USER RULE).** Before writing anything a person will read (site copy, video script, captions, deck, write-up, form answers, README, messages to the user), read `~/.claude/agents/hackathon-team/vendor/never-write-like-this/SKILL.md` and follow it. Check the draft against it before handing it over.
