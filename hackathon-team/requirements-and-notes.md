# Requirements and notes: Open Agentic Web Challenge

## Team input
Written by lead-agent from the user's answers, 10 Dec 2026.
1. Seed idea: none. The user asks the strategist to suggest ("I don't even know what exists in the first place so tell me what do you suggest").
2. Skills / stacks: no preference: "anything that can maximise my chance of winning". Nothing to avoid.
3. Interests: none stated; the strategist decides.
4. Reusable earlier work: none.
5. Team: solo.
6. Availability: "All the time when this session is active."
7. Video narration: the user will record it ("Sure").
8. Other events: Twilio Voice AI Hackathon scrapped; this is the only event.
9. Public site and repo: approved ("Yes"): public Vercel site and public GitHub repo with an open-source licence when the build is ready.
10. Goal, in the user's words: "Do what ever it takes to maximise our chance of winning and also lets try to build something that is extraordinarily strong and unique that is actually useful to the people and to win".

Lessons applied from lessons.md (Codegeist 2026 Top 3):
- Check the environment before the code (DNS, browser hosts) when something renders blank.
- Test the judge's path on a fresh browser profile, on the exact public build, early, well before the feature freeze.
- Read the rules first-hand (lead read the rules page in the built-in browser 9 Dec) and record every organiser message as sent or unsent.

## Approved direction
**APPROVED BY THE USER, 10 Dec 2026: Handover Desk** (strategist round 4 pick, refined with the user's ChatGPT reviews). User's go-ahead (dictated, verbatim): "Building, can you create a separate folder for this so I can open this session in it?" Lead read this as the explicit yes and told the user so in chat. Project folder: C:\Users\nanda\dev\handover-desk.
- Promise: Handover Desk makes IT service transitions accountable by connecting independent providers, validating handover evidence and recording verified acceptance.
- Scope: IT service-provider transitions ONLY (client moves a service from an outgoing provider to an incoming provider). Not HR, procurement, contract management, general vendor governance, ServiceNow-style ITSM or a general assistant.
- Persona: the client's IT service or vendor manager.
- Three origins, one site each (separate hostnames): client desk (runs the checks in its own browser code; private context: cutover date, exit terms, client access log, never leaves), outgoing provider site, incoming provider site. No fourth auditor site; after the 16 Dec check, publish the checker as a peer-callable tool (community tool, C7e).
- Trust model, every item labelled: Claim (provider says, no proof) / Evidence (dated provider record, verbatim quote checked in code) / Verified (confirmed by an independent second source: incoming provider's own test run, or the client's own records). A claim alone never passes; critical items (access removed, runbooks work) must be Verified. Credential VALUES are never requested, only rotation records.
- The ONE scenario (build nothing else until it works on public URLs): 1) outgoing provider submits runbook v1 (stale test); 2) incoming provider's test fails at a named step; 3) client requests corrected evidence (cross-origin write, confirm); 4) outgoing provider publishes runbook v2; 5) incoming provider's test passes; 6) client approves the final versioned handover (irreversible, confirm) and gets a receipt naming the exact versions.
- Biggest technical risk: step 4 (provider site changes its evidence after another origin's request; static hosts keep no visitor state). Prove it in the 12 Dec milestone.
- Honesty: provider sites and test runs are labelled simulated demo data (C23). No unsourced statistics in pitch text. Regulatory hook verified: DORA Art. 28(8) (exit and transition plans, tested) — https://www.digital-operational-resilience-act.com/Article_28.html
- Milestones: 12 Dec two origins + cross-origin request/response change; 16 Dec all three origins pass build_network --check / check_partner (kill check: change course if it fails); 23 Dec fresh-profile judge path on public URLs; 5 Jan feature freeze; 6-9 Jan video (user narrates) and write-up; internal submit-by 9 Jan 14:30 IST.
- Fallbacks if killed: Payroll Pre-Check, Vendor Evidence Desk (both have real-world competitors).
- Positioning (USER, 11 Dec): "Existing platforms have limitations ... Taking those limitations, we are going to build our app/product. So even while explaining, we can say, 'Even if these kinds exist, they have those limitations, but ours does not have those limitations.'" Use the Strategy Round 5 "Today vs Handover Desk" table. Wording rule: a "theirs" cell says only "not described on <source page>", never "cannot"; every "ours" cell must be true of the shipped build. pitch-submission-agent re-fetches every cited page before submission.
- Round 5 SMALL ADDs, approved by lead 11 Dec (inside the six-step scenario, no new screen, ~4.5 h): (1) SHA-256 hash per runbook version on the receipt; (2) v1 -> v2 diff on the receipt (quote and test result, one table); (3) receipt limits line: "evidence check, not an audit; not a compliance statement; quotes checked verbatim; test runs are simulated demo data". OUT: "any provider can join" claims and any compliance claim.
Gate history: USER decision, 10 Dec 2026: "I want you to only follow the idea when I have explicitly confirmed it. First, show me the idea. When I confirm it, we'll start with its deployment and everything." This overrides ROSTER pipeline step 3 (auto-approve) for this event. No implementation agent builds until the user confirms in chat.
**USER DECISION 10 Dec 2026: farming idea SCRAPPED** (Farmgate Arbiter / FPO Offer Ledger / Farmgate Ledger, all variants). User's words: "farmers' kind of thing is risky for me because most of the farmers do not use this kind of thing ... the thing they are going to enter is for HRs and corporate people, so we need to create something that is actually used by corporate people. I would like to scrap this idea and move for another one." New hard constraint for strategy: the primary users must be corporate people (employees, HR, procurement, finance, ops). Strategist round 3 runs from that. The Farmgate text below is kept only as history.
**Former proposal (scrapped): Farmgate Arbiter** (lead's recommendation after strategist round 2).
- One line: an FPO coordinator in India sells a produce lot to the best of three buyers. Small single-task AI agents, running in the browser on the visitor's own key (or a free OpenRouter sign-in), read each buyer's messy terms (grade and moisture deductions, transport, payment delay, rejection clauses) into comparable net offers. They draft a counter against a private reserve that is never revealed. Code does the arithmetic, consent cards gate every cross-origin contact, and the run ends in a receipt.
- Network (details in Strategy): front `farmgate_arbiter`; LLM agents `terms_reader` (one per buyer, schema-checked), `counter_drafter`, `trade_explainer`; coded site actions `read_band`, `get_lot`, `compute_net`, `check_reserve` (never returns the reserve), `draft_counter`, `send_counter`, `accept_offer` (irreversible), `write_receipt`. Buyer desks and the price desk are separate origins and make zero model calls. Shaped like the tidewhistle_guesthouse reference.
- Keys: BYOK only, no publisher key, no publisher-paid tokens (CLR-002 settled by office hour item 17). A missing key gives the spec §4 setup error, next to a clearly labelled recorded-run preview. Budget: 7 requests per run, hard cap 8.
- Judging: four criteria at 25% each per the Official Rules (CLR-001 settled); community tools go under Potential Impact (tested evaluator module, MIT).
- UI: Track A web app; plain HTML, CSS and ES modules, no framework; full playbook §4 design pass. Language: JavaScript only (Node 22 for the repo's build and check scripts). Hosting: free static hosts, one origin per site (main site + price desk + 3 buyer desks).
- Kill checks: 16 Dec (two-origin consent and offer round trip passes build_network --check / check_partner, else switch to Kirana Restock or a scripted-only scope); 23 Dec (judge path on public URLs, else two buyers and no explainer). Fallback cut after 1 Jan per Strategy.
- Not in any pitch until verified: the Mozambique 12% figure; the FPO counts (confirm from PIB or SFAC originals).
- Runner-up: Kirana Restock Arbiter (3.35).

## Strategy
- Mode: blank slate. Reason: Team input has no seed idea or domain, and Constraints lists no assigned or selectable problem statements (no tracks stated; CLR-001 and OI-6 open). Mode decided 10 Dec 2026 by strategist-agent.
- Round: 5 (current, 11 Dec 2026). Feedback log:
  - Round 5 (11 Dec, USER): "let's not only build this, but also let us consider that this already exists. Existing platforms have limitations, right? I want to break those limitations ... 'Even if these kinds exist, they have those limitations, but ours does not have those limitations.'" Result: competitor-limitations analysis, mapping to the six-step scenario, SMALL ADDs and a Today vs Handover Desk table (Round 5 block above Round 4). Approved direction NOT edited. Nothing new is built until the user approves the SMALL ADDs.
- Round: 4 (10 Dec 2026). Feedback log:
  - Round 4 (10 Dec, USER): "Difficult to build, it's okay, but the main thing is it should be unique and a bit different." Then, after the lead's payroll research (Payroll Pre-Check, fallback only): "Find a real-world gap." Result: round 4 run below. Pick: Two-Provider Handover Desk (3.68); runner-up Secondment Recharge Desk (3.13). Vendor Evidence Desk (round 3) and Payroll Pre-Check stay as fallbacks.
  - Round 1 (10 Dec): Farmgate Arbiter recommended, keyless deterministic core, 3.85.
  - Round 2 (10 Dec, lead verdict): keyless code-only core fails the organisers' usefulness test (office hour item 2: "show a problem agents solve that the plain site can't"); a plain comparison site could do it. It also conflicts with spec §4 (missing key must stop the model call with a setup error). CLR-002 is settled by office hour item 17 (BYOK; judges pay their own tokens; "free and unrestricted" means no paywall or login). CLR-001: the Official Rules prevail with FOUR criteria (25% each); community tools go under Potential Impact. Changes made: (1) LLM agents do the core value on the judge's own key; code does arithmetic and the reserve check as coded tools; (2) keyless path becomes a labelled recorded-run preview beside the §4 setup error, not the core; (3) network shape matched to the reference tidewhistle_guesthouse (1 LLM agent, site actions as website_* tools, peers as URLs, llm_config, max_steps 12); (4) persona who holds the key named; (5) call budget per run set against OpenRouter free limits. Re-scored below.
  - Round 3 (10 Dec, USER): "farmers' kind of thing is risky for me because most of the farmers do not use this kind of thing ... the thing they are going to enter is for HRs and corporate people, so we need to create something that is actually used by corporate people. I would like to scrap this idea and move for another one." Result: all farming variants (Farmgate Arbiter, FPO Offer Ledger, Farmgate Ledger) and Kirana Restock SCRAPPED by the user. New hard constraint: primary users are corporate people who would use it at work today. Round 3 run below; round 2 kept as history.
- Status: round 5 (11 Dec) competitor-limitations analysis ready for lead and user review: Approved direction untouched; 3 SMALL ADDs (about 4.5 h) need the user's approval before any build. Round 4 recommendation was ready for user approval (10 Dec) and is now superseded by the approved Handover Desk. Nothing is built until the user approves.

### Round 5: competitor limitations
- Mode: seed (Approved direction, Handover Desk). Reason: the direction is approved; this round tests it against existing products. Approved direction not edited.
- Rule used: a "theirs" cell says only what the page fetched on 11 Dec states. "Not described" means the page does not mention it, not that the product cannot do it. Anything else is INFERRED.
- Checks: 10 WebSearch calls; 7 WebFetch (6 returned content; the Whistic help-centre guide returned 403 and is cited from a search snippet only); repo grep of `sites/` on 11 Dec for hash, version, receipt, Verified and Claim labels.

#### Competitors and cited limitations
| Product or approach | What it does for a provider handover (source) | Limitation for this job |
|---|---|---|
| ServiceNow SIAM / Supplier Lifecycle Operations | Supplier self-service for onboarding tasks; supplier contacts use a portal (https://www.servicenow.com/docs/r/xanadu/source-to-pay-operations/supplier-lifecycle-operations/explore-supp-mgmt.html, fetched) | Supplier offboarding or termination not described on that page. INFERRED: the outgoing provider's runbook evidence would sit in the client's instance, not with the provider. |
| OneTrust TPRM | Vendor page says the lifecycle includes offboarding (https://www.onetrust.com/solutions/third-party-management/, vendor claim) | G2 shows 5 reviews (4.5/5): too few to judge (https://www.g2.com/products/onetrust-third-party-management/reviews, search). No offboarding criticism found. INFERRED: both providers would need access to the client's tenant. |
| Mitratech Prevalent | "Automates exit procedures and contract close-out so an ended vendor relationship doesn't leave open risk behind" (https://www.mitratech.com/products/prevalent/, fetched) | Transfer of records or work to an incoming vendor not described. Vendor sharing described only as general portal use. |
| ProcessUnity TPRM | Vendor portal questionnaires | One G2 reviewer: a vendor contact could hold only one questionnaire at a time; described as a one-off (https://www.g2.com/products/processunity-tprm-platform/reviews?page=5, search). Incoming vendor not described. |
| Archer third-party module | Includes a vendor portal (search) | "Strong for organisations already running Archer", with implementation weight as a drawback (https://gbhackers.com/tprm-tools-buyers-guide/, 2026 guide, search). Incoming vendor not described. |
| Panorays | Checks vendor answers against external documents and posture scans (https://panorays.com/?p=16513, search) | Exit article: exit strategies must be "documented" and "tested", and the article does not describe a handover between two providers (https://panorays.com/blog/ict-exit-strategies-for-dora-standards/, fetched). Outside-in: the outgoing provider's own runbook is not read as evidence (not described). |
| DORA exit-plan templates: Orbiq | Word, PDF and Markdown exit-plan template (https://www.orbiqhq.com/templates/dora-exit-strategy-plan, fetched) | No knowledge-transfer or receiving-provider section; a template tests nothing. The page has no legal-advice disclaimer, despite a search snippet saying so. |
| DORA exit-plan tools: Vendorica, Enactia | One search, no result | NOT ASSESSED. Do not cite. |
| Trust centres: Whistic | "You choose which Trust Center content is public, which is gated, and who can see it. Sharing ... is granted by the vendor, never assumed." (https://www.whistic.com/trust-center, fetched). Free-user snapshots show content "as it stood when shared" (Whistic help centre, search snippet) | A vendor publishes its own posture to buyers. No outgoing-to-incoming handover described. INFERRED: scope, not a fault. |
| Trust centres: Drata buyer-side agent (closest agentic competitor) | Reads vendor information "hosted on Drata Trust Centers" and "automates access requests with explicit consent" (https://drata.com/about/news/drata-unveils-industry-first-agentic-ai-capabilities-to-transform-enterprise-trust-workflows, fetched 10 Dec, round 3) | The article does not say whether it sends or approves anything. Both sides must sit on Drata (INFERRED from "hosted on"). A judge may call it an existing feature. |
| Trust centres: Vanta | Vendor's own page argues questionnaires are a weak trust signal (https://www.vanta.com/resources/security-questionnaires-are-ineffective) | Vendor claim against questionnaires; no handover described. Competitor-written critique (6clicks) not used: biased. |
| Knowledge-transfer: Trupeer | Turns recordings into SOPs (vendor blog, https://www.trupeer.ai/blog/ai-documentation-generator) | G2 users: an update means re-recording the video (https://g2.com/products/trupeer/reviews?page=5, search; small review counts). |
| Knowledge-transfer: Tech Mahindra KTF / transition whitepaper | Transition-AI pitch (https://www.techmahindra.com/insights/whitepapers/infusing-agentic-ai-low-touch-it-transitions/, fetched round 4) | The page does not say how knowledge is captured or whether it reads the outgoing provider's systems. Pain, qualitative only: tacit knowledge is "particularly vulnerable to loss" in IT outsourcing transitions (https://www.emeraldinsight.com/insight/content/doi/10.1108/VJIKMS-04-2019-0053/full/html, search snippet). |
| Workflow: Taskade AI Transition Agent | Works on the workspace's own vendor and knowledge-transfer records (https://www.taskade.com/templates/change-management/vendor-change, fetched round 4) | One party's workspace only. |
| Workflow: Process Street | Scheduled vendor reviews; offboarding as a recurring checklist (https://www.process.st/hub/vendor-management-software/vendor-maintenance-workflow-software/, search) | A checklist with no test step; second-party access not described. |
| Default: email, spreadsheets, SharePoint or Confluence | No source fetched | INFERRED: no independent test and no version pinning. Keep out of any pitch number. |

#### Regulatory anchor (fetched)
- DORA Art. 28(8): "For ICT services supporting critical or important functions, financial entities shall put in place exit strategies." "Exit plans shall be comprehensive, documented ... shall be sufficiently tested and reviewed periodically." Transition: "to securely and integrally transfer them to alternative providers" (https://www.digital-operational-resilience-act.com/Article_28.html). Check against the EUR-Lex text before submission. The rule applies to critical or important functions, so the pitch must say the desk fits that scope.

#### Mapping: limitation to Handover Desk answer
Status is against the six-step scenario and the trust model in the Approved direction.

| Limitation | Handover Desk answer | Status | Where it stands on 11 Dec |
|---|---|---|---|
| L1 The record sits in one party's platform (ServiceNow, Mitratech, OneTrust, Drata) | Three independent origins; each provider publishes on its own site; no one logs in to the client's tool | IN MVP | `sites/client-desk`, `outgoing-provider`, `incoming-provider` exist (day-1 proof, commit bb8e38d) |
| L2 Outside-in scans and questionnaires (Panorays, Vanta, Whistic) do not test the provider's runbook | The incoming provider's own test of each version gates acceptance | IN MVP (steps 2 and 5) | `incoming-provider/lib/test-runs.js` returns runs by version |
| L3 Templates and checklists have no test step (Orbiq, Process Street); DORA asks for "sufficiently tested" plans | Claim / Evidence / Verified labels; a claim alone never passes; critical items must be Verified | IN MVP (design) | Labels not in code yet (grep found none) |
| L4 No versioned evidence (Whistic snapshot, Trupeer re-record, static pages) | Runbook v1 and v2 keep their own versions; the receipt names the exact versions | IN MVP (steps 1, 4, 6) | `outgoing-provider/lib/runbook-store.js` holds v1 and v2 per request; receipt not built |
| L5 Client's exit terms and access log go to a hosted platform (INFERRED) | Client's private context never leaves the browser; requests carry item names only | IN MVP (design) | Client desk private context: to build |
| L6 Cross-party writes without a per-action confirm (not described on the ServiceNow and Mitratech pages) | Consent before each cross-origin contact; write windows show destination and ask a confirm | IN MVP | `outgoing-provider/bridge/write-window.js` exists |
| L7 Credential values and access evidence (not described on the Mitratech page) | Credential values never requested; rotation records only | IN MVP (design) | Not yet tested in code |
| L8 Licence and implementation weight (Archer, search) | BYOK; no platform licence; the judge pays their own model tokens | IN MVP | CLR-002 settled by office hour item 17 |
| L9 A closed platform (INFERRED) | Open spec: manifests and network files are public | Spec property only | "Any provider can join by publishing a manifest" is OUT: the build has two providers, and an unlisted origin is refused |
| L10 Compliance claims | Label says "evidence check, not an audit"; never "compliant" or "DORA compliant" | IN MVP for the label; any compliance claim OUT | |

#### SMALL ADDs (max 3, ranked by strength per hour)
1. **Content hash per runbook version on the receipt** (SHA-256 of each version's text, page and JSON). Answers L4: the receipt proves the exact text tested. Effort about 2 h. No hash in `sites/` (grep 11 Dec); the incoming runtime already has `web-crypto.js`, so this reuses it.
2. **Version diff on the receipt**: for each item, which quote and which test result changed from v1 to v2, as one table. Answers L4 and the re-record limit (Trupeer). Effort about 2 h. Adds a table row, no screen.
3. **Receipt limits line**: "Evidence check, not an audit. Not a compliance statement. Quotes checked verbatim in code. Test runs are simulated demo data." Answers L10 and the honesty rule. Effort about 0.5 h.
Total about 4.5 h. None adds a screen. ADD 1 and 2 need the user's approval because they change the scenario's receipt.

#### Today vs Handover Desk (for the pitch)
| Limitation | Today (theirs, cited) | Handover Desk (ours, as built in the six steps) |
|---|---|---|
| Where the record lives | Mitratech: offboarding and exit close-out run inside the client's platform; transfer to an incoming vendor not described (https://www.mitratech.com/products/prevalent/) | Each provider publishes its runbook on its own site; the client desk reads it after consent. No provider logs in to the client's tool. |
| Who checks the evidence | Panorays checks answers against external documents and posture scans (https://panorays.com/?p=16513); its DORA exit article does not describe a handover between two providers (https://panorays.com/blog/ict-exit-strategies-for-dora-standards/) | The incoming provider runs its own restore test on each runbook version. Acceptance waits for that test to pass on version 2. |
| Documents versus tests | DORA Art. 28(8): exit plans must be "sufficiently tested" (https://www.digital-operational-resilience-act.com/Article_28.html). Orbiq's exit-plan template has no test step (https://www.orbiqhq.com/templates/dora-exit-strategy-plan) | A claim without a second source stays labelled Claim. A critical item cannot pass on a document alone. |
| Versions | Whistic free-user snapshots show content "as it stood when shared" (Whistic help centre, search snippet); updates need a request to the sender | Runbook v1 and v2 each keep their version. The receipt names the exact versions. (With SMALL ADD 1 it also shows the hash of each.) |
| Consent and private context | Drata's buyer-side agent automates access requests with explicit consent (https://drata.com/about/news/drata-unveils-industry-first-agentic-ai-capabilities-to-transform-enterprise-trust-workflows). The article does not say whether it sends or approves anything | Consent before each cross-origin contact. The cutover date, exit terms and access log stay in the client's browser; the receipt lists what was not sent. |
| Acceptance | Not described on the Mitratech, Panorays or ServiceNow pages fetched on 11 Dec | The client approves the final versioned handover only after the incoming provider's test passes on version 2, with a confirm. |

#### Risks for this round
1. Drata is the closest agentic competitor and can be called "existing". The pitch must lead with the three origins and the incoming provider's own test, not with consent.
2. Every "theirs" cell is "not described on the page fetched", not "cannot". Re-check each one before the pitch, and keep the wording.
3. Vendorica and Enactia were not assessed. Do not name them as competitors until checked.
4. The label "Verified" is only as strong as the incoming provider's independent test. Only synthetic providers are shown (C23).

#### Round 5 sources
- https://www.digital-operational-resilience-act.com/Article_28.html (fetched 11 Dec): Art. 28(8) text.
- https://www.mitratech.com/products/prevalent/ (fetched 11 Dec): offboarding and exit close-out claims; no incoming-vendor transfer described.
- https://panorays.com/blog/ict-exit-strategies-for-dora-standards/ (fetched 11 Dec): exit strategies documented and tested; no two-provider handover described.
- https://www.orbiqhq.com/templates/dora-exit-strategy-plan (fetched 11 Dec): template; one plan per arrangement; no test or receiving-provider section.
- https://www.whistic.com/trust-center (fetched 11 Dec): vendor controls visibility; sharing granted by vendor.
- https://www.servicenow.com/docs/r/xanadu/source-to-pay-operations/supplier-lifecycle-operations/explore-supp-mgmt.html (fetched 11 Dec): supplier self-service; no offboarding described.
- https://drata.com/about/news/drata-unveils-industry-first-agentic-ai-capabilities-to-transform-enterprise-trust-workflows (fetched 10 Dec, round 3): buyer-side agent with consent.
- https://www.techmahindra.com/insights/whitepapers/infusing-agentic-ai-low-touch-it-transitions/ (fetched 10 Dec, round 4): no capture method described.
- https://www.taskade.com/templates/change-management/vendor-change (fetched 10 Dec, round 4): workspace-only records.
- Search results only (not fetched, cited for the stated point): https://www.onetrust.com/solutions/third-party-management/ ; https://www.g2.com/products/onetrust-third-party-management/reviews ; https://www.g2.com/products/processunity-tprm-platform/reviews?page=5 ; https://gbhackers.com/tprm-tools-buyers-guide/ ; https://panorays.com/?p=16513 ; https://www.whistic.com/trust-center (fetched; see above) ; https://www.vanta.com/resources/security-questionnaires-are-ineffective ; https://g2.com/products/trupeer/reviews?page=5 ; https://www.trupeer.ai/blog/ai-documentation-generator ; https://www.emeraldinsight.com/insight/content/doi/10.1108/VJIKMS-04-2019-0053/full/html ; https://www.process.st/hub/vendor-management-software/vendor-maintenance-workflow-software/ .
- Whistic help centre (403 on fetch): https://whistichelp.zendesk.com/hc/en-us/articles/23275594624535-Best-Practice-Guide-For-Free-Users (search snippet only).

### Round 4 (10 Dec 2026): real-world gap
- Mode: blank slate. Reason: no seed and no selectable problem statement in Constraints. The user's 10 Dec decision ("Find a real-world gap") sets the test: unique in the real world, not only absent from the 104 list. Corporate persona (G1) is kept.
- Round: 4 (feedback log above the Candidates table).
- Checks run: 37 WebSearch calls and 2 WebFetch (Tech Mahindra whitepaper; Taskade vendor-change template). Grep of the 104 entries (line numbers = file lines; entry = line − 7): transition, handover, offboard, runbook, exit plan, warranty, dealer, OEM, secondment, outsourc, subrogat, dispute, chargeback, visa, invitation: no hit. "knowledge" hits only Brief Desk (line 29, entry 22). bank, supplier, certificate, insurance hits: Lot Trace Chain (62 to 65), Invoice Desk (95), Counterparty Check (94), Ankommen (66 to 70, health insurance only). last30days and the product-marketing doc were not run (no approved direction yet).

#### Screen (one or more searches per candidate; G2 closest product in brackets)
| # | Candidate (cross-company workflow) | Result | Reason and closest product |
|---|---|---|---|
| 1 | IT services client and vendor: timesheets, milestones, SLA credits against the SOW | Dropped | Shared-platform pattern; Spendflo SLA compliance agent compares vendor figures with the buyer's own; Enterprise DNA |
| 2 | Buyer AP vs supplier AR invoice dispute and short payment | Dropped | SAP Dispute Resolution Agent (SAP runs both sides); ServiceNow invoice dispute agent |
| 3 | Staffing vendor and client contractor rate cards and timesheets | Dropped | Fieldglass and Beeline VMS own both sides; Moxo approval chains |
| 4 | Auditor confirmations and PBC lists | Dropped | Thomson Reuters confirmation platform (both sides on one platform); Diligent; Moxo |
| 5 | Supplier product change notices (PCN) to distributor and customer | Dropped | Z2Data PCN Manager and Accuris (intake); Microsoft Supplier Communications Agent (one ERP) |
| 6 | Freight damage claims shipper, carrier, consignee | Dropped | Loadsmart claims agent; Loop Exception Agent (carrier thread); Spotter |
| 7 | Subcontractor pay applications and lien waivers | Dropped | GCPay, Built (G702/G703 to waiver), Waivr (tokenised sub link) |
| 8 | Retailer deductions and trade-promotion chargebacks | Dropped | SPS Commerce (shared retailer network); HighRadius; ARPflow |
| 9 | OEM warranty claim disputes, dealer side | Dropped (see Warranty note) | Tavant (DMS to OEM); Salesforce warranty agent; SymphonyAI; FrogData; Claimlane |
| 10 | Supplier statement reconciliation vs buyer ledger | Dropped | Oversight; Xelix; Medius; Beam |
| 11 | Customs document discrepancy, forwarder and importer | Dropped | Shipsy; Affinda; DHL customs AI page |
| 12 | Customer reference requests (vendor to referee) | Dropped | UserEvidence; ReferenceEdge; Moxo |
| 13 | Channel partner deal-registration conflicts | Dropped | Introw conflict detection; Channelscaler; PRM portals (one platform) |
| 14 | NDA and MSA clause negotiation between two legal teams' agents | Dropped | Luminance 2023 AI-to-AI NDA demo (the same concept, shown); Workday; DocuSign |
| 15 | CMMC flow-down and SPRS scores, prime and sub | Dropped | Secureframe; Safe Security flow-down; ComplyScore (vendor lifecycle); SPRS lookup rules unresolved |
| 16 | Insurer subrogation demands between insurers | Dropped | Tractable AI Subro (adverse-side packet review); Shift; CLARA |
| 17 | Joint interest billing and cash calls, operator and non-operator | Dropped | Enverus JIBFlow (both sides on one platform); Quorum; Kissflow |
| 18 | Supplier bank-detail change verification | Dropped | Eftsure (cross-company verified network, incumbent); Trustpair; Coupa |
| 19 | Certificate-of-insurance tracking, GC and subs | Dropped | Certificial (live agency feed, 12,000+ agencies, vendor claim); BCS; myCOI |
| 20 | Visa and invitation letters, host and visitor | Dropped | Immigration-advice trap; one-party letter on host letterhead; Remote and Horizons support letters |
| 21 | Intercompany matching within one group | Dropped | Same group ledger owned by one party (Nominal; Kognitos; HighRadius) |
| 22 | Secondment paperwork and monthly recharge, home and host employer | Kept, conditional | Adjacent: BDO cost projection; Topia cost estimate; Deloitte MobilityAdvantage (Equus). None found that reconciles two employers' agreed figures |
| 23 | Service transition handover, outgoing and incoming IT provider, client as coordinator | **Kept (pick)** | No product found in 6 queries plus 2 fetches (below) |
| 24 | JV and partner action-item sync | Kept, conditional, not recommended | No AI product found; pain evidence thin (one dispute article on thin minutes) |

#### Candidates (top 3)
Scores 1 to 5, same rubric. Event = 0.175 × (T + D + I + Q), with Q weighting real-world uniqueness. Guide = 0.15 × (Demo + Build). Scores are the strategist's judgement against the evidence; not measured.

| Candidate | Gates | Event score (70%) | Guide score (30%) | Total | Prize track | Crowded risk |
|---|---|---|---|---|---|---|
| **1. Two-Provider Handover Desk** (client's transition desk; outgoing and incoming IT providers each on their own origin; exit items read from prose, checked in code) | Pass, conditional on the outgoing provider's agent answering after consent (kill check 2) | 2.63 (T4 D3 I4 Q4) | 1.05 (Demo 4, Build 3) | **3.68** | Overall; no category stated (UNVERIFIED) | Low-medium. One-party tools only (Taskade, Process Street, Safe Security, Venminder, Mitratech) |
| 2. Secondment Recharge Desk (home and host employers reconcile hours and the agreed recharge) | Pass, conditional: tax-advice stay-out (below) | 1.93 (T3 D3 I3 Q2) | 1.20 (Demo 4, Build 4) | 3.13 | Overall | Medium: BDO, Topia, Equus cost tools are adjacent (one employer's cost and tax) |
| 3. JV action-item sync | Pass, weak usefulness evidence | 1.75 (T3 D3 I2 Q2) | 1.05 (Demo 3, Build 4) | 2.80 | Overall | Low; not recommended |

Tiebreak: 3.68 vs 3.13 is 17.6%, outside the 10% band; no tiebreak. Runner-up: Secondment Recharge Desk (3.13). It loses on Quality of the Idea and Impact, with a tax-advice risk the design must control.

#### Warranty note (dropped at gate G2 and G4)
Tavant, Salesforce and SymphonyAI own the OEM side and the dealer DMS intake. ustechautomations (vendor) describes an independent dealer-side reconciliation layer, so it is not a clear gap. The dispute-recovery pitch is a single startup article. Dropped: the OEM portal is the one platform both sides already use (G4 fails by the same shared-platform reason).

### Recommended direction (round 4)
**Two-Provider Handover Desk.** A client's IT service manager is moving a service from an outgoing provider to an incoming provider. Today the exit runs by email and shared folders: runbooks, access inventory, credential-rotation records, open tickets and contacts are PDFs, and the client checks dates by hand. The provider's tacit knowledge sits in the outgoing provider's own systems. The two providers are rivals and will never share one platform, and the client's ITSM holds tickets, not the runbooks, test dates or revocation evidence. The desk asks each provider's own agentic site, after consent, for each exit item. Each provider answers in prose from its own handover page. An LLM reads each item with a quoted sentence and a date. Code checks dates against the cutover, access revocation, credential-rotation record presence (not the value), and verbatim quotes. The client's desk asks the outgoing provider for missing items through its own window, and the incoming provider accepts responsibility in its own window with a confirm. Runner-up: Secondment Recharge Desk (3.13).

Persona: IT service or vendor manager at the client (corporate), who runs the transition. The pain is manual checking and a back-and-forth by email. No time or money figure is used (UNVERIFIED: Tech Mahindra "30 to 40%", NASSCOM "60%", a McKinsey "47%" from an Opsio page; kept out).

Why a plain site can't do it: a checklist page cannot read an outgoing provider's prose runbook page, compare its test date with the cutover, or refuse a pass without a dated quote. Doing this in one party's tool would need both providers' records in one place.

### Core flow (judge's path, under 2 minutes, planned 6 model requests)
1. Open the client's transition desk. The exit checklist loads (eight item types from the client's own exit schedule, labelled synthetic). The page says "kept in this browser". No key is needed to see the flow; a key runs the readers.
2. Consent card per provider origin (outgoing, incoming): the destination and the exact items asked.
3. `exit_reader` (LLM, one call per provider) reads the outgoing provider's handover page and returns per item: status, quote, date. A missing date gives "not evidenced", never "pass". Output is schema-checked; failures are shown.
4. `check_handover` (code): last test date inside the window before cutover; access revocation on or before cutover; rotation record present (the record only; no credential value is requested); each quote found verbatim; an owner named. Demo: outgoing provider's runbooks last tested 14 months ago and no rotation record. Both flagged.
5. `gap_explainer` (LLM) writes a per-item gap list, each gap citing its quote.
6. Cross-origin write "request missing items": the outgoing provider's own window shows the destination and item names, and asks for a confirm.
7. "Accept handover" (irreversible; responsibility moves): the incoming provider's window shows the items and dates and asks for a confirm.
8. Fail-closed: an unlisted fourth origin is refused; a quote not found fails its item; a run over the cap stops with a visible error and keeps its receipt.
9. Receipt (page and JSON download, hash-chained): consents, origins, what was sent (item names only), what was not sent (credential values, SOW figures, checklist thresholds), model requests used, outcome.

### Network shape and budget
- Front LLM agent `handover_desk` on the client origin (reference shape: one front agent, max_steps 12). Coded actions as website_* tools: `load_checklist`, `ask_provider` (consent-gated read), `check_handover`, `request_items` (write, confirm), `accept_handover` (irreversible, confirm), `write_receipt`.
- LLM sub-agents: `exit_reader` (one call per provider, schema-checked) and `gap_explainer` (one call).
- Provider desks: outgoing (serves the handover page; `request_items` write; `callerOrigins` = client origin only) and incoming (`accept_handover` write only). Both make zero model calls. One unlisted origin for the demo.
- Private context (C30, named fields): checklist thresholds, SOW figures, client identity stay in the client's sly_data. Requests carry item names only. No key in any request (C40, C42).
- Budget: planned 6 (front routing 1, exit_reader 2, gap_explainer 1, front turns after tool results 2). Hard cap 8. UNVERIFIED: whether the reference runtime batches the two reads; measure at kill check 1 (16 Dec). Free OpenRouter account: 50 a day, so about 6 full runs a day; per minute well under 20. A judge on their own key has no daily cap.
- Model size (C26): one reader call per provider page, under about 1,200 words each; say which model and size were tested (UNVERIFIED until tested).

### Secondment Recharge Desk (runner-up, conditional)
Home and host employers each run an agent on their own origin. Monthly, the host posts hours share and the home computes the recharge from the signed agreement's formula (entered by the user from the agreement). Code applies the formula, compares both sides, and asks for a confirm before the invoice request. Stay-out (tax-advice trap): code outputs arithmetic on the agreed formula only. It makes no tax, permanent-establishment, 183-day, transfer-pricing or immigration conclusion, and the page says "consult your tax adviser". Salary stays in the home's browser; only the recharge figure and hours share cross the origin.

### MVP (round 4 pick)
- In: client desk plus two provider desks (zero model calls on providers) and one unlisted origin; eight item types; `exit_reader`; `check_handover` with unit tests; `gap_explainer`; one cross-origin write with confirm; one irreversible accept with confirm; fail-closed demos; receipt; BYOK only (OpenRouter sign-in or paste); recorded-run preview labelled beside the §4 setup error.
- Next steps (not built): real provider exports; ITSM ticket-linking; multi-service batch; SLA-credit calculation; second language.
- Cut order if late: accept, then explainer.

### UI type (round 4 pick)
- Track: A (web app). Medium: a clear status grid per item (dates, quotes, gaps) and a supplier-style timeline of the cutover. UI technology: plain HTML, CSS and ES modules; no framework, no 3D (playbook §2).
- Why: usefulness (organiser item 2) is the judged point; the grid shows the gap in one screen; time left favours a plain build.
- Platform limits checked: spec §3 requires the runtime in a normal web page executing JS; the reference runtime runs read actions without a dialog and gates writes (references/site_actions.md, WebFetch round 2).
- Domain skills for this project: none from the 5b list.
- Languages: JavaScript only (binding: browser runtime, spec §3). Extra: none.
- Platform features used in depth: agent-manifest, published network file with private-context rules, consent cards per origin, actions with effect and confirm, sly_data deny-by-default, links, receipt.
- Differentiator: both providers are agentic sites; each side's private context stays in its own browser; the handover acceptance happens in the receiving party's window after a confirm.
- Design effort: full playbook §4 design pass.

### Open issues handling (round 4)
| CLR id | Risk | Status | How this direction stays safe if the strict reading is final |
|---|---|---|---|
| CLR-002 | Critical | Settled by office hour item 17 (BYOK) | Provider desks make zero model calls; requests carry item names only; cap 8 per run; judges pay for their own tokens |
| CLR-001 | Medium | Settled by the Official Rules (four criteria) | Scores use four criteria; community tools not in this build |
| CLR-003 | Medium | READY_TO_SEND (manual) | Run build_network and check_partner on all origins before each freeze |
| CLR-004 | Medium | READY_TO_SEND (manual) | Freeze text and live sites at 11 Jan 08:00 PT |
| OI-5 (actions.json) | Medium | OPEN, working reading | actions.json per origin from the same registry, labelled as the working format |
| OI-7 (C43) | Medium | OPEN, working reading | Demo: two-origin consent and read; cross-origin write; key never reaches a provider; private context absent from requests (receipt shows it); invalid network, unlisted origin and over-cap refused |

### Honest risks (round 4 pick)
1. Adoption assumption: real providers will publish prose handover pages on agentic sites. Judges see synthetic providers (C23). The submission must say so.
2. Architecture family: prose evidence checked against a rule in code is the Vendor Evidence Desk pattern (round 3 fallback). The difference is two agentic providers and acceptance in the receiver's window. A judge may still read it as one family.
3. Search evidence is vendor-heavy. The gap rests on 6 queries and 2 fetches; the lead should spot-check ITSM suites' provider-transition modules before the gate is called passed.
4. Credentials: the design never requests or sends values, only the rotation record. Any build that touches values fails the design.
5. Scope: 4 weeks solo, three origins, eight items, one write, one accept.

### Gate status and checks (round 4 pick)
- G1 pass (client IT service or vendor manager). G2 pass with 6 queries and 2 fetches: no product queries the outgoing provider's own system with that provider's consent. Closest, all one-party: Taskade AI Transition Agent (fetched: works on the buyer's workspace records, no outside system named); Process Street vendor-transition workflow (task assignment); Tech Mahindra Knowledge Transfer Framework and Mphasis transition whitepaper (provider-internal, no outside system described; Tech Mahindra fetched: "the page doesn't say" how capture works); Safe Security exit pack, Venminder, Mitratech (offboarding checklists); Atlassian and ServiceNow migration pages (ticket moves, not provider-to-provider handover).
- G3 pass: no entry in the 104 mentions transition, handover, offboarding, runbook or exit plan. Neighbours by line: Shutdown Clerk (line 9, vendor shutdown in repositories), Lot Trace Chain (62 to 65), Counterparty Check (94), Invoice Desk (95).
- G4 pass: outgoing and incoming providers are rivals; neither will adopt the other's platform; the client's ITSM holds tickets, not the outgoing provider's runbooks, tacit knowledge or rotation evidence.
- G5 pass in design: 3 origins, zero model calls on providers, 6 planned calls per run.
- Regulated-advice: no legal, security-certification or assurance conclusion; the page says "evidence check, not an audit".

### Search queries (exact, round 4)
Screen: as listed in the Screen table (each candidate's first query was one of: "AI agent reconcile timesheets milestones SLA credits client and IT services vendor against SOW"; "AI agent invoice dispute short payment resolution buyer accounts payable supplier accounts receivable"; "AI agent staffing agency client contractor rate card timesheet approval between companies"; "AI agent auditor confirmation requests PBC list client auditor exchange software"; "supplier product change notification PCN AI agent distributor customer software"; "freight damage claim resolution AI agent shipper carrier consignee software"; "subcontractor pay application lien waiver exchange AI agent general contractor software"; "trade promotion deduction dispute AI agent retailer supplier chargeback software"; "warranty claim dispute OEM dealer AI agent software automation"; "vendor statement reconciliation between two companies AI agent supplier statement mismatch software"; "customs document discrepancy freight forwarder importer commercial invoice AI agent exchange software"; "customer reference request AI agent software vendor referee coordination"; "channel partner deal registration conflict AI agent vendor software"; "service transition handover outgoing vendor incoming vendor AI agent knowledge transfer software"; "intercompany or inter-company agreement matching between separate legal entities AI agent software"; "AI agent to agent contract negotiation NDA MSA between two companies legal teams software"; "insurer subrogation recovery demand between insurers AI agent software claims recovery"; "joint interest billing cash call AFE partner approval operator non-operator AI agent software"; "secondment agreement employee transfer between companies intercompany paperwork software"; "CMMC flow-down supplier attestation prime contractor subcontractor software SPRS score collection"; "certificate of insurance tracking Certificial subcontractor AI agent vendor COI software"; "Eftsure Trustpair verified supplier network bank detail verification cross-company"; "supplier bank detail change verification callback fraud AI agent accounts payable software"; "visitor invitation letter visa support host company agent software business visitors"; "joint venture partners action items meeting minutes sync between companies AI agent software partner governance"; "vendor exit transition management software outgoing supplier incoming supplier handover runbook credentials tracking"; "G2 vendor offboarding transition software managed services exit plan"; "IT outsourcing transition outgoing provider incoming provider runbook knowledge handover AI agent product"; "Capterra service transition management software multi-vendor handover tracking"; "ServiceNow or Jira Service Management outsourcing transition knowledge handover between two service providers client app"; "Infosys Wipro TCS Accenture Kyndryl knowledge transfer accelerator platform outgoing vendor handover tool"; "employee secondment management software host company home company recharge timesheet platform"; "secondee cross-border secondment costs recharge agreement tool HR finance between two companies AI"; "global mobility software secondment cost projection host recharge Topia Equus"; "independent dealer warranty claim denied short paid recovery appeal software OEM chargeback"; "G2 warranty claims management software dealer OEM portal claim dispute"; "dealer management system OEM warranty claim reconciliation AI agent Capterra").

Note: the Round 4 brainstorm query for "Visa and invitation letters" etc. Fine.

### Round 4 sources
- Fetched: https://www.techmahindra.com/insights/whitepapers/infusing-agentic-ai-low-touch-it-transitions/ (fetched 10 Dec: no connection to outgoing provider's systems described; "reduce effort by up to 30–40%" vendor claim, UNVERIFIED, not used).
- Fetched: https://www.taskade.com/templates/change-management/vendor-change (fetched 10 Dec: AI Transition Agent works on the workspace's own vendor comparison and knowledge-transfer records).
- Search, product level: https://www.process.st/hub/vendor-management-software/vendor-transition-workflow-software-for-properties/ ; https://www.safe.security/?p=23588 ; https://mitratech.com/resource-hub/blog/vendor-offboarding-checklist ; https://www.venminder.com/blog/vendor-exit-strategy-considerations ; https://www.kyndryl.com/content/dam/kyndrylprogram/cs_ar_as/peak-matrix-assessment-us-en.pdf (provider scale, no handover tool) ; https://insights.techmahindra.com/assets/knowledge-as-a-strategic-asset-in-it-service-transitions.pdf ; https://www.mphasis.com/content/dam/mphasis-com/global/en/downloads/whitepaper/mphasis-whitepaper-leveraging-ai-in-transition-programs.pdf ; https://www.servicenow.com/ and community.atlassian.com migration threads (ticket moves).
- Warranty and others: https://tavant.com/products/warranty-ai/ ; https://www.symphonyai.com/applications/warranty-claims-agent ; https://www.autoremarketing.com/subprime/new-frogdata-solution-aims-smooth-warranty-claims-improve-dealer-cash-flow ; https://ustechautomations.com/resources/blog/automate-reconcile-manufacturer-warranty-claims-2026 .
- Secondment: https://www.bdo.co.uk/en-gb/insights/advisory/international-advisory-services/international-mobility-cost-projections-tool ; https://topia.com/products/cost-and-immigration-risk-management ; https://www.deloitte.com/cbc/en/services/tax/services/deloitte-equus-global-mobility-software.html ; https://www.centuroglobal.com/articles/what-is-secondment/ (recharge mechanics, general).
- Crowded (checked): https://www.spendflo.com/agents/ai-sla-compliance-reporting-agent ; https://www.sap.com/products/erp/dispute-resolution-agent.html ; https://www.certificial.com/blog-post/the-state-of-ai-powered-certificate-of-insurance-review-2026 ; https://www.eftsure.com/faq/ ; https://trustpair.com/eftsure-alternative/ ; https://www.luminance.com (via CNBC 2023 https://www.cnbc.com/2023/11/07/ai-negotiates-legal-contract-without-humans-involved-for-first-time.html) ; https://www.tractable.ai (via https://iireporter.com/tractable-launches-subrogation-solution-ai-subro/) ; https://www.enverus.com/products/jibflow/ ; https://www.diligent.com/resources/blog/pbc-list-ai-audit ; https://www.z2data.com/products/pcn-manager ; https://www.loadsmart.com (via search) .
- Local: docs_agentic_websites.md (104 entries; greps above).

### Round 3 (history): corporate-user constraint
- Mode: blank slate, under the user's hard constraint (corporate users at work). Reason: Team input has no seed, and Constraints lists no selectable problem statement. The user's 10 Dec decision sets the persona, not a problem statement.
- Crowding basis: docs_agentic_websites.md has **104 entries** (data rows, file lines 8 to 111, one per entry). Round 2's "112 rows" counted lines, not entries; correct it here. Grep by domain word; line numbers below are file lines, which equal entry numbers plus 7 (row 8 = line 8 = first entry). Pitch notes (lead's section) still says 112: flagged to lead, not edited.
- Checks run this round: 5 WebSearch, 3 WebFetch (riskledger, Drata, EU AI Act Annex III). last30days and the product-marketing context doc were NOT run (no approved direction yet; the .agents/product-marketing.md file is not written this round). competitor-profiling was not run in full; the product-level check is from search results only.

#### Crowding evidence (per candidate)
- Procurement / RFQ / supplier: OpenRFQ Procurement Desk (line 36): one RFQ to three supplier sites after consent cards, sealed quotes, award and invoice match in the browser, budget kept by the buyer. AegisWeave (line 24): sealed-bid multi-agent procurement. AgenticFab (line 43): SHA-256 signed RFQs. Lot Trace Chain family (lines 62 to 65, four entries): suppliers' desks answer a buyer after consent, only lot ids leave the browser. Invoice Desk (line 95) and Counterparty Check (line 94): a business-name check against public records. FactGate (line 25): checks a seller before paying it.
- Travel: Trip Relay (line 31): flight then hotel after a consent card, PII blocked, signed receipt. TripSteward (line 74): hotel rooms and flights across peers after consent cards. CityGlide (line 75) and MetroPass (line 76): transfers and experiences. The organisers' guesthouse reference (not in the list) is a single-site booking template that these entries build on, so a travel build reads as a reskin of it.
- Scheduling: Overlap (line 23): cross-company meeting times with no calendar shared, consent cards, signed pages. Same concept as B2B scheduling.
- Recruiting and hiring: no entry in the list about hiring, careers, interviews, candidates for employers, onboarding or payroll (checked: recruit, hiring, interview, career, CV, onboard, payroll). Line 92 and line 110 "candidate" are unrelated words. Product-level crowding is high (search results, not fetched: Workable Agent, Employment Hero Recruitment Agent, Paraform, Dialpad, Eightfold).
- Employment verification: no entry in the list (grep: employ, verification, background). Product-level crowding high (search results, not fetched: Checkr, First Advantage, Experian Verify, ADP, Equifax).
- Vendor due diligence (the pick): no entry in the list does "ask each supplier's own evidence and check it against the buyer's private policy". Nearest neighbours: Lot Trace Chain (62 to 65), Counterparty Check and Invoice Desk (94 to 95), and the agentic-site verifiers (trust or audit, lines 12, 14, 34, 42, 84, 90), which check agent sites, not suppliers. Product-level: Drata's buyer-side agent, FETCHED 10 Dec: it "autonomously accesses vendor information hosted on Drata Trust Centers", "automates access requests with explicit consent", ingests "live trust artifacts", and runs "criteria-driven security reviews" with links to evidence. The article does not say whether it sends or approves anything, and it describes Drata's own criteria, not the buyer's private policy. Vendor-side questionnaire tools (Vanta, Conveyor, UpGuard; search results, not fetched) answer questionnaires for the vendor.
- Contract vs playbook: Soi (line 89) reads contracts against quoted rules; CommonTable (line 78) keeps only verbatim-quoted terms. Product-level crowding high (search results, not fetched: Harvey, Ironclad, Gavel, LegalSifter; Anthropic's open-source contract-review skill, search result).

#### Candidates
Scores 1 to 5. Same rubric as round 2: Event = 0.175 × (T + D + I + Q), where T is Technological Implementation, D is Design, I is Potential Impact and Q is Quality of the Idea (four criteria, 25% each, 70% of total). Guide = 0.15 × (Demo + Build). Total max 5.00. Scores are the strategist's judgement against the evidence above; they are not measured.

| Candidate | Gates | Event score (70%) | Guide score (30%) | Total | Prize track | Crowded risk |
|---|---|---|---|---|---|---|
| **1. Vendor Evidence Desk** (supplier onboarding and due diligence for a new supplier; buyer's policy private; vendors' prose evidence read by LLM, checked in code) | Pass, conditional: differentiator must be demoable on public URLs by 23 Dec | 2.63 (T4 D4 I4 Q3) | 1.05 (Demo 4, Build 3) | **3.68** | Overall; no category stated (UNVERIFIED) | High at product level (Drata buyer-side agent, Vanta, Conveyor). Medium in the list: nearest are Lot Trace Chain (62 to 65), Counterparty Check and Invoice Desk (94, 95). Our one sentence: the buyer's private policy is checked in code against dated quotes from prose evidence (expiry, scope, region, insurance floor, subprocessors), not lot quality and not public records |
| 2. Contract clause check against vendor's published terms (runner-up; buyer's playbook private) | Pass, conditional: cross-origin value is thin, since vendor terms are public pages | 2.10 (T4 D3 I3 Q2) | 1.20 (Demo 4, Build 4) | 3.30 | Overall | High at product level (Harvey, Ironclad, Gavel, LegalSifter, Anthropic's contract-review skill). List: Soi (89), CommonTable (78) |
| 3. Employment verification desk (HR asks each prior employer's agentic site for dates and title after candidate consent; candidate CV stays in the browser) | Pass, conditional: FCRA (US) and state rules apply; EU AI Act Annex III 4(a) risk if AI filters or evaluates people (fetched text; applicability to this design UNVERIFIED) | 2.10 (T4 D3 I3 Q2) | 1.20 (Demo 4, Build 4) | 3.30 | Overall | High at product level (Checkr, First Advantage, Experian, ADP, Equifax). Nothing in the list |
| 4. Candidate-role screening across company career sites | FAIL: Annex III 4(a) names "to analyse and filter job applications, and to evaluate candidates" as high-risk; the person using it at work is the applicant, not HR | 1.93 (T3 D3 I3 Q2) | 1.05 (Demo 4, Build 3) | 2.98 | Overall | High at product level (Workable Agent, Employment Hero, Paraform, Eightfold). Nothing in the list |
| 5. Corporate travel within a private travel policy | FAIL: crowded. Trip Relay (31) and TripSteward (74) are the same concept | 2.10 (T4 D3 I3 Q2) | 1.05 (Demo 4, Build 3) | 3.15 | Overall | High: lines 31, 74; guesthouse template |
| 6. Procurement RFQ across supplier sites with a private budget | FAIL: crowded. OpenRFQ Procurement Desk (36) is the same flow, and AegisWeave (24) and AgenticFab (43) overlap | 1.93 (T4 D3 I3 Q1) | 1.05 (Demo 4, Build 3) | 2.98 | Overall | Very high: 24, 36, 43 |
| 7. Cross-company B2B meeting scheduling, each calendar private | FAIL: crowded. Overlap (23) is the same concept with the same consent-card design | 1.93 (T4 D3 I3 Q1) | 1.05 (Demo 4, Build 3) | 2.98 | Overall | Very high: line 23 |

Gate notes: no Constraint is broken (C1 to C45 read); all candidates are BYOK (C18, C40) with no publisher key; every candidate has a corporate persona except 4; every candidate needs an actions.json (C8) and a human confirm on each write (C38).

Ranking (passing candidates only): 1 (3.68), then 2 and 3 tied at 3.30. Tiebreak for the top pick: 3.68 vs 3.30 is a gap of 11.5%, outside the 10% band, so no tiebreak. Tiebreak for the runner-up: Team input has no skill or interest factors and the event score is equal, so the rule does not decide. The strategist recommends **2 (contract check)** as runner-up because candidate 3 carries FCRA and Annex III exposure that a judge may read as a risk. This is a judgement, not the rule; the user chooses.

### Recommended direction (round 3)
**Vendor Evidence Desk.** A vendor-risk or procurement-onboarding analyst at a company onboards a new supplier. Today they chase a security questionnaire, insurance certificates and policies by email, read PDFs, and check expiry dates and scope by hand before they record an approval. The analyst's own policy (minimum assurance period, insurance floor, allowed data regions, subprocessor rules) stays in the browser. The desk asks each supplier's own agentic site after a consent card. Each supplier answers in prose from its own trust page (a SOC 2 bridge-letter paragraph, a scope-exclusion clause, insurance wording, a subprocessor list written in sentences). An LLM reads and extracts each control with a quoted sentence and its date. Code checks the dates, scope, region, insurance floor and subprocessors against the private policy, and fails any claim whose quote is not found word for word in the page. The desk then asks for the missing items and opens the supplier's own window for an updated certificate, with a confirm, and the analyst approves the vendor. Runner-up: Contract clause check (3.30).

Persona: vendor-risk or procurement-onboarding analyst (IT security or procurement, corporate). The pain is time and back-and-forth. No time or money figure is used in the pitch: the riskledger page (fetched) says only that the cost of these questionnaires is "measured in weeks", with no source, and the person-day figures in the search summary had no traceable source (UNVERIFIED, not used).

Why a plain site can't do it: a page of links to vendor trust pages can't read a prose bridge letter, compare its period to the analyst's private policy, or refuse a pass without a dated, quoted sentence. A page that did this would have to upload the policy to a server.

### Core flow (judge's path, under 2 minutes, planned 7 model requests)
1. Open the buyer desk. The analyst's policy profile loads and shows "kept in this browser". The page states that no key is needed to see the flow and that a key is needed to run the readers.
2. Add three synthetic supplier desks (labelled, C23), each on its own origin. A consent card per supplier names the origin and the exact control questions.
3. Per supplier, `evidence_reader` (LLM) reads the supplier's prose trust page and returns one answer per control: value, quote, date. A missing date gives "not evidenced", never "pass". Output is schema-checked; a schema failure is shown, not hidden.
4. `check_evidence` (code): date window, scope covers the service, region, insurance at or above the floor, subprocessors on the list, and each quote found verbatim in the page. Supplier C has a bridge letter that ended four months ago and an insurance floor in prose below the minimum: both flagged.
5. `gap_explainer` (LLM) writes a plain-language gap list per supplier. Each gap cites its quote.
6. Cross-origin write: "request updated certificate" opens supplier C's own window, which shows the destination and the fields and asks the judge to confirm (office hour item 8; C38 across origins).
7. "Approve supplier" (irreversible write to the buyer's approved list) shows the record and asks for a confirm. The analyst decides.
8. Fail-closed moments: an unlisted fourth origin is refused with a visible error; a quote not found verbatim in the page fails that control; a run over the cap stops with a visible error and keeps its receipt.
9. Receipt (page and JSON download, hash-chained): each consent, each origin, what was sent (the control questions only), what was not sent (policy thresholds, supplier shortlist, the analyst's identity), model requests used, outcome.

### Network shape (reference: tidewhistle_guesthouse; one front LLM agent, coded tools as website_* actions)
- Buyer desk, front agent `vendor_evidence_desk`: LLM, instructions, max_steps 12 (reference), per-run budget cap 10 requests.
- Coded actions (browser, no model): `load_policy` (browser-local sly_data, deny by default), `ask_supplier` (consent-gated bridge read), `check_evidence`, `request_certificate` (write on the supplier's origin, confirm in its window), `approve_supplier` (irreversible, confirm), `write_receipt`.
- LLM sub-agents: `evidence_reader` (one call per supplier, schema-checked), `gap_explainer` (one call).
- Supplier desks ×3 (synthetic, labelled) and one unlisted origin (demo): each its own Vercel project and origin, static prose trust page, `agent-manifest.json`, network file with bridge actions only (`get_trust_page`, `request_certificate`), `callerOrigins` = the buyer origin only. Supplier desks make zero model calls.
- Private context (C30, named fields): policy thresholds, supplier shortlist, analyst identity stay in the buyer's sly_data. Requests carry the control questions only. No key appears in any request (C40, C42).
- actions.json (C8): generated per origin from the same registry as the actions, as in round 2's working reading (OI-5).

### Call budget per run (planned 7, hard cap 10)
- Planned: front routing 1; evidence_reader 3 (one per supplier); gap_explainer 1; front turns after tool results 2. Total 7.
- Worst case: each tool-result turn is a model request, so the count can reach about 10 if the runtime does not batch the three supplier reads in one turn. UNVERIFIED: whether the reference runtime batches parallel tool calls. Measure it at the first kill check (16 Dec). The cap of 10 is enforced in the runtime, and a run that hits it stops with a visible error.
- Free account: 50 a day gives about 5 full runs a day at the cap (7 at plan). Per minute: at most 10, well under 20. A judge on their own key has no daily cap.
- Model size (C26): each supplier page is about 1,200 words of prose at most; the reader does all eight controls in one call. If a small model fails the schema, one retry is allowed and counted. The site states the model and size it was tested on (UNVERIFIED until tested).

### MVP (round 3)
- In: buyer desk and three supplier desks (zero model calls on suppliers); eight controls per supplier; `evidence_reader`, `check_evidence` (code, with unit tests), `gap_explainer`; one cross-origin write with a confirm in the supplier's window; approve with confirm; fail-closed demos (unlisted origin, quote not found, over the cap); receipt; BYOK only (OpenRouter sign-in or paste); recorded-run preview labelled beside the §4 setup error.
- Next steps (not built): real supplier feeds and real trust pages; SIG or CAIQ question templates; EU and UK supplier-risk rule sets as data (not cited here); multi-supplier batch; a second language.

### Open issues handling (round 3)
| CLR id | Risk | Status | How this direction stays safe if the strict reading is final |
|---|---|---|---|
| CLR-002 | Critical | Settled by office hour item 17 (BYOK) | No publisher key; the supplier desks make zero model calls; the buyer desk's requests carry only control questions; the cap is 10 per run; judges pay for their own tokens |
| CLR-001 | Medium | Settled by the Official Rules (four criteria) | Scores above use four criteria; community tools are not in this build |
| CLR-003 | Medium | READY_TO_SEND (manual) | Run build_network and check_partner on all four origins before each freeze |
| CLR-004 | Medium | READY_TO_SEND (manual) | Freeze text and live sites at 11 Jan 08:00 PT |
| OI-5 (actions.json) | Medium | OPEN, working reading | actions.json per origin, generated from the registry, labelled as the working format |
| OI-7 (C43) | Medium | OPEN, working reading | Demo all seven checks: two-origin consent and read; a second-origin cross-origin write; the key never reaches a supplier; private context absent from requests (receipt shows it); invalid network, unlisted origin, over the cap refused |

### Honest risks (round 3, pick)
1. Product-level crowding: Drata's buyer-side agent (fetched 10 Dec, 24 Mar 2026) already reads vendor trust centres with consent. A judge can call this an existing feature. The text must name what is different: an open site per supplier, the buyer's policy in the browser, and dated quotes required for every pass.
2. Adoption: judges will see synthetic suppliers (C23). The claim that real suppliers will publish prose evidence on agentic sites is an assumption, and the submission must say so.
3. Accuracy: an LLM can misread scope. The quote check and the "not evidenced" default limit it; a human still approves.
4. Not an assurance opinion. Do not write "compliant", "certified" or "safe". Supplier-risk regulation is UNVERIFIED and not cited.
5. Neighbour risk: Lot Trace Chain (62 to 65) uses the same ask-then-check shape. The demo must show the policy check and the write, not the architecture alone.
6. Scope for four weeks solo: three suppliers, eight controls, one write, one approve. Cut in this order if needed: approve, then the explainer.

### Gate status for the pick
Pass, conditional on (a) the cross-origin write and the policy check both running on the public URLs by 23 Dec (kill check 2), and (b) the planned call count being measured at 16 Dec (kill check 1). If (a) fails, the desk keeps the policy check and drops the write.

### Domain skills, languages, UI (round 3 pick)
- Domain skills: none from the 5b list apply.
- Languages: JavaScript only (same as round 2; binding: browser runtime, spec §3). Extra: none.
- UI: Track A web app; plain HTML, CSS and ES modules; design pass by playbook §4; a per-control gap table and a supplier-by-supplier status grid. Platform limits checked: the reference runtime runs read actions without a dialog and gates only writes (references/site_actions.md, round 2 WebFetch).
- Differentiator: the buyer's policy never leaves the browser, every pass needs a dated verbatim quote, and the one write happens in the supplier's own window after a confirm.

### Round 3 sources
- Local: C:\Users\nanda\dev\open-agentic-web\notes\spec\docs_agentic_websites.md (104 entries; line numbers in this section): domain grep, 10 Dec.
- https://riskledger.com/resources/true-cost-supplier-security-questionnaire (WebFetch 10 Dec): says costs are "measured in weeks", cites no survey; no person-day figures on the page. Used only as the qualitative claim.
- https://drata.com/about/news/drata-unveils-industry-first-agentic-ai-capabilities-to-transform-enterprise-trust-workflows (WebFetch 10 Dec, dated 24 Mar 2026): buyer-side agent, consent, criteria-driven reviews; no statement on sending or approving.
- https://artificialintelligenceact.eu/annex/3/ (WebFetch 10 Dec): Annex III point 4(a) text on recruitment and selection. Applicability to a given design is UNVERIFIED.
- Search results, NOT fetched (product-level only; no figures used): https://conveyor.com/blog/ai-agents-for-security-questionnaires; https://www.vanta.com/downloads/save-time-on-security-reviews-with-questionnaire-automation-trust-center; https://www.upguard.com/blog/ai-security-questionnaire-software.md; https://www.harvey.ai/en-US/blog/how-to-redline-a-contract-with-ai; https://ironcladapp.com/resources/articles/how-to-build-legal-playbook-for-ai; https://www.gavel.io/resources/gcs-guide-to-playbook-based-ai-redlining-corporate-legal-teams-their-gut; https://www.legalsifter.com/blog/ai-contract-review-for-procurement; https://checkr.com/background-check/employment-verification; https://www.experian.com/business/products/experian-verify/employment-screening; https://resources.workable.com/workable-agent; https://employmenthero.com/products/recruitment-agent/; https://www.paraform.com/insights/ai-recruiting-agent; https://eightfold.ai/blog/ai-agents-recruiting/.
- Held back, UNVERIFIED, not used in any pitch: the "2 to 3 weeks, 5 to 8 person-days" figure (no traceable source), the "5 times faster" vendor claim, the SHRM 27% figure (via Paraform snippet), the "70% faster" vendor claims.
- providers.md (local, round 2): OpenRouter free limits 20 a minute and 50 a day.

### Round 2 history (SCRAPPED by the USER, 10 Dec: Farmgate Arbiter and Kirana Restock)
### Candidates
Scores 1 to 5. Official Rules list FOUR Stage Two criteria at 25% each (CLR-001 resolved in favour of the rules): Technological Implementation (T), Design (D), Potential Impact (I, which includes community tools shared), Quality of the Idea (Q). Event = 0.175 × (T+D+I+Q), so Event is 70% of the total. Guide part = 15% each on demo-ability in 2 minutes (Demo) and buildable in time left (Build), so Guide = 0.15 × (Demo+Build). Total = Event + Guide (max 5.00). Round 1 scores are replaced by the round 2 scores in this table.
Guide overlap map: "judging criteria fit" is absorbed by the event part; "originality" is absorbed by Quality of the Idea; "uses platform deeply" is absorbed by Technological Implementation. Only Demo and Build keep the 30%.

| Candidate | Gates | Event score (70%) | Guide score (30%) | Total | Prize track | Crowded risk |
|---|---|---|---|---|---|---|
| **1. Farmgate Arbiter** (round 2): smallholder-group sales; LLM agents read buyer terms, draft a counter against the private reserve, explain; code does arithmetic and the reserve check | Pass (check 1 and check 4 pass, see Persona and Usefulness below) | 2.80 (T4 D4 I4 Q4) | 0.90 (Demo 4, Build 2) | **3.70** | Overall prize; no category stated (UNVERIFIED) | Low. grep of the 112-row list for farm, crop, mandi, agri, harvest, produce: no hit |
| 2. Kirana Restock Arbiter (runner-up, same engine): small shop compares wholesaler terms and offers | Pass | 2.45 (T4 D3 I4 Q3) | 0.90 (Demo 4, Build 2) | 3.35 | Overall prize | Medium: Kasirku (shop reseller orders), Second Helping (shops) |
| 3. Tenant Repair and Deposit Arbiter | FAIL, crowded: Soi (sourced rules desks, Desk Kit, contract reading) and Plainly (rental agreements) cover the same architecture and domain; no concrete differentiator. Highest raw score, so it is the first to re-check if Soi's domain changes | 2.63 (T4 D4 I4 Q3) | 1.05 (Demo 5, Build 2) | 3.68 | Overall | High |
| 4. Freelancer late-payment chaser | Pass, conditional | 2.28 (T4 D3 I3 Q3) | 0.90 (Demo 4, Build 2) | 3.18 | Overall | Medium: Invoice Desk, Counterparty Check |
| 5. Benefits eligibility navigator | Pass; high-stakes advice | 2.45 (T4 D3 I4 Q3) | 0.75 (Demo 3, Build 2) | 3.20 | Overall | Low-medium: Ankommen guides, Deadline Desk |
| 6. Council planning pre-check | Pass | 2.28 (T4 D3 I3 Q3) | 0.75 (Demo 3, Build 2) | 3.03 | Overall | None found, but needs council data |
| 7. Energy tariff switch | FAIL, no concrete differentiator | 1.93 (T3 D3 I3 Q2) | 0.90 (Demo 3, Build 3) | 2.83 | Overall | Medium: Pricing Beacon, SpendLens, GridShift |
| 8. Refund escalation | FAIL, crowded | 1.93 (T3 D3 I3 Q2) | 1.05 (Demo 4, Build 3) | 2.98 | Overall | High: FlightRights Desk, One Notice |
| 9. Open-source dependency triage (community tool) | FAIL, crowded | 2.28 (T4 D3 I4 Q2) | 1.20 (Demo 4, Build 4) | 3.48 | Community | High: LicenseLedger, Shutdown Clerk, Agent Customs |
| 10. Agentic-web directory or validator (community tool) | FAIL, crowded: more than 12 entries in validators, directories and trust tools (Agent Atlas, Gatehouse, Pinned, TrustDesk, Rayo, Knot Verified, NandaSeal, AgentGuard and others) | 2.45 (T4 D3 I5 Q2) | 1.20 (Demo 4, Build 4) | 3.65 | Community | Very high |

Gates applied before scoring: no Constraint broken (C1 to C45 read); no Critical UNCONFIRMED reading unsafe (CLR-002 settled by office hour item 17: BYOK, judges pay their own tokens; the core value runs on the judge's own key, and no publisher pays for tokens); buildable in time left (about 29 days, internal submit 9 Jan 14:30 IST); demo in 2 minutes (judge path below); usefulness check 1 (a plain comparison site cannot do it); persona check 4 (a named key holder).
Tiebreak: top two are Farmgate 3.70 and Kirana 3.35, a gap of 9.5%, inside the 10% band. Tiebreak applies: Team input has no skill or interest factors, so the rule is the higher event-criteria score. Farmgate 2.80 against Kirana 2.45. Farmgate wins.
Crowding note: row 3 has the highest raw score among passing-looking rows but fails the crowded gate. Ranking uses passing candidates only.
Honest notes: Potential Impact is 4, not 5, because the price-information evidence is mixed. A UK aid working paper (Mitra et al.) finds no average price gain when traders do not compete, so the value depends on buyers competing; the design gives the seller several competing buyers and an LLM-read comparison. An earlier Mozambique study figure is NOT used in any pitch draft until its source is confirmed.

### Recommended direction (round 2 HISTORY, SCRAPPED by the user, 10 Dec)
**Farmgate Arbiter** (round 2). A farmer-producer organisation (FPO) coordinator in India sells an aggregated lot (for example 2 tonnes of grade B tomatoes) to the best of several buyers. The coordinator sets the reserve price (the lowest the FPO will accept) and pastes or selects each buyer's free-text terms: grade and moisture deductions, transport, payment days, rejection clauses. Small LLM agents (each with one task) turn those terms into comparable net offers, check the arithmetic and the reserve through coded tools, draft a counter-offer against the reserve, and explain the trade-off in plain words. The plain site cannot do this: a comparison page does not read "rejected if moisture above 14%" or price 45 payment days against the reserve. The LLM reads; code computes and enforces. The reserve never leaves the browser; buyers see only the lot. Sending a counter or accepting an offer is an irreversible action with a confirm. The judge runs the whole flow on their own key or a free OpenRouter sign-in. A recorded-run preview is shown beside the spec §4 setup error when no key is set. Runner-up: **Kirana Restock Arbiter** (same engine for a small shop buying from wholesalers): it loses the tiebreak on event score and lacks a named FPO-style persona with a public scale.

### Persona who brings the key (check 4)
- Primary: the FPO coordinator or manager, a paid staff member of a Farmer Producer Organisation in India who already negotiates sales for members. They have a laptop or phone, email, and can make a free OpenRouter sign-in or top up a small prepaid balance for their own FPO. Scale: the government reports 10,000 FPOs formed under the central scheme, while an SFAC RTI reply counts 3,711 under SFAC's share and a Rajya Sabha reply counts 8,875 registered as of 30 June 2024; the count is not uniformly documented, so the pitch says "thousands of FPOs" and cites the range (sources below).
- Secondary: an agri-startup field agent or extension worker who sits with the coordinator.
- Judges: bring their own key or sign in to OpenRouter (free-model default). Judges pay their own tokens, per office hour item 17.
- Cost to the coordinator per full run: a few cents on a small paid model (UNVERIFIED: check current OpenRouter pricing before any pitch claim).

### Call budget per run (check 5)
- Limits (providers.md, OpenRouter free models): 20 requests a minute and 50 a day until the account has bought 10 credits. One chat turn can take several requests.
- Full judge path, planned calls: front agent routing 2; terms_reader 3 (one per buyer); counter_drafter 1; trade_explainer 1. Total 7 model requests per run.
- Hard cap: 8 model requests per run, enforced by max_steps and a per-run budget in the runtime (reference max_steps is 12; we set 8). A run that hits the cap stops with a visible error and keeps its receipt.
- Result: at most 6 full runs a day on one free account (50 ÷ 8, with margin), and no more than 8 requests in any minute (well under 20). A judge who pays their own key has no daily cap.
- Buyer and price desks make zero model calls: their terms and rate cards are served as public data and read through bridge actions. The spec allows a peer network to run on the caller's router, so any future buyer agent would add to this budget; this build does not use one.

### Architecture matched to the reference (check 3)
Reference: notes\spec and the repo's examples/guesthouse_agentified: tidewhistle_guesthouse.network.json has ONE LLM agent (tidewhistle_assistant, instructions, max_steps 12, llm_config model alibaba/qwen3.8-flash), no coded tools in the tools array, two peer URLs, and site actions reached as website_* tools from agent-manifest.json actions.agentTools. Our build uses the same pattern, with more agents because each has one small task:
- Front LLM agent `farmgate_arbiter`: routes, calls website_* tools and peer URLs. (Reference shape.)
- LLM agents `terms_reader` (one call per buyer, output checked against a JSON schema), `counter_drafter` (one call), `trade_explainer` (one call). Each is a tool of the front agent or a named peer-free sub-agent in the same network file.
- Coded site actions (website_*): read_band, get_lot, compute_net (price, grade and moisture deductions, transport km × rate, commission, payment-delay cost at a stated rate), check_reserve (returns above or below only, never the reserve value), draft_counter (returns text, does not send), send_counter (irreversible), accept_offer (irreversible), write_receipt.
- Peers (URLs in tools, allowed_peers in manifest): price-reference desk and three buyer desks, each on its own origin with its own manifest, network file, links.json and bridge with callerOrigins. Each desk is one template plus a per-origin JSON file.
- Manifest: llm_router base_url and byok_router both set to https://openrouter.ai/api/v1; no publisher key anywhere; default inference not offered (spec §4 allows BYOK-only); peer_policy closed; allowed_peers lists the four desk origins.
- Missing key: the runtime stops the model call with a clear setup error (spec §4, "a missing key MUST stop the model call with a clear setup error"). The recorded-run preview is shown next to that error.

### Recorded-run preview (keyless, labelled)
When no key is set, the page shows the spec §4 setup error and a button "Watch a recorded run". It replays the full trace of one real run captured on the judge-path build (the consent cards, peer requests with no key and no reserve in them, each model request and its output, the receipt). It is labelled "recorded run, not live", and it is not the core flow. It proves the trace; it does not do the work.

### UI type
- Track: A (website and app). Medium: a strong UI system with data visualisation (the price band and the net-offer ranking) and restrained motion, per playbook section 5. UI technology: plain HTML, CSS and ES modules with no framework and no build step beyond the repo's own Node scripts. Chosen because the repo's reference runtime is vanilla JS, the host is static, and a 3D or scroll build would not add to the judges' criteria (playbook section 2: 3D only if it earns its place).
- Why: Potential Impact and Quality of Idea are judged on the usefulness of the flow (organiser item 2). A clear, fast, mobile-first app shows the flow in under 2 minutes. Time left is about 29 days, so a framework or 3D would cost the demo.
- Platform limits checked: the spec requires the runtime to run in a normal web page and execute the network in JavaScript (spec section 3). Vanilla JS meets this. The reference runtime's read and write actions run without a dialog; only irreversible actions show a confirm (references/site_actions.md, WebFetch 10 Dec). The spec asks for writes to be shown first (spec section 3.1), so every state-changing action is marked irreversible.
- Domain skills for this project: none from the step 5b list. The chart work uses the `dataviz` skill (not in the 5b list, so not assigned to other agents as a domain skill).
- Languages: JavaScript (binding: the browser runtime is JS, spec section 3, and the static host runs no server code). Extra: none. The repo's build and check scripts run on Node 22 or newer (agentify-website, quickstart); that is build tooling in the same language family, not a second language in the product.
- Platform features used in depth: agent-manifest.json (networks, front_man, llm_router, allowed_peers, peer_policy, actions block), the published network file (agents, tools, private-context rules), links.json, consent cards for each cross-origin contact, peer bridge actions with callerOrigins (the buyers' sealed-offer read and the bulletin read), actions registered with effect and confirmation (accept), sly_data private-context deny-by-default (reserve price), fail-closed demos (invalid network, composition cycle, over-budget request, denied origin), BYOK via OpenRouter Connect (optional explainer).
- Differentiator: the arbiter pattern for a farmer, where the browser decides and the buyers compete on sealed offers. Judges see the buyer origins, each consent card, a denied origin refused, a private reserve that never appears in any peer request (shown in the receipt), and the net ranking. The demo shows the second origin receiving only the lot.

### Core flow (judge's path, on the judge's own key or free OpenRouter sign-in, about 90 seconds, 7 model requests)
1. The judge opens the public site. The page shows the setup line: "Needs a key. Sign in with OpenRouter (free model) or paste your own." The four desk origins are listed, labelled synthetic.
2. The judge signs in with OpenRouter (consent to the key; no publisher key). The FPO profile loads: tomatoes, 2 tonnes, grade B, reserve set. The reserve is shown as "kept in this browser".
3. Run: the front agent asks the price-reference desk for the band (consent card names the origin and the exact request). The band is charted.
4. For each of three buyer desks (co-op, trader, processor): consent card, then the buyer's terms are read through its bridge. terms_reader turns each free-text terms page into the JSON schema; a schema failure stops that buyer with a visible error.
5. compute_net runs per buyer (coded arithmetic); check_reserve flags any offer under reserve. Ranking and a net sheet show every deduction.
6. counter_drafter drafts a counter at or above reserve for the best buyer, the coded check re-runs on the draft, and the draft is shown, not sent. Sending is an irreversible action with a confirm that names the destination and the amount.
7. trade_explainer gives the trade-off in plain words (English; a second language is next steps).
8. Fail-closed moments: an unlisted fourth origin is refused with a visible error; one buyer's invalid terms schema stops that buyer; a run over 8 model requests stops with a visible error.
9. The receipt: each consent, each origin, what was sent (lot and request), what was not sent (reserve, other offers, keys), each model request count, the outcome. Hash-chained, downloadable.
Keyless: the setup error and the recorded-run preview (labelled, not live).

Usefulness (office hour item 2): a plain site can show buyers' terms and a price table. It cannot read the clauses, net each buyer against the seller's reserve, and draft the counter, all with the reserve kept private. The LLMs do the reading and drafting; code does the numbers.

The four properties in Babak Hodjat's arbiter post, mapped to this flow: code decides the outcome (step 5); the private reserve is never disclosed to a buyer (step 9); a buyer is asked once per lot per run, so repeated probing is refused (step 4); settlement needs the user's approval (step 6). The post describes sealed bids, policy enforced in code, and approval before settlement (cognizant blog, cited). Map only what the build implements: all four are in scope.

### MVP
- In: the core flow above on four desks (1 price desk, 3 buyer desks), each on its own origin as a free-host project, zero LLM calls on the desks. Network (reference shape): one front LLM agent `farmgate_arbiter`, plus LLM agents `terms_reader`, `counter_drafter`, `trade_explainer`, each with one task and a JSON-checked output. Site actions as website_* tools (read_band, get_lot, compute_net, check_reserve, draft_counter, send_counter [irreversible], accept_offer [irreversible], write_receipt). agent-manifest.json with OpenRouter as BYOK router only; links.json; bridge actions with callerOrigins on each desk; actions.json generated from the same registry (working reading of OI-5); sly_data reserve rule; consent cards; hash-chained receipt (page and JSON download); four fail-closed demos; 8-request cap per run; recorded-run preview (labelled) beside the §4 setup error; tested deterministic module (farmgate-arbiter.js: net, reserve, schema check; MIT) as the community tool under Potential Impact; one-page README; screenshots; mobile at 390 px.
- Next steps (not built): real Agmarknet or data.gov.in feed (no API; key and licence unclear, UNVERIFIED); Hindi, Swahili and other translations; offline support (service worker); buyers' own networks beyond the demo; NANDA Index identity checks (manifest hash pinned, not the Pinned or Gatehouse tooling); cross-site calls from the co-op's own agent into the arbiter; multi-lot bundles; mobile app wrapper.

### Open issues handling
| CLR id | Risk | Status | How this direction stays safe if the strict reading is final |
|---|---|---|---|
| CLR-002 | Critical | Settled by office hour item 17 (organiser clarification, top precedence): BYOK, judges pay their own tokens; "free and unrestricted" read as no paywall or login. Forum post only if the user wants it | The core value runs on the judge's own key (OpenRouter sign-in or paste). No publisher key and no publisher-paid path: the manifest's router is BYOK-only. Missing key: the §4 setup error stops the model call; the recorded-run preview is labelled and is not the core flow. Call budget: 7 planned, 8 hard cap per run, against OpenRouter free limits of 20 a minute and 50 a day (providers.md); judges with their own key have no daily cap. |
| CLR-001 | Resolved by the Official Rules (lead, 10 Dec): FOUR Stage Two criteria at 25% each | Headings: Technological Implementation, Design, Potential Impact (community tools shared go here), Quality of the Idea. The office hour's five-criteria list is not used. Forum post only if the user wants it |
| CLR-003 | Medium | READY_TO_SEND (manual) | Run build_network.mjs --check and check_partner.mjs on all 5 sites before each freeze. The official validator is not published yet; re-run when it is. |
| CLR-004 | Medium | READY_TO_SEND (manual) | Freeze the submitted text and the live sites at 11 Jan 08:00 PT. After that, only outage fixes, logged. |
| OI-5 (actions.json) | Medium | OPEN | No actions.json schema exists in the repo, in SKILL.md, in references/site_actions.md, or in nsdeploy docs/actions.md (WebFetch 10 Dec). Actions are registered in code (actions.register); the manifest lists them under actions.agentTools. Working reading: generate actions.json at each site base from the same registry as site-actions.js (name, description, inputSchema, effect, callerOrigins), so the two cannot drift. Also keep the manifest's actions block. Labelled in the submission as the working format. |
| OI-6 (rules raw text) | Medium | OPEN (lead) | Lead to save the rules page to notes\rules-raw.txt. |
| OI-7 (C43 checks) | Medium | OPEN | Working reading: demonstrate all seven checks. The four demo failures in the core flow cover check 7. Checks 1 to 6 are in the core flow. |
| OI-8 (spec version) | Low | OPEN | Target 0.2 (fd872b9). Recheck if the spec changes before 11 Jan. |
| OI-9 (organiser email) | Low | OPEN | Not used. Forum only. |

Judge mapping for Ramesh Raskar's identity and trust area: the consent card shows each peer's origin and manifest hash. A full NANDA Index check is next steps.
Judge mapping for Toto Bille (Mozilla): the user controls each consent, can delete the stored key, and the code is open source (MIT or Apache-2.0).
Judge mapping for Madisen Taylor (AI Commons): the no-key path runs on any modern Android Chrome browser (the Gemini Nano route is desktop-only, so it is not used). The data snapshot is a few KB. Usefulness for low-resource farmers is the reason for the design.

### Time plan (IST; internal submit-by Sat 9 Jan 2027 14:30)
- 10 to 11 Dec: user approval (lead). Public repo skeleton (licence chosen, README, empty site folders). Ask lead to send the CLR forum post only if the user wants it.
- 12 to 16 Dec: walking skeleton: one price desk and one buyer desk on separate origins, manifest, network, links, actions.json, build --check and check_partner passing, consent card working. Kill check 1 on 16 Dec.
- 17 to 22 Dec: two more buyer desks; compute_net with unit tests; reserve in sly_data; repeat-probe limit; the four fail-closed demos; the receipt.
- 23 Dec: first judge-path test on a fresh browser profile on the public URLs (Codegeist lesson 2). Kill check 2.
- 24 Dec to 2 Jan: design pass (playbook section 4, full), mobile 390 px, scripted run and explainer, copy.
- 3 to 5 Jan: feature freeze 5 Jan 18:00 IST. Devpost text drafted against each criterion heading.
- 6 Jan: second judge-path test on the exact public build. User records the narration (6 to 7 Jan, user's own voice, under 2 minutes).
- 7 to 8 Jan: video edit, screenshots, Devpost text final.
- 9 Jan 14:30 IST: internal submit-by. Official deadline 11 Jan 21:30 IST. Live sites stay up to 25 Jan.

### Kill criterion and fallback
- Kill check 1 (16 Dec): the two-origin consent and sealed-offer round trip does not pass build_network --check and check_partner. Switch to the runner-up engine (Kirana Restock) on the same design, or drop to the scripted run only.
- Kill check 2 (23 Dec): the zero-key judge path is not complete on the public URLs. Cut the buyers to two desks and remove the optional explainer.
- Fallback scope cut (any time after 1 Jan): keep the core flow, the price band, the three offers, the net sheet, the reserve rule, the consent cards and the receipt. Move accept, the explainer, the four fail-closed demos (keep two: denied origin and invalid network) and the module tests to next steps.

### Sources
- Round 2 additions (10 Dec): https://raw.githubusercontent.com/cognizant-ai-labs/agentic-web/main/examples/guesthouse_agentified/tidewhistle_guesthouse.network.json and .../tidewhistle_guesthouse.hocon (WebFetch; reference shape: 1 LLM agent, max_steps 12, llm_config, peers as URLs). Local notes\spec\examples_guesthouse_agentified_agent-manifest.json (llm_router, allowed_peers, peer_policy, actions.agentTools). FPO scale: https://www.pib.gov.in/PressReleasePage.aspx?PRID=2037661 and https://sfacindia.com/fpos.aspx (10,000 scheme; SFAC RTI figure 3,711 and Rajya Sabha figure 8,875 reported in a secondary WebSearch summary, UNVERIFIED against the originals; lead to confirm). OpenRouter free limits: local docs_providers_providers.md.
- https://cognizant-agenticweb.devpost.com/updates/47965-office-hour-nov-24-9am-pt-q-a-summary and local copy notes\organiser-updates-2026-12-10.md: judging weights, usefulness, BYOK, small models, actions.json, validator, interop signals.
- https://github.com/cognizant-ai-labs/agentic-web (commit fd872b9; local copy notes\spec\spec-at-fd872b9.md): MUST rules, sections 2 to 6, consent, fail closed, BYOK, interop checks (C28 to C45).
- https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/agentic_websites.md (local copy notes\spec\docs_agentic_websites.md, fetched by gh 10 Dec): crowding check, 112 rows (grep 10 Dec).
- https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/providers/providers.md (local copy notes\spec\docs_providers_providers.md): OpenRouter sign-in, free model, limits 20 a minute and 50 a day.
- https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/providers/otari.md (local copy): hosted Otari and BYOK paths.
- https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/quickstart.md and README (local copies): build flow, Node 22, serve_site, build_network, check_partner.
- https://raw.githubusercontent.com/cognizant-ai-labs/agentic-web/main/skills/agentify-website/SKILL.md (WebFetch 10 Dec): no actions.json in the skill; steps for agentified sites.
- https://raw.githubusercontent.com/cognizant-ai-labs/agentic-web/main/skills/agentify-website/references/site_actions.md (WebFetch 10 Dec): action fields, effect values, read and write run without dialog.
- https://raw.githubusercontent.com/cognizant-ai-lab/nsdeploy/main/docs/actions.md (WebFetch 10 Dec): actions are registered in code; no actions.json; discovered-actions.json is a build lock; callerOrigins default deny.
- https://www.cognizant.com/us/en/ai-lab/blog/ai-agent-negotiation-open-agentic-web (WebFetch 10 Dec): arbiter must not let LLM agents decide outcomes, must not leak private limits, sealed bids, user-controlled settlement.
- https://data.gov.in/resource/current-daily-price-various-commodities-various-markets-mandi (WebSearch 10 Dec): daily mandi prices exist; no API ("Request API"); a key is generally required; licence unspecified on one listing. UNVERIFIED for reuse.
- https://assets.publishing.service.gov.uk/media/57a08a9ced915d622c000803/Mitra-Et-Al-2012-Working-Paper.pdf (WebSearch 10 Dec): price information does not raise average prices when traders do not compete.
- https://d.lib.msu.edu/etd/1583/FULL_TEXT/view (WebSearch 10 Dec): a Mozambique maize study reports a 12% price difference for informed sellers. UNVERIFIED: the search did not show which of the returned links holds the figure; lead to confirm.
- https://developer.chrome.com/docs/ai/prompt-api (WebSearch 10 Dec): built-in Gemini Nano is not supported on Android or iOS and needs about 22 GB; so it is not a no-key path for smallholders.
- https://en.prnasia.com/story/556061-0.shtml and https://www.webull.com/news/15909510258552832 (WebSearch 10 Dec): $13,000 prize fund, winners announced at Davos, January 2027. No category structure found (UNVERIFIED).
- Searches not run or not returned (for lead): Devpost prize categories page for this event (the search returned no category list); FAO or World Bank market-information-system evaluations (the search returned none); last30days run on the event and on the agri theme (not run: this strategist ran only local sources and the WebSearch tool); the Devpost rules page (blocked in earlier audit; lead paste used).

## Dev loop

## Event
- Name: Open Agentic Web Challenge, Cognizant AI Lab, run on Devpost: https://cognizant-agenticweb.devpost.com/
- Theme: "an open, safe and interoperable web of AI agents using today's web technologies" (welcome email, Devpost support, 8 Dec 2026, thread 1a254f5f8f9d1464).
- Tracks: NOT STATED IN RULES. Priority stated in the welcome email: "a working, publicly accessible open agentic website that agents can discover and work with". Second priority: open web technologies conforming to the spec (discovery, identity, orchestration, transactions).
- Sponsors named in the welcome email: Cognizant AI Lab, MIT Media Lab NANDA, Mozilla, AWS, UT Austin School of Computing, AI Commons, UN ITU-T S17.
- Rules: https://cognizant-agenticweb.devpost.com/rules. WebFetch gets HTTP 403. Lead read it first-hand in the built-in browser on 9 Dec; this audit uses lead's paste as first-hand (verbatim text not in the repo; see Open issues OI-6).
- Updates and office hour: https://cognizant-agenticweb.devpost.com/updates and https://cognizant-agenticweb.devpost.com/updates/47965-office-hour-nov-24-9am-pt-q-a-summary (lead first-hand, 10 Dec). Organiser clarification: ranks first in source precedence.
- Spec (conformance target): https://github.com/cognizant-ai-labs/agentic-web at commit fd872b9221aeb8ff762b75a5badbf84b23c133cc ("MVP Profile 0.2 | 6 November 2026"), the last spec commit before the Submission Period start (12 Nov 2026 04:00 UTC). Later commit a0ceda3 (19 Nov) is cosmetic per lead's diff: version 0.3, two links, two typos.
- Gmail: the only event mail found is Devpost's welcome email (support@devpost.com, 8 Dec 2026, thread 1a254f5f8f9d1464). It is not from the organiser's domain. No organiser-domain email was found in the 9-10 Dec search.
- Last checked: 10 Dec 2026 ~12:40 IST (local sources; web quota reset 11:30 IST 10 Dec).

## Organiser channels
| Channel | Status | Named at |
|---|---|---|
| Devpost discussion forum (questions) | VERIFIED: "Questions go to the Devpost discussion forum" | https://cognizant-agenticweb.devpost.com/updates (lead first-hand, 10 Dec) |
| Slack channel (paste-only; do not post) | VERIFIED as the organiser's Slack invite, paste-only | welcome email, thread 1a254f5f8f9d1464: https://join.slack.com/t/openagenticwe-llj6028/shared_invite/zt-4gfqlwz2t-FTCfpZ8zWlbPGCLxDZ9rIQ |
| Rules-page "For questions" email | NOT VERIFIED: address not captured in the paste | rules page (lead paste does not include it) |
| "Email the hackathon manager" link on the overview | NOT VERIFIED: address not recorded | overview page (lead to copy the address if it is shown) |
| Mozilla OSAI Discord (#otari-ai) | Vendor support, not an organiser rules channel | welcome email (https://discord.gg/AzMfpN3VNS) |

Rule: no organiser message goes by email until the address is verified. The forum post is manual (the user posts it).

## Constraints
Status key: CONFIRMED = organiser or official text. WORKING = strictest reasonable reading in force. UNCONFIRMED (CLR-nnn) = open, see Open issues. NOT STATED IN RULES = the sources are silent.

| # | Item | Rule (short quote) | Source | Status |
|---|---|---|---|---|
| C1 | Eligibility, age | "at least the age of majority where they reside as of the time of entry" | rules, lead paste 9 Dec | CONFIRMED. User is 18, India (user, 4 Dec, Codegeist record) |
| C2 | Excluded territories | Brazil, Quebec, Russia, Crimea, Cuba, Iran, North Korea, OFAC lists | rules, lead paste | CONFIRMED. India not excluded |
| C3 | Team size and entrant type | NOT STATED IN RULES in the paste. Solo chosen by the user | - | NOT STATED IN RULES |
| C4 | Newness | "new or significantly updated during the period" (period: 11 Nov 2026 20:00 PT to 11 Jan 2027 08:00 PT) | rules, lead paste | WORKING: all code and content written after 11 Nov 2026 20:00 PT. No earlier project reused |
| C5 | Public access and browser | publicly accessible; standard open web tech; "runs consistently in a current browser" | rules, lead paste | CONFIRMED (lead paste) |
| C6 | Spec conformance | conforms "to the spec as of the start of the Submission Period" | rules, lead paste | WORKING: conform to fd872b9 (MVP Profile 0.2). The 0.3 changes are not required |
| C7 | Submission components | public URL containing: (a) a publicly accessible conforming .json describing an agent network and capabilities; (b) a runtime file that runs the network in the browser; (c) an interface for users or agents to interact with the network; (d) optional interface to configure LLMs and keys; (e) the network interacts with the website, optionally with other agentic websites and/or is callable by them. Plus a text description | rules, lead paste (first-hand paraphrase) | CONFIRMED (lead paste). Mapped to spec files in C14 to C19 |
| C8 | Organiser: actions file | "if agents act on the site, an actions.json specifying what they can do" is required | office hour 24 Nov, item 10 | CONFIRMED organiser text. Path and format NOT STATED (CLR-003) |
| C9 | Organiser: validation | "an automated script filters out invalid submissions first" (Stage 1). Validator in repo at skills/agentify-website/scripts; "an official simpler validator is planned before the deadline" | office hour, items 1 and 11 | CONFIRMED that a script exists. Which one is official: UNCONFIRMED (CLR-003) |
| C10 | Organiser: runtime and UI | "Manifest + runtime.js + index.html is NOT enough" (needs agent network JSON and actions.json when agents act). The repo runtime/UI is "one example implementation", optional | office hour, items 10 and 12 | CONFIRMED |
| C11 | Video length | "< 2 min" | rules, lead paste | CONFIRMED. WORKING: aim for 1:50 or less |
| C12 | Video content | shows the project running in a browser; "must include the Entrant explaining the Project (not AI generated)" | rules, lead paste; overview | CONFIRMED. WORKING: the user narrates in their own voice (user agreed 10 Dec). No AI-generated voice. Overrides demo-agent's default no-voice pipeline for this event |
| C13 | Video host and music | public on YouTube; no third-party trademarks or copyrighted music without permission | rules, lead paste | CONFIRMED. WORKING: no third-party music or logos |
| C14 | Screenshots | "one or more screenshots" | rules, lead paste | CONFIRMED |
| C15 | Otari (optional) | If Otari is used: the Otari account email and a sentence on a problem faced with Otari. Otari credits "have RUN OUT" (first 100 registrants; hosted Otari only) | rules, lead paste; office hour item 22; welcome email | CONFIRMED. WORKING: do not depend on Otari; if used, give the email and the sentence |
| C16 | Open source and licence | overview: "Everything you build is open source". Rules allow open source "provided the Entrant complies with applicable open source licenses". Third-party SDKs and APIs must be authorised | overview; rules, lead paste | WORKING: public repo with an OSI licence (user approved 10 Dec). Third-party APIs only if authorised |
| C17 | Free and unrestricted testing | project "must be free and unrestricted for judges" until judging ends (18 Jan 2027). Judges may judge from text, images and video only | rules, lead paste | UNCONFIRMED (CLR-002, Critical). See C18 |
| C18 | Judges' LLM tokens | "Your app shouldn't supply tokens at all." Visitors bring their own key; "judges pay for their own tokens". A server-side LLM "is allowed but discouraged" | office hour, item 17 (headline item) | CONFIRMED organiser text. WORKING: no publisher-paid token path. The core flow must run with no key; AI features ask the visitor for a key (BYOK). Mechanics: CLR-002 |
| C19 | Live site | "The site must stay live until one week after judging ends: 25 Jan 2027"; possibly longer for winners | office hour, item 9 | CONFIRMED organiser text. WORKING: keep the public site and install-free URL live and working to 25 Jan 2027 at least |
| C20 | Post-deadline edits | "you can edit your submission right up to the deadline" (headline). Edits after 11 Jan 2027 08:00 PT: NOT STATED IN RULES for this event | office hour headline; rules | UNCONFIRMED (CLR-004). WORKING: freeze the submitted text at the deadline. Live site stays up and unchanged except for outages |
| C21 | Multiple entries and prizes | multiple entries welcome; "One prize per submission" | office hour, items 24-25; rules, lead paste | CONFIRMED |
| C22 | AI coding tools | "AI coding assistants allowed (Claude Code named)" | office hour, item 13 | CONFIRMED organiser text. WORKING: user directs, reviews and owns all code; keep a decision record. Ownership line: "All Submissions remain the intellectual property of the individuals or organizations that developed them" (earlier event text; NOT STATED IN RULES for this event) |
| C23 | Synthetic data | "Synthetic data or a mock-up is fine" | office hour, item 13b | CONFIRMED |
| C24 | Judging help text | judges read the submission text and project description first, then idea and usefulness more than code | office hour, items 2-3 | CONFIRMED organiser text (guidance, not a rule) |
| C25 | Address each criterion | "The submission must clearly address each criterion." Automated tools may rank or score | office hour, item 4 | CONFIRMED organiser text. WORKING: the text covers each criterion under its own heading |
| C26 | Model size | works with any LLM, "including small ones"; if it needs more (long context, 20-30B+), say so on the site and in the submission | office hour, items 19-20 | CONFIRMED guidance. WORKING: say which model and size the site needs |
| C27 | Language | English | NOT STATED IN RULES in the paste | NOT STATED IN RULES. WORKING: write everything in English |
| C28 | Spec: network file (MUST) | "The canonical representation MUST follow the Neuro SAN Agent Network HOCON File Reference"; "The published form MUST preserve the Neuro SAN data model and MUST NOT depend on local includes, environment substitutions, or publisher-only file paths" | spec fd872b9 §2 | CONFIRMED (verbatim from spec file) |
| C29 | Spec: minimum network (MUST) | "The minimum interoperable network definition MUST be declarative data." Minimum content (§2.1): "A stable network name, a short description, and the name of its front agent"; each agent "a unique name within the scope of a single agent network hocon description, a function description, instructions when it uses an LLM, and a list of agents or tools it may call" | spec §2.1-2.2 | CONFIRMED (verbatim). The name, description and front agent are stated without MUST, but they are the minimum content |
| C30 | Spec: private context (MUST) | "A network MUST explicitly name fields that may pass downstream or upstream." Private data is deny-by-default across sites | spec §2.1 | CONFIRMED (verbatim) |
| C31 | Spec: runtime (MUST) | "A conforming runtime MUST be usable from a normal web page and MUST execute the published graph in JavaScript." | spec §3 | CONFIRMED (verbatim) |
| C32 | Spec: fail closed (MUST) | "The runtime MUST fail closed and report unavailable capabilities clearly; it MUST NOT bypass browser security controls." | spec §2.1 | CONFIRMED (verbatim) |
| C33 | Spec: manifest file and location | Peer resolution: "the runtime treats the preceding path as the site base and retrieves `agent-manifest.json` from that base". Manifest required content: "One or more networks with name, front_man, and hocon" (§3.3 table) | spec §3.2 item 1, §3.3 | CONFIRMED (verbatim). Answer to the coordinator's question: a fixed name and location exist ONLY for agent-manifest.json at the site base. No well-known path is required (".well-known/nsdeploy/ ... not required") |
| C34 | Spec: network file name | "This filename is a convention, not an interoperability requirement; runtimes use the location declared in the site manifest." (for `<network>.network.json`) | spec §3.3 | CONFIRMED (verbatim). No file name is mandatory; the name is whatever the manifest's hocon field declares |
| C35 | Spec: HTTPS and CORS (MUST) | "Production deployments MUST use HTTPS; loopback HTTP is acceptable for local development." "Cross-origin artifacts MUST be published with appropriate CORS headers." | spec §3.2, §3.3 | CONFIRMED (verbatim). Applies if another origin fetches the artifacts; co-hosted artifacts need no CORS (§3.4) |
| C36 | Spec: validation before model call | "Reject malformed networks, duplicate or missing agent references, an invalid front agent, and unsupported executable definitions before any model call." | spec §3.1 (imperative, no MUST) | CONFIRMED (verbatim) |
| C37 | Spec: consent (MUST) | "An interactive runtime MUST provide a consent mechanism governing contact with third-party origins." Default: "obtain the user's approval before each contact" | spec §3.2 | CONFIRMED (verbatim). Organiser item 15 says the same for connecting to another network |
| C38 | Spec: site actions (MUST) | "The runtime MUST validate arguments and show the user the destination and arguments before a write or irreversible operation." Unknown outcomes: "the browser runtime MUST NOT independently repeat a write whose outcome is unknown" | spec §3.1 | CONFIRMED (verbatim) |
| C39 | Spec: untrusted peers (MUST) | "Peer-network definitions MUST be treated as untrusted input to the caller's inference model." "the runtime MUST NOT execute undeclared peer code." | spec §5 | CONFIRMED (verbatim) |
| C40 | Spec: BYOK (MUST, if BYOK is offered) | "the user MUST be able to select or enter the permitted router base URL, model, and credential"; "A conforming runtime MUST NOT place it in URLs, manifests, agent network specification, prompts, action arguments, traces, analytics, or peer-site requests."; "When the selected router requires a key, a missing key MUST stop the model call with a clear setup error."; "The user MUST be able to delete stored profiles." | spec §4 | CONFIRMED (verbatim). Applies because BYOK is the working path (C18) |
| C41 | Spec: default inference | "A runtime can conform without offering BYOK when the published default inference path runs the network." | spec §4 | CONFIRMED (verbatim). Conflicts in spirit with C18 (organiser: no tokens from the app). WORKING: BYOK only. See CLR-002 |
| C42 | Spec: public requests | "Public artifact requests MUST NOT include the caller's private credentials." "Peer sites ... MUST NOT receive the visitor's credential." | spec §3.4, §4 | CONFIRMED (verbatim) |
| C43 | Spec: interoperability checks (no MUST) | "An implementation is interoperable when it can demonstrate all of the following": publish a two-agent HOCON network and manifest over HTTPS; run in a browser; call an internal agent and one grounded capability (MCP or registered site action); load an exact named network from a second origin after approval; show the second site never receives the key; show private context absent; stop an invalid network, a cycle, an over-budget request and a denied origin with visible errors | spec §6 | CONFIRMED text. Whether judges check this is UNCONFIRMED (CLR-003). WORKING: demonstrate all seven in the video or on the site |
| C44 | Spec: MCP and site actions | MCP is "the baseline interface for tools and data"; site actions are "registered with the browser runtime" with name, purpose, input schema, effect, and handler | spec §3.1, §1.2 | CONFIRMED (verbatim) |
| C45 | Spec: BYOK credential storage (reference) | "the reference runtime stores profiles, including credentials, in origin-scoped localStorage" | spec §4 | CONFIRMED (verbatim). Reference only; the MUSTs in C40 govern |

Sources used for C28-C45: /notes/spec/spec-at-fd872b9.md (local copy of commit fd872b9, fetched via gh 10 Dec). Verbatim quotes checked against that file.

## Judging criteria
Judging for this event has two stages. Sources conflict on the Stage 2 list (CLR-001).

- Stage One: pass or fail on spec conformance, checked by an automated script first (office hour, items 1 and 11). Rules paste: "Stage One pass/fail conformance".
- Stage Two, rules paste (lead first-hand, 9 Dec): "equally weighted" criteria: Technological Implementation, Design, Potential Impact, Quality of the Idea. Weight: equal, 25% each (four criteria). Tie-break in that order (lead paste).
- Stage Two, office hour 24 Nov (organiser, item 1): five criteria: technological implementation, design, potential impact, community contribution ("tools/services built and shared"), quality of idea. Weight: 20% each if five criteria are equal.
- CONFLICT (CLR-001, Medium): four or five criteria, and which weight applies. WORKING: plan for five equal criteria (20% each), with community contribution covered by the Potential Impact or a separate heading. Covering all five costs little.
- Usefulness: "USEFULNESS" is what matters most (office hour, item 2). Judges read the submission text and project description first, then idea and usefulness more than code (item 3).
- Automated analysis may rank or score submissions; the text must address each criterion clearly (item 4).
- Judging window: 11-18 Jan 2027 (rules, lead paste). Judging runs "after the deadline, over about a week" (item 5). Winners announced at the Davos Annual Meeting, January 2027 (welcome email).

## Deadlines
- Submission Period: 11 Nov 2026 20:00 PT (= 12 Nov 2026 09:30 IST) to 11 Jan 2027 08:00 PT (= 11 Jan 2027 16:00 UTC = 11 Jan 2027 21:30 IST). Sources: rules, lead paste; welcome email ("Submit on DevPost by Jan 11, 2027").
- Official submit-by: Mon 11 Jan 2027 21:30 IST (08:00 PT).
- Judging: 11-18 Jan 2027 (rules). Judging ends 18 Jan 2027 5 pm PT (= 19 Jan 2027 06:30 IST) (office hour, item 9).
- Testing must stay free and unrestricted until 18 Jan 2027 (rules).
- Live site until 25 Jan 2027 (office hour, item 9), longer if the project wins (Davos).
- Internal submit-by: Sat 9 Jan 2027 14:30 IST. Lead-agent's proposal matches.
- Buffer working:
  - Event duration = Submission Period = 11 Nov 20:00 PT to 11 Jan 08:00 PT = 1,452 h.
  - Base: 10% = 145.2 h, clamped to the 48 h maximum = 48 h.
  - +2 h video must be uploaded (public YouTube).
  - +2 h app must be deployed publicly (live site and public repo).
  - +1 h several files (text, JSON, runtime, screenshots, video link).
  - +2 h judge-path test on a fresh browser profile and the exact public build (rules: runs in a current browser; Codegeist lesson 2).
  - Total 55 h.
  - Cap: 25% of time left at audit (about 750 h) = about 190 h. Not binding.
  - Result: 21:30 IST 11 Jan minus 55 h = 14:30 IST Sat 9 Jan 2027. Override: none recorded.

## Open issues
Critical first. Each row: CLR, risk, status, working reading, affects. "Status" is the clarifications-log status.

| ID | Risk | Status | Working reading | Affects |
|---|---|---|---|---|
| CLR-002 | Critical | READY_TO_SEND (manual: Devpost forum, user posts) | Core flow must run with no key; AI features ask the visitor for a BYOK key; no publisher-paid token path. Judges pay their own tokens (C17, C18, C41) | strategist-agent (core flow), backend-agent, frontend-agent, demo-agent, pitch-submission-agent, qa-agent (judge path) |
| CLR-001 | Medium | READY_TO_SEND (manual) | Five Stage 2 criteria, 20% each, community contribution covered; tie-break as listed (Judging criteria) | strategist-agent, pitch-submission-agent, demo-agent |
| CLR-003 | Medium | READY_TO_SEND (manual) | Official Stage 1 check: the repo script (candidate: skills/agentify-website/scripts/check_partner.mjs, purpose not confirmed) plus the spec §6 checks. Required actions.json: path and schema not in repo (C8). Re-run when the official validator appears | integration-agent, backend-agent, env-setup-agent, qa-agent |
| CLR-004 | Medium | READY_TO_SEND (manual) | Submitted text frozen at 11 Jan 2027 08:00 PT. Live site and repo unchanged until 25 Jan except outage fixes (C20) | lead-agent, qa-agent, bugfix-agent |
| OI-5 | Medium | OPEN (no clarification needed) | The repo tree has no actions.json file. Site actions are JS registrations (templates/site-actions.js, references/site_actions.md). Strict reading: the submission needs an actions.json at the site base once agents act on the site. Its schema is unknown until CLR-003 is answered or the repo's skills/agentify-website/SKILL.md is read | backend-agent, integration-agent |
| OI-6 | Medium | OPEN (lead action) | The rules text exists only in lead's first-hand paste. Ask lead to save the full rules page to C:\Users\nanda\dev\open-agentic-web\notes\rules-raw.txt, as on Codegeist. This makes C5, C7, C11, C13, C16, C17 verbatim | rules-scope-agent, lead-agent, pitch-submission-agent |
| OI-7 | Medium | OPEN | Interoperability checks (C43) may or may not be judged. Working reading: demonstrate all seven checks | demo-agent, qa-agent, strategist-agent |
| OI-8 | Low | OPEN | Spec version 0.2 is the target. Repo main is 0.3 with cosmetic changes only (per lead's diff). Recheck the diff if the spec changes again before 11 Jan | integration-agent |
| OI-9 | Low | OPEN | Organiser email address not verified. Only the forum and paste-only Slack are verified channels | rules-scope-agent |

Gap check: C3, C27 and the Tracks item are NOT STATED IN RULES in the paste. Mark them as such in the report. The Otari voucher code is not recorded here (sponsor code).

## Data model

## API contract

## External services

## Submission

## Decisions
Format: date, tag (USER, LEAD or AGENT), decision, source.
- 9 Dec, USER: Codegeist 2026 closed (recorded as a user decision by lead-agent). Source: status.md, Previous event line.
- 10 Dec, USER: Team is solo. Source: requirements Team input item 5.
- 10 Dec, USER: No stack preference: "anything that can maximise my chance of winning". Nothing to avoid. Source: Team input item 2.
- 10 Dec, USER: No seed idea; the strategist suggests the idea. Source: Team input item 1.
- 10 Dec, USER: The user records the video narration in their own voice. Source: Team input item 7; Constraints C12.
- 10 Dec, USER: Twilio Voice AI Hackathon scrapped; this event is the only one. Source: Team input item 8.
- 10 Dec, USER: Public Vercel site and public GitHub repo with an open-source licence, when the build is ready. Source: Team input item 9; status.md USER DECISIONS ("9. Yes").
- 10 Dec, USER: Available whenever the session is active. Source: Team input item 6.
- 10 Dec, USER: Goal: maximise the chance of winning and build something strong, unique and useful. Source: Team input item 10.
- 10 Dec, AGENT (strategist-agent): Mode is blank slate (no seed idea, no assigned problem statement). Source: Strategy, Mode line.
- 10 Dec, LEAD: Strategist round 1 (keyless deterministic core, Farmgate Arbiter, 3.85) rejected. Plain code with no agents fails the usefulness test (office hour item 2) and conflicts with spec §4 (a missing key must stop the model call with a setup error). Source: Strategy, round 2 feedback log.
- 10 Dec, LEAD: CLR-002 settled by office hour item 17: BYOK; judges pay their own tokens; "free and unrestricted" means no paywall or login. Source: office hour item 17; Open issues CLR-002.
- 10 Dec, LEAD: CLR-001 settled by the Official Rules: four Stage Two criteria at 25% each; community tools go under Potential Impact. Source: rules (lead paste, 9 Dec); Judging criteria.
- 10 Dec, LEAD: Strategist round 2 Farmgate Arbiter auto-approved under full autonomy (score 3.70; runner-up Kirana Restock Arbiter 3.35). The user may override. Source: Approved direction; Strategy, round 2.
- 10 Dec, LEAD: Approved direction fixes the Track A web app, plain HTML/CSS/ES modules with no framework, JavaScript only, BYOK only, 7 planned and 8 capped model requests per run. Kill checks 16 Dec and 23 Dec; fallback cut after 1 Jan. Source: Approved direction; Strategy, Call budget and Kill criterion.
- 10 Dec, LEAD: Internal submit-by Sat 9 Jan 2027 14:30 IST; official Mon 11 Jan 2027 21:30 IST. Source: Deadlines (rules-scope-agent); status.md.
- 10 Dec, LEAD: Codegeist shared files archived by lead, because rules-scope-agent has no shell. Source: status.md, 10 Dec 12:22 IST.
- 10 Dec, LEAD: Spec and repo fetched with gh, because subagent WebFetch hit the weekly limit (resets 11:30 IST 10 Dec). Source: status.md, 10 Dec.

## Links
- Event: https://cognizant-agenticweb.devpost.com/
- Rules: https://cognizant-agenticweb.devpost.com/rules (WebFetch returns HTTP 403; lead read it in the browser on 9 Dec; verbatim copy not yet saved, OI-6)
- Updates and office hour: https://cognizant-agenticweb.devpost.com/updates and https://cognizant-agenticweb.devpost.com/updates/47965-office-hour-nov-24-9am-pt-q-a-summary
- Spec repo: https://github.com/cognizant-ai-labs/agentic-web at commit fd872b9221aeb8ff762b75a5badbf84b23c133cc (MVP Profile 0.2); local copies in C:\Users\nanda\dev\open-agentic-web\notes\spec\
- Showcase list: https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/agentic_websites.md (local copy notes\spec\docs_agentic_websites.md)
- Local notes folder: C:\Users\nanda\dev\open-agentic-web\notes
- Not created yet: site (Vercel), public repo (GitHub), video, deck, status page (optional), backup repo, Devpost submission page.

## Pitch notes
Only measured or sourced facts. Nothing from the build yet, so there are no measured numbers (load time, speed, Core Web Vitals) to record.
- Observed (strategist-agent grep, 10 Dec): the showcase list in docs/agentic_websites.md has 112 rows. A grep for farm, crop, mandi, agri, harvest and produce found no hit. Source: Candidates table, Farmgate row. Use: the crowding claim.
- Sourced limit, not our measurement: OpenRouter free models allow 20 requests a minute and 50 a day until the account has bought 10 credits. Source: providers.md (local copy notes\spec\docs_providers_providers.md). Use: the call budget and the judges' own-key story.
- Cited, not read by us: Mitra et al. (UK aid working paper, 2012) finds no average price gain from price information when traders do not compete. Source: WebSearch result, 10 Dec (https://assets.publishing.service.gov.uk/media/57a08a9ced915d622c000803/Mitra-Et-Al-2012-Working-Paper.pdf); the PDF itself was not read. Use: state it as a limit of the idea, with the citation.
- HELD BACK, UNVERIFIED, do not use in any pitch until confirmed: the Mozambique 12% figure (source link unconfirmed); the FPO counts (10,000 scheme figure; 3,711 SFAC RTI figure; 8,875 Rajya Sabha figure) until checked against the PIB or SFAC originals; the $13,000 prize fund (WebSearch only, not checked against the rules).

## Time log
Times are IST. "Left to submit-by" uses the internal submit-by (9 Jan 14:30) and the official deadline (11 Jan 21:30).
| Phase | Start (IST) | End (IST) | Note |
|---|---|---|---|
| 0. Kickoff | 9 Dec 2026 ~23:00 | 10 Dec 2026 12:45 | About 13 h 45 min spent. At the end, about 721.75 h left to internal submit-by and about 776.75 h to the official deadline. |
| 1. Strategy | 10 Dec 2026 12:50 | 10 Dec 2026 ~13:20 | About 30 min spent, two strategist rounds. At the end, about 721 h left to internal submit-by and about 776 h to the official deadline. |
| 2. Setup | 10 Dec 2026 ~13:25 | (in progress) | env-setup-agent started. |
