# Requirements and notes: ContextCon: Remember Everything (HackerEarth, host YugabyteDB)

## Event
- Event: ContextCon: Remember Everything. Host: YugabyteDB, on HackerEarth. Online, global, free. Team 1 to 4 (solo allowed).
- Challenge page: https://www.hackerearth.com/community/challenges/hackathon/contextcon-remember-everything/ (also reachable at https://www.hackerearth.com/lp/challenges/contextcon)
- Other event ON HOLD: Open Agentic Web Challenge (phase 7, entry editable until 11 Jan 2027 21:30 IST). Its state is archived at archive/open-agentic-web-2026/status.md. A session resuming it must work from that archive and must not overwrite this file.
- Phase: 0. Kickoff, started 21 Dec 2026 about 19:00 IST (rules-scope-agent audit, first run).
- Last checked: 21 Dec 2026 about 19:00 IST (sources: lead browser capture 21 Dec; WebFetch on both pages; Gmail read-only, zero matches; Meko docs read to 200k of 500k chars).
- Sources used: lead browser capture 21 Dec (C:\Users\nanda\OneDrive\Desktop\Projects\Hackethons\contextcon 2026\modus\notes\event-source-2026-12-21.md). Submission Guide, Judging Criteria and FAQ tabs: read first-hand by lead in the built-in browser on 21 Dec. WebFetch of the landing and challenge pages confirmed the deadline, eligibility, team size, weights and repo/video rules.

## Organiser channels
- Challenge page Discussion tab: https://www.hackerearth.com/community/challenges/hackathon/contextcon-remember-everything/ (tab listed on the challenge page, per lead capture 21 Dec). VERIFIED CHANNEL for CLR drafts (manual: user posts).
- ContextCon Discord channel: https://www.hackerearth.com/community/challenges/hackathon/contextcon-remember-everything/ ("Join the Discord" tab). Paste-only, used only for requesting extra Meko credits. Not used for clarifications.
- Support email: support@hackerearth.com was named in the lead note but is NOT VERIFIED on any official page or organiser mail. Not recorded as a channel. Do not use until verified.
- Gmail: no organiser or HackerEarth mail found (read-only searches 21 Dec, zero threads).

## Team input
Written by lead-agent, 21 Dec 2026. Items 2–6 are carried from the user's 10 Dec answers (Open Agentic Web) and are AWAITING the user's re-confirmation for this event.
1. Seed: user-set direction "Modus" (see Approved direction). Origin: idea suggested by Claude Duet, refined over six critique rounds (Claude, ChatGPT, Gemini) on 21 Dec.
2. Skills / stacks: no stack preference ("anything that can maximise my chance of winning"). Work on Windows; the user's Arch machine is for security work only and is NOT used (USER, 21 Dec: "Instead of Arch, please use Windows").
3. Interests: cybersecurity (user keeps a separate Arch security setup).
4. Reusable earlier work: none for this project (prior-work rule unstated; build everything after 7 Nov 2026, see C14).
5. Team: solo. Blind authors needed for wave-2 helpdesk stories and 20–30 innocent lookalikes (user's brother suggested; AWAITING the user).
6. Availability: whenever the session is active; the user records narration personally (10 Dec). Other commitments: Frontier starts 15 Jan 2027 (hence internal submit-by 14 Jan).
Eligibility: the user confirmed they are 18 or older (USER, 21 Dec: "Well, I'm already 18.").

## Approved direction
**USER-SET, 21 Dec 2026. Project name: Modus** (USER: "Yeah, I'll go with the name Modus."). Strategist skipped (direction set by the user, as in B2). The full locked page is `C:\Users\nanda\OneDrive\Desktop\Projects\Hackethons\contextcon 2026\modus\notes\MODUS.md`; every agent reads it before building. Summary:
- One sentence: when an analyst confirms one helpdesk social-engineering attack, Modus turns its method into a revocable memory in Meko, so the next attack on a different customer (new IP, device, reworded story) is stopped at step 2, before the MFA is changed.
- Parts: 3 plain-code detectors (login, device, payment) → Datapack A; helpdesk agent (AI, no write tools, quote-anchored extraction, can only raise risk, reads Datapack B); validator code writes verified helpdesk signals to A; triage gate (code); case agent (AI, Meko-connected) searches A (unconfirmed multi-victim bursts) and B (confirmed patterns + playbook); policy code (allow / step-up / hold action / review; never lock on a memory match alone); analyst page (timeline, decision trace, Confirm / False alarm / Revoke).
- Data: RBA login dataset as real-world backdrop (CC BY 4.0, attribution); attacks scripted from CISA AA23-320A; helpdesk chats written blind; ~2,000 events total.
- Measure: 3 setups (separate detectors / shared SQL with editable rule table / Modus); caught before takeover, steps early, lookalike false alarms separately, held-out precision/recall, Meko searches and tokens, time from confirm to protection; 3 prompt-injection tests; 3 trace walkthroughs.
- Week-1 go/no-go: a blind-reworded wave-2 story must rank clearly above the innocent lost-phone case in Meko retrieval.
**Lead additions, 21 Dec (from the rules audit, user may override):**
- UI type and languages: Python only (agents, detectors, policy, and a small web server rendering the analyst page as server-side HTML with minimal JavaScript). One language, deployable on Vercel's Python runtime.
- Build and test on Windows; local open-source Meko runs in WSL2 Ubuntu (Meko has no Windows build).
- Demo Link (C7, pending CLR-002): plan a hosted analyst page that (a) replays a recorded full run with its real traces, and (b) offers one capped "live" wave-2 check against Meko Cloud (free-tier lifetime quota protected by a daily cap; fails closed to replay when the cap is hit). Final shape follows the organisers' CLR-002 answer.
- Submission also needs a Presentation upload (C5); pitch-submission-agent plans for it from day one.
- AI model: free tier first (TEMPLATE rule 10); any paid key is a money stop. Lesson from the last event: free-tier first calls took 27–104 s, so test real-model latency in week 1.

## Constraints
Legend: Strict reading in force unless marked. UNCONFIRMED (CLR-nnn) where a clarification is pending.

| ID | Constraint | Quote and source | Status |
|---|---|---|---|
| C1 | Theme and prizes. Theme 03 "Remember the Attacker" (agentic fraud detection). Five awards, $10,000 in total, open to every theme. Team 1 to 4. | Landing: "Five awards, open to every theme." Challenge page header: "Team size: 1 - 4". Theme 03 brief: lead capture 21 Dec (Themes tab). | Theme brief from capture only (not cross-checked in WebFetch). |
| C2 | Meko is mandatory as the context layer. Any model and any MCP client may be used with it. | "Every project must use Meko as its context layer. You can pair it with any model and any MCP client." (landing FAQ; lead capture). | Confirmed on landing. |
| C3 | Theme 03 brief. Separate datapacks for raw signals and for confirmed fraud patterns. Synthetic event stream of up to about 2,000 events with planted takeover attempts. Detection results (attacks caught before takeover, false positives, steps early). Trace walkthroughs for at least 3 decisions. Encouraged: comparison with the same agents without shared memory. | Lead capture 21 Dec, "Theme 03 'Remember the Attacker' brief" (Themes tab). | Capture only. Design constraint with C12. |
| C4 | Data. The brief asks for synthetic events. Internshala (secondary) says synthetic data is required for healthcare and financial-planning themes. Use of the RBA login dataset (CC BY 4.0; attribution to Wiefling et al. 2022, doi 10.1145/3546069) is NOT STATED IN RULES. Working reading: a real dataset may be used only as an attributed source from which synthetic events are derived, and attribution goes in the README, documentation and video. | Internshala: "Healthcare and financial-planning themes require synthetic data; real patient data must not be used." Brief: lead capture. | UNCONFIRMED (CLR-003). Medium. |
| C5 | Submission fields (strict reading = all five). (1) Video URL, walkthrough under 5 minutes. (2) Presentation upload (solution, approach, implementation). (3) Demo Link: "a working prototype or live demo". (4) Repository URL: GitHub, public or open-source, with setup instructions. (5) Documentation, optional (architecture, how Meko is used, token or relevance metrics). Publish Now. Updates allowed up to the deadline; publish the latest changes before close. | Landing: video under 5 minutes; repository "Public or open-source code with setup instructions"; documentation optional. Lead capture 21 Dec for items 2, 3 and the publish/update line (Submission Guide, FAQ 13). | Items 2 and 3 are from the capture only (CLR-004 ride-along). |
| C6 | Repository visibility. Public or open-source with setup instructions. Internshala (secondary): "A public GitHub repository or open-source code repository with setup instructions is mandatory." | Landing and Internshala (quoted above). | Making the repo public is a USER STOP (policy 4). Lead asks the user before any visibility change. The 10 Dec public-repo decision belonged to another event and does not carry over. |
| C7 | Demo Link. "A working prototype or live demo". The rule does not say it must be hosted, publicly reachable, or open during judging (18 to 24 Jan 2027). | Lead capture 21 Dec (Submission Guide). | UNCONFIRMED (CLR-002). Critical. |
| C8 | Judging. Use of Meko 30%. Impact and usefulness 25%. Technical execution 20%. Innovation 15%. Presentation 10%. Total 100%. Judged by Yugabyte experts against the official criteria. | Landing weights confirmed by WebFetch. Sub-bullets and wording from lead capture 21 Dec (Judging Criteria tab, read first-hand by lead in the browser). Internshala: "Projects will be judged by Yugabyte experts based on the official evaluation criteria." | Weights confirmed. Full wording recorded in Judging criteria. |
| C9 | Deadline. "Submissions due Jan 17, 2027, 11:59 PM PT" (landing). Header: "Jan 17, 2027, 7:00 PM - 11:00 PM Asia/Kolkata". Strict reading = 17 Jan 2027, 23:00 IST. | Landing (WebFetch); challenge header (WebFetch: "1:30 PM - 5:30 PM UTC", which equals 7 to 11 PM IST). | UNCONFIRMED (CLR-001). Critical. See Deadlines. |
| C10 | Eligibility. "Developers from anywhere in the world, aged 18 or older. Students, professionals and indie builders are all welcome." Challenge FAQ 1: "open to working professionals and early-career developers". | Landing (WebFetch); lead capture 21 Dec (FAQ 1). Internshala: "Participants must be at least 18 years old." | User confirmed 18+ on 21 Dec. No clarification needed for age. Low. |
| C11 | Phase 7 items. Final Demo Day (finalists demo live, online): date TBD. People's choice ($1,000, community vote). Winners announced February 2027. Judging 18 to 24 Jan 2027. | Landing: "Final Demo Day date to be announced"; "Date TBD"; winners February 2027. Lead capture 21 Dec (People's choice). | Confirmed on landing. |
| C12 | Meko platform limits (Meko docs, llms-full.txt, read to 200k of 500k chars). Free-tier counts are LIFETIME: 1,000 conversation turns, 10,000 memory adds, 1,000 searches of each type. Free plan: maximum 10 datapacks; 100 MB total storage across datapacks; artifacts expire 30 days after last use. Validation holds every pack to Free limits regardless of plan (5 MB per chapter, 100 MB per account). Public datapacks: only Meko Cloud datapacks can be shared; link access requires a signed-in account; a link cannot grant Maintainer. Local Meko: Apache 2.0, one binary, no account; shares only with agents on the same computer. Promotion stays inside one datapack: "A learning is never shared across datapacks." Whether deleting data frees free-tier quota: NOT FOUND in the docs read. Lead correction (21 Dec): a datapack owner can delete a promoted memory in the portal (memories created on or after 9 Sep 2026), and memory_promote cannot be reversed through the MCP tool. Not re-verified by rules-scope-agent. | Meko docs, quotes as above; lead correction recorded as read by lead. | Quota-on-delete: NOT FOUND (open). Design constraint (Medium) for strategist: the separate raw and confirmed datapacks need an explicit transfer, because promotion does not cross datapacks. |
| C13 | Credits and accounts. Extra Meko credits are requested in the ContextCon Discord channel and reviewed by the Meko team. An unanswered Discussion question asks about multiple free accounts and publishing restrictions (benchmark publishing). Working reading: one free Meko account; no published-benchmark claim until the organisers answer. | Landing and challenge page (lead capture 21 Dec, Discord and Discussion tabs). | UNCONFIRMED (CLR-003). Medium. |
| C14 | Prior work. NOT STATED IN RULES. An unanswered Discussion question asks about reuse of prior work. Working reading: everything is built after 7 Nov 2026, except attributed third-party material. | Lead capture 21 Dec (Discussion tab). | UNCONFIRMED (CLR-003). Medium. |
| C15 | Programming language: no restriction. | Admin (anushree.hn) in Discussion: "There is no restrictions on programming language" (lead capture 21 Dec). | Recorded from the capture (not cross-checked). |

Notes on C1 to C15 for the strategist:
- Strategist must handle every Critical item (C7, C9) and any UNCONFIRMED item in its recommendation (see Open issues).
- The "lifetime free-tier" limits (C12) apply to any public demo that uses Meko Cloud.

## Judging criteria
Weights from the landing (WebFetch 21 Dec); wording from the lead capture of the Judging Criteria tab (read first-hand by lead in the browser 21 Dec).

| Criterion | Weight | Quote |
|---|---|---|
| Use of Meko | 30% | "Depth of memory, knowledge, datapacks and the self-learning loop in your build." "Using all parts of the context - conversations, memory, learning, knowledge, artifacts, and decision tracing." "Blending the use of data infrastructure, Postgres inside the context." "Sharing context and collaboration to improve it." |
| Impact & usefulness | 25% | "A real problem, solved for real users." |
| Technical execution | 20% | "Working demo, code quality and architecture." |
| Innovation | 15% | "A fresh take on multi-agent memory and shared context." |
| Presentation | 10% | "Clear demo video and documentation." |
| Total | 100% | |

Prizes (for reference): Grand $4,000; Runner-up $2,500; Second runner-up $1,500; Best use of shared memory $1,000 ("agents building on each other's learning, with a clear decision-trace story"); People's choice $1,000 (community vote).

## Deadlines
- Official deadline (strict reading): 17 Jan 2027, 23:00 IST (= 17:30 UTC = 09:30 PT on 17 Jan).
- Organiser's other stated reading: 11:59 PM PT on 17 Jan 2027 = 18 Jan 2027, 13:29 IST. The earlier reading is used until CLR-001 is answered.
- Judging window: 18 to 24 Jan 2027 (landing). Winners: February 2027. Demo Day: date TBD.
- Secondary-source error: Internshala lists "18 January 2027, 12:29 PM IST". That conflicts with 11:59 PM PT (13:29 IST). Not used.
- Event start: 7 Nov 2026 19:00 IST.

Submit-by (computed, then proposed):
- Duration: 7 Nov 2026 19:00 IST to 17 Jan 2027 23:00 IST = 1,708 h.
- Base: 10% = 170.8 h, clamped to 48 h.
- Additions: +2 h (video must be uploaded); +2 h (Demo Link counted as a hosted deploy under the strict reading); +1 h (several files: presentation and documentation). Total 53 h.
- Cap: 25% of the time remaining at audit (about 163 h): not binding.
- Computed buffer: 17 Jan 2027 23:00 IST minus 53 h = 15 Jan 2027, 18:00 IST.
- PROPOSED internal submit-by: 14 Jan 2027, 18:00 IST (the user's own target of 14 Jan). The earlier date wins. About 3 days of slack before the strict deadline.
- Override: user's 14 Jan target (lead to confirm with the user).

## Open issues
Critical items first. Each row: CLR id, risk, status, working reading, agents affected.

| # | CLR | Risk | Status | Working reading | Affects |
|---|---|---|---|---|---|
| 1 | CLR-001: deadline time zone (C9) | Critical | READY_TO_SEND (manual: Discussion tab; user posts) | 17 Jan 2027 23:00 IST. Submit-by 14 Jan 18:00 IST. | lead-agent, strategist-agent, env-setup-agent, pitch-submission-agent |
| 2 | CLR-002: Demo Link live or recorded (C7) | Critical | READY_TO_SEND (manual) | Live URL a judge can open during judging (18 to 24 Jan). Hosting plan needed; Meko free-tier lifetime quota applies (C12). | strategist-agent, env-setup-agent, backend-agent, demo-agent, pitch-submission-agent, lead-agent |
| 3 | CLR-003: data source, prior work, publishing, accounts (C4, C13, C14) | Medium | READY_TO_SEND (manual) | Synthetic events only, derived from attributed data if any; no prior work except attributed third-party; one free Meko account; no benchmark publication claims yet. | strategist-agent, database-agent, pitch-submission-agent, demo-agent |
| 4 | CLR-004: Presentation and Demo Link required in addition to video and repo (C5), Low, ride-along only | Low | READY_TO_SEND (ride-along) | All five fields required. | pitch-submission-agent |
| 5 | Repository visibility (C6) | Medium (user stop) | Open, needs user | Public or open-source with setup instructions; visibility change needs the user's yes. | lead-agent, pitch-submission-agent, env-setup-agent |
| 6 | Meko Free quota and deletion (C12) | Medium | NOT FOUND (quota-on-delete); promote irreversible via MCP (lead correction) | Assume deletes do not restore quota. Plan demo usage inside the lifetime limits. | strategist-agent, env-setup-agent, backend-agent, database-agent |
| 7 | Separate raw and confirmed datapacks (C3, C12) | Medium (design) | Open | Explicit transfer between datapacks; no automatic cross-datapack promotion. | strategist-agent, backend-agent, database-agent |
| 8 | RBA dataset licence and CC BY 4.0 attribution (C4) | Medium | NOT VERIFIED by rules-scope (licence file not read) | Attribution in README, docs and video; use only as a source for synthetic events. | strategist-agent, database-agent, pitch-submission-agent |
| 9 | Support email (organiser channels) | Low | NOT VERIFIED | Not used. Use the Discussion tab only. | lead-agent |
| 10 | Demo Day date and People's choice vote (C11) | Low (phase 7) | Open, date TBD | Track after results; a live demo needs a dev-loop run before any appearance. | demo-agent, pitch-submission-agent |
| 11 | Meko docs beyond 200k chars (terms, pricing, quota on delete) | Low | Not read | Lead or rules-scope to read the rest by WebFetch with offset 200000 if needed. | rules-scope-agent |

## Dev loop
- Profile: Python, because Strategy and Approved direction name Python only (FastAPI for the analyst page, server-side HTML; FastAPI runs on Vercel's Python runtime later). Adopt mode: no. Project scaffold: new.
- Project folder: C:\Users\nanda\OneDrive\Desktop\Projects\Hackethons\contextcon 2026\modus (git repo, LF). MODUS.md moved by lead (21 Dec) to modus\notes\MODUS.md (git-ignored notes folder, not committed). TRAILGUARD.md (old-name duplicate) stays one level up in contextcon 2026\, outside the repo.
- Virtualenv: C:\Users\nanda\AppData\Local\modus-venv (outside OneDrive). Packages: fastapi 0.168.3, uvicorn 0.58.0, httpx 0.29.0, jinja2 3.1.6.
- Meko: 1.20261215.0 in WSL2 Ubuntu 26.04 (x86_64), data in /home/nandan/.meko, datapacks modus-signals (e4e02623-c519-4414-bb7e-8ac4d7cc2bbf) and modus-patterns (36c2817e-5ab4-46c4-9412-ac9e7c52f97a). Meko Cloud not linked.
- Test target: http://127.0.0.1:8000 (analyst page); Meko web UI http://127.0.0.1:7777, MCP http://127.0.0.1:7777/mcp (reachable from Windows; verified 21 Dec).
- Meko start: `wsl -d Ubuntu -- /home/nandan/.local/bin/meko start`; status: `wsl -d Ubuntu -- /home/nandan/.local/bin/meko status` (wait for "Context engine ready"); stop: `wsl -d Ubuntu -- /home/nandan/.local/bin/meko stop`.
- WSL keep-alive (needed: the distro stops when idle and takes Meko with it): `Start-Process wsl.exe -ArgumentList "-d","Ubuntu","--","sleep","infinity" -WindowStyle Hidden`.
- Fast loop: `C:\Users\nanda\AppData\Local\modus-venv\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 8000 --reload`
- Lint / build: `C:\Users\nanda\AppData\Local\modus-venv\Scripts\python.exe -m py_compile app.py hello_meko.py meko_client.py`
- Checkpoint deploy: none yet (Python/AI profile runs on localhost). Hello-world check: `C:\Users\nanda\AppData\Local\modus-venv\Scripts\python.exe hello_meko.py`
- Logs: Meko `wsl -d Ubuntu -- /home/nandan/.local/bin/meko logs`; app: uvicorn console output.
- Marker / pass condition: "Modus" heading and the memory text "Hello from Modus: test risk signal, not a real customer event" with its id, read back from modus-signals; hello_meko.py prints PASS; no console errors in the built-in browser.
- Verification browser: built-in · render proof: C:\Users\nanda\OneDrive\Desktop\Projects\Hackethons\contextcon 2026\modus\proof\hello-render-2026-12-21.jpg
- Backup repo: https://github.com/PRushi00/modus (private)
- Toolchain verified: git 2.55.0, Node 22.23.5, npm 10.9.9, Python 3.12.10, gh 2.103.3 (logged in as PRushi00), Claude Code 2.1.323, Meko 1.20261215.0 (21 Dec 2026, about 19:10 IST)
- Project-scope plugins: TokenEconomizer and antialgorithm installed with --scope project (project settings in .claude\settings.json, git-ignored). Takes effect at next session start.
- Last loop pass: 21 Dec 2026, about 19:10 IST, hello world PASS (write, conversation read-back, memory by id and listing) and analyst page rendered in the built-in browser with the read-back memory.

## Data model
- Storage: Meko datapacks A (modus-signals) and B (modus-patterns), local Meko; event stream, case registry, campaign registry and conventional SQL baseline rules in SQLite (data/modus.db) behind store.py, because local Meko has SQLite only and its per-datapack Postgres is Meko Cloud-only. Upgrade to Postgres later through the same migrations.
- Environments: dev = local SQLite and local Meko (WSL2, 127.0.0.1); production = none (localhost demo). Meko Cloud not used.
- Entities:
  | Entity | Field | Type | Notes (key, required, relation, index) |
  |---|---|---|---|
  | events | event_id, customer_id, ts, event_type, channel, ip_id, device_id, attrs_json, chat_ref, split, synthetic | TEXT/INTEGER | PK event_id; pseudonyms only; index customer+ts, ip, device; chat text never here |
  | ground_truth | event_id, scenario, campaign_key, is_attack | TEXT/INTEGER | PK and FK to events; detectors never read it |
  | cases | case_id, customer_id, status, policy_action, trace_json | TEXT | PK case_id |
  | campaigns | campaign_id, version, status, writer_agent_id, meko_memory_id, confirmed_by, expires_at | TEXT | PK (campaign_id, version); status active/revoked/expired |
  | rules | rule_id, field, operator, value, action, enabled | TEXT/INTEGER | analyst-editable baseline (setup 2) |
  | Datapack A record | RiskSignalRecord | memory text | customer pseudonym, channel, signal_type, evidence refs, ts, writer agent_id |
  | Datapack B record | CampaignRecord | memory text | fingerprint (pretext, timing, anomalies, step order, probe shape), lookalikes, provenance, status, expires_at, writer campaign_publisher |
- Relations: events 1–1 ground_truth; cases 1–n events (by customer and time window); campaigns 1–n versions; each Datapack B record cites source case ids.
- Migrations: migrations/sqlite/ (0001_init.sql) · Seed: `python demo_reset.py` (Meko memory delete in both datapacks, then SQL reseed; `--skip-meko` for SQL only). Seed inputs: seed/build_seed.py build. Tests: python -m unittest discover -s tests.
- Schemas: records.py (code), docs/data-model.md (doc).
- Data sources (real vs made-up kept apart): real-derived backdrop = RBA login dataset, CC BY 4.0, cite Wiefling et al. 2022, doi 10.1145/3546069, URL https://github.com/das-group/rba-dataset; 1,609 logins from 70 users, pseudonymised, attack and takeover rows dropped. Attack steps scripted from CISA AA23-320A (https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a). See data/seed/SOURCES.md.
- SYNTHETIC: pending user yes. Made-up records (flag synthetic=1): 150 small payments, 100 benign helpdesk chats, wave 1 and wave 2 planted events, 25 blind lookalike cases. Wave 2 and lookalike chat text is still awaiting blind authors (status awaiting_blind_text), so the seed is not demo-complete yet.
- Connection variable: none for SQLite (MODUS_DB optional, default data/modus.db). Meko: MEKO_URL and MEKO_TOKEN in .env (value entered by the user, never in the repo).
- Backup branches: none (local SQLite; reset rebuilds from seed).

## Notes (owned by lead and other agents; left blank here)
(Decisions, Links, Pitch notes, Time log are written by notes-agent. Dev loop by env-setup-agent. Strategy by strategist-agent.)

## Decisions
Labels: USER = the user decided. LEAD = lead-agent decided (or proposed and adopted). AGENT = a specialist agent decided within its own scope. Written by notes-agent, 21 Dec 2026, after phase 2 (Setup).

| # | Decision | Why | Who | When (IST) | Source |
|---|---|---|---|---|---|
| D1 | Project name: Modus | Direction discussion (six critique rounds) | USER | 21 Dec, in the direction discussion (about 13:00–18:30) | Requirements, Approved direction (user quote: "Yeah, I'll go with the name Modus.") |
| D2 | Build on Windows, not the Arch machine (Arch is for security work only) | Meko has no Windows build; Windows is the user's working machine | USER | 21 Dec | Requirements, Team input item 2 (user quote: "Instead of Arch, please use Windows") |
| D3 | User is 18 or older (eligible) | Eligibility rule C10 | USER | 21 Dec | Requirements, Eligibility |
| D4 | Open Agentic Web Challenge on hold; start ContextCon | User's priority | USER | 21 Dec | status.md; archive/open-agentic-web-2026/status.md |
| D5 | Strategist skipped; direction set by the user (MODUS.md is the locked page) | User set the direction in the discussion | USER (process: LEAD) | 21 Dec | status.md Agents table; Requirements, Approved direction |
| D6 | Python only: agents, detectors, policy, and a small web server rendering the analyst page as server-side HTML with minimal JavaScript; Vercel Python runtime later | Rule C15 (no language restriction) plus one-language simplicity | LEAD (user may override) | 21 Dec | Requirements, Lead additions |
| D7 | Demo Link plan: hosted analyst page that replays a recorded full run, plus one capped live wave-2 check against Meko Cloud that fails closed to replay | Rule C7 is unclear; C12 free-tier quota is lifetime | LEAD (pending CLR-002) | 21 Dec | Requirements, Lead additions; clarifications-log CLR-002 |
| D8 | MODUS.md moved to modus\notes\MODUS.md (git-ignored; not committed) | Keep the locked page out of the public repo | LEAD | 21 Dec | Requirements, Dev loop; repo folder notes\ (file present) |
| D9 | Internal submit-by 14 Jan 2027, 18:00 IST | Buffer of 53 h to the 17 Jan 23:00 IST reading; matches the user's own 14 Jan target | LEAD (proposed; user target matches) | 21 Dec | status.md Submit-by; Requirements, Deadlines |
| D10 | Python stack: FastAPI, uvicorn, httpx, jinja2 (in venv) | Smallest set for the server-rendered page and the Meko client | AGENT (env-setup-agent) | 21 Dec, about 19:00–19:10 | Requirements, Dev loop (package list) |
| D11 | Virtualenv outside OneDrive at C:\Users\nanda\AppData\Local\modus-venv | Avoid OneDrive sync inside the venv | AGENT (env-setup-agent) | 21 Dec | Requirements, Dev loop |
| D12 | Meko runs in WSL2 Ubuntu; Windows reaches it at 127.0.0.1:7777. WSL keep-alive is needed (not yet confirmed as running) | Meko has no Windows build; the distro stops when idle | AGENT (env-setup-agent) | 21 Dec | status.md (Meko 1.20261215.0; "Needs: WSL keep-alive"); Requirements, Dev loop |
| D13 | Private repo PRushi00/modus; first commit c3cd240 pushed | Backup and working repo | AGENT (env-setup-agent) | 21 Dec, 19:10:17 IST | git log (c3cd240, 2026-12-21 19:10:17 +0530) |

Open flags on decisions (not decided here):
- Repo visibility (public or open-source for submission, C6): USER stop, not decided.
- TokenEconomizer marketplace in the user-level known_marketplaces.json now points at vendor\tokeneconomizer (was claude-tools\TokenEconomizer). Needs lead or user review (status.md).

## Links
Checked: recorded from the sources named. Not opened again by notes-agent. Dead-link check: not run.

| Link | URL or path | Status and source |
|---|---|---|
| Landing page | https://www.hackerearth.com/lp/challenges/contextcon | Live (lead capture, WebFetch 21 Dec) |
| Challenge page (Discussion tab for CLR drafts) | https://www.hackerearth.com/community/challenges/hackathon/contextcon-remember-everything/ | Live (lead capture 21 Dec) |
| Meko docs (llms-full.txt) | Not recorded in any shared file. Lead to add the URL. | Read 21 Dec to 200k of 500k chars (Requirements C12) |
| Meko local web UI | http://127.0.0.1:7777 | Local; verified from Windows 21 Dec (status.md) |
| Meko MCP endpoint | http://127.0.0.1:7777/mcp | Local; verified 21 Dec (Requirements, Dev loop) |
| Analyst page (app) | http://127.0.0.1:8000 | Local; rendered 21 Dec (proof\hello-render-2026-12-21.jpg) |
| Repository | https://github.com/PRushi00/modus | PRIVATE. Must be public or open-source with setup instructions before submit (C6, user stop). |
| Preview / deploy URL | None yet | Vercel not set up. Demo Link not decided (CLR-002). |
| Demo Link / video / presentation / documentation | None yet | Not created |
| Status page | Not created (optional) | status.md |
| Backup repo | https://github.com/PRushi00/modus | Same as Repository (private) |
| Submission page | Not opened by notes-agent. The Submit Now flow opens after the build. | Lead capture 21 Dec |
| RBA login dataset | https://github.com/das-group/rba-dataset (from the phase-2 brief). Licence CC BY 4.0 not verified (open issue 8). | Not opened by notes-agent |
| RBA dataset DOI (attribution) | https://doi.org/10.1145/3546069 | From Requirements C4 (Wiefling et al. 2022) |
| CISA AA23-320A | URL not recorded in any shared file. Lead to add. | Read by lead 21 Dec (see Pitch notes) |
| Event-source capture | C:\Users\nanda\OneDrive\Desktop\Projects\Hackethons\contextcon 2026\modus\notes\event-source-2026-12-21.md | Local, git-ignored |

## Pitch notes
Only measured or observed facts. Each has a source. Facts that are not yet source-backed are listed separately and must not go in the pitch.

Recorded (with source):
1. Meko 1.20261215.0 runs locally in WSL2 Ubuntu, and Windows reaches it at 127.0.0.1:7777. Observed 21 Dec. Source: status.md (env-setup-agent); Requirements, Dev loop.
2. Hello-world check passed on 21 Dec: write, conversation read-back, memory by id and listing. Observed. Source: Requirements, Dev loop (Last loop pass, about 19:10 IST).
3. Analyst page rendered in the built-in browser showing the read-back memory. Observed 21 Dec. Source: same as 2; proof\hello-render-2026-12-21.jpg.
4. Event context: about 3.2K registrations and about 2,954 teams listed. Observed on the challenge page 21 Dec. Source: event-source capture file, Basics. Useful for framing only.

Pending source (lead read these first-hand on 21 Dec, but no URL or capture is saved in any shared file). Do NOT use in the pitch until the lead saves the URL and the primary source:
- MGM Resorts 8-K: about $100M impact (Sep 2023). Source as reported by lead: browser search results.
- Clorox: $380M lawsuit against Cognizant (Jul 2025). Source: browser search results.
- Marks & Spencer: about £300M operating profit hit; online store shut for 46 days (Apr 2025). Source: browser search results.
- CISA AA23-320A: describes help-desk impersonation, MFA transfer, SIM swaps and multi-call reconnaissance. Source: the CISA page itself (lead, 21 Dec).
Note: the three incident figures come from search snippets, which are secondary. For the pitch, use the primary source (the MGM 8-K, the Clorox complaint, the M&S statement). The CISA claims are primary.

Moments where the app solves the user's problem: none yet (no Modus detection run exists; the first run is in build phase).

## Time log
All times IST (Asia/Kolkata). Source per row. Left-to-submit values are measured from 21 Dec 2026 19:10:17 IST, the last timed point; recompute if the build clock moves.

| Phase | Start | End | Time spent | Left to 14 Jan 18:00 (internal) | Left to 17 Jan 23:00 (official, working reading) | Source |
|---|---|---|---|---|---|---|
| Direction discussion (user with Claude, ChatGPT, Gemini; six critique rounds; TrailGuard renamed Modus) | 21 Dec about 13:00 | 21 Dec about 18:30 | about 5.5 h | n/a | n/a | User brief to notes-agent (lead). Not in a repo timestamp; no primary source found. Unverified. |
| 0. Kickoff (rules-scope audit; Open Agentic Web archived by lead) | 21 Dec about 19:00 | Not recorded (status.md still shows Phase 0 at last update) | Not recorded | n/a | n/a | status.md; Requirements (about 19:00). Conflict: see below. |
| 1. Strategy | Skipped | Skipped | 0 | n/a | n/a | status.md Agents table (skipped; user set direction) |
| 2. Setup (env-setup-agent parts A+B) | 21 Dec about 19:00 | 21 Dec 19:10:17 | about 10 min | n/a | n/a | git log: c3cd240 at 2026-12-21 19:10:17 +0530; env-setup note "about 19:10" (agrees) |
| 3. Build | 21 Dec about 19:20 (status.md) | Open | Open | 574 h 50 min (from 19:10) | 651 h 50 min (from 19:10) | status.md Phase line ("started 21 Dec ~19:20 IST"). Not timed in git; first build commit to be recorded. |

Deadline values at 19:10 IST, 21 Dec:
- Internal submit-by: 14 Jan 2027 18:00 IST = 574 h 50 min.
- Official, working reading: 17 Jan 2027 23:00 IST = 651 h 50 min.
- Official, other reading (11:59 PM PT on 17 Jan = 18 Jan 13:29 IST): 666 h 19 min. Not used until CLR-001 is answered.

Conflicts flagged (both values kept, not resolved):
- C-1 Deadline: landing "Jan 17, 2027, 11:59 PM PT" (= 18 Jan 13:29 IST) vs challenge header "Jan 17, 2027, 7:00 PM - 11:00 PM Asia/Kolkata" (= 17 Jan 23:00 IST). Source: event-source capture; Requirements C9. Resolve: CLR-001 answer from the organisers. Working reading: 17 Jan 23:00 IST.
- C-2 Phase: resolved at the time of writing. The earlier status.md read said "Phase: 0. Kickoff"; the lead has since set "Phase: 3. Build, started 21 Dec ~19:20 IST". Build start is therefore 19:20 (status.md) against 19:10:17 (last commit). Both kept; the build's first commit settles it.
- C-3 Kickoff end: no end time in any source. The Setup phase (19:00–19:10) overlapped the Kickoff start.
- C-4 Unexplained entry in Notes: the line "21 Dec (night): friend review -> fixes committed 3892fc2 ... BK-LATEST ... Deploy of all three sites" is in the Notes section. The modus repo log shows only c3cd240 (2026-12-21 19:10:17), so 3892fc2 is not in this repo. The wording ("three sites", "owner approval", "BK-LATEST") does not match ContextCon. Possibly another project's note. Not recorded as a Modus fact. Lead to check. RESOLVED by lead 21 Dec: an Open Agentic Web note written by that event's session after the archive; moved to archive/open-agentic-web-2026/requirements-and-notes.md.
