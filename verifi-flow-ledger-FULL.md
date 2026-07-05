# Verifi Flow Ledger — Following the Unit, Birth to Close
**Updated 7/05. All four phases mapped (7/03). Batch 5 stragglers (Q23–Q26) answered 7/03 — see Answer Log — and three of the four are now also built: Q23 (RM reject/kill) and Q24 (loud Hub alert) were already in the prototype; Q26 (Command Center toggle) was built for real in v21 (7/05). Q25 (order-case final close) is still genuinely open — see Open question queue below. Promoted to verifi-flow-spec-v1.md on 7/03; this ledger continues as the evidence trail + build log for everything since.**

**Legend:** ✅ confirmed · 🟡 assumed · ❌ gap · ⚡ contradiction w/ prototype · 📌 parked for stakeholder · ✏️ corrected

**Structural insight (Batch 4):** the **Order case is the long-running spine** — the install (Operational) case closes at billing, but the Order case keeps going: returns, IO closure, SC documentation, until final close (→ Q25). Also: **Operational cases must be creatable WITHOUT a parent order** (brownfield — equipment already on site at transition; new install & upgrade can start mid-life).

**Roles:** CSM · FSM · Install Manager (**optional for mid-life; pull in for large counts; some regions use external teams**) · FST · 3rd Party Crew · Customer crew · Finance (dyn) · Supply Chain (dyn) · RM · 3rd-party returns logistics · **Command Center (transitional team: receives sends, pushes to SAP, closes the install case — keep "for a while" for double-duty documentation until the system is trusted; now toggleable for real, v21, 7/05)**

---

## Phase 0 — Pre-order ✅ CLOSED
Customer request → CSM/FSM create (dynamic form = the case; CMMS autofill) → dual line-by-line approval; field-level re-approval on change; full history → IM confirms labor/crew (weekly timeout escalation; SC fallback notifies all) → no-contract gate = Finance + RM → IO at SC, blocks order-case close ⚡.

## Phase 1 — Birth ✅ CLOSED
SC sets estimated date (requested set at creation ⚡) → Mark Shipped: units born in SF; partial + multi-destination shipments, tracked & arrival-confirmed per destination → SC creates units in Hub (task) → Hub owns sync → system auto-creates ONE install case, COLI per unit → labor processed (Verifi/3rd-party).
**Q22 ✅:** tracker flags = shipping logistics: **Fleet = TLC (main company carrier)**; **Short / Drop = alternate shipping types** when multiple methods are needed to get a shipment out.

## Phase 2 — Arrival, install & install-case closure ✅ CLOSED
2.1 FSM+CSM co-track shipping; short → Product Request (= rush parts); damaged/DOA 📌.
2.2–2.4 Crew closes COLIs → FSM validates (3rd party & customer only; Verifi exempt) → FSM check-and-fix (WOLI / coordinate / on-the-spot). Post-ship crew change = notify + propagate everywhere ✏️.
2.5 ✏️ refined: FSM **sends to Command Center** (real team) → CSM billing review (**"yes bill"**) → billing bills → **at actual billing, the field AND all COLIs lock — history never changes** → Command Center pushes to **SAP** → **closes the INSTALL case only.** Order case continues (returns, IO closure) → Q25.
*(Billing review's target home = future billing object.)*

## Phase 3 — Mid-life ✅ CLOSED this batch — *prototype direction validated by Franco ("mapped out well")*
- Created by CSM/FSM, **lighter approvals** (no heavy dual machinery). **De-install–return-to-Verifi keeps the Finance-approval-before-work gate** (matches prototype ✅).
- **Unit-centric self-validation:** the case is created *against the unit*; the unit knows its truck; de-install removes the truck from the unit (**stamped truck is critical**) and the system validates itself; the unit then clearly presents as available-for-re-install, and customer or field team calls out which truck it goes on.
- IM optional (large counts / external-team regions) — design task: optional IM routing.
- **Q20 ✅:** truck-ready is an informal "it's ready" signal; system should give a **gentle, non-annoying reminder** that a unit is waiting (13-day counter = waiting time, no hard threshold) and must **guarantee only ONE open re-install ticket per unit.**

## Phase 4 — Returns & unit death ✅ CLOSED
Scope: new installs (excess; over-ship policy) + return-to-Verifi only. FSM does the return → SC takes over post-ship → 3rd-party logistics collects → SC confirms arrival + **which unit** → Hub removal = unit death.
**Q21 ✅:** terminal state already flows through the data pipeline; **the one missing piece: Salesforce doesn't currently ask WHICH unit is returning** → concrete field gap (unit picker on the return), and it's exactly the datum SC needs for Hub removal.

---

## 📌 Stakeholder parking lots
**Field teams:** damaged/DOA reality · full WOLI workflow *(updated 7/05: v21 added a minimal "blocks billing/lock" rule — the real field-team WOLI process itself is still theirs to define)*.
**Supply Chain (James K):** weekly IM-escalation cadence OK? · preferred channel for "return arrived + unit" signal.
**Finance (Jim):** billing object shape · billing dispute path · **order-case final-close ownership** *(Q25 — Batch 5 said this was "added to both parking lots" but it never actually landed here; added 7/05)*.
**Leadership/process:** how long Command Center double-duty lasts; decommission criteria · **order-case final-close ownership** *(Q25, same gap — added 7/05)*.

---

## Open question queue
*(Restructured 7/05 — Batch 5's Q23/Q24/Q26 were answered same-day in the Answer Log below but this queue was never updated to reflect that; fixing the inconsistency here rather than leaving it silently stale.)*

**Resolved & built:**
- ~~**Q23:** RM rejection~~ → back to CSM/FSM for edit + field-level re-approval, plus a kill/cancel action (Batch 5, 7/03). Built: "RM reject" and "Kill order" actions on the order case.
- ~~**Q24:** Hub failure modes~~ → flag Supply Chain, loud & fast, resolved before units arrive (Batch 5, 7/03). Built: loud err-styled Hub-task note. Reconfirmed sufficient 7/05 — no count-mismatch simulation requested.
- ~~**Q26:** Command Center~~ → first-class step, toggleable off once trusted (Batch 5, 7/03). **Actually built** 7/05 (v21): real `ccEnabled` toggle on the SC dashboard, default on; applies to Order-install, Movement, and Mid-life; Supply Chain's own order-closing steps never routed through it.

**Still open:**
- **Q25:** The order case's final close — after returns processed + IO closure, who closes it (SC? Finance?), and is anything else on its checklist? Untouched since Batch 5.
- **Q27 (new, 7/05):** Franco reported "+ New Case → New Unit Order" not working, after the v21.1 Re-Install fix. Traced the whole path (picker → `pickType` → `showOrderForm` → `submitOrder`) — none of it was touched in v21 or v21.1, no logic issue found in the code. Not fixed, because it can't be reproduced from the code alone — needs Franco's exact repro steps (nothing happens? an error? wrong screen?) before anything gets changed.

*(Billing dispute lives in Finance parking lot; deferred to billing-object design.)*

---

## Answer log
**7/02 — B1:** trigger; co-create+approve; IM discovered; requested vs estimated dates; SF birth → Hub sync; partial shipments; IO blocks close ⚡; labor processing scope.
**7/02 — B1b:** form = case (dynamic, CMMS autofill); field-level re-approval + history; IM mechanics; contract gate ⚡; dynamic roles; budget-exceeded OOS.
**7/02 — B2:** weekly IM escalation; Spark = system type, one case/COLI-per-unit; multi-destination; Product Request; universal excess RO; FSM check-and-fix; validation matrix.
**7/02 — B3:** returns scope ✏️; post-ship crew change notify-only ✏️ (retraction); closure chain v1; PR = rush parts; WOLI 📌; returns chain → Hub removal; Returns names = FSMs; per-destination = yes; parking lots created.
**7/03 — B4:**
- Closure ✏️: chain closes the **install case only**; order case continues through returns/IO closure. Lock timing refined: **at actual billing on CSM yes-bill — field + all COLIs lock permanently.**
- Q18: Command Center = real team; → SAP; closes install case; transitional ("till we trust the system").
- Q19: mid-life = CSM/FSM, lighter approvals; brownfield origin required (new install/upgrade startable mid-life, no parent order); return-to-Verifi keeps Finance gate; unit-centric self-validation via stamped truck; IM optional (large counts / external teams).
- Q20: informal ready signal; gentle reminder; **one open re-install per unit — hard rule.**
- Q21: terminal state via data flow exists; **SF missing "which unit is returning" field.**
- Q22: Fleet = TLC carrier; Short/Drop = alternate shipping types.

**7/03 — B5 (FINAL reverse-engineering batch):**
- Q23: RM rejection → back to CSM/FSM for edit + re-approval, **plus a kill/cancel action** — orders must be terminable or they live forever.
- Q24: Hub failures (task undone, sync missing, count mismatch) flag **Supply Chain — very loud, very fast; must be resolved BEFORE units arrive on site** (that's the SLA anchor).
- Q25: Order-case final closer unknown (Finance? SC?) → added to both parking lots.
- Q26: Command Center = first-class step, **toggleable off once the system is trusted.**

## STATUS: REVERSE-ENGINEERING COMPLETE 7/03
All phases mapped. Remaining unknowns live in stakeholder parking lots (field teams: DOA, WOLI · SC: escalation cadence, return-arrival signal, order-case close · Finance: billing object, dispute path, order-case close). This ledger is now the **evidence trail**; the working document going forward is **verifi-flow-spec-v1.md**.

---
**7/02 — Doc drop (CMMS build spec + feature requests) & live-case screenshots:**
- **The COLI content, recovered:** mandatory post-install checklist — air/water/hydraulic leak-free (OEM+Verifi), >5 satellites, cellular+backend connected, hydraulic charge/discharge correct, drum speeds registering, fluids adding accurately (WNM), connections tightened, cables/hoses abrasion-protected, truck cleaned, documentation complete; Verifi-only commissioning (tilt, settings, config, firmware, software). Plus **System Service Ready — explicitly "tied to billing and service lifecycle"** — and **Equipment Ship Back**, both required for closure.
- **Per-truck mandatory fields:** Truck # (auto), TCG/Unit #, Mixer Make (McNeilus/Beck/Terex/Revolution/Oshkosh/ConTech/Continental), WDS #, Propulsion (Pump/Pressure), System Type (V3, V3 w/Admix, V5 Basic VAS, Spark, V5 temperate/cold/Admix — each with **"Module only (Upgrade)" sub-option**), Install Reason (Fleet expansion / New Account / **Upgrade**), VIN optional. Case cannot close without them — validation-rule enforced.
- **Bulk installs (25–400+):** parent case per deployment, one child **"install WOLI"** per truck; parent closes only when all children complete. Excel truck-list upload auto-creates WOLIs assigned to territory FSM. Contractor access = future placeholder. ← independently confirms our one-case-per-order / COLI-per-unit model and names the child object.
- **Role reveal:** the Install Manager's real title is **Installation Specialist** (Martin Campbell / John Bruschi). New roles seen: CSR, CEM, Ops Manager, Sales Coordinator, Anca Dinulescu (billing/CC).
- **NEW PHASE (−1): Customer Onboarding** case category w/ auto-checklist: payer number, install order form to CC, install dates w/ contractor, cell-signal tests, Hub/portal setup (SAP → SF account flow), training, go-live prep — **"Notify CC + Anca of Go-Live/Billing Start Date"** ties billing start to go-live. 📌 Big future territory — parked, not blocking install flow.
- **Truck master-data problem (their words):** "by the time an asset comes into Salesforce, installation is already done" — business wants trucks creatable directly in SF. Explains the stamped-truck emphasis.
- **Live case fields (screenshots):** CSM Billable Status + CSM Billing Comments (→ Franco's no-bill-with-reason requirement), Billing Status, Assigned FST, Install Reason incl. Re-Install, Equipment Ship Back checkbox, Location, Related Case, Mixer Make, Propulsion, TCG/Unit #, WDS #.

**7/02 — Franco (v11 review):** create-new button bug · restore COLI content · add No-bill + reason · restart button · mid-life & upgrade case creation · Supply Chain dashboard. → v12.

---
## 7/03 — AUDIT vs earlier prototype versions (v4/v6 request)
**v4/v6 threads are not in my searchable history** — likely inside a Claude Project (project chats are walled off from here) or another workspace. Franco to either share the v4/v6 files or name the project. However, two recovered threads enabled a real audit:

**A. v9 screen inventory (from the launch-deck thread, which screenshotted every v9 screen):** cases list · ordering case · operational case · units list · unit record (journey stepper) · Pending Actions tab · Supply Chain tab · Finance tab · FSM worklist tab · Mgmt dashboard · COLI modal + post-install checklist.
**v12 vs that inventory — restored in v12.1:**
- ✏️ Return Order six-stage stepper (Requested → BOL → Picked Up → Shipped → Received → Processed) — v12 had compressed it to 3 clicks. Restored with stage ownership: FSM through Picked Up/Shipped, SC from there; Processed = Hub removal.
- ✏️ Unit journey indicator (Born → Installed → Billed → Retired) on each unit row — nod to v9's unit-record journey stepper.
**Still absent from v12 (deliberate or pending Franco's call):**
1. Dedicated FSM worklist tab · 2. Pending Actions tab (partially superseded by the NEXT thread bar) · 3. Dedicated Finance tab (actions now scattered across order/returns) · 4. Mgmt dashboard (only SC dashboard exists) · 5. Seeded multi-case list views (v12 starts empty by design per "Create New"; v9's browsable world of ORD-00021 / CASE-00041 / CASE-00055 / CASE-00060 is gone).

**B. Production go-live backlog intel (from the 5/22 backlog-analysis thread — real CMMS bugs, direct risks to this design):**
- "Return orders not creating when closing WOLI" — the exact auto-RO mechanism our flow depends on already exists in prod and breaks. ⚠️ risk register.
- Removed Epics: **SAP billing integration** (descoped — consistent with the Command Center doing the SAP push manually, and a reason the toggle-off may be far away), **real-time shipping notifications** (descoped — affects our per-destination tracking ambitions), **combined Hub/Salesforce reporting**, SSO.
- Contract module shipped unstable (save failures, layout bugs) — our contract gate depends on that object. ⚠️
- WOLI / parts-consumption bugs in FSM/FST workflows — our WOLI-fix path and Product Request ride on these. ⚠️

---
## 7/03 — PROJECT THREAD RECOVERED: "Salesforce truck transfer case architecture" (the v4–v7 build thread)
Now that this chat is in the project, the original build thread is searchable. **Context that v12 had dropped or never inherited — all restored to the record:**
1. **>40 trucks → Finance approval** threshold, alongside >20 → RM. (v12 only had the RM gate. ✏️ restored in v13.)
2. **Unit Movement record type** — purely move/remove/reinstall (Franco confirmed; New Install stays under Verifi Install). Movement Intent picklist: Transfer (Another Truck) · Transfer to Another Account · De-Install keep · De-Install–Return to Verifi · Re-Install.
3. **WOLI-pair mechanics:** Transfer auto-generates Deinstall WOLI (Ready to Dispatch) + Reinstall WOLI (On Hold — No Truck Yet). **Per-WOLI billing on each one's own clock — nothing waits on a slow truck.** Case status rolls up to Closed when all WOLIs close.
4. **Stamping rationale (the full version):** WOLI stamped with Unit ID + TCG + Truck at creation so when the unit disappears (Hub removal on return, or cross-account move) the record and the bill survive. Same protection covers over-ordered new units that get returned.
5. **Cross-account transfer:** Deinstall WOLI on Account A + Reinstall WOLI on Account B; payer/contract change happens in the Hub, not SF; **SF won't know the timing** of the unit vanishing on A and appearing on B — only that it will happen.
6. **Case cap 20 units; individual WOLIs cancellable** (status Cancelled, kept for audit); **a billed/locked WOLI can never be cancelled.** Duplicate guard: a unit already on an open movement case can't be added to another.
7. **De-install–return Finance handoff detail:** whole case sits Pending Finance, no WOLI dispatches until approved; dual notification (in-case role-locked Approve/Reject + auto-email while Finance is external); **surface First Commissioned date for the depreciation call; approval triggers the Return Order.**
8. **Truck-ready trigger: FSM, CSM, or the CUSTOMER via portal.** Ready → WOLI Activated → auto-assigned to FST. Pending reinstalls carry **30-day aging**.
9. **Checklist docs auto-attach by intent + version as SharePoint links** (newest doc, never static copies): V5 De-install / Re-install / Commissioning / Install / Testing / Return Order checklists.
10. Checklist completion = proof-of-work gate → Work Complete → **auto-handoffs fire: Send to CC, Send to SAP/Jim, CSM billing review.**
11. New Unit Ordering feed: units flow into SF with **no truck yet → FYI list of incoming installs for field teams; "confirm trucks as they arrive" is a step inside the install flow**, not a separate worklist.
12. From the billing-POC thread: **never-commissioned unit = NOT billable; commissioned-but-unlinked = STILL billable**; de-install-return triggers depreciation; module upgrade and same-day transfer are modeled billing cases.

**7/03 — Franco (v12.1 review):** mid-life creation must start at the same New Case entry (not Units tab) · billing review stuck — make approval happen from the thread · SC IO-closure step dropped ✏️ · need an open-cases list for the team · movement (de-install/re-install/transfer) missing. → v13.

**7/03 — Franco (v13 review) → v14:** fields are intentional, stop flattening (full order-form + live-case fields restored; account/location → auto-pull FSM/FST; parts sheet = the 1:1 replacement) · returns bug: must support parts AND unit together (fixed, checkboxes) · **no-bill rewrite**: legitimate outcome, does not bounce to FSM; RM approves; >5 units → Finance also; then continues non-billable and locks ⚡ *supersedes the v1.1 "back to FSM" rule* · movement bug: no selectable units pre-ship → seeded installed account units (U-2511-A01/A02) exist from the start.

---
## 7/03 — Diagnosis-first fix (Franco: "still gets stuck" + de-install unusable)
**Ran diagnostics before writing code, per Franco's instruction. Three root causes found, not one:**
1. **UI bug, not a flow bug:** the top NEXT bar's "Switch to [role]" helper was coded to hide itself whenever a step was marked `free` (tab-navigation steps like "Open Returns"). But the button *inside* that tab still required a specific role (FSM) — so the one rescue affordance was suppressed at the exact moment it was needed. Root cause of both return screenshots.
2. **Structural gap:** the switch-role helper only ever existed in the single global NEXT bar, which only tracks the main Order spine. Unit Movement and Verifi Install cards had zero in-card guidance — every button was a silent role-gate. This, not a logic bug, is why the de-install case felt unusable — the Finance→dispatch→checklist→stamp→SC-receipt chain was intact underneath.
3. **Found while diagnosing (not yet reported):** the movement duplicate-guard (one open case per unit) failed silently — closed the form with only a log line, no visible error. Would present identically to "the button didn't work."
**Fix (v15, systemic not cosmetic):** every `<Btn>` in the app now carries its own inline "→ Role" switch pill whenever it's role-blocked — 52 call sites updated in one pass. This replaces reliance on the single top bar entirely. Duplicate guard now shows a visible inline error naming the conflicting case.

---
## 7/03 — MAJOR CORRECTION: Unit Movement rebuilt against the real "Salesforce truck transfer case architecture" thread
Franco: "look at how the fields under de-install/keep-at-account/re-install/transfer operated in the older versions, look at the actual fields and Case→COLI. This is completely missing." Diagnosed before building — searched and found the actual 26-version build thread with real screenshots of the live "Truck Install" object and case screens, plus six confirmed architecture decisions Franco had locked in a prior session. v13–v15's Unit Movement was a plausible-looking invention that contradicted this real, already-decided architecture in multiple places. Corrected in v16 — see Spec v1.4 for the full amendment. Headline corrections: "Transfer" ≠ physical work (was modeled as a WOLI pair — wrong); real Install Reason picklist adopted verbatim; COLI = Case Order Line Item with the real Truck-Install field set; 3rd-party manual-TCG + FSM validation gate added (was missing entirely); data-flow verification indicator added; per-COLI billing-month confirmation added (was a flat "billed" toggle); Upgrade removed from the Service picker (routes through Ordering per confirmed decision); schedule-lite + Planning Gantt placeholder added per Franco's own explicit request in the original thread ("great to add at the bottom so it isn't forgotten").
**Still DRAFT (per the original thread's own labels, not resolved there either):** field-requirements-by-reason matrix, master picklists, parts-consumption catalog. Not blocking — carried forward as open items, not invented.

---
## 7/03 — Best-in-class audit delivered (verifi-workflow-audit.md)
Franco set three standing rules going forward: (1) finish work fully or flag scope up front before starting, (2) never drop/remove anything without asking first, (3) think systems-forward. Delivered a full audit benchmarked against FSL/ServiceMax, ITIL approvals, O2C/CPQ, subscription revenue recognition, and RMA standards — 20 numbered gaps across order-to-cash, field service, reverse logistics, approvals, case visibility, plus 4 architecture-level flags (Field History Tracking never actually built despite being requested in Phase 0; "billed forever" has no correction path; cross-system sync is task-based not event-based; UI role-gates aren't real security). No prototype changes made — audit only, awaiting Franco's prioritization.

---
## 7/03 — v4–v7 diff resolved (v18) + Field History Tracking (v17)
Franco uploaded the actual v4–v7 JSX source (previously only reachable as secondhand summaries). Verified the training/reference-files claim was real (v7's PRESET_FILES, v5's unitVer-filtered files) before building anything, per standing rule against inventing.
**Built:** Field History Tracking (v17 — real old→new table, distinct from the narrative log, currently scoped to Order fields + billing status). De-install-specific 5-item checklist + required photo capture; version/reason-tagged reference files restored; dual truck-stamp (create + complete); Parts Consumed field; combined "De-install & Re-Install (new truck)" reason; multi-unit case creation with per-unit duplicate blocking; billing/IO-GL decoupling made explicit in the UI; non-physical Account Change rebuilt as a real sequence (unit switch → truck switch if flagged → Command Center → team confirms) rather than a single confirm click (v18).
**Declined by Franco, not built:** separate Pending Re-installs worklist tab (#6); full unit Integration Details page (#10).
**New open question (added to Supply Chain/Finance parking lot):** what PR/mechanism does Transfer parts-consumption actually route through? Flagged inline on every Transfer case in the prototype (mirrors the source thread's own "XXXXX" flag — still unresolved there too).

---
## 7/03 — Franco's systems audit request: 2 real bugs found & fixed, 1 real gap confirmed & flagged (not silently built)
Franco asked for verification, not reassurance, before touching v18. Ran a comprehensive presence audit (33 v16-era functions checked individually) — all confirmed intact. Then traced every status transition in the new v18 movement code for dead ends and found:
1. **Real bug (Franco's find, confirmed):** the unit picker let ANY Install Reason apply to a unit in ANY status — selecting Re-Install on a currently-installed unit made no sense but was allowed. Root cause: no reason↔status validity check ever existed. **Fixed** with a `validForReason()` matrix (Re-Install requires "available"; De-install/Deinstall/Transfer reasons require "installed"), enforced in both the picker UI (units grey out with a tooltip) AND inside `submitMove` itself as defense in depth — not just a UI-layer prevention.
2. **Real dead end (found during my own audit, not reported by Franco):** a Finance-rejected Return-to-Verifi movement case had no recovery action — the log claimed "returns to CSM/FSM (edit or kill)" but no such button existed. **Fixed** with Resubmit and Withdraw actions.
3. **Confirmed gap, NOT silently fixed:** the guided NEXT-bar thread only ever branches on Order-case state — it has zero awareness of Verifi Service (movement) or Verifi Install (mid-life) cases. Once a movement case exists, there is no top-level "what do I do next" guidance; users rely entirely on the inline role-switch pills, case by case. This is real and Franco should decide whether to extend the thread pattern to cover movement/mid-life cases (substantial new scope) before the team demo, rather than have it built silently.
Also broadened the Account-Change "team confirms" gate from CSM-only to CSM/FSM, matching "the team" language used everywhere else in the spec.

---
## 7/03 — v19: unified cross-case thread + Verifi Install rebuilt to full depth
Franco: "it should work the same throughout the entire thing" + "I really think you took some big steps back on this case [Verifi Install] — the older version had significantly better ways to interact with it." Both addressed directly, not incrementally:
1. **Unified thread.** Extracted the existing Order-case logic into `nextOrderStep()` (unchanged content, now returns null instead of a terminal message once fully resolved so other cases can surface). Added `nextMidStep()` and `nextMoveStep()` covering every status in each engine. `next()` now tries Order → every open mid-life case → every open movement case, in order, returning the first actionable step found anywhere. Case ID is always named in the message. Card highlighting (`hot`) extended to match, using case-id-qualified keys (`mid-COLI-xxxx`, `mv-COLI-xxxx`) so the blue highlight still lands on the correct card even with many cases open at once.
2. **Verifi Install (mid-life) was confirmed to be exactly as thin as Franco suspected** — traced the actual code: 2 buttons, no fields, no checklist, and brownfield units never even got created in the unit list. Rebuilt from scratch onto the same COLI engine as Movement and Order-install: real unit creation, territory-based FST pull, 13-item checklist with real checkboxes, System Ready gate, 3rd-party/customer FSM validation stage, Parts Consumed, billing-month confirm + lock.
3. **Movement COLI checklists were prose, not real checkboxes** — found during the unification work (the three engines had three different levels of interaction depth, which is exactly the fragmentation Franco was reacting to). Fixed: movement COLIs now render the actual 13-item or 5-item (de-install) checklist with checkboxes and a real completion gate, matching Order-install's UI exactly.
4. **Two more dead ends found and fixed:** movement "On Hold — Not Ready" had no reopen button (added `moveResumeHold`); confirmed the earlier Rejected-case fix (Resubmit/Withdraw) is intact.
5. **Franco's reported bug (Re-Install selectable on an installed unit) fixed properly**, not patched: added a real `validForReason()` matrix, enforced in both the picker UI and inside `submitMove` as defense in depth.
Full drop-check run before publishing: zero dangling references to removed code, all new pieces present, every pre-existing feature (order flow, returns stepper, SC dashboard, no-bill chain, field history, restart) verified still intact.

---
## 7/04 — v20: cherry-picked features from the older reference draft (arielgregorytejocote.github.io/Salesforce)
Franco linked the live source of the screenshots. Attempted to fetch it directly — the page is a pure client-rendered React shell (CDN scripts, no static text), so the fetch tool returned only page metadata, not the actual JSX. Did not guess at unseen code; rebuilt strictly from the five screenshots plus Franco's explicit letter-by-letter answers (A–N), stated as a scope commitment before writing any code, per standing rule.
**Built exactly as directed:**
- C: consolidated Approvals & routing summary card — additive only, existing functional approval cards untouched underneath.
- D: Supply Chain owner-family card, consolidating every SC-owned action in one place; SC dashboard tab kept as the detailed tracker (nothing removed).
- G: per-install-case lifecycle stepper (Pending → Awaiting Ship Date → Units Shipped → Units Arrived → Closed), distinct from the order-level spine.
- H/I/K: Related/Details sub-tabs + compact COLI table + detail modal — applied to **all three COLI engines** (Order-install, Movement, Mid-life), not just the one engine shown in the reference screenshots, per systems-forward consistency.
- J/L: plain-English closure line + green "Closure recorded" banner explaining the operational-billing date rule.
- N: real empty-state guidance on the Verifi Service unit picker when zero units qualify for the selected reason (this was the root of "still not letting me do the re-install" — confirmed as correct logic, fixed the missing explanation).
**Declined per Franco: F (persistent sidebar), M (Pending Re-installs tab — explicitly contradicts an earlier decision; flagged and skipped).**
**A confirmed as already-correct (no change): the global cross-case thread stays instead of per-case banners. B confirmed as already matching: ship → Hub search → auto-create install case.**
Drop-check run before publishing: every feature from v1 through v19 verified still present; nothing silently altered.

---
## 7/05 — Full v20 audit delivered (no changes made) — 11 gaps found, 7 answered by Franco same day

Ran the standing-rule full-lifecycle audit against v20 before touching anything: every actor, object, automation, and cross-engine interaction traced end to end. Found 11 items — cross-engine duplicate guard only checked Movement against itself (not Order-install or Mid-life); brownfield registration had no TCG/truck dedupe; Command Center toggle was spec'd (§4.6) but never built; mid-life had no CC step at all while Order/Movement had two different ones; No-bill had approve-only, no reject/dispute path; Hub failure modes — only 1 of 3 named cases (task-undone) modeled; per-destination arrival confirmation was a log line, not a real step; `moveBillConfirm`/`midBillConfirm` recorded no field history (Order's `yesBill` did); WOLI could co-exist with a locked/billed case with no gate; two contradictory aging numbers shipped in one string (13-day counter vs "30-day aging" text); schedule-lite existed for Movement only despite being physical-COLI-general in spec. Delivered as findings only — confidence explicitly stated as <95%, pending Franco's answers.

**Franco's answers, same day (these are now the confirmed spec, not assumptions):**
1. **Unbilled ≠ open.** The duplicate guard is about one case per unit across engines — NOT about billing status. A de-install COLI + its own pending re-install living on the SAME case is the intended hold pattern, never a conflict. Only a SECOND, separate case reaching for a unit that already has one gets blocked.
2. **No-bill rejection:** RM or Finance can reject (not just approve). Bounces back to CSM, who can revise-and-resubmit or escalate straight to Finance.
3. **Command Center scope:** applies everywhere except Supply Chain's own order-closing steps — mirrors the pattern New Unit Ordering already used.
4. **Billing/CC sequencing:** a COLI's bill state can fire at its own closure (per-COLI clock, unchanged) — but Command Center (the push-to-SAP-and-close action) should wait for the WHOLE CASE to close, not fire per-COLI.
5. **Aging:** 13 days is correct; the "30-day" text was the error.
6. **Schedule-lite:** extend to every physical COLI, not just Movement.
7. **Hub failure modes:** the existing loud/err-styled alert is sufficient design; no need to simulate the count-mismatch case.

---
## 7/05 — A second prototype file (index__8) surfaced a ground-up rebuild — NOT adopted as the base, but mined for ideas

Franco uploaded a second file that turned out to be a completely different, minified production build (Tailwind + bundled React, not the editable Babel-JSX source) with a simplified two-case-kind model (Order + one generic "Operational" case covering Install/De-install/Re-install/Transfer/Return). Traced it function-by-function before reacting. It had genuinely lost a long list of previously-confirmed v20 features: dual approval + field-level re-approval/history, Installation Specialist confirmation, kill/cancel, WOLI, No-bill, Product Request, schedule-lite/Gantt, dual truck-stamp, per-COLI billing-month confirm, real Command Center step, Hub failure alerting, brownfield mid-life as its own entry point, multi-destination shipping. It also had one real bug worth noting even though it wasn't adopted: its COLI-checklist selector gave Re-Install COLIs the De-install checklist (wrong) — checked, and **v20 was already correct on this** (`coliListFor`: only `De-install`-prefixed types get the 5-item list).

Two of its features directly contradicted decisions Franco had already made and reaffirmed twice: a persistent "Logic & rules" sidebar (declined in the 7/04 ledger entry, item F) and a dedicated "Pending Re-installs" nav tab (declined twice — v1.5 #6 and again in the 7/04 entry, item M). Flagged both explicitly rather than silently re-including or silently dropping either way.

**Franco's decision:** keep v20 as the base in full — "do not drop ANY of the v20 scope" — and port this file's genuine re/de-install UX improvements into it. Both contradicting items **stay declined.**

---
## 7/05 — v21 built: full parity pass, all 7 answers + audit gaps closed

Scope confirmed before building: (1) Re-Install already uses the correct install checklist in v20 — no fix needed, just verify it stays that way; (2) full parity pass — dual-stamp, schedule-lite, cancel/audit, multi-unit, and the real duplicate guard, all of which turned out to be **already built in v20** except the guard and schedule-lite scope, which needed the actual fix; (3) sidebar and Pending Re-installs tab confirmed OUT; (4) WOLI-blocks-lock default (proposed: lock waits until any open WOLI on the case's units is resolved) — **confirmed** by Franco as the rule going forward.

**Built:**
- **Cross-engine duplicate guard** (`unitOpenElsewhere`) — checks Order-install, Mid-life, AND Movement now, not just Movement-against-itself. Wired into both `submitMove`'s submit-time check AND the unit-picker's inline disabled/tooltip display (found and fixed a mismatch mid-build: the picker was still calling the old Movement-only check even after the submit-time guard was unified — would have shown a unit as pickable that submit would then reject).
- **Brownfield dedupe:** `submitInstallCase` now blocks registering a new unit on a truck that already has an installed unit on record.
- **No-bill rejection edge:** RM/Finance can reject; bounces to CSM (revise-and-resubmit to RM, or escalate to Finance); a Finance rejection is final and forces the case back to a normal Yes-bill review. New billing states: `no-rejected`, `no-rejected-final`.
- **Command Center toggle** (`ccEnabled`, default ON) — real checkbox on the SC dashboard tab, not just spec text. Order-install's existing CC step now respects it (bypasses + auto-closes when off). Movement and Mid-life gained a CC step they never had: once every COLI in a case is billed/cancelled, the case goes to `"Ready for Command Center"` (if the toggle is on) instead of closing immediately, waiting for an explicit case-level "push to SAP & close" action.
- **WOLI-blocks-lock**, applied consistently across all three engines, at both the thread (NEXT bar) and modal-button level — not just Order-install, which is the only engine that could raise a WOLI before this session. Movement and Mid-life can now raise one too (`moveWoli`, `midWoli`). **Bug caught and fixed while wiring this:** in all three engines, logging a WOLI against a "Pending FSM" / "Submitted – Pending FSM" coli didn't actually block the Validate button — someone could log the WOLI and then just validate right past it. Closed in the thread logic AND the modal buttons, all three engines.
- **Schedule-lite** extended from Movement-only to Order-install and Mid-life (all physical COLIs, per answer #6).
- **Aging text** — the stray "30-day" reference removed from `week()`'s own log line (missed on the first pass inside `moveReady`; caught on a second sweep).
- **Field history** added to `moveBillConfirm`/`midBillConfirm` (Order's `yesBill` already had it — this closed the "billed forever, no audit trail on 2 of 3 engines" gap from the audit).
- Cosmetic: removed a dead ternary in `submitInstallCase` (`m.by!=="Verifi" ? "Ready to Dispatch" : "Ready to Dispatch"` — both branches identical; the actual by-Verifi distinction happens at completion, not creation).

**Verified already-present, not rebuilt** (per the "full parity pass" ask): dual truck-stamp (`truckStampedAtCreate`/`truckStampedAtComplete`), cancel-with-audit (`cancelColi`, billed COLIs immutable), real multi-unit checkbox picker with per-unit status validation.

Full drop-check run before publishing (diffed every changed line against v20): every removal was superseded by an extended version of the same logic; nothing silently cut.

---
## 7/05 — v21.1: real Re-Install bug fixed from a screenshot, seed data added, docs added

Franco tested v21 and reported (with a screenshot showing case 00003011, reason "Re-Install," NEXT bar asking to complete a "5-item De-install checklist"): **"I have a re-install but it forced a de-install. Re-install is basically an install."** Confirmed from the code, not just the screenshot: `submitMove`'s `if (phys)` block unconditionally created a De-install COLI for ANY physical reason — including standalone "Re-Install," which should never de-install anything (`validForReason` already required the unit to be `"available"`, i.e. already off a truck from an earlier, separate case).

**Fixed:** a De-install COLI is now only created when the reason actually calls for one (`Deinstall*` or `De-install &*`). A standalone Re-Install creates ONLY a Re-Install COLI, and — since "Re-install is basically an install" — it starts at `"Ready to Dispatch"` immediately instead of `"On Hold — Awaiting Truck"` (that hold status is now correctly reserved for the combined De-install & Re-Install pairing, where the new truck genuinely isn't known yet at case-creation time).

**Also added, same request:**
- A third seeded unit, `U-2511-A03`, starts `"available"` (already off a truck) so the standalone Re-Install case is testable on a fresh load/restart without first running a full De-install case to produce one.
- Fake how-to docs are now shown **per-COLI** (a "Docs" column in every COLI table + a matching list inside every COLI's detail modal, all three engines), reusing the existing `PRESET_FILES` name library via a new `docsFor(type)` helper. Previously this only existed as a single text blurb on Movement case cards.

**Explained, not changed:** Franco flagged not understanding the "WOLI guards aren't on every downstream mutation" note from the v21 handoff — clarified in plain language (WOLI blocks the two places that actually matter: validate and bill-confirm) and noted that the Validate-button gap found during this same fix closes most of what that note was flagging.

**Still open, unresolved:** Franco reported "the top button is no longer working for new unit ordering." Traced the entire `+ New Case → New Unit Order` path (picker, `pickType`, `showOrderForm`, `submitOrder`) — none of it was touched in v21 or v21.1, and no logic issue was found. Not fixed because it couldn't be reproduced from the code alone — **waiting on Franco's exact repro steps** (nothing happens? an error? wrong screen?) before touching working, untouched code. *(Carried into the Open question queue above as Q27.)*
