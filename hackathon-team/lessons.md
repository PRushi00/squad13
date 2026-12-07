# Lessons

Permanent. It's never archived or reset. `notes-agent` appends one entry per event at its end, and `lead-agent` and `strategist-agent` read the **Top 3 lessons** of every entry at each kickoff. Suggested rule changes are applied only after the user approves them.

## Atlassian Codegeist 2026, 14 Nov to 7 Dec 2026 (entry submitted 7 Dec; submission period closes 22 Dec 2026 12:00 PT; judging 5 Jan to 3 Feb 2027; results not known)
### Top 3 lessons
1. Check the environment before the code: the blank Forge panel on 22 Nov was local DNS refusing `*.cdn.prod.atlassian-dev.net`, not an app bug, and the same symptom came back on 4 Dec with its cause never confirmed.
2. Test the judge's path on a fresh site, on the exact production build, early: the first such test was 6 Dec, after the feature freeze, and the Rovo install-order bug (ROVO-1239) was known only from a 4 Dec forum read.
3. Read the rules first-hand and record every organiser message as sent or unsent: the rules text came in on 5 Dec, CLR-002 to CLR-005 have no send record, and an agent filled the Devpost form on 7 Dec against a 6 Dec rule that none would.

### Per phase
| Phase | Worked | Didn't | Time (planned → actual) |
|---|---|---|---|
| 0. Kickoff and rules audit | Constraints table with a source per row; rules text pasted 5 Dec (status.md row 20) | Rules page bot-blocked until the paste; Gmail never connected (requirements "Event"; status.md row 27) | not recorded |
| 2. Setup (dev loop) | Walking skeleton passed end to end on dev 3.3.0, 22 Nov (status.md row 31) | Blank panel cost the session; a package swap to stable (D1) was tried before the DNS cause was found (status.md rows 29-30) | not recorded; skeleton 15 to 22 Nov (requirements "Time log") |
| 3. Build, Tier 1 | Build exit met 22 Nov on v3.7.0 (status.md row 26) | Clock ran one step late from timing jitter (P4) | not recorded |
| 4. Verify, Tier 1 | Zero open bugs on the Tier 1 path; BUG-006 retest completed on a new QA ticket (bug-log BUG-006) | Retest blocked when the open question expired (30 Nov) | planned Sun 29 Nov; actual 30 Nov (requirements "Time log") |
| 3. Build, Tier 2 | Shipped and verified on dev 3.20.0 (status.md row 57) | Log line said "escalate" when the ladder had not climbed (BUG-015); silence timing bug BUG-009 | planned due 6 Dec; actual 1 Dec (status.md row 3) |
| 3. Build, Tier 3 | Items 1 to 6 verified live on dev 4 Dec; no scope change (status.md rows 5, 55) | Try-it press did not reach the backend on 4 Dec (status.md row 58); BUG-016 to BUG-028 found in the 4 Dec round | not recorded in sources; actual 1 to 4 Dec |
| 4. Verify and layer 8 platform reviews | Feature freeze 5 Dec, app complete 5 Dec, 200 tests; security fixes BUG-032, 035, 036, 037 (bug-log; status.md row 21) | Reviews found High issues late: BUG-035 cross-tenant link, BUG-032 read-by-id leak | freeze planned Thu 10 Dec; actual 5 Dec (status.md row 23) |
| 5. Demo, pitch and submission prep | Judge guide, fresh-site judge test PASS 6 Dec, production v2 (status.md row 17); video 7 Dec (PROJECT_STATE) | Phase held on the user's 5 Dec instruction; demo-agent and pitch-submission-agent never started, the lead built the video and the form (status.md rows 8, 60-61; lead report 7 Dec) | production planned 11-15 Dec; actual 6 Dec (requirements "Links") |
| 6. Submit | Submitted 7 Dec, 15 days before the official deadline (lead report 7 Dec) | Constraint T1 (no agent on devpost.com) was overridden without a Decisions entry first (requirements "Constraints" T1; D32) | internal submit-by Sun 20 Dec 18:30 IST; actual 7 Dec |

### Stuck loops
- Blank Forge panel, zero resolver logs (22 Nov) → Wi-Fi DNS refused `*.cdn.prod.atlassian-dev.net` → fixed: user set DNS to 1.1.1.1 / 8.8.8.8 (status.md rows 30-31). A stable-package swap was tried first and was not the cause (status.md row 29).
- Same blank panel with no backend logs (4 Dec) → suspected the same host/DNS problem, not confirmed → unresolved in the record (status.md row 56, frontend-agent). The 6 Dec fresh-site test passed (status.md row 17).
- Built-in browser could not render Forge iframes → worked around with the other browser routes (ROSTER "Seeing the app"; lead report 7 Dec). Root cause not recorded.
- Try-it press did nothing on 4 Dec (no sample, no log line) → cause undetermined → cleared by a later round (Try it x2 on 5 Dec, status.md row 58). Cause unresolved.
- BUG-006 retest blocked: the open question had already gone Unconfirmed, and reopening a QA ticket was denied by auto mode (bug-log BUG-006, 30 Nov) → fixed by a new QA ticket ITS-6276, VERIFIED the same day.
- Keep-awake and Remote Control denied by auto mode → both stayed off for the whole event (status.md row 37). Unresolved.
- Gmail connector invalidated 22 Nov and never reconnected (status.md row 33) → organiser emails were manual. Unresolved.
- Status page never created (status.md row 36). Not a blocker for the entry. Unresolved, not needed.

### Rule issues and organiser answers
- CLR-003 (judge sites and Rovo): Atlassian staff, 11 Nov: judges use the demo sites, which include Rovo, and the install link is site agnostic (community thread 103823; status.md row 6). No change to the entry rules.
- ROVO-1239: activating Rovo after install hides the agent until a redeploy (Atlassian staff repro, community thread 86838). Judge guide now says "activate Rovo before installing" (status.md row 4).
- Personal data: Atlassian staff say an account ID alone is not personal data (community thread 54402, comment 9). Not reconfirmed since 2022. Distribution form answered "No" (requirements "Constraints" T6 (d); status.md row 17).
- Rules text pasted 5 Dec resolved CLR-001, 006, 007, 008 and 009 (requirements "Open issues").
- Participation Prize: first 300 eligible submissions. Submitting early was the reason for the 7 Dec entry (requirements "Constraints", line on Participation Prize).
- C18: the production app must keep working through 3 Feb 2027 (requirements "Constraints" C18). Still in force.
- Rules page read first-hand 7 Dec: the entry matched every requirement (commit cfe9700; lead report 7 Dec).
- Unresolved: M1 (CLR-002 to CLR-005) has no record of being sent, and no organiser answer. CLR-002 and CLR-005 are still READY_TO_SEND in clarifications-log.md. That log still shows CLR-001 READY_TO_SEND while requirements say RESOLVED on 5 Dec. Not edited here (the log is rules-scope-agent's file).
- Deviation: T1 (6 Dec) said no agent drives devpost.com. On 7 Dec the lead filled every form field in the built-in browser at the user's request (lead report 7 Dec). The user pressed Submit. Record: D32.

### What judges saw
- Nothing known yet. No judge feedback, scores or organiser feedback appear in any source as of 7 Dec 2026. Judging 5 Jan to 3 Feb 2027.
- Our own proxy only: the fresh-site judge test PASS on 6 Dec (status.md row 17).

### Suggested rule changes (for the user to approve)
**All six APPROVED and APPLIED, 7 Dec 2026 (user: "Apply all six"):** env-setup-agent B step 3 (environment before code); rules-scope-agent B step 7 (send status); lead-agent Autonomy (overriding a written constraint), A step 3 (keep-awake and Remote Control optional), C steps 3 and 4 (superseded by lead; IST phase times).

| Agent file | Change | Reason |
|---|---|---|
| `env-setup-agent.md` | When a Forge panel is blank with zero resolver logs, check DNS for `*.cdn.prod.atlassian-dev.net` before any code change, and check the user's memory notes on known environment issues | 22 Nov root cause; same symptom on 4 Dec |
| `lead-agent.md` | Before the lead does a step that a Constraints row forbids (for example "no agent touches devpost.com"), record the user's override as a USER decision in Decisions | D32 and T1, 7 Dec |
| `rules-scope-agent.md` | Every READY_TO_SEND message gets a SENT or NOT SENT line at each phase start; anything unsent at submit is raised to the user | M1 and CLR-002/005 have no send record |
| `lead-agent.md` | Phase starts and ends are logged with IST times, not dates only; the Time log then supports the "build is late" check | Most Time log rows are "not recorded" or dates only |
| `lead-agent.md` | When the lead does an agent's job, the agent's status row says "superseded by lead" with the reason | demo-agent and pitch-submission-agent stayed "not started" in status.md |
| `lead-agent.md` (phone access) | Keep-awake and Remote Control are optional when auto mode denies them, not a required setup | Both denied for the whole event (status.md row 37) |
