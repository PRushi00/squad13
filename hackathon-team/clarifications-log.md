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
- Status: CLARIFIED
- Rule text and source: "free and unrestricted for judges" until judging ends (rules, https://cognizant-agenticweb.devpost.com/rules, lead first-hand paste 9 Dec); "Your app shouldn't supply tokens at all"; "judges pay for their own tokens" (office hour 24 Nov, item 17, https://cognizant-agenticweb.devpost.com/updates/47965-office-hour-nov-24-9am-pt-q-a-summary)
- Conflict or gap: whether a judge without a key can test the core flow. The spec's default-inference path (spec §4, fd872b9) conflicts in spirit with "no tokens from the app".
- Working reading: the core flow runs with no key. AI features ask the visitor for a BYOK key. No publisher-paid token path.
- Affects: strategist-agent (core flow), backend-agent, frontend-agent, demo-agent, pitch-submission-agent, qa-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user). Verified at https://cognizant-agenticweb.devpost.com/updates
- Message: M1, question 1
- History:
  - 10 Dec 2026 IST: drafted; handed to the user through lead-agent (manual channel, not sent)
  - 11 Dec 2026 (phase 3 start): still not posted (no record of a user post; forum not reachable from here). Build impact noted: the public model step needs a key; the ChatGPT refinement adds LLM extraction to the handover steps. Working reading unchanged; keyless path for steps 1-6 required. Raised to lead-agent as Critical.
  - 11 Dec 2026 (lead, forum read): reply received, forum topic 46134 (https://cognizant-agenticweb.devpost.com/forum_topics/46134-do-we-need-to-provide-default-model-so-that-judges-can-test-without-their-own-key), organiser Noravee (Manager), 10 Dec. Lead paste, not re-fetched here (forum returns HTTP 403 to WebFetch). Resolved; CLR-002 is CLARIFIED. Risk line above left as written (append-only); risk now resolved, not Critical.
  - 11 Dec 2026: Decision recorded: judges test with their own key (BYOK). A site-funded default is allowed under the organiser's conditions (rate-limited, disclosed in the submission, what a visitor sees at the limit, site key kept on the server, visitor's own key forwarded and never replaced). C17, C18 and C41 updated in requirements-and-notes.md.
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-001: Stage Two criteria (four or five) and weights
- Risk: Medium
- Status: CLARIFIED
- Rule text and source: "equally weighted" criteria: Technological Implementation, Design, Potential Impact, Quality of the Idea (rules, lead paste 9 Dec). Five criteria, including community contribution (office hour 24 Nov, item 1)
- Conflict or gap: four or five criteria; the weight per criterion
- Working reading: five criteria at 20% each, community contribution covered
- Affects: strategist-agent, pitch-submission-agent, demo-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message: M1, question 2
- History:
  - 10 Dec 2026 IST: drafted; batched with CLR-002 (handed to the user, not sent)
  - 11 Dec 2026 (lead, live rules page in the built-in browser): the rules text gives four equally weighted criteria. Question 1 of M1 revision 2 is answered by the rules; not posted.
  - 12 Dec 2026 IST (phase 4 check): rules page not re-readable here (HTTP 403); lead's 11 Dec read used. Resolved.
- Organiser response: none on this question. Answered by the rules text as read by lead, 11 Dec.
- Decision: four criteria at 25% each; community tools count under Potential Impact. The office hour's five-criterion list is not used for weights. Rules text governs. Working reading in force.

### CLR-003: Official Stage One validator and actions.json
- Risk: Medium
- Status: PARTLY CLARIFIED. Part 1 (actions.json) rests on the forum reply logged as CLR-009, role confirmed (organiser manager, 14 Dec). Part 2 (official validator release) open
- Rule text and source: "an automated script filters out invalid submissions first"; "an official simpler validator is planned before the deadline" (office hour 24 Nov, items 1 and 11). "if agents act on the site, an actions.json" (item 10). Repo: skills/agentify-website/scripts holds build_network.mjs, check_partner.mjs, serve_site.mjs (tree-main.txt, local)
- Conflict or gap: which script is the official check; actions.json path and schema are not in the repo (no actions.json in the tree); whether judges check the six §6 interoperability checks of the spec
- Working reading: run check_partner.mjs and the spec §6 checks; include actions.json at the site base; re-run when the official validator is released
- Affects: integration-agent, backend-agent, env-setup-agent, qa-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message: M1, question 3
- History:
  - 10 Dec 2026 IST: drafted; batched with CLR-002 (handed to the user, not sent)
  - 11 Dec 2026: posted by the user as forum topic 46157 (lead; the user said "Yes, post it").
  - 12 Dec 2026 IST (phase 4 check): reply by Noravee (Manager) read in Gmail (Devpost notification, received 12 Dec 02:23 UTC). Organiser answer recorded below.
  - 14 Dec 2026 IST (phase 5 check): official validator still NOT released. The repo folder skills/agentify-website/scripts holds only build_network.mjs, check_partner.mjs, serve_site.mjs (GitHub, read 14 Dec). README still promises the script "before the challenge deadline". No organiser message since 12 Dec 02:23 UTC in Gmail. Status unchanged (part 2 open).
- Organiser response: Noravee (Manager), forum topic 46157, 12 Dec 2026 02:23 UTC: "No actions.json is required, and the spec defines no such file." "The official Stage 1 check is the validation script the README promises. It isn't in the repo yet." "An official validation script will be in this repo before the challenge deadline ... We can't give a date yet." Also: "Set each action's effect carefully, since Stage 1 checks that the page asks before an irreversible one." Also: "bridge ... if other sites will call your network."
- Decision: (a) actions.json: not required; actions go in the agent-manifest actions block; bridge needed for peer calls. CLARIFIED, C8 updated. (b) Official validator: not released, no date. Stays open (Medium); re-check each phase; no further message planned unless the release date goes unannounced past the freeze. Working reading: keep running check_partner.mjs, build_network.mjs --check and the spec §6 checks.

### CLR-004: Edits after the deadline
- Risk: Medium
- Status: CLARIFIED
- Rule text and source: "you can edit your submission right up to the deadline" (office hour 24 Nov, headline). "The site must stay live until one week after judging ends: 25 Jan 2027" (item 9). Post-deadline edits: NOT STATED IN RULES for this event
- Conflict or gap: whether the live site and repo may change between 11 Jan 08:00 PT and 25 Jan 2027
- Working reading: submitted text frozen at the deadline. Live site unchanged except outage fixes
- Affects: lead-agent, qa-agent, bugfix-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message: M1, question 4
- History:
  - 10 Dec 2026 IST: drafted; batched with CLR-002 (handed to the user, not sent)
  - 11 Dec 2026 (lead, live rules page in the built-in browser): rules text answers the question: post-deadline changes are limited to infringing, personal or inappropriate material. Not posted.
  - 12 Dec 2026 IST (phase 4 check): rules page not re-readable here (HTTP 403); lead's 11 Dec read used. Resolved.
- Organiser response: none on this question. Answered by the rules text as read by lead, 11 Dec.
- Decision: freeze the submission at 11 Jan 2027 08:00 PT. After that, the live site changes only for infringing, personal or inappropriate material. Working reading in force (C20).

### CLR-005: Third-party services (Vercel Blob, Otari router) and "authorised"
- Risk: Medium
- Status: CLARIFIED
- Rule text and source: "Third-party SDKs and APIs must be authorised" (rules, lead paste 9 Dec; requirements C16). Otari: office hour item 22 and Devpost email 10 Dec (https://cognizant-agenticweb.devpost.com/updates)
- Conflict or gap: whether a hosting platform's storage (Vercel Blob, synthetic demo state) and a visitor-chosen API router (Otari default base_url, BYOK) need organiser authorisation. Rules page not re-read on 11 Dec (HTTP 403)
- Working reading: allowed as user-chosen and disclosed in the write-up; no publisher-paid tokens
- Affects: backend-agent, env-setup-agent, pitch-submission-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user)
- Message (for the next phase batch, one post with any Low item): "Hello organisers, the rules say 'Third-party SDKs and APIs must be authorised'. Our project uses (a) a hosting platform's storage service to keep synthetic demo state for a static website, and (b) an API router that each visitor selects and pays for with their own key, with a default router that is a sponsor's service. Does either need organiser authorisation? If so, what is the process?"
- History:
  - 11 Dec 2026 IST: drafted and staged in this log (manual channel, not sent)
  - 11 Dec 2026 (lead, live rules page): the rule reads "must be authorized to use them in accordance with any terms and conditions or licensing requirements of the tool". The drafted question misquoted it. Question withdrawn: do not post the M1 question 4 text.
  - 12 Dec 2026 IST (phase 4 check): rules page not re-readable here (HTTP 403); lead's 11 Dec read used. Resolved.
- Organiser response: none needed.
- Decision: no organiser authorisation needed. Vercel Blob and the Otari router are used under their own terms and licences, user-chosen, and disclosed in the write-up. Working reading in force.

### CLR-006: Cognizant employee-only prize (third-party claim)
- Risk: Low
- Status: READY_TO_SEND
- Rule text and source: a third-party grants site (WebSearch 11 Dec, aggregator, not fetched) says Cognizant staff "can win only the Employee Prize". The Cognizant blog (page dated 12 Nov 2026, fetched 11 Dec) says the challenge is "open to developers, researchers, startups, businesses, and students worldwide" and names no employee rule.
- Conflict or gap: aggregator claim against the primary source; official rules page not re-read (OI-11)
- Working reading: no employee-only rule; the user is not Cognizant staff (to confirm with the user)
- Affects: rules-scope-agent
- Channel and recipient: Devpost discussion forum, manual, only with a Medium or Critical message
- Message (ride-along only): "Does the Employee Prize mean that employees of Cognizant are excluded from the main prize pool? Please quote the rule."
- Note 11 Dec: the forum bug report (topic 46136) on the employee checkbox is related; see CLR-007.

### CLR-007: Submission form "Employee of Cognizant/Mozilla/AWS" checkbox
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: forum topic 46136, "Submission form bug: Employee of Cognizant/Mozilla/AWS checkbox is required with no 'No' option" (https://cognizant-agenticweb.devpost.com/forum_topics/46136). Read by lead 11 Dec; the rules-scope fetch returned HTTP 403, and the organiser reply (if any) was not read.
- Conflict or gap: a required answer about employment status with no "No" option. A wrong answer would be a false statement on the entry.
- Working reading: the user answers truthfully, after checking the eligibility question in CLR-006. Nothing is pre-ticked or guessed.
- Affects: pitch-submission-agent, lead-agent (form pre-fill is a stop item for the user)
- Channel and recipient: Devpost forum (ride along with the next M1 revision if no organiser reply on 46136 arrives first)
- Message (ride-along): "The submission form requires an answer to 'Employee of Cognizant/Mozilla/AWS' with no 'No' option. Is there a way to answer 'No'? Please confirm what should be selected by an entrant who is not an employee of those organisations."
- History:
  - 11 Dec 2026 IST: logged from the lead's forum read
  - 12 Dec 2026 IST (phase 4 check): no organiser reply on forum 46136 in the Devpost notifications in Gmail. Forum not readable from here; lead to check.
  - 14 Dec 2026 IST (phase 5 check): still no organiser reply in Gmail (search from 11 Dec). Forum 46136 not readable (403). Not sent; rides along with the next Medium or Critical message, or the office hour question on 17 Dec if the user asks there.
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-008: Open source and public repo (organiser answer)
- Risk: Medium
- Status: CLARIFIED
- Rule text and source: overview "Everything you build is open source"; rules "provided the Entrant complies with applicable open source licenses" (lead paste 9 Dec). Organiser Olivier Francon (Manager), forum topic 46023, about 1 Dec 2026 (https://cognizant-agenticweb.devpost.com/forum_topics/46023): "a public static site is enough"; "No need to open source your repo"; no repo or licence required. Resources FAQ updated to remove "as long as your project itself is open source" (lead paste 11 Dec).
- Conflict or gap: the overview line and the FAQ change; the later organiser answer is the more specific.
- Working reading: open source not required for judging. The user's 10 Dec decision (public repo with an OSI licence) stands as the user's choice.
- Affects: pitch-submission-agent, env-setup-agent (licence file), lead-agent
- Channel and recipient: none (answered)
- History:
  - 11 Dec 2026 IST: answer read by lead on the forum; not re-fetched here (HTTP 403)
- Organiser response: see the rule-text line above (lead paste, 11 Dec)
- Decision: C16 changed. Pitch must not say open source is required. The licence choice is the user's.

### M1 revision 2 (11 Dec 2026, replaces M1 for posting; the original M1 stays above as history)
Question 1 (tokens) is answered by topic 46134, so it is dropped. Questions 2 to 4 are not answered by any forum reply the lead has reported (validator, criteria, edits). Question 4 (third-party services) is CLR-005, a Medium item for this phase batch. CLR-007 rides along only if no reply on 46136 arrives first. Before posting, the user checks every quoted phrase against the live rules page, the updates page and the forum topics.
---
Subject: Open Agentic Web Challenge: rules clarifications

Hello organisers,

I have four questions about the Open Agentic Web Challenge. Each quotes the rules, the 24 Nov office hour or the forum.

1. Stage Two criteria. The rules list four equally weighted criteria: Technological Implementation, Design, Potential Impact, and Quality of the Idea. The 24 Nov office hour lists five, including community contribution. Which list applies, and what weight does each criterion carry?

2. Validation and actions file. The office hour says an actions.json is required when agents act on the site, and that a validation script is in skills/agentify-website/scripts. Which script is the official Stage One check? What is the required path and format of actions.json? When will the simpler official validator be released?

3. Edits after the deadline. May entrants change the live site or the public repository between the deadline (11 Jan 2027, 08:00 PT) and the end of judging, for example to fix a bug? Or must the submitted version stay unchanged?

4. Third-party services. The rules say "Third-party SDKs and APIs must be authorised". Our project uses a hosting platform's storage service to keep synthetic demo state for a static website, and an API router that each visitor selects and pays for with their own key. Does either need organiser authorisation? If so, what is the process?

Thank you.
---
Log status for M1 revision 2: READY_TO_SEND (manual: Devpost forum, user posts). Not sent.
- History:
  - 11 Dec 2026 IST: logged (Low, not sent alone)
- Organiser response: none yet
- Decision: pending. Working reading in force.

### CLR-009: Forum reply on topic 46157 (actions block, runtime, Stage 1 script): organiser manager (CONFIRMED role)
- Risk: Medium
- Status: CONFIRMED as an organiser-side reply (Devpost "MANAGER" label, read by lead on forum 46157, 14 Dec). Still a forum reply, not the validator: the Stage 1 script remains unreleased.
- Rule text and source: forum reply by "Noravee" to "Which validation script is the official Stage One check, and what format must actions.json use?" (https://cognizant-agenticweb.devpost.com/forum_topics/46157-which-validation-script-is-the-official-stage-one-check-and-what-format-must-actions-json-use), Devpost notification in Gmail, 12 Dec 2026 02:23 UTC (thread 1a26810458c9bcb0). Reply text: "No actions.json is required, and the spec defines no such file." Actions go in an actions block in agent-manifest.json. Copies of runtime/ from before 11 December stop such an agent with "Duplicate website tool". "The official Stage 1 check is the validation script the README promises ... It isn't in the repo yet." "Set each action's effect carefully, since Stage 1 checks that the page asks before an irreversible one."
- Conflict or gap: Earlier forum read by lead (topic 46134, 10 Dec) labels Noravee "Manager". The lead's 12 Dec message calls this reply a participant's, not official. This agent could not open devpost.com/Noravee or the forum (HTTP 403), so the role is unverified. Lead's upstream check (cognizant-ai-labs/agentic-web, origin/HEAD 0fcb116): commit 7c2644a (11 Dec) confirms the "Duplicate website tool" behaviour; current docs no longer mention actions.json; templates/agent-manifest.json has an actions block.
- Working reading: treat the actions-block and runtime points as the working build target (backend-agent is upgrading runtime and manifests). Do not treat actions.json as required and do not treat the reply as an organiser rule until the role is verified. The official Stage 1 validator is NOT released (no date).
- Affects: backend-agent, integration-agent, qa-agent, lead-agent
- Channel and recipient: none (no message needed; the question was already posted as topic 46157 by the user on 11 Dec)
- Message: none
- History:
  - 12 Dec 2026 IST (phase 4 check): reply found in Gmail; logged as UNCONFIRMED per lead instruction. CLR-003 part 1 downgraded to match.
  - 14 Dec 2026 IST (phase 5 check): role still unverified (403 on forum and profile). Reply text confirmed as above. Status unchanged.
  - Watch each phase: "Stage 1 validation script released?" (forum, Devpost notifications, and the Devpost/organiser repo). Not released at 12 Dec.
  - 14 Dec 2026 IST (phase 5 check): full reply text read in Gmail (thread 1a26810458c9bcb0). The reply's three points: (1) build_network.mjs --check and check_partner.mjs are "the agentify skill's build and test helpers"; the official Stage 1 check "isn't in the repo yet"; "Participants and judges will run the same script." (2) "No actions.json is required, and the spec defines no such file"; actions go in an actions block in agent-manifest.json; bridge needed for peer calls. (3) "We can't give a date yet." Role still unverified: the forum page and devpost.com/Noravee return 403 to WebFetch. The Devpost notification carries no role label. Lead to read the role label on forum 46157 in the browser.
- Organiser response: none beyond the reply above.
- Decision: 14 Dec 2026 IST, lead read forum 46157 in the browser: the reply author shows "Noravee MANAGER". Treat the actions-block, runtime and "asks before irreversible" points as the organiser working rule. Re-check when the validator ships.

### CLR-010: Submission form fields and judge test instructions (not stated in rules)
- Risk: Low
- Status: READY_TO_SEND (ride-along only; never sent alone)
- Rule text and source: no rule text found on form fields or test instructions. Required items as stated: public URL, text description, one or more screenshots, YouTube video link (rules, lead paste 9 Dec; C46). Judges test with their own key (forum 46134). Secondary: Devpost rules text in a search snippet, 14 Dec (https://cognizant-agenticweb.devpost.com/rules, 403 to WebFetch)
- Conflict or gap: the exact form fields, character limits and any "how to test" or test link field are NOT STATED IN RULES in any source read
- Working reading: submit the four required items; the submission text gives a short judge path (keyless recorded run plus own-key run); no login is required
- Affects: pitch-submission-agent, demo-agent, lead-agent
- Channel and recipient: Devpost discussion forum, manual (handed to user), only as a ride-along
- Message (ride-along only): "Hello organisers, does the submission form ask for test instructions or a test link for judges, and is there a character or item limit on the text description? The rules say the project must be free and unrestricted for judges."
- History:
  - 14 Dec 2026 IST (phase 5 start): drafted and logged (Low). No organiser message found in Gmail that answers it. Lead to read the live submission form in the browser and record its fields in C46.
- Organiser response: none
- Decision: pending. Working reading in force.
