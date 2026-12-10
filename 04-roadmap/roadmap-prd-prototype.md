[prd-and-prototype.md](https://github.com/user-attachments/files/36156357/prd-and-prototype.md)# _(not filled in)_, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** _(not filled in)_

## 1. The Big Picture
- **Vision:** liminate manual end-of-shift data entry by automatically assembling the Daily Report from cached route events and letting drivers review and submit in one tap.
- **Press release:** RouteLogic has launched Smart Daily Report Auto-Fill under its RouteLogic Velocity initiative to eliminate the end-of-shift paperwork bottleneck for frontline drivers. The feature uses local offline caching and deterministic auto-fill to automatically record stops in zero-signal areas, reducing manual double-entry and turning daily reporting into a one-tap submission process. You can read the full analysis at RouteLogic.
- **Success metric:** Daily Report Submission Rate & Task Completion Time — lifting end-of-shift daily report completion from 18% to ≥75% across pilot accounts while cutting reporting time by ≥50% (from 9.7 minutes down to <3.0 minutes, with a target of <30 seconds from review to one-tap submit).
- **Guardrail:** Manager Reporting CSAT (≥4.3 / 5.0, protecting our current 4.5 baseline) & Sync Data Integrity (0% offline report loss or duplicate records)

## 2. The Details
### User stories
- As a Field Operator driving through cellular dead zones, I want my stop arrivals, departures, and completion statuses saved locally in real time, so that an app crash or signal drop never erases my shift data.
### Screens to build
- • AC 2.1: Tapping "End Shift / Daily Report" opens a single-screen summary pre-populated with: Driver ID, Route ID, Shift Start/End Time, Completed Stops vs. Planned Stops, Failed/Skipped Stops, and Total Elapsed Time.
- • AC 2.2: All auto-filled fields are read-only by default; drivers only tap a primary "Confirm & Submit Report" CTA (completed in ≤2 taps from route completion).
- • AC 2.3 (Should Have): If any planned stop has no status logged, highlight that row in amber and require selecting a 1-tap reason chip before enabling submission.
### Functional requirements
- 1. Offline Event Write Latency (<100ms): The mobile app must write every route event (Shift Start, Stop Arrival, Stop Completed/Failed, Shift End) to local encrypted device storage (SQLite / IndexedDB) within 100 milliseconds without requiring an active network connection.
- 2. Crash & Reboot Data Persistence (100% Recovery): If the app crashes, force-closes, or the device reboots mid-route, 100% of locally cached route events and timestamps must restore automatically upon relaunch with zero data loss.
- 3. Deterministic Field Auto-Population (100% Core Fields): Upon tapping End Shift / Daily Report, the system must automatically pre-populate 100% of core fields (Driver ID, Route ID, Shift Start/End Timestamps, Completed vs. Planned Stops, Failed/Skipped Stops, and Total Elapsed Time) from cached route events in <1 second.
- 4. Two-Tap Submission Flow (≤2 Taps): Drivers must be able to review the single-screen report summary and submit it in 2 taps or fewer, with zero mandatory free-text typing.
- 5. Offline Confirmation & Immediate Clock-Out (<500ms): Tapping Confirm & Submit must display a confirmed status ("Report Saved — Ready to Clock Out") within 500 milliseconds regardless of network availability, allowing the driver to close the app immediately.
- 1. Automated Background Sync & Retry (≤60s Reconnect Sync): Any offline-queued report must automatically sync to the Manager Reporting Suite within 60 seconds of network reconnection, retrying failed attempts via exponential backoff (5s, 15s, 60s) until an HTTP 200 acknowledgment is received.
- 2. Idempotent Schema Mapping (0% Duplicates): Every submitted payload must include a unique idempotency key (route_id + driver_id + date) and map 100% of fields to the existing Manager Reporting database schema, guaranteeing 0% duplicate records and zero breaking changes to manager dashboards.
### Smart behaviors (Situation → Outcome)
- • If the driver logs a stop arrival, completion, or failure in a cellular dead zone, then write the event and local device timestamp to encrypted on-device storage within <100ms with zero network dependency.
- • If the app crashes, force-closes, or the device reboots mid-route, then restore the active route state and 100% of cached stop events automatically upon relaunch.
- • If the driver taps End Shift / Daily Report, then auto-populate all core report fields (Driver ID, Route ID, timestamps, stop counts, and elapsed time) from cached events in <1s with zero manual typing.
- • If the driver taps Confirm & Submit while offline, then display "Report Saved — Ready to Clock Out" within <500ms, lock the report to prevent accidental edits, and place the payload in a persistent background sync queue.
- • If cellular or Wi-Fi connectivity is restored after an offline submission, then automatically transmit the queued report within 60s using exponential backoff (5s, 15s, 60s) until an HTTP 200 confirmation is received.
- • If a network flicker or timeout causes a retry of an already-received payload, then deduplicate the submission on the backend using its unique idempotency key (route_id + driver_id + date) so Manager Reporting records zero duplicates.
- • If a driver ends their shift early with unvisited stops remaining, then auto-fill all completed stops, flag remaining stops as Unattempted — Shift Ended, and still allow one-tap submission without blocking clock-out.
- If a device's system clock drifts while offline, then preserve the local device timestamp as the operational event time while logging server-received time separately so delivery timelines remain accurate for managers.
### Technical constraints
- • No Generative AI / LLM APIs: Do not integrate external LLM endpoints (e.g., OpenAI, Gemini) to summarize shifts—use deterministic rule-based mapping from existing route state so auto-fill works offline in <100ms at zero token cost.
- • No New Backend Database Tables or Reporting APIs: Do not build a new reporting microservice or alter the Manager Reporting database schema—map the auto-filled JSON payload directly into the existing report ingestion endpoint to protect our 4.5 Manager Reporting CSAT guardrail.
- • No Heavy On-Device Relational DB Migrations: Do not introduce complex ORM layers or multi-table sync engines (e.g., Realm, Couchbase Mobile)—use lightweight native key-value/local storage (localStorage / IndexedDB / SQLite single-table event log) with simple React state (useState / useReducer) for the active shift view.
- • No Real-Time WebSockets or Live Streaming: Do not maintain persistent socket connections for report syncing—use standard REST POST requests triggered only on explicit submission and browser/OS online reconnect events.
- • No Multi-Device Conflict Resolution Engine: Do not build CRDTs or merge-conflict UIs—lock a shift to a single active driver session (route_id + driver_id + date) with idempotent overwrite protection.
- • No Mobile PDF/CSV Rendering Libraries: Do not bundle client-side PDF generators or file-export dependencies into the mobile app—all formatted exports remain exclusively on the desktop Manager Reporting Suite.
- • No Third-Party Analytics SDKs: Do not add heavy new telemetry libraries—log pilot timing events (report_opened, report_submitted, sync_completed) through the existing lightweight event logger.

## 3. The Logistics
### Features out
- • Retroactive / Multi-Day Report Editing: Drivers can only submit today's active shift on mobile; historical corrections belong in the desktop coordinator/manager portal.
- • Custom Manager Report Templates: Managers already rate Reporting at 4.5 / 5.0; no configurable fields, custom sections, or conditional form builders.
- • Voice-to-Text or Free-Text Shift Narratives: No dictation APIs or open-ended summary text boxes that slow down clock-out.
- • In-App PDF / CSV Export or Email Sharing: Drivers submit directly to the system; exporting remains desktop-only.
- • AI Predictive ETA Recalculations (B7): Excluded (11% driver adoption) to preserve UI speed and offline reliability.
### Edge cases & safety guard
- Edge Case	Expected System Behavior
- Zero-Signal Depot Clock-Out	Driver taps Confirm & Submit offline → app immediately shows "Report Saved — Ready to Clock Out" (<500ms), locks the form, and queues the payload locally until connectivity returns.
- Mid-Route App Crash / Force-Close	App writes every stop event locally in <100ms; upon relaunch, active route state and 100% of logged timestamps restore automatically with zero data loss.
- Network Flicker / Timeout During Sync	Backend uses idempotency key (route_id + driver_id + date) to deduplicate retries (5s, 15s, 60s backoff), guaranteeing 0% duplicate reports in the Manager Suite.
- Partial Route / Early Shift End	Driver ends shift with unvisited stops → system auto-fills all completed stops, marks remaining stops Unattempted — Shift Ended, and allows one-tap submission without blocking clock-out.
- Device Clock Drift Offline	App captures local device timestamp as operational event time and attaches server-received timestamp on sync so delivery timelines aren't distorted by delayed uploads.
- Device Storage Near Capacity	Purge synced local report payloads older than 7 days automatically on successful HTTP 200 confirmation to prevent storage bloat on frontline devices.
### Decision log
- 1. Deterministic Rule-Based Auto-Fill Over Generative AI Summaries
- • Decision: Build auto-fill using local, rule-based mapping from cached route events rather than integrating a generative AI/LLM endpoint to write narrative shift summaries.
- • Rationale: Protects our 4-week pilot timeline (2 engineers), guarantees <100ms offline execution in cellular dead zones without API latency or failure states, and eliminates AI token costs—while still lifting driver reporting completion from 18% to ≥75%.
- 2. Strict Schema Compatibility Over Custom Manager Report Fields
- • Decision: Reject requests from Sales and Account Management to add customizable report fields or new executive metrics, mapping B2 directly into the existing Manager Reporting schema.
- • Rationale: Managers already rate Reporting at 4.5 / 5.0 CSAT (our primary guardrail). Freezing the backend schema avoids database migrations, prevents scope creep, and keeps 100% of engineering focus on eliminating the driver's 9.7-minute manual reporting bottleneck.
### Evals
- • Eval 1 — Airplane Mode Endurance Test: Complete a simulated 15-stop route entirely in Airplane Mode, force-kill the app twice mid-route, submit the Daily Report offline, and restore Wi-Fi → verify 100% of timestamps/stops match and sync completes within ≤60s.
- • Eval 2 — Idempotency Stress Test: Replay the same POST report payload 10 times simultaneously under simulated packet loss → verify exactly 1 record exists in the Manager Reporting database.
- • Eval 3 — Speed & Tap Benchmark: Time 5 test runs from tapping End Shift to Confirmed Submission → verify ≤2 taps and <30 seconds total task duration (vs. 9.7 min baseline).
- • Eval 4 — Schema Regression Eval: Ingest 20 pilot auto-filled reports into the staging Manager Reporting Suite → verify zero broken charts, null-field errors, or export failures (4.5 Manager CSAT guardrail).

## MoSCoW scope
- **Must:** B2 · Smart Daily Report Auto-Fill; less work for driver
- **Should:** B6 · Driver Alert Notifications; importent for efficiancy
- **Could:** B1 · One-Click Compliance Checklist; less work for driver
- **Won't (now):** B3 · Shift Handoff Wizard; efficiency for driver

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._

_____

## PRD snippets

_The key elements of your simplified PRD._
<img width="1289" height="684" alt="image" src="https://github.com/user-attachments/assets/67117a85-993d-466c-86ea-f1269b42f55d" />

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._
<img width="1220" height="1022" alt="image" src="https://github.com/user-attachments/assets/a8d02aa0-cd1b-4ea5-829a-0af9cd1842f6" />

_[screenshot or link to your prototype]_
file:///C:/Users/MOKR/Downloads/routelogic-velocity-prototype-v2.html
