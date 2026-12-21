# Bug log - Open Agentic Web Challenge (2027)

| ID | Title | Severity | Layer | Status |
|---|---|---|---|---|
| BUG-001 | Receipt panel shows a stray literal "null" under the receipt buttons | High | 1 | VERIFIED |
| BUG-002 | Step buttons open a consent card ~3,700 px below, off screen, with no scroll or inline pointer; the step looks frozen | High | 1 | VERIFIED |
| BUG-003 | No-key visitor dead-ends at step 3: it says "ask the assistant in the chat", the chat demands a key, and nothing points to the Keyless mode switch | High | 1 | VERIFIED |
| BUG-004 | Turning on the Keyless mode switch does not re-render: no banner, no keyless step buttons until a reload or another action | High | 1 | VERIFIED |
| BUG-005 | Keyless step 3 output is not labelled "recorded" where it appears, and its copy says the explanation is "in the chat below" where nothing appears | High | 6 | VERIFIED |
| BUG-006 | Step progress and error messages render only in #message near the top of the page (y~496), never at the step; a declined card leaves the step silently unchanged | High | 2 | VERIFIED |
| BUG-007 | At 1440 the checklist table overflows its panel; the "Quote checked in code" column is cut off behind a horizontal scrollbar | High | 1 | VERIFIED |
| BUG-008 | REC-03 exception dialog with an empty reason closes itself and shows the error far off screen | Medium | 2 | VERIFIED |
| BUG-009 | BYOK "Review actions" dialog is unstyled and shows model-facing copy ("The visitor confirms in a dialog first...") | High | critique | VERIFIED |
| BUG-010 | links.json on all three sites still holds the template placeholder `"<network_name>": {}` | Low | 6 | VERIFIED |
| BUG-011 | Two tabs: a stale tab silently overwrites the other tab's case (last write wins, no storage sync) | Medium | 2 | VERIFIED |
| BUG-012 | Outgoing provider request line reads "published, published as version 2" | High | 1 | VERIFIED |
| BUG-013 | Recorded-mode banner is pinned to the left edge, half width, out of line with the page column | High | 1 | VERIFIED |
| BUG-014 | First screen has no clear starting action; "Create handover" invites a click although the demo case already exists | Medium | critique | VERIFIED |
| BUG-015 | On-page receipt does not say the readings were recorded (keyless), and no receipt shows the model requests used | Medium | 6 | VERIFIED |
| BUG-016 | Step 4 hint says "click Open Outgoing provider in the chat below" but the button reads "Open Ridgeline IT Services (fictional)" and appears ~3,800 px below | High | 1 | VERIFIED |
| BUG-017 | Slow first load: the keyless correction button works before the runtime is ready; after a long silent wait the generic runtime dialog appears ("Open action site ... Sign in there if needed") | Medium | 2 | VERIFIED |
| BUG-018 | After Always allow, the console logs a new red error every 20 s per provider (keep-warm iframe of a JSON file in a script-less sandbox) | High | 1 | CLOSED (not a bug, QA test artifact) |
| BUG-019 | Provider write window (step 4 correction request) looks unfinished: native grey buttons, label touching its input, raw fieldset, header flush to the edge, tab title "Action bridge" | High | critique | VERIFIED |
| BUG-020 | On a phone the provider write window renders at 980 px wide (no viewport meta): text and buttons are tiny | High | 3 | VERIFIED |
| BUG-021 | Phone and tablet: the checklist's proof columns (version/hash, signatures, the verbatim quote) sit off-screen in a sideways scroller with no hint, under tall half-empty rows | High | 3 | VERIFIED |
| BUG-022 | Phone: assistant-panel controls on all three sites are under 44 px and some of its text is 10-12 px | Medium | 3 | VERIFIED |
| BUG-023 | Keyboard focus drops to <body> after most step actions and after the exception and approve dialogs close | Medium | 4 | VERIFIED |
| BUG-024 | The step status live region (#message, role=status, aria-live=polite) is detached and re-inserted on every update, so screen readers may not announce step progress or results | Medium | 4 | VERIFIED |
| BUG-025 | Assistant panel text fails WCAG AA contrast on all three sites (grey #999 / #888 / #777 runtime styles) | Medium | 4 | VERIFIED |
| BUG-026 | Provider pages jump on load (CLS 0.34 outgoing desktop, 0.24 incoming mobile): Lighthouse performance 83 and 85 | High | 5 | VERIFIED |
| BUG-027 | "Send the correction request (keyless)" stays enabled after a request is recorded, so a second click raises a second provider-window prompt (a duplicate request) | Medium | 2 | VERIFIED |

### BUG-001: Receipt panel shows a stray literal "null" under the receipt buttons
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, pane width ~800, build 4a10328
- Steps to reproduce: complete the flow to approval (any mode) so a receipt exists, without clicking "Verify this receipt"; scroll to "3. Accept and receipt".
- Expected: nothing under "Download the receipt (JSON) / Print or save as PDF / Verify this receipt".
- Actual: the word "null" is printed under the buttons on the live demo path (receipt screen).
- Evidence: DOM: last child of #receipt-body is text node "null"; screenshot in pane (session 12 Dec 10:43 IST).
- Suspected area: sites/client-desk/script.js renderReceipt(): `body.replaceChildren(..., verification ? renderVerification(verification) : null)`; replaceChildren stringifies null. Fix: spread a conditional array or filter nulls.
- History:
  - 12 Dec 10:44 IST opened by qa-agent
  - 12 Dec 16:47 IST claimed by bugfix-agent
  - 12 Dec 16:48 IST fixed in ba75cf3 by bugfix-agent. Cause: renderReceipt passed a null child to replaceChildren(), which prints it as text. Verified on the prod origin served from local files: last child of #receipt-body is the button row, no "null". Regression check added to keyless-ui-pass. Not deployed yet (deploy after all fixes).
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:00 IST VERIFIED by qa-agent on prod adc8201 (Playwright 1440x900, keyless, no key, step-7 state restored from a full prod run REQ-38DEDB; state-tail.mjs): after approval and before Verify, #receipt-body text has no 'null'; its last child is DIV.form-actions (button row). Verify this receipt then 15/15 Pass. Same result in the full-flow run (retest.mjs). Screenshot st-receipt-1440.png.

### BUG-002: Step buttons open a consent card ~3,700 px below, off screen, with no scroll or inline pointer; the step looks frozen
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, widths 878 and 1440x900, build 4a10328
- Steps to reproduce: fresh profile; scroll to "2. Check the handover"; click "Read the outgoing provider's evidence" (step 1) or "Run the drill on R-07 version 1" (step 2).
- Expected: the consent card is visible, or the page scrolls/points to it ("Answer the card in the assistant below" with a link), and the step shows a waiting state.
- Actual: the button just greys out. The card ("Contact Ridgeline IT Services (fictional) on your behalf? Allow / Always allow / Decline") renders in the chat at page y=5628 while the viewport sits at y=1548-2448 (1440x900). No scroll, focus goes to <body>. A judge sees nothing happen. Same for card 2 (incoming). The hint text "The assistant asks for consent on a card" does not say where.
- Evidence: measured in pane: step-2 button top 1977, card "Always allow" top 5628, scrollY unchanged 1548 after click; document.activeElement = body.
- More evidence: the same for card 3 in step 7 (incoming test runs, card at y=6488) and the step 4 "Open Ridgeline IT Services (fictional)" prompt (y=6369 vs scrollY 2596), see BUG-016.
- Suspected area: sites/client-desk/script.js step handlers / desk.ask (lib/desk.js): scroll the card into view or show a "waiting for your answer on the card below" line with an anchor; or place the chat beside the steps at wide widths.
- History:
  - 12 Dec 10:52 IST opened by qa-agent
  - 12 Dec 16:48 IST claimed by bugfix-agent
  - 12 Dec 16:50 IST fixed in c5433b7 by bugfix-agent. Cause: the runtime appends cards to the chat at the page bottom and scrolls only the chat box; the page never moved. Fix (page code only): a MutationObserver on #agent-app scrolls a new .ns-consent card (consent and provider-window prompt) to the centre and focuses its title while a page step runs, then scrolls back to the step and focuses its heading. Measured at 1440x900 on the prod origin served from local files: card top 392 of 900 (was 3946), focus on the card title (was body); after Always allow, step 1 top 358 (in view). Step 4 prompt covered by the same observer (see BUG-016).
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): card 1 top 392/bottom 508 of 900 with focus on .ns-consent-title; after Always allow step 1 at top 329 and focus on its h3; card 2 (incoming) top 391 with focus on its title, focus back on step 2 h3 after Always allow. Screenshot rt-card1.png.

### BUG-003: No-key visitor dead-ends at step 3: it says "ask the assistant in the chat", the chat demands a key, and nothing points to the Keyless mode switch
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: fresh profile (no key, Keyless switch off by default); step 1 Always allow; step 2 Always allow (drill fails, as designed); read step 3.
- Expected: with no key set, step 3 either offers the recorded explain ("Explain the failure (keyless, recorded)") or says "No key? Turn on Keyless mode above" with a link to the switch.
- Actual: step 3 shows only "Ask the assistant in the chat below to explain the failure." and no button; step 4 "Route the need..." is disabled. Typing in the chat jumps to AI model settings with "To start, connect an AI provider..." (no mention of Keyless mode). The only way on is the unlabelled-as-an-escape checkbox above step 1 ("Keyless mode: no AI key, recorded AI turns"). Intro copy says "The page works without it: use the recorded check in step 7", which skips the fact that step 3 blocks 4-6.
- Evidence: step buttons in DOM after step 2: "Route the need to the outgoing provider [disabled]", "Run the drill on R-07 version 2 [disabled]", "Approve the versioned handover [disabled]"; step 3 text as quoted.
- Suspected area: sites/client-desk/script.js renderSteps (step 3 when !keyless.active and no key); assistant-section.html no-key line; consider defaulting Keyless on when no key profile exists, or a "Run without a key" CTA in the hero.
- History:
  - 12 Dec 10:56 IST opened by qa-agent
  - 12 Dec 16:50 IST claimed by bugfix-agent
  - 12 Dec 16:51 IST fixed in 6ba0226 by bugfix-agent. Cause: step 3's no-keyless branch only pointed to the chat, which needs a key; nothing pointed to the keyless switch. Fix: step 3 shows "No AI key? Turn on Keyless mode" (turns the mode on, focus lands on "Explain the failure (keyless, recorded)"); assistant no-key status links to Keyless mode in step 2. Verified on the prod origin (local files), fresh profile, no key: steps 1-2, offer -> keyless on, explain -> Cross-checked, step 4 Route enabled. Regression check in keyless-ui-pass.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): after steps 1-2 step 3 shows 'No AI key? Turn on Keyless mode'; click checks the switch and focuses 'Explain the failure (keyless, recorded)'; explain then cross-checks and enables step 4.

### BUG-004: Turning on the Keyless mode switch does not re-render: no banner, no keyless step buttons until a reload or another action
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: fresh profile, Keyless switch off; do steps 1-2 (drill v1 fails); click the "Keyless mode: no AI key, recorded AI turns" switch.
- Expected: the recorded-mode banner appears and step 3 shows "Explain the failure (keyless, recorded)"; step 4 shows "Send the correction request (keyless)".
- Actual: checkbox checked and localStorage handover-desk:keyless = "on", but #keyless-banner stays hidden and the step buttons are unchanged (step 3 still says "Ask the assistant in the chat below"). Only the #message line near the top of the page changes, off screen. The page looks broken; it fixes itself only on reload or the next step action. Same in reverse (switching off leaves keyless buttons and the banner).
- Evidence: after click + 2.3 s: switch.checked=true, localStorage "on", banner.hidden=true, step buttons unchanged (no "Explain the failure (keyless, recorded)").
- Suspected area: sites/client-desk/script.js line ~579: the #keyless-switch change handler calls keyless.on()/off() and setMessage() but never renderAll().
- History:
  - 12 Dec 10:59 IST opened by qa-agent
  - 12 Dec 16:50 IST claimed by bugfix-agent (before BUG-003, which builds on it)
  - 12 Dec 16:50 IST fixed in 609f47b by bugfix-agent. Cause: the switch handler never called renderAll(). Verified (prod origin, local files, 1440): ON -> banner shown and keyless buttons present at once; OFF -> both gone. Regression check added to keyless-ui-pass.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): switch on -> banner shown and 'Send the correction request (keyless)' present with no wait; off -> both gone.

### BUG-005: Keyless step 3 output is not labelled "recorded" where it appears, and its copy says the explanation is "in the chat below" where nothing appears
- Severity: High · Layer: 6
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: Keyless on; steps 1-2; click "Explain the failure (keyless, recorded)".
- Expected: the step 3 result carries the recorded label at the output (e.g. "Recorded reply from the incoming assistant (no model call)"), and the copy does not promise a chat explanation in keyless mode.
- Actual: step 3 reads "The incoming provider's assistant explains the failure in the chat below and names the evidence it needs... Signed request: Procedure for transaction-log replay after snapshot restore. The request matches the signed copy." No recorded/keyless label in the step; the chat shows nothing (Execution log 0 events). The only labels are the top-of-page banner (position: static, scrolled off at y=0 while the step is at y~1900) and the #message line at y=496 ("Explaining the failure (keyless, recorded): done."). The recorded reply text itself is never shown.
- Evidence: step 3 innerText after click (quoted above); #message top y=496; #keyless-banner position static; chat "Execution log 0 events".
- Suspected area: sites/client-desk/script.js renderSteps step 3 (keyless branch); show keyless.explainDrill().recordedReply with KEYLESS_LABEL inline; make the banner sticky or repeat the label per AI step.
- History:
  - 12 Dec 11:02 IST opened by qa-agent
  - 12 Dec 16:51 IST claimed by bugfix-agent
  - 12 Dec 16:53 IST fixed in 34530f9 by bugfix-agent. Cause: the keyless explain did not record that its reply was recorded, and step 3 always rendered the BYOK copy ("in the chat below"). Fix: checkIncomingRequest keeps incomingRequestMode (keyless passes "recorded"; receipt strips it, signed drill unchanged); step 3 shows keyless copy and "Recorded reply from the incoming assistant (keyless, no model call): <need>". Verified on the prod origin (local files), keyless steps 1-3 at 1440: label shown in step 3, no "chat below". Unit test (desk.test.mjs) failed before, passes after; keyless-ui-pass check added. Top banner position: BUG-013.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): step 3 reads 'Recorded reply from the incoming assistant (keyless, no model call): ...' and has no 'chat below'.

### BUG-006: Step progress and error messages render only in #message near the top of the page (y~496), never at the step; a declined card leaves the step silently unchanged
- Severity: High · Layer: 2
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: Keyless on, steps 1-3 done, reload (Always allow is per session), click step 4 "Route the need to the outgoing provider", scroll to the card, click Decline.
- Expected: step 4 shows "You declined contact with the outgoing provider. Nothing was searched." (and "Working: ..." while waiting) next to its button.
- Actual: the card shows "Declined"; step 4 is unchanged ("Next", same buttons). The only feedback, "The visitor declined contact with the outgoing provider. Nothing was searched." (class "message error"), is at page y=496 while the visitor is at y=5415. The same applies to every "Working: ..." and "...: done." line, so long steps look idle. Wording "The visitor" is odd when shown to the visitor.
- Evidence: scrollY 5415 after Decline; #message top y=496 text as quoted; step 4 innerText unchanged.
- Suspected area: sites/client-desk/script.js setMessage/renderMessage and index.html #message placement (line 41); render the message inside the active step or make it a sticky toast; lib/keyless.js wording "The visitor declined".
- History:
  - 12 Dec 11:05 IST opened by qa-agent
  - 12 Dec 12:00 IST severity raised to High by qa-agent (demo-path rule: slow steps have no loading state where the visitor is)
  - 12 Dec 16:53 IST claimed by bugfix-agent
  - 12 Dec 16:54 IST fixed in d95c602 by bugfix-agent. Cause: all status went to the single #message under the intro, hidden while the first action ran. Fix: the one live region moves into the step (or the checklist) that started the action, shown while busy; "The visitor declined" reads "You declined" on the page. Verified on the prod origin (local files), keyless, 1440: while card 1 waits, "Working: Reading..." shows in step 1; after Decline, "You declined contact with the outgoing provider. Nothing was read." in step 1, in view (top 548 of 900; prod: -4683). Regression check in keyless-ui-pass.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): 'Working: Reading the outgoing provider's evidence' inside step 1 while card 1 waits; Decline -> 'You declined contact with the outgoing provider. Nothing was read.' in step 1 at top 548 of 900. Exact repro (reload, step 4 Route, Decline) -> 'You declined contact with the outgoing provider. Nothing was searched.' in step 4 at top 570 of 900.

### BUG-007: At 1440 the checklist table overflows its panel; the "Quote checked in code" column is cut off behind a horizontal scrollbar
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: 1440x900; run step 7 "Check the readings" (or any state with readings); look at "Required items, their status, test basis and signatures".
- Expected: all seven columns fit at 1440 (desktop judge width); the verbatim quote, the product's core proof, is readable.
- Actual: table 1104 px inside a 1021 px .table-wrap (main max-width 1120): a horizontal scrollbar appears and the quote column shows only a sliver (one word per line: "Rotati / record / only: ..."). Status cell "ClaimAccept as exception" also squeezes the button.
- Evidence: measured wrap.clientWidth 1021 vs scrollWidth 1104; pane screenshot of REC-02/REC-03 rows at 1440 (12 Dec 11:12 IST).
- Suspected area: sites/client-desk/styles.css checklist table (column widths, the "Signed by" and "Test basis" columns take most space); consider moving signatures/test basis into the expandable "checks" details, or stacking at <1200.
- History:
  - 12 Dec 11:13 IST opened by qa-agent
  - 12 Dec 16:54 IST claimed by bugfix-agent
  - 12 Dec 16:56 IST fixed in c52087f by bugfix-agent. Cause: 9rem min-width on every cell + 13rem item column = 1,104 px > 1,020 px panel; unbreakable hosts in Signed by. Fix (CSS only): checklist-specific column widths, quote column 24%, break-anywhere for long hosts, no blockquote indent, 60rem min. Measured on the prod origin (local files) after step 7: 1440 and 1366 wrap 1020 = scroll 1020 (prod: 1104), quote column 245 px; below ~1100 px it scrolls inside .table-wrap. Layout fix: no unit test (qa browser check).
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): after step 7 .table-wrap client 1020 = scroll 1020 at 1440 and at 1366; quote column 245 px. Screenshot rt-checklist-1440.png.

### BUG-008: REC-03 exception dialog with an empty reason closes itself and shows the error far off screen
- Severity: Medium · Layer: 2
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: after step 7, click "Accept as exception" on REC-03; leave the reason empty; click "Accept exception".
- Expected: the dialog stays open with an inline error under the reason field (or the button stays disabled until 1-200 characters).
- Actual: the dialog closes; "Give the exception a reason of 1 to 200 characters." appears only in #message near the top of the page (y~496), not visible from the checklist. The visitor must find the button and reopen the dialog.
- Evidence: after click, dialog.open=false, #dialog-reason.validationMessage "", #message text as quoted.
- Suspected area: sites/client-desk/script.js exception dialog handler (validate before close; add required/maxlength to #dialog-reason).
- History:
  - 12 Dec 11:13 IST opened by qa-agent
  - 12 Dec 17:01 IST claimed by bugfix-agent
  - 12 Dec 17:02 IST fixed in ccc9fa7 by bugfix-agent. Cause: the method=dialog confirm button closed the dialog before any check; the refusal then went to the far status line. Fix: confirm click is stopped while the reason is blank (empty or spaces); inline alert under the field, aria-invalid, focus back on the field. Verified on the prod origin (local files), keyless, 1440: empty -> dialog open, error shown, focus #dialog-reason (prod: closed); spaces -> open; valid reason -> closes, exception stored. Regression check in keyless-ui-pass.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:00 IST VERIFIED by qa-agent on prod adc8201 (Playwright 1440x900, keyless, no key, step-7 state restored from a full prod run REQ-38DEDB; state-tail.mjs): REC-03 'Accept as exception' with an empty reason -> dialog stays open, inline 'Give the exception a reason of 1 to 200 characters.', aria-invalid=true, focus on #dialog-reason; spaces only -> stays open; a valid reason closes it and stores incident-register:Refused. Screenshot st-empty-reason-1440.png.

### BUG-009: BYOK "Review actions" dialog is unstyled and shows model-facing copy ("The visitor confirms in a dialog first...")
- Severity: High · Layer: critique
- Status: VERIFIED
- Found on: http://127.0.0.1:8080/ (local copy of sites/client-desk, same files as prod 4a10328), mock router 127.0.0.1:9999, width 800
- Steps to reproduce: BYOK set (mock router); in chat send `website_accept_exception {"id":"incident-register","reason":"..."}` (with a real model: "accept REC-03 as an exception").
- Expected: a dialog styled like the desk's own HTML dialogs, with visitor-facing wording.
- Actual: raw system-font buttons "Confirm actions" / "Cancel", monospace block: "accept_exception - http://127.0.0.1:8080 (irreversible) Accept one non-critical item ... The visitor confirms in a dialog first. Refused for critical items ..." then raw JSON args. Destination and arguments ARE shown (C38 met); only the presentation is weak. The approval in BYOK step 8 goes through this dialog, so judges see it.
- Evidence: pane screenshot 12 Dec ~11:25 IST; cancel result "Customer declined; nothing was submitted." ("Customer" vs "visitor" wording also inconsistent).
- Suspected area: action descriptions in sites/client-desk/site-actions.js (description text doubles as dialog copy); dialog styling in assistant.css for the runtime's review dialog.
- History:
  - 12 Dec 11:27 IST opened by qa-agent
  - 12 Dec 12:00 IST severity raised to High by qa-agent (demo-path rule: judges test BYOK (C17); BYOK approval goes through this dialog)
  - 12 Dec 16:56 IST claimed by bugfix-agent
  - 12 Dec 16:58 IST fixed in 7a3855b by bugfix-agent. Cause: the page's own irreversible actions went through the runtime's generic reviewActions dialog (unstyled, prints the model-facing description and raw JSON). Fix (page code, upstream template pattern): site.js sets engine.onActionConfirm; accept_exception and approve_handover get the desk's check, then its styled #confirm-dialog with visitor wording, exact arguments and the requested action; partner actions keep the runtime dialog. Verified on the prod origin (local files) with the mock router at 1440: dialog "Accept REC-03 as a named exception?" with item, status, reason and "accept_exception on handover-client-desk.vercel.app (irreversible)"; confirm stored REC-03 Refused; a critical-item call opened no dialog. gate2 selectors updated (assertions unchanged; S1 now counts any open dialog). Runtime's "Customer declined; nothing was submitted." is runtime text (runner.js), left as is.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:58 IST VERIFIED by qa-agent on prod adc8201 (Playwright 1440x900, BYOK = dev mock router 127.0.0.1:9999, keyless off, state restored at step 7; byok.mjs): chat 'Call website_accept_exception {id: incident-register, ...}' opens the desk's styled #confirm-dialog 'Accept REC-03 as a named exception?' with visitor wording, item, status, reason and 'Requested by the assistant: accept_exception on handover-client-desk.vercel.app (irreversible)'; no model-facing copy, no raw JSON, no 'Customer'. Cancel -> exceptions [] (nothing stored). Screenshot tools/.tmp/qa/passB/byok-nokeyless.png. (My first two attempts failed on a test-locator clash: /^Send/ matched the page's 'Send the correction request (keyless)' button in keyless mode; not a product bug.)

### BUG-010: links.json on all three sites still holds the template placeholder `"<network_name>": {}`
- Severity: Low · Layer: 6
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/links.json, https://handover-outgoing-provider.vercel.app/links.json, https://handover-incoming-provider.vercel.app/links.json, build 4a10328
- Steps to reproduce: GET /links.json on any site.
- Expected: `{"version":1,"networks":{}}` or real entries for the site's network (judges and validators read the public files).
- Actual: `{"version":1,"networks":{"<network_name>":{}}}`. Functionally harmless (runtime engine.js _loadPublishedLinks looks up the real network name and gets {}), but reads as an unfinished template.
- Evidence: curl output for all three sites (12 Dec 11:20 IST).
- Suspected area: sites/*/links.json (copied from agentify-website templates/links.json).
- History:
  - 12 Dec 11:27 IST opened by qa-agent
  - 12 Dec 17:10 IST claimed by bugfix-agent
  - 12 Dec 17:11 IST fixed in ff365ab by bugfix-agent. Cause: links.json copied from the upstream template, which still holds the placeholder. Fix: each site keys {} by its own network name (client_desk_network, outgoing_handover_network, incoming_handover_network), the key the runtime's _loadPublishedLinks reads; behaviour unchanged. build_network --check exit 0 on all three sites locally; check_partner and the public files re-checked after the deploy (see below).
  - 12 Dec 17:42 IST deployed (adc8201; deployments as above). Public /links.json on all three sites now names the site's network; check_partner OK for outgoing_handover_network and incoming_handover_network from the client origin; build_network --check exit 0 on all three. Ready for qa-agent retest.
  - 12 Dec 17:47 IST VERIFIED by qa-agent on prod adc8201: GET /links.json returns {"version":1,"networks":{"client_desk_network":{}}}, {"networks":{"outgoing_handover_network":{}}}, {"networks":{"incoming_handover_network":{}}} on the three sites; no placeholder.

### BUG-011: Two tabs: a stale tab silently overwrites the other tab's case (last write wins, no storage sync)
- Severity: Medium · Layer: 2
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440, build 4a10328 (Playwright, one browser profile, two tabs)
- Steps to reproduce: open the desk in tab A and tab B; in A change Service to "Tab A service (QA)" and click Create handover; in B (still showing the old case) click "Read the outgoing provider's evidence" and Always allow; reload A.
- Expected: B picks up A's change (storage event) or warns "This case changed in another tab, reload", and never drops A's work.
- Actual: B saves its stale in-memory state; A's new case is gone after reload. The same path can drop an approval/receipt made in another tab.
- Evidence: tools/.tmp/qa/two-tabs.mjs output: "after A create: stored Tab A service" / "after stale B step 1: Tab A case OVERWRITTEN by stale tab B" / "A after reload shows Tab A service: false".
- Suspected area: sites/client-desk/lib/desk.js save() writes the whole this.state; no window "storage" listener in script.js. Fix: listen for storage on handover-desk:v1 and reload state + renderAll, or refuse to save when the stored version changed.
- History:
  - 12 Dec 11:40 IST opened by qa-agent
  - 12 Dec 17:02 IST claimed by bugfix-agent
  - 12 Dec 17:05 IST fixed in 45f0da1 by bugfix-agent. Cause: desk.save() wrote the tab's whole in-memory state unconditionally and the page had no storage listener (last write wins). Fix: desk tracks the stored text it last read/wrote; a stale action is refused and the latest case loaded; a mid-step stale save writes nothing and the step says "This case changed in another tab..."; approve won't attach a receipt to a swapped case; the page live-syncs on storage events. Verified with QA's two-tabs steps on the prod origin (local files): B shows A's new case without reload; after B's step 1 the store keeps "Tab A service (QA)"; A after reload shows it (prod: overwritten). Race (A creates while B's card waits): B's write refused, message in step 1, A's case kept. Unit test in desk.test.mjs failed before, passes after.
  - 12 Dec 17:23 IST follow-up ab06996 by bugfix-agent: the page's desk.save re-render wrapper returned undefined, so approve() (which now refuses when save did not write) reported the stale refusal in a single tab; wrapper now returns save()'s result. Found by gate3 part A pre-deploy (route to local files); gate3 7/7 after. keyless-ui-pass now asserts step 7 reads "Approving the handover: done." (8b8fd09).
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:01 IST VERIFIED by qa-agent on prod adc8201 (Playwright, one profile, two tabs, 1440; exact steps via tools/.tmp/qa/two-tabs.mjs): A creates 'Tab A service (QA)' -> stored; stale tab B runs step 1 with Always allow -> store keeps 'Tab A case'; A after reload shows 'Tab A service (QA)': true (Pass A: OVERWRITTEN / false).

### BUG-012: Outgoing provider request line reads "published, published as version 2"
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-outgoing-provider.vercel.app/, width 611, build 4a10328
- Steps to reproduce: complete step 4 (correction request) and publish v2 on the provider page; reload the provider page.
- Expected: "REQ-0AE5B4 for backup-restore: published as version 2".
- Actual: "REQ-0AE5B4 for backup-restore, published, published as version 2" (status word plus suffix).
- Evidence: provider page text after the keyless UI pass publish (12 Dec 11:44 IST).
- Suspected area: sites/outgoing-provider/script.js line ~104 (status text + `, published as version N`).
- History:
  - 12 Dec 11:45 IST opened by qa-agent
  - 12 Dec 12:00 IST severity raised to High by qa-agent (demo-path rule: visible on the step 5 publish page)
  - 12 Dec 16:58 IST claimed by bugfix-agent
  - 12 Dec 16:59 IST fixed in 8a12995 by bugfix-agent. Cause: renderRequests printed the status word and then ", published as version N". Verified on the prod provider page with /api/requests stubbed (no store write): prod "REQ-0AE5B4 for backup-restore, published, published as version 2"; fixed script "REQ-0AE5B4 for backup-restore: published as version 2" and "REQ-111111 for backup-restore: open". Cosmetic copy fix: no unit test.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): published v2 for REQ-803F29 on the provider page, reloaded: 'REQ-803F29 for backup-restore: published as version 2'. Screenshot rt-provider-line.png.

### BUG-013: Recorded-mode banner is pinned to the left edge, half width, out of line with the page column
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, widths 1440x900 and ~800, build 4a10328
- Steps to reproduce: turn on Keyless mode (or localStorage handover-desk:keyless=on) and reload; look at the first screen.
- Expected: the banner spans the content column (or full width) aligned with the header and hero.
- Actual: at 1440 the yellow banner sits at x=0, width 604 px, while the header/hero column starts at x=176; at ~800 it is 560 px wide from x=0. It reads as a layout glitch on the very first screen of the keyless demo.
- Evidence: measured #keyless-banner left 0 / width 604 vs h1 left 176 at 1440; pane screenshots 12 Dec 10:43 and 11:47 IST.
- Suspected area: sites/client-desk/styles.css .keyless-banner (likely max-width without margin-inline auto, or placed outside the centred container in index.html line 32).
- History:
  - 12 Dec 11:48 IST opened by qa-agent
  - 12 Dec 16:59 IST claimed by bugfix-agent
  - 12 Dec 17:00 IST fixed in f277b70 by bugfix-agent. Cause: global p { max-width: 68ch } capped the banner <p> at 604 px from x=0. Fix: .keyless-banner max-width none (full-width bar under the masthead, text centred). Measured on the prod origin (local files): 1440 -> left 0 width 1440 (prod 604), 800 -> 800 (prod 604), 390 -> 390. CSS only, no unit test.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:03 IST VERIFIED by qa-agent on prod adc8201 (Playwright, keyless on, reload; static.mjs): #keyless-banner left 0 / width 1440 at 1440, 800 at 800, 390 at 390 (= viewport, page scrollWidth = viewport); full-width bar under the masthead. Screenshots st-banner-1440.png, st-banner-800.png, st-banner-390.png.

### BUG-014: First screen has no clear starting action; "Create handover" invites a click although the demo case already exists
- Severity: Medium · Layer: critique
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900 and ~800, build 4a10328, fresh profile
- Steps to reproduce: fresh profile, open the desk, look at the first screen for 30 s as a judge with no context.
- Expected: one obvious first action ("Start the check" / "Run step 1") and a hint for visitors without a key ("No key? Turn on recorded mode").
- Actual: the hero explains the idea well, but the first actionable thing is a prefilled form with "Create handover" (primary) and "Start over with the demo case", while the case HD-... is already created below. The steps (the real flow) start ~1,600 px down; the keyless switch is a small checkbox above step 1; the assistant is ~5,000 px down. A judge is likely to click "Create handover" (harmless, no feedback near the button) and then scroll to find what to do.
- Evidence: fresh-profile page text and screenshots (12 Dec 10:46 IST); step 1 button at page y~1900, chat at y~5600 (1440x900).
- Suspected area: sites/client-desk/index.html hero + section 1; consider collapsing "1. Create the handover" when the demo case is loaded, adding a hero CTA that jumps to step 1, and a no-key hint.
- History:
  - 12 Dec 11:48 IST opened by qa-agent
  - 12 Dec 17:05 IST claimed by bugfix-agent
  - 12 Dec 17:06 IST fixed in f28aa85 by bugfix-agent. Cause: the form's primary "Create handover" was the first action although the demo case exists; no pointer to the steps or Keyless mode. Fix: intro CTA "Start the check at step 1" (only primary control on the first screen) + "The demo case is already loaded. No AI key? Turn on Keyless mode" link; Create handover demoted to secondary; section 1 says the demo case is ready. Verified on the prod origin (local files), fresh profile: 1440x900 and 390x844 first screen shows the CTA (prod: no primary action in view); CTA lands on step 2's section heading (#steps) at top 0. Copy/layout: no unit test.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:03 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profiles; static.mjs): the only primary control in the first viewport is 'Start the check at step 1' (1440x900 top 421, 800x900 top 374, 390x844 top 479; 44 px tall) with the 'No AI key? Turn on Keyless mode' line under it; 'Create handover' is no longer primary. CTA lands on #steps (section top 0, step 1 top 192). Screenshots st-first-1440.png, st-first-800.png, st-first-390.png.

### BUG-015: On-page receipt does not say the readings were recorded (keyless), and no receipt shows the model requests used
- Severity: Medium · Layer: 6
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440, build 4a10328
- Steps to reproduce: complete the keyless flow to approval; read "3. Accept and receipt"; download the receipt JSON.
- Expected: the receipt panel states the reading mode ("Readings: Recorded extraction (no key used)" or the model used) and, per Strategy core flow item 9, the model requests used (0 in keyless).
- Actual: the panel lists versions, signatures and the limits line but never mentions recorded mode; the JSON has extraction {mode:"recorded", label:"Recorded extraction (no key used)"} but no model-request count. A printed/PDF receipt from a keyless run is indistinguishable from a model run.
- Evidence: tools/.tmp/evidence/integration/receipt-ui-download.json keys: kind, schemaVersion, label, meaning, handoverId, service, organisations, decision, acceptedVersions, items, diff, exceptions, providerResponses, extraction, privateFieldsNotSent, limits, signatures; receipt panel text (12 Dec 10:43 IST capture) has no "recorded".
- Suspected area: sites/client-desk/script.js renderReceipt (add receipt.extraction.label line); lib/receipt.js for a modelRequests field if wanted.
- History:
  - 12 Dec 11:52 IST opened by qa-agent
  - 12 Dec 17:06 IST claimed by bugfix-agent
  - 12 Dec 17:07 IST fixed in e337d90 by bugfix-agent (scope per lead: the panel states the extraction mode). Cause: renderReceipt never rendered receipt.extraction. Fix: Readings line on the panel and print (recorded / model / mixed). Verified on the prod origin (local files) with QA's keyless receipt: "Readings: Recorded extraction (no key used): no model request was used for the readings." (prod: no mention of recorded). NOT done: a model-request count in the signed receipt JSON (changes receipt schema, receiptHash, verifyReceipt and the kit) -> flagged to lead-agent. keyless-ui-pass check added.
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:00 IST VERIFIED by qa-agent on prod adc8201 (Playwright 1440x900, keyless, no key, step-7 state restored from a full prod run REQ-38DEDB; state-tail.mjs) (scope per lead decision: the on-screen extraction-mode label only, no model-request count in the signed receipt): receipt panel reads 'Readings: Recorded extraction (no key used): no model request was used for the readings.'

### BUG-016: Step 4 hint says "click Open Outgoing provider in the chat below" but the button reads "Open Ridgeline IT Services (fictional)" and appears ~3,800 px below
- Severity: High · Layer: 1
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build 4a10328
- Steps to reproduce: Keyless on; steps 1-3; click "Send the correction request (keyless)".
- Expected: the hint names the exact button ("Open Ridgeline IT Services (fictional)") and the prompt is visible or scrolled to.
- Actual: hint text "Click the button, then click Open Outgoing provider in the chat below. The provider window opens from that click; confirm the write there." The chat prompt reads "Ridgeline IT Services (fictional) will open its own window... Opens on handover-outgoing-provider.vercel.app [Open Ridgeline IT Services (fictional)] [Cancel]" at page y=6369 while the viewport is at y=2596. No scroll; only "Working: Sending the correction request (keyless)" at y~496.
- Evidence: DOM capture 12 Dec 11:09 IST: Open button top 6369, scrollY 2596; hint text from step 4.
- Suspected area: sites/client-desk/script.js line ~338 (hint copy); prompt placement shared with BUG-002.
- History:
  - 12 Dec 11:58 IST opened by qa-agent
  - 12 Dec 17:00 IST claimed by bugfix-agent
  - 12 Dec 17:01 IST fixed in e26d5a5 by bugfix-agent (scroll part by the BUG-002 observer, c5433b7). Cause: hint hard-coded "Open Outgoing provider", while the runtime labels the button with the bridge brand desk.state.outgoing.name. Fix: hint built from that name. Verified on the prod origin (local files), keyless steps 1-3, 1440: hint names "Open Ridgeline IT Services (fictional)" (matches the button); after the click the prompt button top 458 of 900 with focus on its title (prod 4104); Cancel -> "Action window cancelled; action not started. Nothing was sent." shown in step 4, in view (no request written).
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 17:50 IST VERIFIED by qa-agent on prod adc8201 (Playwright, fresh profile, no key, keyless off, popup blocking on, 1440x900; tools/.tmp/qa/passB/retest.mjs, retest.jsonl): step 4 hint names "Open Ridgeline IT Services (fictional)", the prompt button reads the same, sits at y 457 of 900 with focus on the prompt title; popup opened from that click and REQ-803F29 was recorded. Screenshot rt-open-prompt.png.

### BUG-017: Slow first load: the keyless correction button works before the runtime is ready; after a long silent wait the generic runtime dialog appears ("Open action site ... Sign in there if needed")
- Severity: Medium · Layer: 2
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440, build 4a10328 (Playwright, popup blocking ON, runtime/** and site.js delayed 8 s each via page.route)
- Steps to reproduce: Keyless on, steps 1-3 done; reload on a slow connection; click "Send the correction request (keyless)" as soon as it shows (it is enabled before the runtime loads).
- Expected: the button waits (disabled, "Connecting to the assistant...") until site.js has wired the chat prompt, or the fallback copy fits the app.
- Actual: 24.4 s with only "Working: Sending the correction request (keyless)" at the top of the page, then the vendored fallback <dialog> from runtime/action-transport.js openActionWindow ("Continue at https://handover-outgoing-provider.vercel.app to authorize this action. Sign in there if needed." [Open action site] [Cancel]), unstyled and off-message (no sign-in exists). The popup itself still opens from that click (fresh user activation) and REQ-5EECB6 was created, so suspect "window.open after dynamic import" is NOT a popup-block bug: window.open always runs in the visitor's own click on the prompt.
- Evidence: tools/.tmp/qa/corr-slow.mjs output: "correction button enabled before runtime: true", "prompt appeared after 24395 ms; label: \"Open action site\"", "reference recorded: REQ-5EECB6"; popup screenshot tools/.tmp/qa/corr-popup.png.
- Suspected area: sites/client-desk/script.js (disable keyless correction until the runtime's setActionWindowPrompt is registered by site.js); or statically import action-transport.js and register the prompt in script.js.
- History:
  - 12 Dec 11:58 IST opened by qa-agent
  - 12 Dec 17:07 IST claimed by bugfix-agent
  - 12 Dec 17:10 IST fixed in 653610d by bugfix-agent. Cause: step buttons were enabled before site.js wired the runtime's consent card and window prompt, so early clicks used the fallbacks (browser confirm; transport's generic "Open action site" dialog). Fix: site.js reports boot (ready/failed); the 7 provider-contacting step buttons (incl. the keyless correction) stay disabled with "Connecting to the assistant... The steps start when it is ready." until then; on boot failure they run with the browser confirm. Verified on the prod origin (local files) with runtime/** and site.js delayed 8 s each: read button disabled before the runtime, wait line shown, then the runtime card (no native dialog). Prod same test: button enabled early and a native confirm "Contact Ridgeline IT Services (fictional) at ..." appeared (same root cause as the reported correction dialog).
  - 12 Dec 17:42 IST deployed to prod from a clean LF worktree of adc8201 (handover-client-desk-3gbuslvuy, handover-outgoing-provider-7jorr20xr, handover-incoming-provider-otj6psmwc); prod suites green: keyless-ui-pass 25/25, gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7. Ready for qa-agent retest.
  - 12 Dec 18:02 IST VERIFIED by qa-agent on prod adc8201 (Playwright 1440, popup blocking on, keyless, steps 1-3 done, reload with runtime/** and site.js delayed 8 s each; corr-slow-retest.mjs): 'Send the correction request (keyless)' is disabled before the runtime with 'Connecting to the assistant… The steps start when it is ready.' visible; it became clickable after 33.3 s; the click raised the runtime's own 'Open Ridgeline IT Services (fictional)' prompt (no native dialog, no 'Open action site' fallback); popup opened from that click and REQ-F6AF2F was recorded; no page errors.

### BUG-018: After Always allow, the console logs a new red error every 20 s per provider (keep-warm iframe of a JSON file in a script-less sandbox)
- Severity: High · Layer: 1
- Status: CLOSED (not a bug, QA test artifact)
- Found on: https://handover-client-desk.vercel.app/, width 1440, build adc8201 (Playwright Chromium, fresh profile)
- Steps to reproduce: open the desk with DevTools console open; step 1 "Read the outgoing provider's evidence" -> Always allow; step 2 -> Always allow; wait 60 s.
- Expected: no console errors on the demo path (hard rule: a console error a judge could see is at least High).
- Actual: every 20 s, per allowed provider, Chrome logs "Blocked script execution in 'https://handover-outgoing-provider.vercel.app/.well-known/handover-keys.json?keep-warm=N' because the document's frame is sandboxed and the 'allow-scripts' permission is not set." (and the same for handover-incoming-provider). About 6 errors a minute, growing for as long as the desk is open; a judge who opens DevTools sees a wall of red.
- Evidence: tools/.tmp/qa/passB/probe.jsonl last line: console errors for keep-warm=1, 2, 3 on both provider origins during one 2-minute flow (probe.mjs). Not seen in the shorter retest.mjs run (fewer than 20 s after allow before it ended).
- Suspected area: sites/client-desk/lib/keep-warm.js reload(): the hidden iframe loads a JSON file with sandbox="allow-same-origin"; Chrome's built-in JSON viewer injects a script into JSON documents, which the sandbox blocks and reports. Options: point the frame at a tiny static non-JSON file on each provider (for example an empty HTML or text/plain file under /.well-known/), keeping the same origin and connection pool; then re-check the console stays clean for 2 minutes after both Always allows.
- History:
  - 12 Dec 18:03 IST opened by qa-agent
  - 12 Dec 18:21 IST WITHDRAWN by qa-agent: the error came from my own Playwright addInitScript (a MutationObserver probe injected into every frame, including the script-less keep-warm iframes), not from the product. Proof (keepwarm.mjs, fresh profile, step 1 Always allow, 50 s): no-key run and keyless run -> keep-warm iframe reloads to keep-warm=3 with 0 console errors or warnings; the same run with the observer init script -> 3 'Blocked script execution' errors. The fresh 390 visitor run (no init script, full flow) also had 0 console errors. No fix needed; bugfix-agent should skip it.

### BUG-019: Provider write window (step 4 correction request) looks unfinished: native grey buttons, label touching its input, raw fieldset, header flush to the edge, tab title "Action bridge"
- Severity: High · Layer: critique
- Status: VERIFIED
- Found on: https://handover-outgoing-provider.vercel.app/bridge/action-bridge.html (opened from the client desk's "Open Ridgeline IT Services (fictional)" prompt), widths 1440 and 390, build adc8201
- Steps to reproduce: keyless steps 1-3 on the client desk; step 4 "Send the correction request (keyless)"; click "Open Ridgeline IT Services (fictional)"; look at the window that opens.
- Expected: the provider's own window styled like the provider site (its .button styles, spaced form, padded header), since it is the C38 confirmation a judge sees on the live demo path.
- Actual: "Send the request to the provider" and "Cancel" are default grey system buttons (21 px tall); "Your name" label runs into the input with no gap; the fieldset/legend has browser default borders; the "Outgoing provider (demo)" header sits at x=0 with no padding; the window/tab title reads "Action bridge". Same class of issue as BUG-009 (unstyled confirmation on the demo path).
- Evidence: tools/.tmp/qa/passB/corr-popup-retest.png (1440 run), f390-09-popup.png (phone run); measured buttons 206x21 and 58x21 px.
- Suspected area: sites/outgoing-provider/bridge/write-window.js (it loads ../styles.css but its elements use no site classes: header without the masthead class, buttons with "" / "secondary", label without the field layout); document.title is the vendored bridge page's "Action bridge" (write-window.js can set its own title).
- History:
  - 12 Dec 18:05 IST opened by qa-agent
  - 12 Dec 18:30 IST claimed by bugfix-agent (round 2)
  - 12 Dec 18:30 IST bugfix-agent: commit 2813348. Cause: write-window.js built its elements without the site's classes (no masthead, buttons without .button, bare fieldset/label) and styles.css had no form rules; title named the network. Fix: home-page masthead markup, .button/.button.primary, .fields/.field/.actions rules; title 'Confirm the request: Ridgeline IT Services (fictional)'. Local: buttons 270x44/82x44 (1440), 324x44 (390), label gap 4 px, fieldset border 0, header text x=224/16. keyless-ui-pass check added (0d94953).
  - 12 Dec 18:39 IST bugfix-agent: follow-up 9d1d878 scopes the new form rules to main.write-window, so the provider home's assistant summaries stay unchanged.
  - 14 Dec 08:53 IST bugfix-agent: follow-up 56ddaa0: on production the form rendered before its stylesheet loaded (native 21 px buttons measured by keyless-ui-pass); the window now renders once styles.css has loaded or failed. Deployed handover-outgoing-provider-50c6k5g3m; prod keyless-ui-pass: 44 px site buttons.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1), fresh no-key profiles at 1440 and 390 (flow.mjs): title 'Confirm the request: Ridgeline IT Services (fictional)'; buttons .button.primary 270x44 and .button 82x44; label-to-input gap 4 px; fieldset border 0; masthead brand at x=24; 0 unstyled frames sampled while the window loaded (form first seen at 689 ms / 401 ms, every sampled button >= 44 px). At 390 phone width the form is 324x44 buttons, 16 px text (popup-slow.mjs). Throttled Slow 4G: still 0 unstyled frames, but the window is blank for 8.3 s; logged separately as BUG-028 (not caused by this fix). Evidence: tools/.tmp/qa/passC/flow-1440.jsonl, flow-390.jsonl, w1440-05-popup.png, w390-05-popup.png, popup-none.jsonl.

### BUG-020: On a phone the provider write window renders at 980 px wide (no viewport meta): text and buttons are tiny
- Severity: High · Layer: 3
- Status: VERIFIED
- Found on: https://handover-outgoing-provider.vercel.app/bridge/action-bridge.html, phone emulation 390x844 (isMobile, touch), build adc8201
- Steps to reproduce: on a phone (or Playwright isMobile 390x844), run the no-key flow to step 4 and tap "Open Ridgeline IT Services (fictional)"; or open the bridge URL directly on a phone.
- Expected: the window lays out at the device width (390), body text readable without zoom, buttons at least 44 px.
- Actual: innerWidth 980 (the page has no <meta name="viewport">), so the phone shows the whole form zoomed out to about 40%: body text about 6-7 px on screen and the 21 px buttons about 8 px tall. The provider's main page is fine (innerWidth 390, meta present).
- Evidence: tools/.tmp/qa/passB/bridgevp.mjs output: action-bridge.html {innerWidth: 980, meta: false} vs provider home {innerWidth: 390, meta: true}; fresh390.jsonl "provider popup" vw 980; screenshot f390-09-popup.png.
- Suspected area: sites/outgoing-provider/bridge/action-bridge.html is vendored ("Do not edit", copied by build_network.mjs); write-window.js can append <meta name="viewport" content="width=device-width, initial-scale=1"> to document.head when it renders the write form (alongside the stylesheet it already appends), plus 44 px buttons (BUG-019).
- History:
  - 12 Dec 18:05 IST opened by qa-agent
  - 12 Dec 18:30 IST claimed by bugfix-agent (round 2)
  - 12 Dec 18:30 IST bugfix-agent: commit 0d94953. Cause: the form renders in the vendored bridge page, which has no viewport meta (must stay byte-identical). Fix: write-window.js appends meta viewport width=device-width with its stylesheet when it renders. Local 390 isMobile: innerWidth 390 (was 980), body 16 px, buttons 44 px. keyless-ui-pass checks it.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1) (popup-slow.mjs, 390x844 isMobile/touch, form rendered through the real flow, then the window sized to 390): innerWidth 390 (was 980), meta viewport 'width=device-width, initial-scale=1', pointer coarse, body 16 px, buttons 324x44, name field 324x44 16 px, overflowX 0; cancelled, no request filed. Note: opening action-bridge.html directly still shows 980 because the meta is added only when the form renders; that page is a hidden handshake frame, not a visitor page. Evidence: tools/.tmp/qa/passC/popup-none.jsonl, popup-slow.jsonl, popup-none-390.png.

### BUG-021: Phone and tablet: the checklist's proof columns (version/hash, signatures, the verbatim quote) sit off-screen in a sideways scroller with no hint, under tall half-empty rows
- Severity: High · Layer: 3
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, widths 390x844 and 768x1024, build adc8201
- Steps to reproduce: on a phone (390) run the keyless flow to step 7 "Check the readings"; scroll to "What each claim rests on".
- Expected: at phone and tablet widths each item's status, version and the verbatim "Quote checked in code" (the product's core proof) are readable without discovering a hidden sideways scroll, e.g. rows stacked as cards below ~900 px.
- Actual: .table-wrap is 322 px wide at 390 (668 at 768) over a 960 px table; only "Item" and "Status" show, the "Version and hash" header is cut mid-word ("Ver / has"), and the quote column starts at x=730 of 960. Rows are 177-263 px tall with most of the visible width blank (the height comes from the hidden quote column). At 768 the Test basis and Signed by columns also break words mid-word ('simulate / d', 'vercel.a / pp'). No scroll hint or shadow. A judge on the 390 run sheet sees a cropped, mostly empty table at the proof step.
- Evidence: tools/.tmp/qa/passB/table390.mjs: 390 {client 322, scroll 960, rows [263,199,199,177,177,177]}; 768 {client 668, scroll 960}; screenshots f390-13-checklist.png, table-390.png, table-768.png.
- Suspected area: sites/client-desk/styles.css checklist table (BUG-007 fix set a 60rem min width; below ~1100 px it scrolls inside .table-wrap). Consider a stacked card layout per row under ~900 px.
- History:
  - 12 Dec 18:06 IST opened by qa-agent
  - 12 Dec 18:39 IST claimed by bugfix-agent (round 2)
  - 12 Dec 18:41 IST bugfix-agent: commit a515b4a. Cause: the 60rem min-width (BUG-007) made the table scroll in .table-wrap below ~66rem (also at 1024). Fix: below 66rem each row is a card, each proof field a labelled line (data-label + ::before), thead sr-only, ARIA table roles; two fields per line from 40rem; 1440 table unchanged. Local with QA's state-step7.json: 390 scroll 324/client 324, 768 670/670, 1024 926/926, quote inside the panel at all; rows 496-561 px at 390 with no blank width. keyless-ui-pass checks 390/768/1024.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1): table390.mjs (seeded step-7 state) 390 client 324 / scroll 324, rows 521-586 px as cards with every proof field labelled; 768 client 670 / scroll 670; fresh no-key flow end state: 390 .table-wrap 324/324, 1440 1020/1020 (desktop table unchanged). Evidence: tools/.tmp/qa/passC/static-run.txt, flow-390.jsonl, w390-08-checklist.png.

### BUG-022: Phone: assistant-panel controls on all three sites are under 44 px and some of its text is 10-12 px
- Severity: Medium · Layer: 3
- Status: VERIFIED
- Found on: the three home pages at 390x844 (Playwright isMobile, touch), build adc8201; same sizes at 768
- Steps to reproduce: open each site at 390 wide; open "AI model settings"; on the client desk run step 1 to see the consent card.
- Expected: touch targets at least 44x44 px (playbook §11); body text at least 14 px.
- Actual (CSS px, height unless noted): consent card Allow / Always allow / Decline 42; provider-window prompt "Open Ridgeline IT Services (fictional)" / Cancel 42; "AI model settings" summary 31; "Save and start", "Connect with Otari", "Connect with OpenRouter" 27; "New chat" 33; "Developer" 40; "N website actions connected" 19; provider and incoming chat input and Send 34; profile select 28; API key field 26. Client nav links "Case" and "Steps" are 33 and 38 px wide. Checklist "N of N checks pass" summaries 43. Text: "Free tier" / "Billing may be required" 10 px, "your concierge", "partner network" and the settings help 11 px, "Developer" and "N website actions connected" 12 px, checklist "not read" 12.25 px. No horizontal overflow on any site at 390, 768, 1440 or 2560.
- Evidence: tools/.tmp/qa/passB/sweep.json (sweep.mjs, 3 sites x 4 widths), fresh390.jsonl (cards and prompt measured in the live flow); screenshots sw-*-390.png, f390-03-card1.png, f390-08-open-prompt.png.
- Suspected area: the vendored runtime's panel CSS (.ns-*) sets these sizes; override them in each site's own stylesheet (sites/client-desk/assistant.css and the providers' styles.css) under a max-width media query rather than editing the runtime.
- History:
  - 12 Dec 18:08 IST opened by qa-agent
  - 12 Dec 18:45 IST claimed by bugfix-agent (round 2)
  - 14 Dec 08:26 IST bugfix-agent: commit f145574. Cause: the runtime's desktop-sized panel CSS (27-34 px controls, 10-13 px labels) was never overridden; plus site-owned nav links 33/38 px wide, checklist summaries 43 px, code text 12 px. Fix in each site's styles.css under (max-width: 66rem), (pointer: coarse), scoped #agent-app: controls min 44 px/16 px, summaries and help link 44 px, small runtime text 14 px; code 14 px floor; nav min-width 44; runtime files untouched. Local sweep 390/768 with settings open: 0 controls under 44 (keyless checkbox sits in a 44 px label), 0 text under 14 px. keyless-ui-pass check at 390.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1): sweep (3 sites x 390/768, isMobile below 768, touch) with every <details> opened (AI model settings, advanced): 0 controls under 44 px tall on outgoing and incoming; client only the keyless checkbox (20x44, inside its 44 px label) and the step-5 provider link at 768 (21 px tall, logged separately as BUG-029, not in this bug's list); 0 text under 14 px at 390 and 768 on all three sites. Fresh 390 flow: consent cards, provider-window prompt, exception and approve dialogs all have 0 targets under 44. Evidence: tools/.tmp/qa/passC/sweep-open.json, sweep.json, flow-390.jsonl.

### BUG-023: Keyboard focus drops to <body> after most step actions and after the exception and approve dialogs close
- Severity: Medium · Layer: 4
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build adc8201 (Playwright, keyboard only: Tab / Shift+Tab / Enter / typing)
- Steps to reproduce: keyboard only, no key: CTA -> step 1 (card, Always allow) -> step 2 (card) -> "No AI key? Turn on Keyless mode" -> Enter on "Explain the failure (keyless, recorded)"; check document.activeElement. Then Route, the REC-03 exception dialog (confirm), and Approve (confirm).
- Expected: focus stays on the control used, or moves to the step heading / the step's result message, or back to the dialog's opener (as it already does after consent cards and the provider window).
- Actual: document.activeElement is BODY with no visible focus after Enter on "Explain the failure" (the button is removed when the step completes), after "Route the need to the outgoing provider" (the button is disabled while busy, so it loses focus and renderAll's focus-restore finds nothing), after confirming the REC-03 exception dialog (opener re-rendered), and after approving. A keyboard or screen-reader user loses their place each time; reaching Approve after the exception dialog took 40 Tab presses. Focus handling that does work: card 1/2 and the provider-window prompt take focus and give it back to the step heading; the popup gives focus to "Your name"; the exception dialog focuses the reason field; the approve dialog focuses Cancel; every focused element shows a 3 px blue outline.
- Evidence: tools/.tmp/qa/passB/keyboard.jsonl ("focus after explain", "focus after route", "focus returns to the opener ... after the dialog" FAIL, "focus after approval" FAIL) and keyboard-order.txt (full Tab sequence).
- Suspected area: sites/client-desk/script.js run()/renderAll(): the focus restore reads document.activeElement after the busy re-render has already disabled or removed the button; keep the step id (origin.step) and focus the step's h3 (or the result message) when the used control is gone; confirmDialog(): return focus to the opener's data-key after close.
- History:
  - 12 Dec 18:11 IST opened by qa-agent
  - 14 Dec 08:27 IST claimed by bugfix-agent (round 2)
  - 14 Dec 08:53 IST bugfix-agent: cause: renderAll() restored focus only to the same data-key, but the used control is disabled while busy (Route, dialog openers) or removed on completion (Explain), so focus fell to <body>. Fix db877a7: focus falls back to the step's h3 (data-key heading-N) or, in the checklist, #readiness (tabindex -1); run() ends by focusing the same target if focus is on <body>. Deployed client handover-client-desk-6p6c6ki7w. Prod keyless-ui-pass 37/37 (tools/.tmp/bugfix/logs/prod14-keyless-ui-pass-3.log): focus after Explain H3#step-3, Route H3#step-4, exception dialog P#readiness, approve H3#step-7.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1), keyboard only (Tab / Shift+Tab / Enter / typing), 1440, fresh profile, no key (keyboard.mjs): focus after Enter on Explain H3 step 3; after Route H3 step 4; after the REC-03 exception dialog P#readiness ('Every required item passes. The bank can approve.'); after approval H3 step 7; consent cards and the provider-window prompt take focus and return it to the step heading; popup focuses 'Your name'; every step control has the 3 px ring. Also confirmed in the click/tap flows at 1440 and 390 (flow.mjs). Focus no longer drops to body, and #readiness is 'the step's result message' in Expected, so VERIFIED. The remaining distance from #readiness to Approve (49 Tab / 7 Shift+Tab) is logged separately as BUG-031. Evidence: tools/.tmp/qa/passC/keyboard.jsonl, keyboard-run.txt, keyboard-order.txt.

### BUG-024: The step status live region (#message, role=status, aria-live=polite) is detached and re-inserted on every update, so screen readers may not announce step progress or results
- Severity: Medium · Layer: 4
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440, build adc8201 (Playwright with a MutationObserver injected before page scripts; DOM-level check, no real screen reader run)
- Steps to reproduce: run the keyless flow with a MutationObserver on document.body that records, per mutation batch, whether #message (or an ancestor) is in removedNodes/addedNodes and whether its text changed.
- Expected: one live region that stays in the DOM (and visible) and only has its text changed, so "Working: ..." and "...: done." / "You declined ..." are announced.
- Actual: in all 24 status updates of the flow (steps 1-7), #message was removed and re-appended in the same batch as its text change (it is the same node object, moved into the active step's .step-body by renderMessage after renderSteps rebuilt the list), and it is toggled hidden/visible. Browsers treat a live region inserted together with its new text as new content, which NVDA/JAWS with Chrome often do not announce. Focus moves to the step heading after cards (BUG-002 fix), but the result text itself ("Incoming drill on R-07 v1: the drill failed.", "You declined contact ...") is likely silent.
- Evidence: tools/.tmp/qa/passB/probe-cards-live.json "live": every entry {moved: true, changed: true, sameNode: true, parent: "step-N"}; probe.mjs. Independent of that instrumented run, the code does this on every render: renderSteps() calls list.replaceChildren(...), which detaches the <li> holding #message, and renderMessage() then re-inserts the node with step.append(node) (sites/client-desk/script.js ~lines 124-133 and 517-526); an observer cannot cause that.
- Suspected area: sites/client-desk/script.js renderMessage() (node.append into the step on each render) and renderSteps() (list.replaceChildren). Options: one persistent visually-hidden live region outside the step list that only gets textContent updates (announcements), plus the visible copy in the step; or a per-step live region that renderSteps keeps instead of recreating.
- History:
  - 12 Dec 18:11 IST opened by qa-agent
  - 14 Dec 08:38 IST claimed by bugfix-agent (round 2 takeover)
  - 14 Dec 08:53 IST bugfix-agent: cause: #message was both the live region and the visible in-step message, so renderSteps()/renderMessage() detached and re-inserted it with each new text. Fix 7159512 (+ e2e probe placement f774033, 41f1ce0): #message is now an sr-only role=status region that stays where index.html puts it (never hidden or moved) and only gets textContent when the text changes; the visible copy is a separate .message paragraph moved next to the step. Deployed client handover-client-desk-6p6c6ki7w. Prod keyless-ui-pass check with QA's MutationObserver method: same node, connected, not hidden, 0 detaches, 24 text changes including Working: ... and Approving the handover: done. Retest note: the visible step message is now .message (e.g. #step-7 .message), #message is the live region.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1), MutationObserver installed after load (not an init script) over the full no-key flow at 1440 and 390: #message is one node, role=status aria-live=polite, 0 detaches, 0 replacements, never hidden, stays outside the step list, connected for every change; 24 text changes per run in order ('Working: Reading the outgoing provider's evidence' ... 'Approving the handover: done.'); the visible copy is #step-N .message (e.g. #step-2 .message 'Incoming drill on R-07 v1: the drill failed.'). DOM-level only; no real screen reader run. Evidence: tools/.tmp/qa/passC/flow-1440.jsonl, flow-390.jsonl (last BUG-024 line).

### BUG-025: Assistant panel text fails WCAG AA contrast on all three sites (grey #999 / #888 / #777 runtime styles)
- Severity: Medium · Layer: 4
- Status: VERIFIED
- Found on: the three home pages and the client desk at step 7, 1440x900, build adc8201
- Steps to reproduce: open any site; look at the assistant panel ("Agents working for you" list, "New chat", and the opened "AI model settings").
- Expected: body text at least 4.5:1 (large text 3:1).
- Actual (computed on the rendered page): "your concierge" / "partner network" / the peer network addresses (.ns-arole, .ns-aaddr, #999 on white, 11 px) 2.85:1; "Agents working for you" heading (#888 on #fbfcfe, 12 px) 3.45:1; "New chat" (#888, 13.3 px) 3.49-3.54:1; settings hints (.ns-hint, #777, 11 px) 4.41-4.48:1; "Free tier" / "Billing may be required" (#777, 10 px) 4.48:1. Every site-owned text element passes (194 text elements checked on the client home, 278 at step 7, 91 outgoing, 96 incoming; all failures are .ns-* runtime panel classes).
- Evidence: tools/.tmp/qa/passB/contrast-motion.json (contrast-motion.mjs).
- Suspected area: vendored runtime panel CSS; override the .ns-arole, .ns-aaddr, .ns-hint, panel h3, the New chat button and small elements in each site's own stylesheet (with BUG-022's size fixes) instead of editing the runtime.
- History:
  - 12 Dec 18:12 IST opened by qa-agent
  - 14 Dec 08:26 IST claimed by bugfix-agent (round 2)
  - 14 Dec 08:27 IST bugfix-agent: commit 1bd91e5. Cause: runtime panel text uses var(--ns-muted, #999/#888/#777) and no site set --ns-muted. Fix: #agent-app { --ns-muted: var(--muted) } in each site's styles.css (all above 6:1). QA's contrast-motion script on local copies: 0 fails on client, client step 7, outgoing, incoming. keyless-ui-pass checks the computed greys.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1): contrast-motion.mjs (1440, details opened, reduced motion): client 194 text elements 0 fails, client step 7 277 / 0, outgoing 78 / 0, incoming 96 / 0; reduced motion: transitions 0s, no running animations. Evidence: tools/.tmp/qa/passC/static-run.txt, contrast-motion.json.

### BUG-026: Provider pages jump on load (CLS 0.34 outgoing desktop, 0.24 incoming mobile): Lighthouse performance 83 and 85
- Severity: High · Layer: 5
- Status: VERIFIED
- Found on: https://handover-outgoing-provider.vercel.app/ (desktop preset) and https://handover-incoming-provider.vercel.app/ (mobile and desktop presets), build adc8201; Lighthouse 13.8.0 on Chromium 160 headless
- Steps to reproduce: run Lighthouse on each provider home page (mobile and desktop presets); or load the page and watch the sections below the first panel.
- Expected: CLS at most 0.1 (playbook §11) and performance at least 90; the outgoing page is on the live demo path (step 5 publish), so no visible layout jump.
- Actual: outgoing desktop CLS 0.342 (performance 83): section#assistant moves 0.341 when the evidence above it loads. Incoming mobile CLS 0.239 (performance 85) and desktop 0.113 (97): the drill section (section.panel "The recovery drill (R-07)") moves when #runs swaps its one-line "Loading the test runs." placeholder for the run list. Outgoing mobile happened to score CLS 0 in this run (timing dependent). LCP is fine everywhere (0.3-1.9 s).
- Evidence: tools/.tmp/qa/passB/lh/outgoing-provider-desktop.json, incoming-provider-mobile.json, incoming-provider-desktop.json (layout-shifts and cls-culprits-insight audits). Single Lighthouse run per preset; timing dependent (outgoing mobile scored CLS 0 in the same pass). The cause is in the page structure: one-line loading placeholders replaced by taller content after fetch.
- Suspected area: sites/incoming-provider/index.html #runs and #keys placeholders, sites/outgoing-provider (the evidence/runbook block filled by script.js after fetch): reserve the space (min-height on the placeholders sized to the loaded content, or render the static demo content in the HTML and only update it), so later sections do not move.
- History:
  - 12 Dec 18:16 IST opened by qa-agent
  - 12 Dec 18:45 IST claimed by bugfix-agent (round 2)
  - 12 Dec 18:45 IST bugfix-agent: commit 77abd81. Cause: #runbook (outgoing) and #runs/#keys (incoming) start as 25 px loading lines and become 505-984 px after fetch, pushing later sections after first paint. Fix: min-height per width band = smallest loaded height in that band (measured; no gap), #requests one line; 412 and 1350 covered exactly. New tools/e2e/provider-cls.mjs (fetches delayed 1.5 s): prod before 0.094-0.426, local after 0-0.001. Lighthouse re-run after deploy (see the round-2 report).
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1): Lighthouse 13.8.0 (Chromium 160 headless, scratchpad CLI on port 9333) outgoing mobile perf 100 CLS 0, desktop 100 CLS 0; incoming mobile 100 CLS 0, desktop 100 CLS 0. Deterministic check with the API and well-known fetches delayed 1.5 s (tools/e2e/provider-cls.mjs on prod): worst CLS 0.001 across 412/390/768/1350/1440 on both providers (was 0.094-0.426). Evidence: tools/.tmp/qa/passC/lh/*.json, lh/summary.txt, provider-cls.txt.

### BUG-027: "Send the correction request (keyless)" stays enabled after a request is recorded, so a second click raises a second provider-window prompt (a duplicate request)
- Severity: Medium · Layer: 2
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, build adc8201 (Playwright, keyless)
- Steps to reproduce: keyless steps 1-4: click "Send the correction request (keyless)", click "Open Ridgeline IT Services (fictional)", confirm in the provider window (a REQ is recorded and prefilled in step 5); go on to step 7; click "Send the correction request (keyless)" again.
- Expected: once a correction request is recorded, the button is disabled or reads as done (for example "Correction request sent: REQ-XXXXXX"), or a second send asks first; no duplicate request.
- Actual: the button stays enabled; the second click puts a second live "Ridgeline IT Services (fictional) will open its own window ... [Open Ridgeline IT Services (fictional)] [Cancel]" prompt in the chat under the first one marked "Opened". Confirming it would file a duplicate correction request on the provider (I did not complete the second write).
- Evidence: tools/.tmp/qa/passB/rt-byok-nodialog.png (two prompts: the first "Opened", the second still open) from tail.mjs/probe.mjs, where a test locator /^Send/ clicked the page's correction button a second time; code: sites/client-desk/script.js ~line 480, the correction button's disabled expression is busy !== "" || assistant === "loading" || !checked, with no check for an existing reference.
- Suspected area: sites/client-desk/script.js renderSteps step 4 (disable or relabel the correction button when desk.state.providerResponses has a correction-request reference; keep a deliberate "send again" path only if wanted).
- History:
  - 12 Dec 18:24 IST opened by qa-agent
  - 14 Dec 08:40 IST claimed by bugfix-agent (round 2 takeover)
  - 14 Dec 08:53 IST bugfix-agent: cause: the step-4 button had no check for a recorded request, and keyless.requestCorrection() opened the provider window again without looking at providerResponses. Fix c1fed2c: Desk.correctionRequest(itemId, version) (keyless now stores the corrected version); keyless.requestCorrection refuses a duplicate (field duplicate) before loading the bridge client or opening a window; the button is disabled and reads Correction request sent: REQ-XXXXXX. Unit test in tests/desk.test.mjs failed before, passes after (60/60). Prod keyless-ui-pass: button disabled, Correction request sent: REQ-D74C51.
  - 14 Dec 09:15 IST VERIFIED by qa-agent on prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1): after the keyless correction (REQ-FD9863 at 1440, REQ-3FE5D2 at 390) the step-4 button is disabled and reads 'Correction request sent: REQ-...'; still disabled at step 7 and after a reload; click raises no prompt or window. Forced test (dup027.mjs, seeded state, disabled attribute removed, then clicked): refused with 'The correction request for R-07 version 1 was already sent (REQ-38DEDB). Nothing was sent again.' in #step-4 .message and the live region; 0 prompts, 0 popups, still one correction-request entry. Note (not a bug): the BYOK path (model calls request_runbook_update) has no desk-side duplicate check; it relies on the provider window's own confirm, which the visitor must click. Evidence: tools/.tmp/qa/passC/flow-1440.jsonl, flow-390.jsonl, dup027.png.

### BUG-028: Provider write window stays blank for about 8 s on a slow connection (Slow 4G), with no loading text
- Severity: High · Layer: 2 (demo path: a slow step without a loading state)
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/ -> provider window https://handover-outgoing-provider.vercel.app/bridge/action-bridge.html, width 390 (isMobile, touch), prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1)
- Steps to reproduce: fresh profile, no key; Keyless steps 1-3; step 4 "Send the correction request (keyless)"; with the provider origin on DevTools "Slow 4G" (562.5 ms latency, 1.44 Mbps down), click "Open Ridgeline IT Services (fictional)"; watch the new window.
- Expected (revised 14 Dec by LEAD DECISION, replacing "about a second"): something is visible in the write window within 3 s under QA's Slow 4G emulation (popup-slow.mjs), with no unstyled frames.
- Actual: the window is completely blank (empty white body, no text) for 8.26 s, then the styled form appears at once. Unthrottled the same path takes 0.64 s. No unstyled flash (BUG-019 fix holds).
- Evidence: tools/.tmp/qa/passC/popup-slow.jsonl (firstTextMs 8255, styledFormMs 8255, unstyledFrames 0) and popup-slow-as-opened.png; baseline tools/.tmp/qa/passC/popup-none.jsonl (635 ms). Method: Playwright route on the provider origin for the popup's requests only, each held for 562.5 ms + bytes/180 KB/s (bandwidth not shared between parallel requests, so a real Slow 4G link is likely the same or slower). Request waterfall in the log: 16 requests (action-bridge.html, runtime action-bridge.js -> action-transport/discovered-actions/actions/form-actions/trusted-types/web-crypto, bridge agent-manifest.json, bridge-actions.js, write-window.js, lib/runbook-store.js -> lib/evidence.js, lib/handover-contract.js 31 KB, lib/handover-kit.js 25 KB, then styles.css).
- Suspected area: mostly the module import chain, not the stylesheet: write-window.js imports ../lib/runbook-store.js only for item titles (ITEMS_FOR_WINDOW), which pulls evidence.js, handover-contract.js and handover-kit.js (about 75 KB, two to three extra serial round trips) before anything renders; styles.css (BUG-019 fix) is only the last hop (about 0.6 s). Do NOT fix this by dropping the stylesheet wait (that brings BUG-019 back). Options: inline the one item title in write-window.js instead of importing runbook-store.js; start styles.css earlier (e.g. a Vercel response header Link: </styles.css>; rel=preload; as=style and rel=modulepreload for the bridge modules on /bridge/action-bridge.html, since the vendored HTML must not be edited); render the masthead plus a "Loading the request..." line as soon as write-window.js runs.
- Caused by: none (pre-existing; the BUG-019 fix adds about one round trip at the end)
- History:
  - 14 Dec 09:15 IST opened by qa-agent
  - 14 Dec 09:22 IST claimed by bugfix-agent (round 3)
  - 14 Dec 09:40 IST bugfix-agent: cause: about 13 serial round trips before the window rendered: write-window.js imported runbook-store.js (-> evidence, handover-contract, handover-kit) for one title; the vendored bridge finds each runtime module and the manifest only after its parent loads; styles.css started only when the request arrived. Fix 1e272b2: ITEMS in lib/items.js (no imports, runbook-store re-exports it); vercel.json Link modulepreload headers for the bridge modules + fetch preload for bridge/agent-manifest.json on /bridge/action-bridge.html (vendored HTML/runtime untouched); styles.css starts when write-window.js runs in the confirmation window only, form still waits for it (BUG-019 kept). Reproduced 8293 ms on prod; QA popup-slow emulation with HEAD files: 1950 ms, 0 unstyled frames, each file fetched once. Regression check in keyless-ui-pass. Prod number after deploy below.
  - 14 Dec 10:30 IST bugfix-agent: deployed HEAD 19e584e (client f6v52mdh9, outgoing gngeaq0t6, incoming i6h2ayqc1->54qveei4h). Prod: popup-slow (QA method, copy tools/.tmp/bugfix/r3/popup-slow.mjs) slow 1997 ms (before 8293), unthrottled 336 ms (before 635), 0 unstyled frames, each file fetched once; keyless-ui-pass 39/39 incl. the BUG-028/029/031 checks; gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7, npm check 60/60; demo:reset clean. Logs tools/.tmp/bugfix/logs/r3-*.
  - 14 Dec 10:40 IST bugfix-agent: QA's popup-slow.mjs unmodified except the output folder (tools/.tmp/bugfix/r3/popup-slow-orig.mjs) on prod: firstTextMs 1970 (before 8255/8293). Note: the bug's Expected says something within about a second; the brief target was under 3 s. The last hop is styles.css (starts ~1.28 s, ~0.6 s). Adding </styles.css>; rel=preload; as=style to the Link header would likely reach ~1.3 s, but the desk's hidden bridge frame would then fetch the stylesheet too (unused-preload warning). Left for lead/QA to decide.
  - 14 Dec 09:50 IST VERIFIED by qa-agent on Prod HEAD 19e584e (client f6v52mdh9, outgoing gngeaq0t6, incoming 54qveei4h), against the revised Expected (LEAD DECISION: something visible within 3 s under Slow 4G emulation). QA's tools/.tmp/qa/passC/popup-slow.mjs re-run UNMODIFIED at 390 (isMobile, touch, popup blocking on): slow firstTextMs 1960 (before 8255), styledFormMs 1960 (text and styled form arrive in the same frame), unstyledFrames 0, first text the masthead "Ridgeline IT Services / Fictional provider"; 13 popup requests, each once (items.js 393 B replaces the runbook-store chain; styles.css last at 615 ms); unthrottled 360 ms (before 635). 390 layout: innerWidth 390, viewport meta, 16 px body, buttons and input 44 px, overflowX 0; Cancel files no request. Code check: write-window.js renders nothing until the stylesheet's load/error promise resolves, so no unstyled frame is possible. Evidence: tools/.tmp/qa/passC/popup-slow.jsonl, popup-none.jsonl, popup-slow-as-opened.png, popup-slow-390.png; log tools/.tmp/qa/passD/retest.log; round-3 originals in tools/.tmp/qa/passD/round3-before/.

### BUG-029: Tablet (768): the step-5 provider link is a 21 px tall touch target
- Severity: Medium · Layer: 3
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 768x1024 (touch), prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1)
- Steps to reproduce: open the client desk at 768 wide on a touch device; find step 5's link "handover-outgoing-provider.vercel.app (opens in a new tab)" (the link a visitor follows to publish version 2).
- Expected: touch target at least 44 px tall (playbook §11), like the other controls after the BUG-022 fix.
- Actual: the link is 426x21 px at 768 (one line). At 390 it wraps to 46 px; at 1440 (mouse) it is fine. It is the only control under 44 px on the client at 768 apart from the keyless checkbox inside its 44 px label.
- Evidence: tools/.tmp/qa/passC/sweep-open.json (client 768 small: 'handover-outgoing-provider.verce' 426x21), link768.mjs output: 390 h 46, 768 h 21, parent <p> holding only the link.
- Suspected area: sites/client-desk/script.js line ~499 (step 5 el("p", null, el("a", ...))); give that link the same 44 px min-height / inline-flex treatment under the BUG-022 media query (max-width: 66rem), (pointer: coarse) in sites/client-desk/styles.css.
- History:
  - 14 Dec 09:15 IST opened by qa-agent
  - 14 Dec 09:41 IST claimed by bugfix-agent
  - 14 Dec 09:46 IST bugfix-agent: cause: the BUG-022 44 px rule covered only the assistant panel; the step-5 link stayed a plain inline link. Fix 0e0d572: class touch-link on that link joins the BUG-022 rule (inline-flex, min-height 44px, under max-width 66rem or pointer coarse). HEAD served locally: 768 h 21 -> 44, 390 h 50, 1440 mouse unchanged. Regression check in keyless-ui-pass at 768.
  - 14 Dec 10:30 IST bugfix-agent: deployed HEAD 19e584e (client f6v52mdh9, outgoing gngeaq0t6, incoming i6h2ayqc1->54qveei4h). Prod: popup-slow (QA method, copy tools/.tmp/bugfix/r3/popup-slow.mjs) slow 1997 ms (before 8293), unthrottled 336 ms (before 635), 0 unstyled frames, each file fetched once; keyless-ui-pass 39/39 incl. the BUG-028/029/031 checks; gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7, npm check 60/60; demo:reset clean. Logs tools/.tmp/bugfix/logs/r3-*.
  - 14 Dec 09:50 IST VERIFIED by qa-agent on Prod HEAD 19e584e (client f6v52mdh9, outgoing gngeaq0t6, incoming 54qveei4h): QA's link768.mjs (same steps as found; touch contexts): 768 -> 426x44 (before 21), 390 -> 290x50. Evidence: tools/.tmp/qa/passD/retest.log ("== link768").
### BUG-030: Keyboard: Shift+Tab into the cutover date field shows no focus at all
- Severity: Medium · Layer: 4
- Status: CLOSED (not a bug, QA test artifact)
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1) (Playwright Chromium 160 headless)
- Steps to reproduce: keyboard only; on "1. Create the handover", put focus in "Oldest acceptable test, days" and press Shift+Tab.
- Expected: the cutover date field shows the 3 px focus ring (as it does when reached with Tab) or a highlighted date segment (WCAG 2.4.7).
- Actual: document.activeElement is input[name=cutoverDate], but it matches neither :focus nor :focus-visible, outline none, and no segment is highlighted: nothing on screen shows where focus is. Tab (forward) into the same field shows the ring and the highlighted day segment. Seen in the full keyboard run as "elements focused without a visible ring: INPUT:2027-01-31" (not seen in Pass B because that run never tabbed backwards through the form).
- Evidence: tools/.tmp/qa/passC/date-focus-back.png (after Shift+Tab: no ring, no highlight) vs date-focus.png (after Tab: ring); datering.mjs output: shift-tab (focus-visible false, focus false, outline 'none 3px'), tab (focus-visible true, focus true, outline 'solid 3px'); keyboard-run.txt last line.
- Suspected area: sites/client-desk/styles.css line ~113 (input:focus-visible only). Chromium puts focus inside the date input's internal fields; try input[type=date]:focus-within (or label:has(input[type=date]:focus-within)) for the ring, then re-check both Tab directions.
- History:
  - 14 Dec 09:15 IST opened by qa-agent
  - 14 Dec 09:40 IST WITHDRAWN by qa-agent: headless-shell artifact. In a real Chrome (Claude Browser pane, Chrome 156, same prod page) Shift+Tab from 'Oldest acceptable test, days' puts focus on the date field's built-in calendar-picker button: input :focus-within true (:focus false, as in headless), and the browser draws its own visible focus ring around the calendar icon. Playwright's headless shell draws no ring for that internal button, which is what the keyboard run saw. Focus is visible (WCAG 2.4.7 met); the ring is the browser's, not the site's 3 px blue one (cosmetic, not logged). No fix needed; bugfix-agent should skip it.

### BUG-031: Keyboard: after accepting the REC-03 exception, Approve (the next action) is 49 Tab presses away from where focus lands
- Severity: Medium · Layer: 4
- Status: VERIFIED
- Found on: https://handover-client-desk.vercel.app/, width 1440x900, prod HEAD 41f1ce0 (client 6p6c6ki7w, outgoing 50c6k5g3m, incoming i6h2ayqc1) (Playwright, keyboard only, seeded step-7 state)
- Steps to reproduce: keyboard only, at step 7 with the checklist showing "Blocking approval: REC-03": Enter on "Accept as exception", type a reason, Enter on confirm. Focus lands on P#readiness ("Every required item passes. The bank can approve."). Now reach "Approve the versioned handover".
- Expected: the next action is close: focus lands on (or one Tab from) Approve, or the readiness message is followed directly by the Approve control.
- Actual: #readiness is in the checklist below step 7, and Approve sits above it (Approve y=3486, #readiness y=4842; Approve comes before #readiness in the DOM). From #readiness: 49 Tab presses (forward through the rest of the checklist, receipt, assistant panel and back round the page) or 7 Shift+Tab presses. A keyboard user who Tabs forward, as most do, travels the whole page. This is the harm BUG-023 described (40 presses then); BUG-023 itself (focus lost to body) is fixed.
- Evidence: tools/.tmp/qa/passC/approve-dist.txt (approve-dist.mjs: landed P#readiness, fwd 49, back 7, readinessBeforeApprove false); tools/.tmp/qa/passC/keyboard-run.txt ("Tabs to reach Approve after the dialog").
- Suspected area: sites/client-desk/script.js confirmDialog/renderAll focus fallback for the exception dialog (BUG-023 fix db877a7 sends it to #readiness). Options: when the exception makes the handover approvable, focus the Approve button (or the step-7 heading, 1-2 Tabs from Approve); or render an "Approve the versioned handover" control right after #readiness.
- History:
  - 14 Dec 09:40 IST opened by qa-agent
  - 14 Dec 09:47 IST claimed by bugfix-agent
  - 14 Dec 10:05 IST bugfix-agent: cause: the BUG-023 fallback sends focus to #readiness (checklist, below step 7) while Approve is above it in step 7. Fix 19e584e: runExceptionDialog focuses the enabled Approve button once the exception makes the handover approvable (still-blocked keeps the BUG-023 fallback). Seeded step-7 keyboard run (approve-dist variant tools/.tmp/bugfix/r3/b031.mjs), HEAD served locally: landed on BUTTON Approve the versioned handover, 0 Tabs (prod before: P#readiness, 49). keyless-ui-pass BUG-023 focus check now expects Approve; local run tools/.tmp/bugfix/logs/r3-local-keyless-ui-pass.log 38/39 (the 1 fail is the BUG-028 check against the not-yet-deployed provider).
  - 14 Dec 10:30 IST bugfix-agent: deployed HEAD 19e584e (client f6v52mdh9, outgoing gngeaq0t6, incoming i6h2ayqc1->54qveei4h). Prod: popup-slow (QA method, copy tools/.tmp/bugfix/r3/popup-slow.mjs) slow 1997 ms (before 8293), unthrottled 336 ms (before 635), 0 unstyled frames, each file fetched once; keyless-ui-pass 39/39 incl. the BUG-028/029/031 checks; gate2 11/11, gate3 7/7, gate1 7/7, public day1 7/7, npm check 60/60; demo:reset clean. Logs tools/.tmp/bugfix/logs/r3-*.
  - 14 Dec 10:05 IST VERIFIED by qa-agent on prod HEAD 19e584e (client f6v52mdh9, outgoing gngeaq0t6, incoming 54qveei4h), keyboard only: (1) exact steps, approve-dist.mjs unmodified (seeded step 7, Enter on Accept as exception, typed reason, Enter on confirm): landed on BUTTON "Approve the versioned handover" (before P#readiness), so 0 Tab presses; Approve enabled. (2) Full fresh-profile, no-key keyboard-only run keyboard.mjs at 1440 (popup blocking on): after the exception dialog focus is on Approve with the 3 px ring, in view, inside step 7; Enter opens the approval dialog; flow ends Approved; 0 elements focused without a visible ring. (keyboard.mjs's "Tabs to reach Approve: 40" is not a distance: focus already started on Approve, and the helper presses Tab before it checks, so it counted its way away from Approve and back.) (3) Fresh no-key flows (click/tap) at 1440 and 390: focus after the exception dialog = BUTTON[approve]. Known limit, per lead, not a bug: when the assistant accepts the exception through the chat, focus stays in the chat (not tested). Evidence: tools/.tmp/qa/passD/retest.log ("== approve-dist"), tools/.tmp/qa/passD/regress.log, tools/.tmp/qa/passC/keyboard.jsonl, flow-1440.jsonl, flow-390.jsonl.

### OBS-001: With a real free model (z-ai/glm-5.3:free), the desk asks the incoming assistant in free text and omits the forIncomingAssistant fields
- Severity: Low (observation, model-dependent) · Layer: prompt
- Status: OPEN (observation; not assigned)
- Found on: https://handover-client-desk.vercel.app/ in the Claude browser pane, 17 Dec, OpenRouter free key, lead real-AI test.
- Actual: partner message was "Please explain in your own words why your R-07 version 1 recovery drill failed (failed step 4, ASSERT_ROW_COUNT ...)"; the incoming assistant replied it needs versionHashPrefix, reason and need word for word, and would not guess. The prompt (client_desk_network.hocon line 89) already says to pass only the forIncomingAssistant fields.
- Note: one run, one weak free model, after a page reload between the drill and the ask. Re-test with a stronger model before changing the prompt.
- 17 Dec LEAD: OBS-001 reproduced on Groq openai/gpt-oss-120b (partner message "Please explain why the R-07 version 1 drill failed and what evidence you need."). Prompt fix c238286 committed and pushed; not deployed (prod deploy awaits user approval); needs a real-key retest.

### OBS-002: Groq gpt-oss-120b: turns end with an empty reply (partner and desk)
- Severity: Low (observation, model-dependent) · Status: OPEN
- 17 Dec, client desk on prod, Groq free key. After "Allow" on the incoming-provider card, 3 calls returned 200 (5.2 s, 1.2 s, 1.4 s) and the turn ended with no assistant text under the card. Not seen on z-ai/glm-5.3:free. Retest after the OBS-001 deploy.
- 17 Dec LEAD: OBS-001 FIX VERIFIED in production on z-ai/glm-5.3:free (partner message now carries the forIncomingAssistant JSON). Exposed BUG-032 below.

### BUG-032: Incoming explain_drill_result refuses a 13-character hash prefix, and the partner assistant reports it as "no record exists"
- Severity: Medium · Layer: partner action validation · Status: VERIFIED by lead 17 Dec (deployed 7033f93; real-key run on glm-5.3:free: explain_drill_result succeeded, cross-check matched). QA re-check optional.
- Found: 17 Dec, real-key run, z-ai/glm-5.3:free. Desk sent versionHashPrefix "d3599853c04c9" (13 hex). explain.js required /^[0-9a-f]{12}$/ and the bridge schema maxLength 12, so the call was refused; the desk could not see why and re-ran the drill.
- Fix: accept 12-16 hex and use the first 12; full 64-character hash still refused. Regression assertion in tests/incoming.test.mjs.
