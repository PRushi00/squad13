# Clarifications log: ContextCon: Remember Everything (HackerEarth, host YugabyteDB)
Append-only. Writer: rules-scope-agent. Only the Status and History lines of earlier entries may change.

Channel for all entries: the challenge page Discussion tab, https://www.hackerearth.com/community/challenges/hackathon/contextcon-remember-everything/ (manual: handed to user; this agent cannot post). Verified in the lead capture 21 Dec (Discussion tab). Support email is NOT verified and is not used. Discord is paste-only and is not used.

Batch: CLR-001 and CLR-002 (Critical, drafted at once) and CLR-003 (Medium) go in one Discussion post, one question per point. CLR-004 (Low) rides along only.

---

### CLR-001: Submission deadline time zone
- Risk: Critical
- Status: READY_TO_SEND
- Rule text and source: "Submissions due Jan 17, 2027, 11:59 PM PT" (https://www.hackerearth.com/lp/challenges/contextcon, WebFetch 21 Dec). Challenge header: "Jan 17, 2027, 7:00 PM - 11:00 PM Asia/Kolkata" (challenge page, lead capture 21 Dec).
- Conflict or gap: 11:59 PM PT on 17 Jan is 13:29 IST on 18 Jan; the header says 23:00 IST on 17 Jan.
- Working reading: 17 Jan 2027, 23:00 IST (the earlier). Internal submit-by 14 Jan 2027, 18:00 IST.
- Affects: lead-agent, strategist-agent, env-setup-agent, pitch-submission-agent
- Channel and recipient: Discussion tab (challenge page). Verified at the challenge page URL.
- Message:
  Subject: ContextCon: submission deadline time zone
  Hello organisers, the landing page says "Submissions due Jan 17, 2027, 11:59 PM PT", while the challenge page header says "Jan 17, 2027, 7:00 PM - 11:00 PM Asia/Kolkata". Which is the final submission deadline? If it is 11:59 PM PT, please confirm the exact IST time. Thank you.
- History:
  - 21 Dec 2026 about 19:00 IST: drafted and logged (READY_TO_SEND, manual). Handed to lead-agent for the user.
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-002: What the Demo Link must be
- Risk: Critical
- Status: READY_TO_SEND
- Rule text and source: "Demo Link: a working prototype or live demo." (Submission Guide, lead capture 21 Dec, read first-hand by lead in the browser.)
- Conflict or gap: whether the link must be a live URL judges can open during judging (18 to 24 Jan 2027), or whether a recorded walkthrough or replay is acceptable. Not stated in the rule text.
- Working reading: a live URL a judge can open during judging, with the lifetime Meko Free limits in mind (Constraints C7, C12).
- Affects: strategist-agent, env-setup-agent, backend-agent, demo-agent, pitch-submission-agent, lead-agent
- Channel and recipient: Discussion tab (challenge page). Verified at the challenge page URL.
- Message:
  Subject: ContextCon: what the Demo Link must be
  Hello organisers, the Submission Guide asks for "a working prototype or live demo" in the Demo Link field. Must that link be a live URL that judges can open during judging (18 to 24 Jan 2027)? Or is a recorded walkthrough or replay mode acceptable? Thank you.
- History:
  - 21 Dec 2026 about 19:00 IST: drafted and logged (READY_TO_SEND, manual).
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-003: Data source, prior work, publishing and accounts
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: Theme 03 brief asks for "synthetic event stream" (lead capture 21 Dec, Themes tab). Internshala (secondary): "Healthcare and financial-planning themes require synthetic data; real patient data must not be used." Prior-work question unanswered in Discussion (lead capture 21 Dec). Benchmark publishing, multiple free accounts and publishing restrictions question unanswered in Discussion (lead capture 21 Dec). Landing: extra Meko credits requested in the Discord channel.
- Conflict or gap: NOT STATED IN RULES for licensed third-party data (for example CC BY 4.0 datasets), prior work, benchmark publishing, and account count.
- Working reading: synthetic events only, derived from an attributed public source if one is used; no prior work except attributed third-party material; one free Meko account; no published-benchmark claim until answered.
- Affects: strategist-agent, database-agent, pitch-submission-agent, demo-agent
- Channel and recipient: Discussion tab (challenge page).
- Message:
  Subject: ContextCon: data source, prior work and publishing
  Hello organisers, (1) The Theme 03 brief asks for a synthetic event stream. May a public dataset with its own licence (for example CC BY 4.0, with attribution) be used as the source from which synthetic events are derived? (2) Is reuse of work created before the event start date allowed, and if so, must it be declared? (3) Are there restrictions on publishing benchmark results, and on how many free Meko accounts a team may use? Thank you.
- History:
  - 21 Dec 2026 about 19:00 IST: drafted and logged (READY_TO_SEND, manual).
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-004: Presentation and Demo Link required in addition to video and repository
- Risk: Low
- Status: READY_TO_SEND (ride-along only; never sent alone)
- Rule text and source: Landing checklist lists video, repository and optional documentation. Submission Guide (lead capture 21 Dec) also lists Presentation upload and Demo Link.
- Conflict or gap: the landing and the Submission Guide list different fields.
- Working reading: all five fields required (strict).
- Affects: pitch-submission-agent
- Channel and recipient: Discussion tab (ride-along with CLR-001 to CLR-003 only).
- Message (ride-along only): "Hello organisers, the landing checklist names the video, repository and documentation, while the Submission Guide also names a Presentation upload and a Demo Link. Are all five fields required? Thank you."
- History:
  - 21 Dec 2026 about 19:00 IST: drafted and logged (READY_TO_SEND, ride-along).
- Organiser response: none yet
- Decision: pending. Working reading in force.
