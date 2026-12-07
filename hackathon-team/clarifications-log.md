# Clarifications log - Atlassian Codegeist 2026
Append-only. Writer: rules-scope-agent. Only the Status and History lines of earlier entries may change.

Shared message M1 covers CLR-002, CLR-003, CLR-004 and CLR-005. It is one message, so there are no duplicates.

M1 channel: manual (handed to user). No verified email exists, because the rules-page address was unreadable and Gmail is disconnected. Options for the user:
- (a) The rules-page "For questions" email, once the user has read it on the live page. This is the formal "written request for clarification".
- (b) A public post on the Atlassian Developer Community with the tag codegeist-2026 (verified at https://community.developer.atlassian.com/t/heads-up-developers-codegeist-2026-is-officially-open/103506).

M1 text:
---
Subject: [Codegeist 2026] Rules clarification: AI assistants, judge test sites, Marketplace copy, post-deadline fixes (CLR-002 to CLR-005)

Hello Codegeist team,

I have four questions about the Codegeist 2026 Official Rules.

1. AI coding assistants. The rules allow open source and authorised third-party tools, and state that "All Submissions remain the intellectual property of the individuals or organizations that developed them." They do not mention AI coding assistants. May an entrant use an AI coding assistant to suggest or draft code, provided the entrant directs the work, reviews and understands all of it, and owns the result?

2. Judges' test environment. The app must install "in a judge's test environment via an installation link". Which Atlassian Cloud plan will the judges' Jira sites be on (Free, Standard or Premium), and will Rovo be enabled on them?

3. Marketplace bonus. The Best Marketplace Published App bonus requires an app that is "published or submitted for listing". Atlassian's documentation says an app submitted for listing cannot be shared through an installation link. May the judges' installation link point to a separate, unlisted copy of the same app?

4. Changes after the deadline. The rules allow a Submission to be modified after the Submission Period only to remove infringing, personal or inappropriate material. Does this also mean that the app deployment behind the installation link must not be updated, for example with a bug fix, between the deadline and the end of judging?

Thank you.
---
Before sending, the user should check the quoted phrases against the live rules page. They come from search snippets.

### CLR-001: Official rules not read first-hand
- Risk: Critical
- Status: READY_TO_SEND
- Rule text and source: whole page, https://codegeist2026.devpost.com/rules (HTTP 403 bot check; not bypassed)
- Conflict or gap: every rules constraint comes from search-engine snippets of the official page or from third-party summaries. Snippets can be cut short or paraphrased.
- Working reading: the strictest reading of each snippet or summary, as written in Constraints C1 to C27.
- Affects: all agents; pitch-submission-agent, demo-agent and lead-agent most
- Channel and recipient: the user (not an organiser). The user opens the pages in their own browser.
- Message: "Please open https://codegeist2026.devpost.com/rules in your normal browser, select all, and save the text as C:\Users\nanda\dev\stillfixed\notes\rules-raw.txt. Do the same for the FAQ and Updates tabs if they exist. Please also copy the email address from the 'For questions' line, and tell me whether the Devpost page names a Discord or discussion board."
- History:
  - 22 Nov 2026 IST: drafted and handed to the user through lead-agent
- Organiser response: n/a
- Decision: pending

### CLR-002: Use of AI coding assistants
- Risk: Critical
- Status: READY_TO_SEND
- Rule text and source: "All Submissions remain the intellectual property of the individuals or organizations that developed them." (https://codegeist2026.devpost.com/rules, snippet). The user's 13 Nov rules summary says: "The Official Rules do not expressly describe generative AI or AI coding assistants by name" (notes/01-platform.md section 7.1).
- Conflict or gap: no rule says whether AI-assisted code counts as the entrant's own work. Winners are verified.
- Working reading: allowed only if the user makes the product decisions, reviews and can explain every line, and owns all rights, with a decision record kept in notes/. This already matches project CLAUDE.md, so no work is blocked.
- Affects: lead-agent, backend-agent, frontend-agent, database-agent, integration-agent, notes-agent, pitch-submission-agent
- Channel and recipient: manual (handed to user). Rules email (unverified address) or the forum tag codegeist-2026 (verified at the announcement URL above).
- Message: M1, question 1
- History:
  - 22 Nov 2026 IST: drafted; handed to the user (Gmail disconnected, no verified email)
- Organiser response: none yet
- Decision: pending

### CLR-003: Judges' test environment (plan, Rovo)
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: the app must install "in a judge's test environment via an installation link" (rules as quoted on https://community.developer.atlassian.com/t/codegeist-2026-swap-a-10-minute-install-test-my-link-in-your-site-yours-in-mine/103885). No plan is named anywhere (thread 103715; no organiser reply).
- Conflict or gap: unknown Jira plan; unknown whether Rovo is on. The Rovo assistant and the Best Agents bonus depend on it.
- Working reading: judges use Jira Free without Rovo. The core flow (Ask, Act) must work fully without Rovo. Rovo features are labelled in the setup steps and video as needing Rovo.
- Affects: backend-agent, frontend-agent, demo-agent, pitch-submission-agent
- Channel and recipient: as M1
- Message: M1, question 2
- History:
  - 22 Nov 2026 IST: drafted; handed to the user
- Organiser response: none yet
- Decision: pending

### CLR-004: Marketplace bonus versus the install link
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: "published or submitted for listing", with the listing link or the Marketplace review ticket (https://codegeist2026.devpost.com/, snippet). Atlassian docs: an app submitted for listing cannot be shared by install link (notes/01-platform.md section 5.4).
- Conflict or gap: whether a separate unlisted copy is acceptable as the judged app.
- Working reading: if a listing goes ahead, judges get a separate unlisted copy with identical code. Decision by 10 Dec, per BLUEPRINT.
- Affects: lead-agent, integration-agent, pitch-submission-agent
- Channel and recipient: as M1
- Message: M1, question 3
- History:
  - 22 Nov 2026 IST: drafted; handed to the user
- Organiser response: none yet
- Decision: pending

### CLR-005: Production deploys after the deadline
- Risk: Medium
- Status: READY_TO_SEND
- Rule text and source: Sponsor and Devpost "may permit you to modify part of your Submission after the Submission Period" to remove infringing, personal or inappropriate material (https://codegeist2026.devpost.com/rules, snippet)
- Conflict or gap: the rules do not say whether the live app behind the install link counts as part of the frozen Submission.
- Working reading: no production deploys from 23 Dec 2026 1:30 AM IST until judging ends on 3 Feb 2027. The production app and install link must stay working, unchanged.
- Affects: lead-agent, qa-agent, bugfix-agent, integration-agent
- Channel and recipient: as M1
- Message: M1, question 4
- History:
  - 22 Nov 2026 IST: drafted; handed to the user
- Organiser response: none yet
- Decision: pending

### CLR-006: Tie-break method
- Risk: Low
- Status: UNRESOLVED
- Rule text and source: if tied "on all applicable criteria, the panel of Judges will vote" (rules, snippet). A third-party summary says ties are compared criterion by criterion, Technological Implementation first (github.com/JannetEkka/DSProjects/issues/86).
- Conflict or gap: whether the criteria are compared in order before the judges vote.
- Working reading: Technological Implementation decides first. Prioritising it costs nothing.
- Affects: strategist-agent, pitch-submission-agent
- Channel and recipient: not sent (Low; may ride along with a later message)
- Message: none
- History:
  - 22 Nov 2026 IST: logged; not sent
- Organiser response: n/a
- Decision: strict reading in force

### CLR-007: Video host and length
- Risk: Low
- Status: UNRESOLVED
- Rule text and source: "The video portion of the Submission should be less than five (5) minutes. Judges are not required to watch beyond five minutes." YouTube, publicly viewable (rules, snippet). The "3 minutes" figure was another entrant's advice.
- Conflict or gap: whether Vimeo is also accepted. The 3-versus-5-minute question is settled by the snippet.
- Working reading: public YouTube video, at most 4:59. The main story lands by 3:00, which BLUEPRINT already plans for.
- Affects: demo-agent, pitch-submission-agent
- Channel and recipient: not sent (Low)
- Message: none
- History:
  - 22 Nov 2026 IST: logged; not sent
- Organiser response: n/a
- Decision: strict reading in force

### CLR-008: "Students only" eligibility field versus the rules text
- Risk: Low
- Status: UNRESOLVED
- Rule text and source: "Individuals who are at least the age of majority where they reside as of the time of entry" (rules, snippet). A third-party report says Devpost's eligibility field reads "Students only" (github.com/helenkwok/grounding-climate/issues/2).
- Conflict or gap: the two readings differ.
- Working reading: the user must meet both: a current student, and at least 18 (India) at the time of entry. The user's student status is in CLAUDE.md. Their age is not recorded and must be confirmed by the user.
- Affects: lead-agent
- Channel and recipient: not sent (only the user can confirm)
- Message: none
- History:
  - 22 Nov 2026 IST: logged; question passed to the user through lead-agent
- Organiser response: n/a
- Decision: pending the user's confirmation

### CLR-009: Teamwork Graph bonus, read and/or write
- Risk: Low
- Status: UNRESOLVED
- Rule text and source: "connects data into Teamwork Graph and/or consumes data from the Teamwork Graph API" (user's docx summary). Another summary says "An app can't do both" (github.com/JannetEkka/DSProjects/issues/86).
- Conflict or gap: whether doing both is allowed. This only matters if the TWG stretch item is built.
- Working reading: reading the graph alone qualifies. Do not also build a connector.
- Affects: strategist-agent, backend-agent
- Channel and recipient: not sent (Low)
- Message: none
- History:
  - 22 Nov 2026 IST: logged; not sent
- Organiser response: n/a
- Decision: strict reading in force
