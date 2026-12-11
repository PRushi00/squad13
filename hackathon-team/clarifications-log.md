# Clarifications log - Open Agentic Web Challenge (2027)
Append-only. Writer: rules-scope-agent. Only the Status and History lines of earlier entries may change.

Channel for all four: manual (handed to user). The organiser's address is NOT verified (no organiser email recorded). Verified channel: the Devpost discussion forum, per https://cognizant-agenticweb.devpost.com/updates (lead first-hand, 10 Dec 2026). The user posts it; this agent cannot post. Slack is paste-only and is not used.

Batch message M1 covers CLR-002 (Critical, drafted at once), CLR-001, CLR-003 and CLR-004 (Medium). One post, so no duplicates.

M1 text (for the forum, post as one thread):
---
Subject: Open Agentic Web Challenge: four rules clarifications

Hello organisers,

I have four questions about the Open Agentic Web Challenge. Each quotes the rules or the 24 Nov office hour.

1. Judges' tokens and free testing. The rules say the project must be "free and unrestricted for judges" until judging ends. The 24 Nov office hour says judges pay for their own tokens and that the app "shouldn't supply tokens at all". Does "free and unrestricted" mean that the site's non-AI features must work with no key, while AI features ask the judge for their own key?

2. Stage Two criteria. The rules list four equally weighted criteria: Technological Implementation, Design, Potential Impact, and Quality of the Idea. The 24 Nov office hour lists five, including community contribution. Which list applies, and what weight does each criterion carry?

3. Validation and actions file. The office hour says an actions.json is required when agents act on the site, and that a validation script is in skills/agentify-website/scripts. Which script is the official Stage One check? What is the required path and format of actions.json? When will the simpler official validator be released?

4. Edits after the deadline. May entrants change the live site or the public repository between the deadline (11 Jan 2027, 08:00 PT) and the end of judging, for example to fix a bug? Or must the submitted version stay unchanged?

Thank you.
---
Before posting, the user should check each quoted phrase against the live rules page and the office-hour summary.

### CLR-002: Judges' LLM tokens versus "free and unrestricted" testing
- Risk: Critical
- Status: READY_TO_SEND
- Rule text and source: "free and unrestricted for judges" until judging ends (rules, https://cognizant-agenticweb.devpost.com/rules, lead first-hand paste 9 Dec); "Your app shouldn't supply tokens at all"; "judges pay for their own tokens" (office hour 24 Nov, item 17, https://cognizant-agenticweb.devpost.com/updates/47965-office-hour-nov-24-9am-pt-q-a-summary)
- Conflict or gap: whether a judge without a key can test the core flow. The spec's default-inference path (spec §4, fd872b9) conflicts in spirit with "no tokens from the app".
- Working reading: the core flow runs with no key. AI features ask the visitor for a BYOK key. No publisher-paid token path.
- Affects: strategist-agent (core flow), backend-agent, frontend-agent, demo-agent, pitch-submission-agent, qa-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user). Verified at https://cognizant-agenticweb.devpost.com/updates
- Message: M1, question 1
- History:
  - 10 Dec 2026 IST: drafted; handed to the user through lead-agent (manual channel, not sent)
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-001: Stage Two criteria (four or five) and weights
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: "equally weighted" criteria: Technological Implementation, Design, Potential Impact, Quality of the Idea (rules, lead paste 9 Dec). Five criteria, including community contribution (office hour 24 Nov, item 1)
- Conflict or gap: four or five criteria; the weight per criterion
- Working reading: five criteria at 20% each, community contribution covered
- Affects: strategist-agent, pitch-submission-agent, demo-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message: M1, question 2
- History:
  - 10 Dec 2026 IST: drafted; batched with CLR-002 (handed to the user, not sent)
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-003: Official Stage One validator and actions.json
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: "an automated script filters out invalid submissions first"; "an official simpler validator is planned before the deadline" (office hour 24 Nov, items 1 and 11). "if agents act on the site, an actions.json" (item 10). Repo: skills/agentify-website/scripts holds build_network.mjs, check_partner.mjs, serve_site.mjs (tree-main.txt, local)
- Conflict or gap: which script is the official check; actions.json path and schema are not in the repo (no actions.json in the tree); whether judges check the six §6 interoperability checks of the spec
- Working reading: run check_partner.mjs and the spec §6 checks; include actions.json at the site base; re-run when the official validator is released
- Affects: integration-agent, backend-agent, env-setup-agent, qa-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message: M1, question 3
- History:
  - 10 Dec 2026 IST: drafted; batched with CLR-002 (handed to the user, not sent)
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-004: Edits after the deadline
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: "you can edit your submission right up to the deadline" (office hour 24 Nov, headline). "The site must stay live until one week after judging ends: 25 Jan 2027" (item 9). Post-deadline edits: NOT STATED IN RULES for this event
- Conflict or gap: whether the live site and repo may change between 11 Jan 08:00 PT and 25 Jan 2027
- Working reading: submitted text frozen at the deadline. Live site unchanged except outage fixes
- Affects: lead-agent, qa-agent, bugfix-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message: M1, question 4
- History:
  - 10 Dec 2026 IST: drafted; batched with CLR-002 (handed to the user, not sent)
- Organiser response: none yet
- Decision: pending. Working reading in force.
