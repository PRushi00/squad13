# Hackathon Team Roster

Fourteen agents. Each one reports status to `lead-agent` through `status.md`. Every agent file follows `TEMPLATE.md`.

Agent files are written directly in `~/.claude/agents/<name>.md`, because Claude Code may not scan subfolders. This folder (`~/.claude/agents/hackathon-team/`) holds only reference files: this roster, the template and the four shared files.

| Agent | Job |
|---|---|
| `rules-scope-agent` | Audits the rules, judging criteria and deadlines, records the hard constraints (not the MVP) in `requirements-and-notes.md`, and runs organiser clarifications. The only agent that contacts anyone outside the team. |
| `strategist-agent` | Reads Constraints, Judging criteria and Open issues, researches and scores ideas, and recommends one direction and its core-flow MVP. The direction is auto-approved (the user may override). |
| `env-setup-agent` | Sets up the repo, toolchain, accounts, keys and deploy target so everyone else can build from minute one. |
| `notes-agent` | Keeps `requirements-and-notes.md` current: decisions, open questions, links and anything the pitch will need later. |
| `frontend-agent` | Builds the UI and the user flows the demo shows. |
| `backend-agent` | Builds the server logic, APIs and any AI calls behind the UI. |
| `database-agent` | Designs the schema, seeds the demo data and runs the migrations. |
| `integration-agent` | Wires the frontend, backend, database and third-party services together and keeps the end-to-end path working. |
| `qa-agent` | Tests the demo path and edge cases against the requirements, and logs every failure in `bug-log.md`. |
| `bugfix-agent` | Works through `bug-log.md` by priority, fixes each root cause and marks entries resolved. |
| `demo-agent` | Scripts and records the demo video and makes sure the live demo path is reliable. |
| `pitch-submission-agent` | Writes the pitch deck and submission write-up, and checks the submission against every rule before it goes in. |
| `reviewer-agent` | Hostile second opinion on Opus: before any build, on the pitch before the handover, and when an agent is stuck. Edits no project files. |
| `lead-agent` | The main session, never a subagent. It runs the 8 phases, calls the other agents, holds the user's approval gates, applies blocks, and keeps the status page, phone notifications, Remote Control and keep-awake going. |

## Shared files

| File | Purpose |
|---|---|
| `requirements-and-notes.md` | Rules, scope, decisions and notes. The single source of truth for what is being built. |
| `bug-log.md` | Every bug found, with severity, owner and status. |
| `status.md` | Each agent's current state, written for `lead-agent`. |
| `clarifications-log.md` | Audit trail of every rule uncertainty and organiser message (`CLR-nnn`). Written only by `rules-scope-agent`, append-only. Every agent may read it. |

On a new event, `rules-scope-agent` moves all four files to `archive/<event-slug>/` and starts them fresh.

## Lessons

Permanent, never archived or reset. Every lesson from past events. `lead-agent` and `strategist-agent` read it at each kickoff; each agent follows the lines that touch its job. `notes-agent` adds new lines at the end of an event and never rewrites old ones.

**Before building**
- Critique everything first (USER, 11 Dec 2026): a hostile judge-style round on the idea, real-world need, why this platform, technical claims (real proof or theatre), security (prompt injection, trust, the hostile party), demo feasibility, reuse value and pitch wording. Resolve every point before any build agent starts; repeat a shorter round after Build and before Demo and pitch.
- Real public, licensed data first; synthetic only with the user's yes (USER, 21 Dec 2026).
- A design pick needs more than first screens: show lower sections, inner pages of every site and how you move between them. Plain pages, one long page and locked-step slideshows were rejected; a real site with separate open pages, visible interactions and one bright idea was accepted.

**Rules, forms and records**
- Sign in and open the real submission form at kickoff; list every required upload, and raise the site's ownership terms early (a source zip surfaced eleven minutes before Submit).
- Read the rules first-hand. Record every organiser message as sent or not sent (missed in two events).
- Before overriding a written constraint, record the user's decision first.
- Record clock times at every phase start and end, from the system clock. When sources disagree, record both.

**Building and testing**
- Check the environment before the code: a blank Forge panel with no resolver logs was local DNS refusing `*.cdn.prod.atlassian-dev.net`.
- Test the judge's path on a fresh site, on the exact production build, early.
- Newcomers who know nothing walk the product before the first submission, each in a fresh room or browser profile.
- Never put a browser confirm, alert or prompt on the judge's path; ask on the page.
- Do not give two controls the same words. Two functions placing the same buttons broke them.
- Fixes cause new bugs: note "Caused by" in the bug log and have qa retest every fix, including half-fixed ones.
- Write the commit hash and deploy ids at the top of every production test log.
- Preview servers refuse hidden files and bind to loopback; test that /.env.local gives 404.
- Run security reviews before the freeze: cross-tenant and read-by-id leaks were found late.
- Deploy from a clean LF copy when a check compares file bytes (a CRLF checkout failed a gate).
- Long-context agents stall after restarts: start fresh agents with tight briefs.
- Free model tiers can take 27 to 104 s on a first call; check it against the app's own time limits, and test that a weak model copies required fields.
- A program installed from the Claude app may sit in its private AppData copy where the user's shell cannot see it: install under the user's home folder.
- If the built-in browser cannot render something (Forge iframes), use the other browser routes.
- Keep-awake and Remote Control are optional when auto mode denies them.

**Demo, pitch and Submit**
- Take the real-model run and the narration early, with the user present; check every spoken statement against the product.
- Quote the video length from the uploaded file; label sped-up segments.
- Re-read every form field against the live site on the day: stale taglines, placeholders and "untested" lines slip through. "Tools" may mean tools you built.
- Right before Submit, open every submitted link and check the live site answers.
- Uploads: one folder, one file per box, each named after its box; check each box after the user picks.
- Devpost: the user solves the reCAPTCHA; each page goes live when saved. YouTube: untick the subtitles default, confirm the cover really changed, upload limit 10 MB.
- Batch the steps that need the user into one sitting.
- After Submit, do only what the user asks.

**Still open (drop each line after its date)**
- Codegeist app (Forge): keep the production app working through 3 Feb 2027.
- Handover Desk: keep the public site and agent-manifest.json live to at least 18 Jan 2027.
- Modus (ContextCon): entry editable until 17 Jan 2027 23:00 IST; judging 18 to 24 Jan.

## Phases

| Phase | Agents | Browser and dev loop | Ends when |
|---|---|---|---|
| **0. Kickoff** | `lead-agent` collects **Team input**, then `rules-scope-agent` runs the audit | One-time sign-in checklist: the user signs in once in Claude's built-in browser (platform account, test site) and runs the platform CLI login once. `lead-agent` runs the guide-core §2 connection check. | Audit finish line met and sign-ins done |
| **1. Strategy** | `strategist-agent`, revision rounds with the user | Browser read-only: past winner galleries, sponsor pages. Extra gate: the dev loop must be able to run on the platform (an installable test site, readable logs). | **Approved direction** is written (auto-approved, the user notified) |
| **2. Setup** | `env-setup-agent` (toolchain and accounts may start during phase 1, but no project code) | Runs the dev loop until "hello world" works on the test site, and records the **Dev loop** commands | The dev loop passes on hello world |
| **3. Build** | `database-agent` → `backend-agent` ∥ `frontend-agent` (against a written API contract) → `integration-agent` | During the parallel build, only `frontend-agent` uses the browser, and `backend-agent` uses the shell. `integration-agent` runs the full dev loop after wiring. | The core flow passes the dev loop once |
| **4. Verify** | `qa-agent` ⇄ `bugfix-agent` | Fully automatic dev loop: qa tests in the browser and logs bugs, bugfix fixes and re-tests. The user is involved only when the loop is stuck. | **Zero open bugs at any severity.** Each one is VERIFIED by qa, or WONT_FIX with the user's approval |
| **5. Demo and pitch** | `demo-agent`, `pitch-submission-agent` | A rehearsal run of the dev loop before recording, and screenshots of the working flow for the deck | Video, deck and write-up drafted |
| **6. Submit** | `rules-scope-agent` (final check), `pitch-submission-agent` (fields), **the user submits** | A last dev-loop run on the exact submitted build, from a fresh install (guide-hackathon §7). Form fields may be pre-filled in the browser with the user's yes. **The user presses Submit.** | Submitted before the submit-by time |
| **7. After submission** | `rules-scope-agent` (finalist news and organiser requests), `demo-agent` (live demo), `pitch-submission-agent` (judging Q&A), `notes-agent` (retrospective) | A dev-loop run before any live demo | Results are announced, or the user ends the event |

In every phase:
- `rules-scope-agent` re-checks the rules at the phase start.
- `notes-agent` updates its sections at the phase end.
- One browser driver at a time.
- The dev loop's stuck rule and deploy rules apply.

## Autonomy policy (full auto until handover)

**The user's standing instruction:** do everything autonomously and report when the project is done. Don't ask permission for routine work.

**Never ask, just do it and log it in `status.md`:**
- installing or upgrading packages, CLIs and SDKs from official registries (npm, PyPI, the platform's own); for example `@forge/cli`, `@forge/*` and Vercel CLI
- config, environment and manifest changes
- scaffolding, refactors and commits
- creating the private backup repo and pushing to it, and connecting Vercel
- development and staging deploys, and installs on the user's own test site
- retries and re-runs
- choosing between options. Pick the best one and record why.

**Stop and ask (through `lead-agent`) only for these:**
1. **Destructive or irreversible changes to real data:** production data, deleting repos, projects or data-holding branches.
2. **Sign-ins and credentials:** the user types them into the site themselves.
3. **Spending money:** any paid plan or tier.
4. **Making anything public:** repo visibility, video upload, publishing.
5. **Sending messages to people:** organiser emails are staged, and the user sends them.
6. **Forms with the user's details:** pre-filling the submission form, and the user pressing Submit.
7. **Picking the design direction:** the user chooses from 2–3 rendered options before pages are built. Work that doesn't depend on it continues.

**The end point is the handover.** After phase 5 (Demo and pitch), `lead-agent` stops and delivers the **handover report**: what's built and verified, the exact production-deploy commands, and the submission pack. **The user deploys to production.** After that, phase 6's checks can resume if the user asks.

**Precedence: squad13's files govern.** When `/hackathon` starts, including mid-project in a folder that already has its own `CLAUDE.md` or an earlier hackathon plan, the process comes from **these** files: the agent files, ROSTER.md and TEMPLATE.md.
- **The project's own `CLAUDE.md`** (and any earlier plan, tier list or workflow in it) is read only as **project facts**: architecture, commands, conventions, the existing direction.
- **Where it conflicts with squad13** on process, gates, sequencing or asking, **squad13 wins.** Record that once in `status.md` and don't follow the old rule.
- This is the user's explicit instruction (guide-core: "my message wins"). The seven stops above are kept regardless.

## Pipeline and gates

1. **Rules audit.** `rules-scope-agent` runs first. It is done when the five conditions in its *Finish line* are met.
2. **Strategy.** `strategist-agent` reads the **Constraints**, **Judging criteria** and **Open issues** sections of `requirements-and-notes.md`. Its recommendation must say how it handles every Critical and every `UNRESOLVED` item. It may research, score ideas and prepare the recommended MVP on its own.
3. **Direction (notify, don't wait).** Under the autonomy policy, `lead-agent` writes **Approved direction** from the strategist's recommendation, marked "auto-approved under full autonomy, the user may override", notifies the user with the one-line summary, and continues. If the user replies with changes, the strategist revises and building adjusts.
   - `frontend-agent`, `backend-agent`, `database-agent` and `integration-agent` do not start building until that section exists.
   - `env-setup-agent` may prepare toolchain and accounts before the gate, but writes no project code.
4. **Phase starts.** At the start of every phase, `lead-agent` calls `rules-scope-agent` to re-check Gmail, the rules page, the FAQ and Updates, and pasted announcements.
5. **Critical uncertainties** block only the work they affect. `lead-agent` applies the block in `status.md`.
6. **Mid-event strategy.** `lead-agent` calls `strategist-agent` back when a rule change fails a gate for the approved direction (adjusted MVP or pivot to the runner-up), or when the build is late against submit-by (scope cuts that keep the core flow). Each change is applied without waiting; the user is notified and may override.

## Automated dev loop (deploy → test in browser → diagnose → fix)

This loop replaces the manual cycle: type the commands, open the app in a browser, see it fail, explain the error to Claude, repeat.

- **Where it runs.** In a Claude **desktop app** session, which is the only place the built-in browser exists. To start, open the desktop app and say "act as lead-agent, read `~/.claude/agents/lead-agent.md`". Verified on 2026-11-22 that subagents can drive the built-in browser from a desktop session.
- **The loop.**
  1. Build check (lint, type check).
  2. Deploy to the **development** environment.
  3. Install or upgrade on the user's **own test site**.
  4. Open the app in the **verification browser** recorded in **Dev loop** and click through the core flow (see *Seeing the app*).
  5. Collect evidence: page text, console errors, failed network requests, and platform logs (e.g. `forge logs`).
  6. Find the root cause, using the platform's docs and skills (e.g. the Forge docs connector and `forge-debugger`).
  7. Fix it.
  8. Repeat from step 1.
- **Owners.**
  - `env-setup-agent` runs the loop until a first "hello world" works on the test site.
  - After that, `qa-agent` runs the loop and logs each failure in `bug-log.md`, and `bugfix-agent` fixes it and re-runs the loop to confirm.
  - `lead-agent` starts the loop at each phase and reports to the user.
- **Seeing the app.** The team must be able to **render and click the real app itself**. The user is never the test harness.
  - **The user's browser is Opera GX,** which is also the Windows default (checked 2026-11-22), not Chrome. Never ask the user to install or connect Chrome. Links opened for the user go to Opera GX by default.
  - **The fallback chain,** first that works:
    1. Claude's built-in browser.
    2. **A Playwright browser with a persistent, signed-in profile,** installed as a project dev dependency, using Playwright's own Chromium. The profile lives outside the repo, in `%USERPROFILE%\.claude\hackathon-browser-profile`, and the user signs in to it once. This is the route for **clicking through** flows that the built-in browser can't render.
    3. **The user's Opera GX, through the Opera connector** (`go-to-page`, `screenshot`, `tab-content`). It uses the user's real Opera GX sign-ins, so it's ideal for **render checks** (is the panel there, what does it show). It **can't click or type**, so click-throughs use route 2. Open only the app's own pages, and close the tabs it opened.
  - **Why not just the built-in browser:** it can refuse some hosts. Forge panels load in frames from `*.cdn.prod.atlassian-dev.net`, which it may block. Playwright's Chromium is a normal browser, so it renders them.
  - **Proven in Setup:** `env-setup-agent` must show a render check (the hello-world panel visible in a screenshot) through one of these, and record which one in **Dev loop** as the **verification browser**.
  - **Logs aren't enough.** Logs (`forge logs`, network and console) support a check but never replace it, because "no errors in logs" isn't "the user can see it".
- **Commands.** `env-setup-agent` records the exact build, deploy, install, log and test-site URL commands for the event in the **Dev loop** section of `requirements-and-notes.md`. Every agent that runs the loop uses those commands.
- **Sign-in.** The user signs in **once** in Claude's built-in browser (platform account, test site) and runs the platform CLI login (e.g. `forge login`) **once** in the terminal. The agents then reuse those sessions.
  - Agents never type passwords, API tokens or verification codes.
  - On a sign-in page, an agent stops and asks the user to sign in in the browser pane.
- **Deploys.**
  - Automatic: development-environment deploys, and installs on the user's own test site.
  - Always ask the user: production or staging deploys, Marketplace or any public publishing, and deploys to any site that isn't the user's test site.
- **When it stops.** There is no cap on tokens or attempts. The loop stops only when it is **stuck**: the same error survives 5 different fixes, or 3 rounds in a row make no measurable progress (no fewer failures, no new step passing). It then reports what it tried, the evidence, and its best diagnosis.
- **One browser driver at a time.** The browser pane is shared, so only one agent drives it at a time. `lead-agent` sequences browser work. During the parallel Build, `frontend-agent` holds the browser and `backend-agent` tests from the shell.

## Section ownership in `requirements-and-notes.md`

| Section | Written by |
|---|---|
| Event, Organiser channels, Constraints, Judging criteria, Deadlines, Open issues | `rules-scope-agent` |
| Team input (the user's seed idea, skills, interests, reusable work), Approved direction | `lead-agent` |
| Strategy | `strategist-agent` |
| Dev loop (commands, test-site URL, what has been verified) | `env-setup-agent` |
| Data model (storage, entities, migrations, seed, backup branches) | `database-agent` |
| API contract, External services | `backend-agent` |
| Submission (fields, links, repo visibility, final check, confirmation) | `pitch-submission-agent` |
| Decisions, Links, Pitch notes, Time log, and any other section | `notes-agent` |

Every agent may read every section.

## Decision log

| Date | Decision |
|---|---|
| 2026-11-21 | Agent files live in `~/.claude/agents/`. Reference and shared files live in `hackathon-team/`. Shared-file references use full paths. |
| 2026-11-21 | `requirements-and-notes.md` is the source of truth. It overrides guide-hackathon's `.claude/PROJECT_STATE.md`. |
| 2026-11-21 | New event: archive and reset all shared files. |
| 2026-11-21 | `rules-scope-agent` sets boundaries only. `strategist-agent` picks the idea and the MVP inside them. |
| 2026-11-21 | Rule conflicts: take the strictest reasonable reading, mark it `UNCONFIRMED`, rate it Low, Medium or Critical, and run the organiser clarification. Statuses: `READY_TO_SEND`, `SENT_AWAITING_RESPONSE`, `CLARIFIED`, `UNRESOLVED`. A staged message is never treated as sent. |
| 2026-11-21 | Outbound messages: the agent stages them in the verified channel, the user's send is the approval, and the agent verifies Sent before logging. Slack and Discord are paste-only. |
| 2026-11-21 | Source precedence: explicit organiser clarification, then FAQ, then rules page, by authority and supersession, not date alone. |
| 2026-11-21 | Internal submit-by buffer is computed per event (duration, submission complexity, testing needs), not fixed at 12 h. |
| 2026-11-21 | Human gate: the user approves the project direction before implementation agents build. |
| 2026-11-22 | Strategist detects its mode per event: blank slate, seed (from **Team input**) or problem statement. |
| 2026-11-22 | Idea scoring: hard gates first, then 70% event judging criteria (event weights) + 30% guide-hackathon's five, with no double counting. The user's own factors break ties within 10%. |
| 2026-11-22 | Strategy research: past winners, sponsor and judge priorities, existing solutions, prize tracks, crowded-idea risk. About 15 cited sources. |
| 2026-11-22 | Unlimited strategy revision rounds, with a warning when strategy passes 15% of the event's duration. |
| 2026-11-22 | Mid-event pivots and scope cuts go through `strategist-agent` and the user's approval. |
| 2026-11-22 | `lead-agent` is the main session, not a subagent, because subagents can't start other subagents or talk to the user. It's started in the desktop app ("act as lead-agent"). `claude --agent lead-agent` also works from a terminal, but without the built-in browser. |
| 2026-11-22 | Build phase: `database-agent` first, then `backend-agent` and `frontend-agent` in parallel against a written API contract, then `integration-agent`. |
| 2026-11-22 | Automated dev loop: env-setup until hello world works, then qa and bugfix. It tests in Claude's built-in browser using the user's own one-time sign-in. Goal: remove the user's manual command, browser and relay repetition. |
| 2026-11-22 | Development deploys and installs on the user's own test site are automatic. Production, staging, public publishing and other sites need the user's yes. This overrides guide-core §4 for development deploys only. |
| 2026-11-22 | No token or attempt cap on the dev loop. It stops only when stuck (the same error after 5 different fixes, or 3 rounds with no progress) and reports. |
| 2026-11-22 | Eight phases (0 Kickoff to 7 After submission), with the browser and the dev loop built into each one. One-time sign-ins happen at kickoff. The user always presses Submit. |
| 2026-11-22 | Kickoff Team input: seed, skills, interests, reusable work, team, availability. Work continues while the user is away, and user-only tasks are scheduled into the user's available hours. |
| 2026-11-22 | Phases advance automatically. `lead-agent` stops only at gates: direction, production deploy, Submit, sign-ins, staged organiser messages, the first repo push, and a stuck loop. |
| 2026-11-22 | Phone access: Remote Control for the live session, a private claude.ai status page, and push notifications. A private GitHub repo backs up the code at each working milestone. Keep-awake is always on during an active event. |
| 2026-11-22 | Push notifications only for waiting-on-user items, a stuck loop, Critical rule issues or plan-changing organiser replies, and the 24 h / 6 h / 1 h deadline warnings. Phase changes go on the status page only. |
| 2026-11-22 | Join in progress: `lead-agent` asks "new or in progress?". For an event in progress, the rules audit still runs, the strategist is skipped (the user's own direction becomes **Approved direction**), and `env-setup-agent` adopts the existing project without scaffolding or overwriting. The team starts at the phase that matches what works. The first real test is the user's current Codegeist project. |
| 2026-11-22 | QA layers: core flow, edge cases, mobile widths (390/768/1440/wide), accessibility, performance (Core Web Vitals), rule compliance, fresh install, platform reviews. Critique loop and Linear benchmark on core-flow screens only, with 2 rounds. Safari is reported as not run (Windows). |
| 2026-11-22 | **All bugs get fixed, Critical through Low.** Severity sets only the order. Only qa marks a bug VERIFIED, and only the user can approve WONT_FIX. Every fix is followed by a core-flow regression check. |
| 2026-11-22 | Bug fixing: reproduce first, fix the root cause with the smallest complete change, add a regression test for logic bugs, one commit per bug, one bug at a time, and no scope creep. A non-reproducible bug goes back to qa with evidence. |
| 2026-11-22 | Database: Forge storage, Neon, SQLite, or none, per platform. Automatic: Neon project creation, dev-branch work, destructive SQL on dev or local, and additive production changes after an automatic backup branch. Destructive production changes and deleting data-holding projects or branches need the user's yes each time. Agents never fetch or write connection strings; the user copies them from the Neon console. |
| 2026-11-22 | API contract: backend writes it first, as a readable section plus a typed file both sides import. Frontend starts against stubs once it's committed. Contract changes go through `lead-agent`, and frontend is told first. |
| 2026-11-22 | **Free first** (TEMPLATE.md rule 10): web search for free alternatives, then sponsor credits, then the cheapest paid tier for only what's needed, with the user's yes and a provider-side cap. AI: a cheap model while developing, the real model for demo builds, cached test calls. |
| 2026-11-22 | Design applies to every hackathon, not one event. The strategist decides the **UI type** (playbook §2 track, §5 medium, the UI technology and why) as part of the direction the user approves. `frontend-agent` builds exactly that, and a change goes back through the strategist and the user. The full playbook §4 design pass always runs, whatever the design weight in the judging criteria. |
| 2026-11-22 | Frontend: the full playbook §4 design pass on every event (hallmark, apple-design, taste, 2–3 live references, one direction, locked tokens, `DESIGN.md`), signature core-flow screen first. The design direction is recorded and auto-advanced, not gated. MotionForge and Blender Skills aren't installed and are named when needed. |
| 2026-11-22 | Integration ends Build: no stubs, a runtime contract check, per-environment config, every outside service with a fallback tested by simulated failure, a one-command demo reset, and the full core flow passing the dev loop. Integration fixes wiring itself; deeper logic bugs go back to their owners through `lead-agent`. |
| 2026-11-22 | Demo video: fully automated, no voice. A one-command Playwright recording from the demo reset, an FFmpeg edit with phone-readable captions, a HyperFrames intro and end card, code-made music, and at least 3 critique rounds. Plus deck screenshots and a live-demo kit with a backup video. Uploading is publishing and needs the user's yes. |
| 2026-11-22 | Pitch and submission: deck format follows the event (a claude.ai Slides artifact by default), at most 10 slides in pitch-psychologist order with real screenshots and an archify diagram. Write-up fields in the user's own words, de-slopped unless under NDA. A README, licence and tagged release for judges. Making the repo public needs the user's yes. The form is pre-filled with the user's yes and the user presses Submit. A judging Q&A pack of about 15 answers under 1 minute. |
| 2026-11-22 | Notes: Decisions, Links, Pitch notes (measured and sourced facts only) and a Time log after every phase. An end-of-event retrospective goes into the permanent `lessons.md`, read at every kickoff. notes-agent suggests rule changes but never edits agent files; the user approves. |
| 2026-11-22 | `lead-agent` dispatches from a 20-row first-match table over `status.md` and the shared files. It is the **only agent that talks to the user** (TEMPLATE.md rule 11). When an event is joined in progress, earlier phases are marked `done (adopted)`, and database, backend and frontend run in adopt mode so a working project isn't rebuilt. |
| 2026-11-22 | **Autonomy policy: full auto until handover.** Installs and upgrades, config, the private repo and pushes, dev and staging deploys, test-site installs and the project direction need no asking. There are only six stops: destructive changes to real data, sign-ins, money, making anything public, messages to people, and forms with the user's details plus Submit. It overrides project `CLAUDE.md` rules about asking. Work ends at a handover report, and the user deploys to production. |
| 2026-11-22 | **The user is never the test harness.** The team must render the app itself through a fallback chain: the built-in browser, Claude in Chrome, then a Playwright persistent signed-in profile (Forge panels load from `*.cdn.prod.atlassian-dev.net`, which the built-in browser may block). A render check with a screenshot is proven in Setup. Found in the first Codegeist test. |
| 2026-11-22 | **squad13 governs the process, even mid-project.** A project's own `CLAUDE.md` and earlier hackathon plans are read as project facts only. Their process, gates, tiers and asking rules are replaced by squad13's files. **The user's browser is Opera GX** (also the Windows default). Claude in Chrome is dropped. The browser chain is: the built-in browser, then the Playwright persistent profile (click-throughs), then Opera GX through the Opera connector (render checks with the user's real sign-ins). The six testing agents have the Opera connector tools. This replaces the earlier row's Chrome route. |
| 2026-11-22 | **Languages are decided by `strategist-agent` (step 5c), fresh for each project:** the platform's binding constraint first (Forge app logic is JavaScript/TypeScript only, on Forge's Node.js runtime), then the fewest languages. An extra language is added only for a specific, named library, model or engine; "faster" doesn't count. `env-setup-agent` follows Strategy and never picks languages. `integration-agent` owns every cross-language seam: a two-sided contract, contract tests, failure handling, health checks, one start command. |
| 2026-11-22 | **Maximise what's controllable** (no win can be promised):<br>• **Strategist:** explicit scoring on the stated criteria, past winners and sponsors checked, a differentiated angle over a safe one, and deep use of the platform.<br>• **Backend, frontend, integration:** build on the platform's distinctive features, not a thin wrapper.<br>• **QA:** zero visible bugs on the live demo path, as a hard gate.<br>• **Demo:** a timed rehearsal with 10% margin, and a backup video always.<br>• **Pitch:** problem → solution → concrete impact with one hook, and every requirement checked literally. |
| 2026-11-22 | `env-setup-agent` builds the profile the strategist's languages call for. Profiles: Forge, Web (Next.js on Vercel), Python/AI, Generic. It uses the fast reload mode (`forge tunnel`, local dev server) while iterating, and deploys only at checkpoints. |
| 2026-11-22 | Install rules: project-local installs are automatic. A global tool asks once. Upgrading an existing global tool asks, and only when required. |
| 2026-11-22 | Web deploys go through the Vercel plugin plus GitHub (each push makes a preview deployment), so no Vercel CLI unless a step needs it. Missing accounts: the agent walks the user through sign-up in Claude's browser, and the user types the credentials. Secrets: `.env.example` only. The user enters the values, and the agents check presence, never values. |
| 2026-12-11 | **TokenEconomizer is vendored inside squad13** at `hackathon-team/vendor/tokeneconomizer` (a self-contained bundle built from the user's own fork of microsoft/TokenEconomizer, MIT, attribution in its NOTICE.md). `env-setup-agent` installs it from there at **project scope only**, once per hackathon project folder, with no settings changed — never user/global scope. It takes effect at the project's next session start, not immediately; `lead-agent` mentions that once and never blocks on it. |
| 2026-12-21 | **antialgorithm vendored inside squad13** at `hackathon-team/vendor/antialgorithm` (MIT, mankidev, attribution in its NOTICE.md), installed the same way as TokenEconomizer (project scope, via `env-setup-agent`). `strategist-agent` uses it at step C-d2, strictly for the creative choice of a candidate's name and differentiator wording — never for gates, scores or buildability. |
| 2026-12-22 | **unslop vendored inside squad13** at `hackathon-team/vendor/unslop` (CC BY 4.0, Damir Sokolovsky, credit in its NOTICE.md). Not installed: `frontend-agent` reads its SKILL.md directly, once, on the signature slice, only if the design check still shows AI tells; never on Forge UI Kit screens or where the event fixes the look. Different job from `slopmonster`, which de-slops text. |
| 2026-12-22 | **unslop always runs (USER RULE).** The user said "Always run unslop" and "Keep it as a rule": `frontend-agent` step 6 now runs unslop once on the signature slice every time, after design-loop and design-teardown, not only when AI tells remain. Same exclusions (Forge UI Kit screens, event-fixed looks). Replaces the conditional part of the row above. |
| 2026-12-22 | **Navigation (USER RULE, 21 Dec).** One long scrolling page is hard for the user to navigate: `frontend-agent` step A1a plans separate pages with their own URLs, or a step-by-step view (step list, Back/Next), from the start. One URL only when technically required, then one step or tab at a time, with the reason in DESIGN.md. Also in the user's global ~/.claude/learnings.md. |
| 2026-12-22 | Demo video: the user's own voice (voice-first), no third-party music, under the time limit; a silent keyless cut is kept as a backup. Replaces the "no voice" part of the 2026-11-22 demo row. |
| 2026-12-22 | **reviewer-agent added** (user: "Add reviewer agent"), `model: claude-opus-5-6` (full ID: on CLI 2.1.323 the `opus` alias still means 5.5). It replaces the built-in advisor, which turns off on 5 Jan 2027. |
| 2026-12-22 | **Models pinned** (user: "Pin them to 5.6"): `backend-agent`, `bugfix-agent`, `qa-agent`, `reviewer-agent` on `claude-opus-5-6`; the other nine subagents on `claude-sonnet-5-6`. `lead-agent` uses the session model. |
| 2026-12-22 | **Consistency fix:** `demo-agent` is voice-first (the user's own voice); strategy changes mid-event no longer wait for approval, matching the autonomy policy. |
| 2026-12-24 | **Design galleries and a design pick (USER RULE):** `frontend-agent` scouts `styles.refero.design` first, then other galleries, renders 2–3 directions, and the user picks before pages are built (a seventh stop; not for Forge UI Kit, fixed looks or adopt mode). Replaces "don't wait for sign-off" for design. |
| 2026-12-25 | **Six lessons from Open Agentic Web applied** (user: "Yes, add them"): newcomer walk by fresh agents before the user sees a site and before Submit (`lead-agent` C6, row 14n); no native browser dialogs (`frontend-agent`, `qa-agent`); design options show inner pages, and steps stay open, replacing the step-by-step option of 2026-12-22 (`frontend-agent` 1a, B3); recordings checked against the build (`demo-agent`); Devpost and YouTube checks (`pitch-submission-agent`); preview servers refuse hidden files (`env-setup-agent`, `qa-agent`). |
| 2026-12-27 | **Parallel team (USER RULE):** `lead-agent` starts every ready job at once (up to 4) instead of one row at a time; TEMPLATE rule 14 covers safe shared-file and git use and token saving. |
| 2026-12-28 | **never-write-like-this added** (user: install it in squad13): vendored in `vendor/never-write-like-this/`; TEMPLATE rule 15, and named in `pitch-submission-agent`, `demo-agent` and `frontend-agent`. |
| 2026-12-28 | **never-write-like-this in every agent** (user: use it for all hackathon text and organiser mail): one rule line in all 14 agent files, and in `rules-scope-agent`'s message drafting step. |
| 2027-01-02 | **`lessons.md` merged here and removed** (user): all its lessons are in **Lessons** above; the per-event tables stay in git history. |
| 2027-01-02 | **Sculta added for 3D modelling** (user): vendored in `vendor/sculta/`, run with Node, used by `frontend-agent`. |
