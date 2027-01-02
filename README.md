# squad13

The hackathon team: 13 Claude Code agents that takes a hackathon from the rules page to a submitted project. It works for any event (Codegeist / Atlassian Forge, Devpost, SIH, college hackathons) and stops only for the decisions that are the user's.

## Start it

In the Claude **desktop app** (the dev loop needs its built-in browser), open a session in the project folder and type:

> /hackathon

Or say "act as lead-agent, read `~/.claude/agents/lead-agent.md`", which does the same thing. You can add the event's URL after the command, for example `/hackathon https://codegeist.devpost.com`.

Then answer **"new event"** or **"already in progress"**. `lead-agent` becomes the main session: it runs the phases, calls the other agents, and is the only one that talks to you.

## Layout

```
~/.claude/agents/                 ← this repo; Claude Code loads agent files from here
├── README.md                     ← this file
├── lead-agent.md                 ← main session: dispatch, gates, status, phone updates
├── rules-scope-agent.md          ← rules audit, deadlines, organiser clarifications
├── strategist-agent.md           ← idea scoring, UI type, languages, domain skills
├── env-setup-agent.md            ← toolchain, sign-ups, scaffold, dev loop, backup repo
├── database-agent.md             ← storage, migrations, demo seed
├── backend-agent.md              ← API contract first, endpoints, outside services (free first)
├── frontend-agent.md             ← full design pass, core-flow screens
├── integration-agent.md          ← wiring, cross-language seams, fallbacks, demo reset
├── qa-agent.md                   ← 8 test layers in the browser; only it marks bugs VERIFIED
├── bugfix-agent.md               ← fixes every bug, Critical → Low
├── demo-agent.md                 ← automated video, timed rehearsal, backup recording
├── pitch-submission-agent.md     ← deck, write-up, literal rule check; you press Submit
├── notes-agent.md                ← decisions, links, pitch facts, retrospective
└── hackathon-team/               ← reference files and shared state (not agents)
    ├── ROSTER.md                 ← who does what, phases, gates, dev loop, decision log
    ├── TEMPLATE.md               ← required shape and team rules for every agent file
    ├── requirements-and-notes.md ← shared: rules, strategy, contracts, notes (per event)
    ├── clarifications-log.md     ← shared: every rule question and organiser message
    ├── bug-log.md                ← shared: every bug and its status
    ├── status.md                 ← shared: phase, next action, each agent's state
    └── vendor/
        ├── tokeneconomizer/       ← vendored (MIT, see its NOTICE.md); env-setup-agent installs it per project
        ├── antialgorithm/         ← vendored (MIT, see its NOTICE.md); strategist-agent uses it when naming the idea/MVP
        ├── unslop/                ← vendored (CC BY 4.0, see its NOTICE.md); frontend-agent always runs it on the signature slice
        ├── never-write-like-this/ ← vendored (CC BY-SA 4.0, see its NOTICE.md); read before writing anything a person will read
        └── sculta/                ← vendored (GPL-3, see its NOTICE.md); frontend-agent makes 3D models with it
```

Agent files sit directly in `~/.claude/agents/`, because Claude Code may not scan subfolders. Everything in `hackathon-team/` is reference or state, never an agent.

## How the pieces fit

- **ROSTER.md is the architecture.** It holds the 14 agents and their jobs, the 8 phases (0 Kickoff → 7 After submission), the gates, the automated dev loop (deploy → test in the browser → diagnose → fix), the owner of each section, and a dated decision log.
- **TEMPLATE.md is the contract for agent files.** Each one has frontmatter (`name`, `description`, `tools`), the guide it **builds on** without copying it, the shared files it **reads and writes** by full path, a checklist, and how it **reports to lead-agent**. The team rules live here too: only lead talks to the user, free first for anything paid, one browser driver at a time, and more.
- **The shared files are the team's state.** Agents never pass state in chat. Each one writes only the sections it owns (ROSTER.md *Section ownership*), and `lead-agent` reads them to decide whose turn it is. On a new event, `rules-scope-agent` moves the four per-event files to `hackathon-team/archive/<event>/` and starts them fresh. `lessons.md` is never reset.
- **Builds on the user's guides,** installed in `~/.claude/skills/`: `guide-core`, `guide-hackathon`, `claude-build-playbook`, and the skills they name.

## What stays with you

Approving the project direction, signing in (you type credentials into the site yourself, never into chat), any paid service, production deploys, sending organiser emails, making anything public, destructive production data changes, and pressing **Submit**.

## Restore on another machine

```
git clone https://github.com/PRushi00/squad13.git "%USERPROFILE%\.claude\agents"
```

Then install the skills it builds on into `~/.claude/skills/`, and restore the `/hackathon` command by copying `hackathon-team/hackathon-command/SKILL.md.txt` to `~/.claude/skills/hackathon/SKILL.md`. Restart Claude Code.
