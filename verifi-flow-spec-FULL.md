# Verifi Supply Chain & Install Flow — Spec v1
**Date:** 7/03/2026, last amended 7/05/2026 · **Source:** reverse-engineered with Franco over Batches 1–5 (evidence trail: verifi-flow-ledger.md) · **Status:** actively maintained through v1.11 (7/05), alongside prototype v21.1. Sections 1–10 are the current rules; amendments below are the dated audit trail of how they got there and what's still open.

---

## 1. Objects

| Object | What it is | Lifecycle anchor |
|---|---|---|
| **Order case** | The long-running spine. Created from the customer request; survives the install; closes only after returns processed + IO closure (final closer TBD — parking lot). | Customer request → final close |
| **Install (Operational) case** | A segment hanging off the order — auto-created when Hub-synced units appear. Must ALSO be creatable standalone (brownfield: equipment already on site; new install & upgrade can start mid-life). Closes when Command Center pushes to SAP after billing. | Units found → billed |
| **Unit** | The physical system (e.g., water module + Spark brain = one unit). **Born** in Salesforce at Mark Shipped; **lives** in Hub (Hub owns data sync after creation); **dies** when SC removes it from Hub after a confirmed unit return. Mid-life cases attach to the unit, not the order. | Ship → Hub removal |
| **COLI** | One per unit per install case. Locks permanently at actual billing — **gated: an open WOLI on the unit blocks the lock (v1.10, 7/05).** | Not Started → locked |
| **WOLI** | Fix work the FSM raises against a unit when installed work is wrong. **Now blocks billing/lock on that unit until resolved (v1.10, 7/05)** — the full field-team WOLI workflow itself is still 📌 unconfirmed. | — |
| **Product Request** | Shortage / rush-parts mechanism — one and the same. | — |
| **Return Order** | On every new install (excess parts — over-ship is policy) and on de-install–return-to-Verifi (the unit). **Never** on keep-at-account or re-install. Must capture **which unit** is returning (field currently missing in Salesforce). | — |
| **Contract** | Salesforce object. Its absence gates the order (see 2.4). | — |
| **IO / PO / GL / CC** | Created when the case reaches Supply Chain. Blocks order-case close. | — |
| **Billing object** | Future (imminent). Target home of the CSM billing review; today the review happens on the case. | — |

## 2. Phase 0 — Order creation & approval

1. Customer requests new units or an upgrade.
2. CSM **or** FSM creates the order. The dynamic form **is** the case-creation screen: show/hide by selection, CMMS autofill, one model per configuration line. Creator proposes labor type (Verifi / Customer / 3rd party — all valid, same process) and sets the **requested** ship/on-site date. Both a primary FSM and primary CSM are captured (per James's form note), plus lease vs sale.
3. **Dual approval:** whichever of CSM/FSM didn't create it must approve the whole order, line by line.
4. **Field-level re-approval machine (pre-ship only):** any changed field is highlighted and must be re-approved before the order proceeds. Full field history is required (who changed what, when).
5. **Install Manager confirmation:** the account's Install Manager (fallback → Supply Chain, notifying FSM + CSM + SC) confirms labor type and crew, and maintains (non-gating) scheduling. IM edits to his own fields are notify-only; edits to anything else bounce the order back to step 4. If the IM doesn't act: escalation reminder, weekly (cadence 📌 confirm with SC).
6. **Contract gate:** if no contract exists on the account, Finance **and** Regional Manager must approve before the order reaches Supply Chain. Separately, >20 trucks requires RM approval.
7. **Rejection path:** RM (or approval) rejection sends the order back to CSM/FSM for edits + re-approval — **and CSM/FSM must have a kill/cancel action** so rejected orders don't live forever.
8. On reaching Supply Chain, Finance (dynamic assignment) creates the IO/PO/GL/CC. This does not block shipping directly, but the order case can never close without it, and real-world holds (unsigned contract) can HOLD shipment.

## 3. Phase 1 — Ship & unit birth

1. Supply Chain sets the **estimated** ship date (distinct from the requested date).
2. **Mark Shipped:** unit IDs are born in Salesforce; shipping documentation is uploaded for team visibility. Partial shipments are normal — one case, multiple shipment notifications and dates. Shipments may be **multi-destination** (split across plants, or to the customer's maintenance shop); tracking and arrival confirmation are **per destination**. Logistics metadata: Fleet = TLC (main carrier); Short/Drop = alternate shipping types.
3. A task assigns Supply Chain to create the units in **Hub**. From then on Hub owns unit-data sync into Salesforce. **Failure modes (task undone, sync missing, unit-count mismatch) alert Supply Chain loudly and fast — the hard deadline is before units arrive on site.**
4. When the system detects the Hub-synced units, it auto-creates **one install case with one COLI per unit**.
5. Supply Chain processes labor (Verifi or 3rd-party labor only — never customer labor).

## 4. Phase 2 — Arrival, install & billing

1. FSM + CSM jointly coordinate shipping and watch tracking (this is why both sign off on ship data). Arrival is confirmed per destination. Shortage → Product Request. Damaged/DOA path: 📌 field teams.
2. The crew (per confirmed labor type) completes COLI checklists. Post-ship crew changes are **notify-only** and must propagate everywhere the crew is referenced (no re-approval loop after ship).
3. **Validation matrix:** Customer crew → FSM validates *and* performs the backend/IO-closure work (customers lack database access). 3rd party → FSM validates. Verifi crew → exempt.
4. FSM validation is **check-and-fix**, not pass/fail: problems become a WOLI on the unit, a coordinated fix, or an on-the-spot fix.
5. **Closure relay:** crew closes COLIs → FSM validates (where required) → FSM **sends to Command Center** → CSM performs the billing review ("yes bill") — today on the case, target on the billing object → **at actual billing, the field and all COLIs lock permanently** → Command Center pushes to SAP and **closes the install case**.
6. **Command Center** is a real team kept for double-duty documentation during transition — build it as a first-class step with a toggle to turn it off once the system is trusted. **✅ Built (v1.10, 7/05):** real toggle, default ON, applies to Order-install, Movement, and Mid-life (Supply Chain's own order-closing steps never routed through it). Default behavior: CC waits for the whole case to close, not per-COLI, before pushing to SAP. Toggled off → cases close directly, bypassing CC.
7. The **order case continues** past install-case closure: returns, IO closure, remaining SC documentation. Final closer TBD (Finance? SC? — 📌 both parking lots).

## 5. Phase 3 — Mid-life (unit-centric)

1. Mid-life cases (de-install, re-install, move, keep-at-account — plus brownfield new install/upgrade) are created by CSM/FSM **against the unit**, with lighter approvals than Phase 0.
2. **De-install–return-to-Verifi keeps the Finance-approval-before-work gate** (depreciation review).
3. The unit knows its truck (**stamped truck is critical**). De-install removes the truck from the unit and the system self-validates. The unit then presents as **available for re-install**; customer or field team calls out which truck it goes on.
4. Install Manager involvement is **optional** — pulled in for large counts; some regions use external teams.
5. Held re-installs: readiness arrives as an informal signal. The system provides a **gentle, non-annoying reminder** that a unit is waiting (waiting-time counter, no hard threshold) and enforces a hard rule: **at most one open re-install ticket per unit.**

## 6. Phase 4 — Returns & unit death

1. FSM is responsible for executing the return; capturing **which unit** (unit vs parts distinction) is essential — this field must be added to the Salesforce return.
2. After the return ships, **Supply Chain takes over**; a 3rd-party logistics partner working with SC collects the material.
3. SC confirms **arrival + which unit** (channel 📌 SC parking lot) and removes the unit from Hub — **unit death**. The terminal-state data flow to Salesforce already exists.

## 7. Cross-cutting rules

1. **Dynamic roles, never people.** Finance, Supply Chain, Install Manager resolve by role/account — Jim, James K, Bruski are today's occupants, not constants. (Beware: multiple Jameses.)
2. **Two-phase change control:** pre-ship = field-level re-approval machine; post-ship = notify + propagate.
3. **One immutability moment:** actual billing on CSM yes-bill locks the field and all COLIs forever.
4. **One open re-install per unit,** enforced.
5. **The unit is the through-line:** cases, COLIs, WOLIs, returns, and mid-life work all attach to it; Salesforce births it, Hub sustains it, Hub removal ends it.
6. Escalations exist but are gentle by default (IM weekly nudge, re-install waiting reminder); Hub failures are the loud exception.
7. **Duplicate guard is unit-global, not engine-local (v1.10, 7/05):** at most one OPEN case may hold a given unit across Order-install, Mid-life, AND Movement — not just within one engine. A de-install COLI and its own pending re-install living on the SAME case is the intended hold pattern, not a conflict; only a second, separate case reaching for a unit that already has one gets blocked.
8. **WOLI blocks the immutability moment (v1.10, 7/05):** billing/lock cannot fire on a unit while it has an open WOLI — the WOLI must be resolved first. (This is only the lock-gate; the underlying WOLI *workflow* itself remains 📌 parked with field teams.)
9. **No-bill has a dispute path, not just an approval path (v1.10, 7/05):** RM or Finance can reject a no-bill, not just approve it. Rejection bounces to the CSM, who can revise-and-resubmit or escalate straight to Finance; a Finance rejection is final and the case must proceed as billable.

## 8. Out of scope (explicitly)
Budget-exceeded handling (FYI only, per Franco 7/02).

## 9. Prototype delta queue (proposed order of rebuild — one handoff at a time)
1. **Order case as spine** — decouple install-case close from order-case close; order tail = returns + IO closure. **✅ shipped.**
2. **Phase 0 rebuild** — dual creator/approver, field-level re-approval + history, Install Manager role + fallback + escalation, contract gate, kill action, requested vs estimated dates. **✅ shipped.**
3. **Closure relay** — Command Center step (toggleable), yes-bill → lock, SAP push, install-case close. **✅ shipped (v1.10, 7/05)** — real toggle; also extended to Movement and Mid-life, which had no CC step at all before.
4. **Unit birth/death plumbing** — Hub-creation task + loud failure alerts, auto-case on unit detection, unit-picker on returns, Hub-removal terminal state. **✅ shipped.**
5. **Brownfield origin** — operational cases without parent order. **✅ shipped** — plus a truck-dedupe check added v1.10 to catch duplicate unit registration.
6. **Returns rework** — universal excess RO on installs, FSM→SC→3rd-party chain, unit-vs-parts. **✅ shipped** — the return form lets FSM flag a unit (not just parts), closing the Q21 field gap in the prototype.
7. **Mid-life polish** — optional IM, gentle reminder, one-open-re-install guard (mostly exists). **✅ shipped** — the guard is now cross-engine (v1.10), not movement-only.

## 10. Open dependencies (stakeholder parking lots)
**Field teams:** damaged/DOA reality · full WOLI workflow *(v1.10, 7/05: the prototype now blocks billing/lock on an open WOLI — the underlying field-team process itself is still theirs to define)*.
**Supply Chain:** IM escalation cadence · return-arrival signal channel · order-case final closer.
**Finance:** billing object shape · billing dispute path · order-case final closer.
**Leadership:** Command Center decommission criteria.
**Engineering (new, 7/05):** "+ New Case → New Unit Order" reported not working post-v21.1 — traced, not reproduced from the code; needs Franco's exact repro steps before it's touched.

---
# Amendments — v1.1 (7/03, from CMMS docs + live-case screenshots)
**COLI definition (was underspecified):** each install WOLI/COLI carries per-truck mandatory fields (Truck #, TCG/Unit #, Mixer Make, WDS #, Propulsion, System Type, Install Reason, VIN opt.) and the mandatory post-install checklist (12 physical/system checks + Verifi-only commissioning). **System Service Ready is tied to billing and the service lifecycle; Equipment Ship Back is a closure requirement.** Validation rules block closure until all of it is complete. Bulk deployments (25–400+): parent case, one install-WOLI child per truck, parent closes only when all children do.
**Billing review is two-way:** CSM's "No — do not bill" requires a reason (CSM Billing Comments); COLIs stay unlocked and the case returns to the FSM to address.
**Naming:** Install Manager's real title = **Installation Specialist**. Additional roles: CSR, CEM, Sales Coordinator, Ops Manager.
**Upgrades:** System Type picklist carries "Module only (Upgrade)" sub-options; Install Reason includes Upgrade — mid-life upgrade cases are first-class.
**New upstream phase (parked):** Customer Onboarding case category with auto-checklist; go-live notification sets the billing start date. Trucks should eventually be creatable in Salesforce pre-install (master-data gap).

---
# Amendments — v1.2 (7/03, recovered from the project build thread)
**Approval thresholds:** >20 trucks → Regional Manager; **>40 trucks → Finance as well.**
**Unit Movement (new first-class case type — purely move / remove / re-install; new installs stay under Verifi Install):** Movement Intent picklist (Transfer Another Truck · Transfer to Another Account · De-Install keep · De-Install–Return · Re-Install). Intents generate **WOLI pairs**: Deinstall (Ready to Dispatch) + Reinstall (On Hold — No Truck Yet). **Per-WOLI billing runs on each WOLI's own clock** — de-install bills at its own Work Complete; nothing waits on a slow truck. Case status **rolls up to Closed** when every WOLI is billed or cancelled. Cap ~20 units/case; WOLIs individually cancellable for audit; **billed/locked WOLIs can never be cancelled**. **Duplicate guard:** one open movement case per unit.
**Stamping (full rationale):** WOLIs are stamped Unit ID + TCG + Truck at creation so the record and its bill survive when the asset disappears (Hub removal on return; cross-account moves). Applies equally to over-ordered new-unit returns.
**Return-to-Verifi movement path:** whole case Pending Finance (First Commissioned date surfaced for depreciation; auto-email while Finance is external) → approval **triggers the Return Order** and releases dispatch → de-install → **SC confirms receipt → unit removed in Hub.**
**Truck-ready trigger:** FSM, CSM, **or the customer via portal** → Reinstall WOLI Activated, auto-assigned to FST. Pending reinstalls carry **30-day aging** reminders.
**Checklist docs** auto-attach per intent + version as SharePoint links (newest doc): V5 De-install / Re-install / Commissioning / Install / Testing / Return Order.
**Work Complete auto-handoffs:** Send to Command Center · Send to SAP/Finance · CSM billing review.
**Incoming-install FYI:** units land in SF with no trucks; field teams see an FYI list; trucks are confirmed as they arrive *inside* the install flow.
**SC documentation tail (restored):** shipment processed + labor + returns + **IO closure** → **SC order close** on the tracker; order-case final close (owner TBD) sits above it.
**Billing-model rules (from POC thread):** never-commissioned unit = not billable; commissioned-but-unlinked = still billable; de-install-return triggers depreciation.

---
# Amendments — v1.3 (7/03, Franco's v13 review)
**Fields are the spec — no flattening.** The order case carries the full MIN-00006 + live-case field set: Account, **Location (ship-to)**, delivery contact/phone, liftgate, receiving hours, priority, lease/sale, desired install date, plus the **parts-order sheet (quantities per configuration — 1:1 replacement of the Excel; over-ship by design)**. COLIs carry the live Verifi-Install fields: VIN (opt), Assigned FST, Install/Completion dates, Billing Status, CSM Billable Status, currency.
**Assignment is pulled, never typed:** selecting Account/Location auto-populates the Primary FSM and Assigned FST from territory.
**Returns can contain excess parts AND a unit** on the same RO — the unit picker applies only to the unit portion; Processed retires the unit and restocks parts.
**No-bill is a legitimate terminal outcome** (e.g., replacement unit — on us): it does NOT return to the FSM. Chain: CSM no-bill + reason → **Regional Manager approval; if the no-bill covers >5 units, Finance approval as well** → case continues as non-billable, field + COLIs lock, Command Center pushes to SAP and closes.
**Seeded account units:** existing installed units exist on every account independent of new orders — movement/upgrade cases must be creatable against them at any time (brownfield reality).

---
# Amendments — v1.4 (7/03, corrected against the real build-thread architecture)
**This corrects, not adds to, v1.2's Unit Movement section — several prior claims were wrong.**

**"Transfer" is dead as a physical-work word.** Confirmed decision: physical movement is always **De-install + Re-install**, never called "Transfer." The two "Transfer…" Install Reason values are **non-physical**: Transfer to Another Truck (name change only) and Transfer to Another Account — neither generates field work, a checklist, or (usually) a bill. They generate a single **billing-only COLI** that the CSM confirms; Account Change captures the destination account at creation. v13–v15 incorrectly modeled "Transfer (Another Truck)" as a full physical De-install/Re-install WOLI pair — wrong, now split correctly.

**Real Install Reason picklist** (from live screenshots): Re-Install · Re-Install due to Truck Damage/Paint/New Drum/etc. · Deinstall – Return Unit to Verifi · Deinstall – Keep at Account · Transfer to Another Truck (non-physical) · Transfer to Another Account (non-physical). New Install and Upgrade are **not** Service reasons — New Install lives under the Verifi Install entrance (existing systems on hand) or auto-generates from New Unit Ordering; **Upgrades route through Ordering, not Service.**

**COLI = Case Order Line Item**, child of Case, replacing the legacy "Truck Install" object. Real mandatory fields: Mixer Make, System Type, TCG/Unit Number, WDS Number, Work Performed By, System Ready, Reason if not Ready, CSM Billable Status, CSM Billing Comments, Assigned FST (auto-pulled from account/location territory), Install Date, Completion Date, Billing Status.

**3rd-party/Customer crews have no Hub visibility** → they manually enter TCG at close. Their close status is **"Submitted – Pending FSM Validation"** — a hard two-stage gate; the FSM validates before the record is real/billable. Verifi crews skip this gate.

**Data-flow verification at closure:** the COLI's stamped expected truck change is compared against the unit's live truck field, surfaced as "✓ verified by data flow" (or "not yet reflected" during the ~1-hour sync delay).

**Billing-month confirmation:** the billable event's month = the unit's actual commission/decommission date from the data flow; the CSM confirms billable + correct month per COLI at closure — this is the per-COLI billing clock, not a single case-level bill.

**Return-to-Verifi parts manifest:** pack list, "write the unit number big," ship-to address depends on Work Performed By (Verifi FST → Verifi address directly; Customer/3rd-party → parts go to the FSM first). Triggered by Finance's depreciation approval alongside the Return Order.

**Schedule-lite (new, not a Service Appointment):** for physical COLIs, before the checklist — confirm location, open-date, and a *suggested* team (confirm, not auto-assign); CC's the CSM; optional customer follow-along. Deliberately kept out of the FST dispatch app so it never pollutes Field Service scheduling KPIs. Lands on a **Planning Gantt** (COLI/case bars across days) — flagged as a future add, intentionally placed at the bottom of Cases so it isn't forgotten.

**Duplicate guard is now visible at the point of selection**, not just on submit: blocked units show disabled in the picker with the conflicting case ID inline.

**Still labeled DRAFT/placeholder** (per the original build-thread's own caveats, carried forward honestly): the field-requirements-by-reason matrix, the master picklists (System Type/Mixer Make/etc.), and the parts-consumption catalog for COLI-level part swaps.

---
# Amendments — v1.5 (7/03, Franco's decisions on the v4–v7 diff)
**Confirmed and built (v18):**
1. De-install has its own 5-item checklist (power down safely · unit removed from truck · components bagged & labeled for return · truck wiring capped/secured · **photos taken of removal**, now a required checkbox) — distinct from the 13-item Install/Re-Install checklist. **Also confirmed real:** version-and-type-specific reference files auto-attach per case (e.g. "FST V5 De-install Checklist.docx"), filtered by System Type + Install Reason — this was dropped in v13–v17 and is restored.
2. Truck is stamped **twice**: at COLI creation (captures the truck it's coming off of) and again at completion (captures the truck it lands on, for Re-Install). Both values are visible on the COLI.
3. **Parts Consumed** is a real COLI closure field (e.g. "Wire harness ×1"), captured at checklist completion.
4. **"De-install & Re-Install (new truck)"** is a combined Install Reason — one selection generates both COLIs together. The Re-Install COLI still opens On Hold — Awaiting Truck and requires an explicit "mark truck ready" action; this stage-gate is deliberately kept (confirmed) because it's what prevents multiple open re-installs from piling up against the same truck.
5. Movement/Service cases support **multiple units per case** — a checkbox picker (not a single dropdown), each unit generating its own COLI(s), each blocked individually if it already has an open COLI elsewhere.
7. **Confirmed and clarified (no architecture change needed — v16 already had this right, now explicitly documented):** billing submits on COLI closure (install and movement COLIs alike); the order case's IO/GL closure is a **separate Finance process on its own timeline** — neither blocks the other.
8. **Open question, not resolved:** Transfer-type parts consumption routes through a different PR ("transfer IO / PR-against-the-case"), not the standard work-order path. The specific PR number/mechanism is unknown — flagged inline on every Transfer-type case and added to the Supply Chain/Finance parking lot.
9. **Non-physical Account Change is not actually non-physical** — the unit (and its truck, if the destination account uses a different one) must be switched. Real sequence: Requested → request unit switch → request truck switch (only if flagged at creation) → send to Command Center → **the team confirms** the move is complete, which closes it. Simple Name Change (Transfer to Another Truck) skips all of this and goes straight to Command Center Action → confirm.

**Explicitly declined — not built, per Franco:**
6. A dedicated "Pending Re-installs" worklist tab — the Cases tab's open-case list is sufficient; no separate nav surface wanted.
10. A full per-unit "Integration Details" record page — not part of this version.

---
# Amendments — v1.6 (7/03, "does not let you keep going" — Verifi Install + unified thread)
**Unified guided thread (all three case types, same interaction throughout):** the NEXT bar is now a cross-case aggregator — it tries the Order case first, then every open Verifi Install (mid-life) case, then every open Verifi Service (movement) case, and surfaces the first actionable step it finds anywhere, with the case ID in the message so it's unambiguous which case it's talking about. Nothing requires a separate manual scan once any case has an open action.
**Verifi Install (mid-life/brownfield) rebuilt on the same COLI engine as everywhere else** — it was a 2-click stub (Open → complete work → validate & close, no fields, no checklist, no unit even created). Now: registering a brownfield unit creates a real new unit record, pulls Assigned FST from account territory, generates a real "Install" COLI with the full 13-item checklist, System Ready gate, 3rd-party/customer FSM validation stage, Parts Consumed, and billing-month confirm + lock — identical mechanics to Order-install and Movement COLIs.
**Movement COLIs got real per-item checklists** — previously they showed only prose + a single button; now they render actual checkboxes (13-item Install/Re-Install list or the real 5-item De-install list, matching v1.5's verbatim source), with "Check all" and a proper completion gate, matching the Order-install COLI UI exactly.
**Two more dead ends found and fixed during this pass:**
- Movement COLIs that went "On Hold — Not Ready" (Service Ready = No) had no reopen action — added `moveResumeHold`, mirroring the pattern that already existed for Order-install and the new mid-life engine.
- (Confirmed from the prior pass) Finance-rejected Return-to-Verifi cases now have Resubmit / Withdraw, verified still present.
**Real bug fixed:** Install Reason had no relationship to a unit's physical status — Re-Install was selectable on units that were already installed, which is nonsensical. Added a `validForReason()` matrix enforced both in the picker UI and inside `submitMove` itself (defense in depth, not UI-only).

---
# Amendments — v1.7 (7/04, cherry-picked from the older reference draft)
Franco surfaced an earlier, more polished reference build (arielgregorytejocote.github.io/Salesforce) via screenshots. Source code wasn't extractable (client-rendered React shell, no static text for the fetch tool to pull) — rebuilt from screenshots + explicit letter-by-letter direction, not guessed.
**Kept as-is (confirmed, no change):** the global cross-case guided thread (vs. per-case banners in the reference) — A. The ship→auto-creates-install-case-via-Hub-search behavior — B, already matched.
**Added — consolidated Approvals & routing summary card** (FSM aligned / CSM aligned / RM approval >20 / Finance approval >40 / Install Manager – who installs? / Install Labor) on the Order tab. Purely additive — the existing functional cards that actually drive approve/confirm/gate actions are unchanged underneath it. — C
**Added — Supply Chain owner-family card**, consolidating every SC-owned action (est ship, mark shipped, Hub task, process labor, close SC order) into one card instead of scattering them across the Order tab and SC dashboard tab. SC dashboard tab kept as the detailed tracker (nothing removed). — D
**Added — per-install-case lifecycle stepper** (Pending → Awaiting Ship Date → Units Shipped → Units Arrived → Closed), scoped to the individual Operational Case, distinct from the order-level spine. — G
**Added — Related/Details sub-tabs + compact COLI table + detail modal**, applied consistently across all three COLI engines (Order-install, Movement, Mid-life) — not just the one shown in the reference screenshots. Clicking a table row opens a modal with the full mandatory-field grid, checklist, and status-appropriate actions; closing the modal returns to the table. — H, I, K
**Added — plain-English closure line** ("All complete & validated → CSM can close the case") and a green **"Closure recorded"** banner inside the modal once a COLI is billed, explaining the operational-billing date rule. — J, L
**Fixed — Re-Install empty-state guidance.** When zero units qualify for a selected Install Reason, the form now explains why and what to do instead of sitting silently disabled. — N
**Explicitly not built:** persistent "Logic & rules" sidebar (F, declined) — Pending Re-installs worklist tab (M, declined — contradicts an earlier explicit decision; the reference screenshot predates that decision).

---
# Amendments — v1.8 (7/05, full v20 audit — 11 gaps found, all 7 answered by Franco same day)
Full lifecycle audit run against v20 before any prototype changes — every actor, object, automation, and cross-engine interaction traced end to end (evidence trail: ledger, 7/05). Findings and Franco's answers, now folded into the base spec above:

1. **Duplicate guard scope — clarified, not changed:** "unbilled" is not the same as "open." A de-install COLI plus its own pending re-install on the SAME case is the intended hold pattern, never a conflict. The guard is about a SECOND, separate case reaching for a unit that already has one — see Cross-cutting rule 7.
2. **No-bill needs a rejection path, not just approval** — see Cross-cutting rule 9.
3. **Command Center scope:** applies everywhere except Supply Chain's own order-closing steps — mirrors the pattern New Unit Ordering already used. Mid-life gets the same CC step Order-install and Movement get.
4. **Billing/CC sequencing:** a COLI's bill state fires at its own closure (per-COLI clock, unchanged) — but Command Center (the push-to-SAP-and-close action) waits for the WHOLE CASE to close, not per-COLI.
5. **Aging is 13 days**, full stop — the "30-day" text that had crept into one log line was the error, not a second real number.
6. **Schedule-lite applies to every physical COLI**, not just Movement.
7. **Hub failure modes:** the existing loud/err-styled alert is sufficient design; no count-mismatch simulation needed.

Also confirmed (no spec change): Re-Install already used the correct 13-item install checklist in the prototype — flagged as a thing to verify stays true, not a bug to fix.

---
# Amendments — v1.9 (7/05, a second prototype file surfaced — not adopted, two declines reaffirmed)
A ground-up rebuild on a different stack (minified bundle, simplified two-case-kind model) was reviewed function-by-function. It had quietly dropped a long list of already-confirmed v1.1–v1.7 spec items (dual approval + history, Installation Specialist confirmation, kill/cancel, WOLI, No-bill, Product Request, schedule-lite/Gantt, dual truck-stamp, per-COLI billing-month confirm, real Command Center step, Hub failure alerting, brownfield mid-life, multi-destination shipping) and included two features that directly contradict standing declines:
- A persistent "Logic & rules" sidebar — **re-declined.** (Originally declined v1.7, item F.)
- A dedicated "Pending Re-installs" nav tab — **re-declined.** (Originally declined v1.5 item 6, and again v1.7 item M.)

**Decision:** the base spec above and the v21 prototype stay built on the original architecture in full — nothing from v1.1–v1.7 is superseded by this file. Its only lasting contribution is confirming, by contrast, that v20's Re-Install checklist logic was already correct (see v1.8).

---
# Amendments — v1.10 (7/05, v21: full parity pass closing the v1.8 gaps)
**Built, superseding/extending the base spec as follows:**
1. **Cross-engine duplicate guard** — now checks Order-install, Mid-life, and Movement (was Movement-only). Enforced both at the point of unit selection (picker shows the conflicting case ID inline) and at submit, as defense in depth. See Cross-cutting rule 7.
2. **Brownfield dedupe** — registering a new mid-life unit is blocked if the chosen truck already has an installed unit on record.
3. **No-bill rejection edge** — RM/Finance can reject; bounces to CSM (revise-and-resubmit to RM, or escalate to Finance); a Finance rejection is final. See Cross-cutting rule 9.
4. **Command Center toggle** — real, default on, cross-engine. See §4.6 and Cross-cutting notes above.
5. **WOLI blocks lock** — cross-engine, at both the guided-thread and detail-screen level. See Cross-cutting rule 8. **Closed while building this:** logging a WOLI didn't previously block the Validate action in any of the three engines — someone could log the WOLI and validate right past it. Now gated in all three.
6. **Schedule-lite** — extended from Movement-only to Order-install and Mid-life (every physical COLI, per v1.8 answer 6).
7. **Field history** — added to Movement's and Mid-life's billing-confirm actions (Order-install's already had it) — closes the "billed forever, no audit trail on 2 of 3 engines" gap.
8. **Aging text** — the stray "30-day" reference is gone; 13 days everywhere (v1.8 answer 5).

**Verified already-built, not rebuilt:** dual truck-stamp, cancel-with-audit (billed COLIs immutable), the real multi-unit checkbox picker with per-unit status validation — all confirmed still present and correct rather than reconstructed.

---
# Amendments — v1.11 (7/05, v21.1: real Re-Install bug fixed, seed data + per-COLI docs added)
**Bug found and fixed:** the base spec (§5, Phase 3) and v1.4's real Install Reason picklist always treated "Re-Install" as requiring the unit to already be `available` — but the movement-case builder was unconditionally generating a De-install COLI for *any* physical Install Reason, including standalone Re-Install. **Corrected:** a De-install COLI is now only generated when the reason actually calls for de-installing (`Deinstall*` or the combined `De-install & Re-Install*`). A standalone Re-Install generates only a Re-Install COLI and — since the unit is already off a truck from an earlier, separate case — starts at Ready to Dispatch immediately rather than On Hold – Awaiting Truck. That hold status is now correctly scoped to only the combined pairing, where the new truck genuinely isn't known yet at case creation.

**Added:**
- A permanently-available seeded unit (in addition to the two seeded installed units) so the standalone Re-Install path is testable on every fresh load without first running a full De-install case.
- Fake how-to docs surfaced **per-COLI** (table column + detail-screen list, reusing the existing checklist-doc naming already defined in §"Checklist docs auto-attach," v1.2) across all three engines — previously this only existed as a single text line on Movement cases.

**Open, not resolved:** Franco reported the "+ New Case → New Unit Order" entry point not working after this fix. The full path was traced and nothing in it was touched by v21 or v21.1 — no logic issue found in the code. Carried as an open item pending Franco's exact repro steps (added to Section 10 above).
