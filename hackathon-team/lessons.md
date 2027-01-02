# Lessons

Permanent. It's never archived or reset. `notes-agent` appends one entry per event at its end, and `lead-agent` and `strategist-agent` read the **Top 3 lessons** of every entry at each kickoff. Suggested rule changes are applied only after the user approves them.

## Standing USER instructions (read at every kickoff, every project)
- **Critique everything, before building (USER, 11 Dec 2026, Open Agentic Web Challenge):** "whenever we are doing it, every critique needs to be done on everything, okay, from the next project onwards." Before the direction gate, run a hostile critic round, as a judge trying to reject the entry, on EVERY part: the idea and its real-world need, why this platform or architecture is required, technical claims (is the "test" or "proof" real or theatre?), security (threat model, prompt injection, trust and signatures), the hostile or uncooperative party case, demo feasibility inside the time limit, reusable ecosystem value, and the pitch wording. Use an independent critic agent plus the user's outside reviewers (Gemini, ChatGPT) when offered. Every point is resolved (built, re-scoped, re-worded, or accepted as a stated limit) before any build agent starts. Repeat a shorter critic round after Build and before Demo and pitch. APPROVED by the user; still to be written into strategist-agent.md and lead-agent.md at this event's retrospective.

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

## Pending rule suggestions (notes-agent, 14 Dec 2026; for the end-of-event retrospective; not applied)
- qa-agent and bugfix-agent: write the git commit hash and deploy IDs into the top of every production suite log.
- lead-agent: record a start clock time (IST) for every phase in status.md.
- notes-agent: when status.md and the log timestamps disagree, record both and flag the conflict; lead reconciles from `vercel inspect` and git.

## Open Agentic Web Challenge, 9 to 21 Dec 2026 (submitted 21 Dec; results not known)
Project: Handover Desk. Submitted on Devpost 21 Dec 2026 (project 1357800). Internal submit-by 9 Jan 2027 14:30 IST; official 11 Jan 2027 21:30 IST.
### Top 3 lessons
1. Re-read the submission against the live site on the day you fill the form. On 21 Dec the write-up still had the old tagline, a "private repo" placeholder, hyphenated codes the site had dropped, and a "BYOK untested" line, although BYOK was tested on 17 Dec.
2. Put the Devpost-only requirements in the submission template from day one: the "how the project follows the open agentic web specifications" section (asked for in the final reminder, missing until 21 Dec), plain text with no markdown, and a real site screenshot as the thumbnail, not a placeholder.
3. Take the real-model run and the final video take early, with the owner present. Free-tier model calls took 27 to 104 s for a first call, the runtime's 90 s per-message deadline cut handoffs, and the owner's first narration take was too noisy and had to be re-recorded.
### Per phase
| Phase | Worked | Didn't | Time (planned → actual) |
|---|---|---|---|
| 0. Kickoff | Team input and rules audit recorded with a source per row | Detail not recorded in the Time log | No planned figure; 9 Dec ~23:00 to 10 Dec 12:45 IST, about 13 h 45 min |
| 1. Strategy | Owner approved the direction on 10 Dec; round 5 competitor check done before the build | Farming idea scrapped by the owner; an auto-approved direction was revoked by the owner about 20 min later; a payroll idea failed the real-world gap test | No planned figure; about 30 min for rounds 1 and 2; rounds 3 to 5 not timed |
| 2. Setup | Three Vercel sites and the private repo live on 11 Dec | Env-setup run stopped mid-deploy on 11 Dec; Chrome Local Network Access blocked the public proof | No planned figure; about 16 h 27 min up to 11 Dec 05:52 IST, including the stop (upper bound) |
| 3. Build | Gates 1 (7/7), 2 (11/11) and 3 (7/7) passed on 11 Dec; drill and signatures ran on the deployed origins | Build end clock not recorded; a provider write window took 8.3 s on Slow 4G (found in Verify) | Not timed |
| 4. Verify | Four QA rounds; 31 bugs logged, 29 verified and 2 closed as test artifacts; zero open on 14 Dec | Long-context agents stalled twice after restarts; a CRLF checkout broke a gate; the deploy time in agent reports (10:30 IST) did not match the logs (09:31 IST) | 11 to 14 Dec; start clock not recorded; ended 14 Dec 10:31 IST |
| 5. Demo and pitch | Keyless cut 104.5 s (14 Dec); voice-first edit on the owner's narration; YouTube video public | Owner's first narration take too noisy, re-recorded; script cut from 263 to 182 words; alignment fix (cut 0.2 s before each spoken line); free-tier real-model footage slow | 14 Dec 10:31 to 12:24 IST team side (about 1 h 54 min); 14 to 21 Dec not timed |
| 6. Submit | Devpost project filled and submitted in one owner session on 21 Dec; repo made public after a clean secret scan; test material removed from production | reCAPTCHA needs the owner present; spec-compliance section missing until 21 Dec; stale text on the last day; an interrupted browser session lost its sign-in (the upload survived as a draft) | Not timed; about 19 days before the internal submit-by (date only) |
### Stuck loops
- Desk agent dropped the partner question's required fields (OBS-001, real-model run, 17 Dec) → weak free model did not copy the fields → fixed in code by sending the object unchanged (c238286); verified on production in test 4.
- Partner refused a 13-character hash prefix, which it requires at 12 (17 Dec) → model copied an on-screen prefix with an extra character → fixed by accepting 12 to 16 hex characters and using the first 12 (7033f93); verified on production in test 4.
- Groq gpt-oss-120b returned empty replies from the desk agent (OBS-002, 17 Dec) → model behaviour, not our code → unresolved; model dropped for the video.
- First model call 27 to 104 s on free tiers, past the runtime's 90 s per-message deadline (vendored runtime, not changed) → handoffs completed on the next message; step 4 skipped in one run → unresolved for a smooth live take.
- Chrome Local Network Access blocked the public https client from the local mock router (11 Dec) → flag in the test browser only (0d6a533); product code unchanged.
- Idle HTTPS connections stalled past the runtime's 10 s bridge handshake (Gate 2) → keep-warm GET after consent → not proven on the owner's network; remains a demo risk.
- CRLF checkout changed the published network.json and failed gate 1 check 1 → deploys now come from a clean LF worktree of HEAD → fixed.
- Provider CLS 0.342 from 25 px loading lines → per-width min-height (77abd81) → CLS 0 on 14 Dec; a client CLS regression of 0.327 on 18 Dec → fixed in 1843132.
- Provider write window blank for 8.3 s on Slow 4G (BUG-028): it imported a store module of about 75 KB → item titles moved to a module with no imports → about 2.0 s after.
- Gate 1 against a local client fails 2 of 7 checks (manifest served over http; runtime copies the BYOK key into a cookie on loopback hosts) → not a leak on production → unresolved in the check; run it against the deployed https origins only.
- Long-context agents stalled after restarts (Verify) → fresh agents with tight briefs finished cleanly → fixed by process.
- Write-up stale on the last day (old tagline, placeholder, codes, "BYOK untested") → re-read against the live site before the form → fixed on 21 Dec.
### Rule issues and organiser answers
- Office hour FAQ (17 Dec): the submitted URL must serve agent-manifest.json; keep the site live 11 Jan to at least 18 Jan; a visitor's key must go straight to the provider or the entry is disqualified (checked in code and by the official checker); entrants must be of legal adult age; sped-up video segments must be labelled; synthetic data is fine if labelled; a no-key demo mode is fine if visitors can enter a key.
- Stage 1 checker (conformance/check_site.mjs) released 16 Dec; PASS on all three sites on 17 Dec, 18 Dec and 21 Dec.
- Devpost final reminder asked for "a description of how your project follows the open agentic web specifications". Not in the write-up until 21 Dec.
- Devpost reCAPTCHA appears when a project is created and must be solved by the owner.
- Devpost employee checkbox has no "No" option (CLR-007); answered truthfully.
- Forum topic 46157 (CLR-003) answered by an organiser (CLR-009, Manager label, confirmed 14 Dec). The rules page blocks fetches; rules were read in the browser.
- YouTube: the subtitles page pre-ticks "make this the default for my channel" (untick it); description links stay unclickable until the channel completes phone verification. The "AI use" question was unanswered after upload; the lead set it to "No" on 21 Dec (real screen recording, the owner's own voice). Resolved.
### Judges' view (if known)
- Not known at 21 Dec. No judge feedback, scores or organiser feedback appear in any source. Our own measures only: Stage 1 PASS on three sites, Lighthouse 100 (18 Dec), unit tests 61/61 (21 Dec). These are not judges' results.
### Suggested rule changes (for the user to approve)
| Agent file | Change | Reason |
|---|---|---|
| `TEMPLATE.md` and `pitch-submission-agent.md` | Add a required "how this project follows the open agentic web specifications" section to the submission template from the first draft. Add two checks: plain text with no markdown in form fields, and a real site screenshot as the thumbnail. | Final Devpost reminder; the section was missing until 21 Dec |
| `pitch-submission-agent.md` | Before any form is filled, re-read every field against the live site and the current repo, and flag each stale phrase (tagline, placeholders, codes, "untested" lines) | Stale text on 21 Dec |
| `pitch-submission-agent.md` (Devpost and YouTube steps) | Devpost: schedule the owner for reCAPTCHA and sign-in. YouTube: untick the subtitles default, answer the altered-content AI question deliberately, and note the phone-verification limit on description links | Devpost and YouTube lessons, 21 Dec |
| `demo-agent.md` | Schedule the real-model take and the owner's narration before the freeze, not in the last week. Keep a keyless cut. Label sped-up segments. Check the final length against the uploaded file, not an earlier cut. | Free-tier latency 27 to 104 s; narration retakes; 109.3 s cut versus 1:45 public video |
| `lead-agent.md` | Record clock times at every phase start and end, including phases 5 to 7. The Time log had no entries from 15 to 21 Dec, so the build-late check had no data. | Time log gap |
| `lead-agent.md` | Batch owner-presence steps (reCAPTCHA, sign-in, publish, Submit) into one owner session | Interrupted session cost the sign-in |
| `qa-agent.md` and `bugfix-agent.md` (carried from the 14 Dec pending list) | Write the commit hash and deploy IDs at the top of every production suite log | Verify timeline mismatch (10:30 vs 09:31 IST) |
| `notes-agent.md` (carried from 14 Dec) | When status.md and log timestamps disagree, record both and flag the conflict | Same mismatch |

**Applied 21 Dec 2026 (user said "Apply them"):** pitch-submission-agent (spec section, plain text, stale-text pass, images everywhere, owner sitting, YouTube settings, uploaded-length check), demo-agent (voice-first option, slow parts early, keyless fallback, uploaded-length only), lead-agent (Time log for every phase incl. 5-7, batched owner sitting), qa-agent (log stamps; key and HTTPS checks on deployed origins only), bugfix-agent (commit and deploy ID in verification logs), notes-agent (record and flag conflicting sources). TEMPLATE.md unchanged: it is the agent-file template; the submission template lives in pitch-submission-agent.

**User lesson (21 Dec 2026, after submission):** "This time, I made a mistake using synthetic data. From next time, I'm going to not repeat this." Applied as a standing rule in strategist-agent (2a) and database-agent (seed step): real public, licensed data first; synthetic only with the user's yes. Partly fixed here: R-07 restore steps adapted from GitLab's real MIT runbook. Event ON HOLD until friends/students review it; then finish once and for all.

## Open Agentic Web Challenge, part 2: restart and resubmission, 21 to 25 Dec 2026
Project: Handover Desk. Reopened 21 Dec, front end restarted 24 Dec, resubmitted 25 Dec (commit eae436a, 15:03 IST). Results not known. Backend, data and rules were kept (lead's brief).
### Top 3 lessons
1. Have people or fresh agents who know nothing about the product walk it before the first submission: the first design passed its live suites in the end, yet most people shown it still found it confusing and the front end was rebuilt after submitting.
2. Never put a browser confirm, alert or prompt on the judge's path: on 25 Dec automated browsers dismissed the native publish confirm and a newcomer walk got stuck. On 14 Dec we had noted it only as missing from the video.
3. A design pick made from first screens is not enough: show the lower sections, the inner pages of every site and how you move between them before building, or the user rejects them one by one.
### What worked / what didn't
- Worked: three rendered directions, user picked "Safety sign" 24 Dec 12:50 IST (status.md, user message).
- Worked: newcomer walks; round 3 finished all six steps (status.md 25 Dec).
- Worked: parallel QA runs exposed lost writes (BUG-050); fixed in 70fd642, 0 of 18 lost on the public service (bug-log, status.md).
- Worked: new narration transcribed and checked; the false "with an AI key" was cut (status.md 25 Dec).
- Worked: final public checks, checker PASS x3, keyless 42/42, open 44/44, gate 2 11/11, gate 3 7/7, layout 25/25 (status.md); unit 71/71 (BUG-050 history).
- Didn't: design attempts rejected in turn as plain, one long page, then slideshow with locked steps (user messages 24 Dec 14:30 to 15:05 IST). Accepted: real website, separate pages, open steps, visible interactions, one bright idea (user 15:26; lead's brief).
- Didn't: a preview server served .env.local with a short-lived Vercel token until closed 25 Dec 08:25 IST (status.md). No value is recorded here.
- Didn't: the prepared Devpost tools note answered "tools used"; the field asks for tools you built (lead's brief; submission.md). Each Devpost page goes live when saved (eae436a).
- Didn't: YouTube silently ignored the custom cover, and the browser upload limit was 10 MB, so a 9.2 MB copy of the 111 s video went up (lead's brief; ffprobe).
- Not tested: real AI key on the new design, real phone, Safari, screen reader (status.md).
### Stuck loops
- Newcomer stuck at publish → native confirm dismissed by automation (lead's brief) → on-page dialog (e27a3c3).
- Fixes causing new bugs: BUG-051 led to 057, 033 to 053 to 059, 056 to 064 → linked by the bug log's "Caused by" lines → 062 and 064 got one placement rule for steps (973081a); 062 to 064 had no qa retest recorded; the lead re-ran their checks on the live site at closing, all pass (open-steps 44/44).
- Newcomer "dead button" → two controls with the same words → renamed (status.md, c64c5bb, 0367d2f).
- Keystone checker failed once ("no model request within 15 s") → cause unknown → 3 of 3 PASS on repeat (status.md).
### Suggested rule changes
**All six APPROVED and APPLIED, 25 Dec 2026 (user: "Yes, add them").**

| Agent file | Change | Reason |
|---|---|---|
| `lead-agent.md` and `qa-agent.md` | Newcomer walk (non-IT friend, hurried judge) before the user sees the site and before Submit. In learnings.md, not in these files | Top lesson 1 |
| `frontend-agent.md`, `qa-agent.md` | No native confirm, alert or prompt on the demo path; ask on the page | Top lesson 2 |
| `frontend-agent.md` | Design options include inner pages of every site. Step 1a: steps stay open, no locked slideshow | Top lesson 3; step 1a still offers a one-step-at-a-time view |
| `demo-agent.md` | Transcribe the user's take and check every statement against the product before editing | One false statement was recorded |
| `pitch-submission-agent.md` | Devpost edits go live on save; "tools" means tools built; confirm the YouTube cover really changed | 25 Dec resubmission |
| `env-setup-agent.md`, `qa-agent.md` | Local preview servers refuse hidden files and bind to loopback; test that /.env.local gives 404 | Token exposed on the preview server |

## Rule change (lead-agent, 22 Dec 2026) — APPLIED 22 Dec on the user's words "Keep it as a rule"
- frontend-agent step 6: USER said "Always run unslop" for ContextCon (22 Dec). Suggest making unslop an always-on pass on the signature slice in frontend-agent.md (and ROSTER decision log), instead of only when AI tells remain. Needs the user's yes to apply permanently.

## ContextCon: Remember Everything, 21 Dec 2026 to 2 Jan 2027 (submitted 2 Jan; judging 18 to 24 Jan; result not known)
Project: Modus, Challenge 3. Published on HackerEarth 2 Jan 10:20 IST, editable until 17 Jan 23:00 IST. All judges, testers and attackers named below were AI playing a part.
### Top 3 lessons
1. Sign in and open the real submission form at kickoff and list every required upload: the source code zip was first seen on 2 Jan 10:09, eleven minutes before Submit.
2. Open every submitted link in the last minutes before Submit: the go-online window had been closed and the site was offline, and only that last check found it (10:15).
3. After Submit, do only what was asked: the lead started judges and checks nobody needed and the user had to stop them.
### What worked / what didn't
- Worked: pass rule and predictions committed before any blind text (36dad11); the one scored run was published as a miss, 3 of 8 attacks paused where 6 were needed, 1 of 8 before the new device where 5 were needed.
- Worked: fresh AI walks changed the product: the memory now changes the advice during the call, and the practice judge reached it unaided (28 Dec, 1 Jan).
- Worked: one folder with two clearly named files for the two upload boxes.
- Worked: finished 12 days ahead of the internal submit-by.
- Didn't: 12 of 43 blind calls were read wrong; live reading was changed afterwards and measured separately.
- Didn't: file picking by pasted path confused the user, who first put the two files in each other's boxes.
- Didn't: CLR-001 to 004 were never recorded as sent (the send-status rule from Codegeist was not followed).
- Not tested: a real restart with auto start, hibernation, Safari, a real second phone after the last changes, real keys for the five AI companies.
### Stuck loops
- Undo changed nothing and gave a false reason (26 Dec) -> rooms began with an example card -> rooms start empty.
- Practice judge's "memory changed it" was not clean (1 Jan) -> testers shared one browser room -> redone one at a time.
- BUG-035 fix (7da78e3) broke the phone talk buttons, BUG-036 High -> two functions placing the same buttons -> e5726bc, verified.
- BUG-038 reopened as half fixed, BUG-039 found -> 172f0ea and 7a1a412, 425 tests pass -> QA never retested them.
- The user's own shell could not see the Python environment (1 Jan) -> it sat in the Claude app's private AppData copy -> new one at the user's home folder.
- Film upload stopped at 73% -> laptop restarted overnight -> picked again.
- Edge on the laptop blocked the tunnel address -> not worked around; tested on the phone.
### Rule issues and organiser answers
- No organiser answer to anything. Deadline zone stayed on the earlier reading (17 Jan 23:00 IST).
- The form required a source code upload that the landing page and Submission Guide, as captured 21 Dec, did not list; the site terms assign posted content to HackerEarth. The user chose to upload the full zip.
### Judges' view (if known)
- Not known. Judging 18 to 24 Jan 2027.
### Suggested rule changes
**All APPROVED and APPLIED, 2 Jan 2027 (user: "Yes, add them").**

| Agent file | Change | Reason |
|---|---|---|
| `rules-scope-agent.md` | At kickoff, ask the user to sign in and open the real form; record every field and upload | Source zip seen on the last day |
| `pitch-submission-agent.md` | Repeat the link check just before the user presses Submit, including that the site answers | Site offline at 10:15 |
| `pitch-submission-agent.md` | For uploads, make one folder with one file per box, each named after its box | Pasted paths, swapped files |
| `lead-agent.md` | The 6 to 7 agents rule ends at Submit; after that, do only what the user asks | Unwanted checks after Submit |
| `lead-agent.md` | Times in status.md come from the system clock, never estimated | 1 Jan times up to about 2.5 h off git |
| `qa-agent.md` | Each practice visitor gets a fresh room or browser profile | Shared room spoiled one walk |
| `learnings.md` (user's file) | Amend "submit links, never paste code": some forms require a code upload, so raise the ownership terms early | This form |
