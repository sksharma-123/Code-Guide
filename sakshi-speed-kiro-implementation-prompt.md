# TASK FOR KIRO: Implement the Sakshi Speed Fix (Moderate Plan)

You are working in my existing local Windows web app. It is a team room with two AI assistants: Saathi (developer) and Sakshi (tester). I am the lead; I approve the implementation plan and the testing plan. The app uses kiro-cli on the client system.

## Your instructions

1. **First inspect the existing codebase.** Understand the current Sakshi testing flow, browser automation, screenshot handling, image annotation, AI calls, document generation, settings, and UI. Do not assume the tech stack, file names, or libraries — discover them from the code.
2. **Before writing code, present your implementation plan** mapping each phase below to the actual files/modules you will change, any new files you will add, any new dependencies you propose (with justification), and the risks you see. Wait for my approval of that plan before implementing.
3. **Implement phase by phase, in order.** After each phase: run the relevant tests/build, demonstrate the acceptance check for that phase, report timing numbers where applicable, and stop for my review before starting the next phase. Do not implement all phases in one go.
4. **Preserve existing behavior and output format.** The testing document format must stay the same. Keep the current serial flow available behind a feature flag (`sakshi.fastMode` or the app's existing settings mechanism) as a safe fallback.
5. **Do not rewrite the app.** Make moderate, targeted changes. Reuse existing libraries and patterns wherever possible; justify any new dependency.
6. **Do not add a Lead/Saarathi agent, auto-approval, or per-scenario capture/annotation/description sub-agents.** Those are explicitly out of scope for this task.
7. **Measure, don't claim.** Every speed improvement must be shown with before/after timing numbers from the Phase 0 instrumentation.
8. If something in this spec conflicts with how the codebase actually works, stop and tell me the conflict with your recommended adjustment instead of silently doing something different.

## Specification

# Sakshi Speed Fix — Moderate Implementation Plan

**Context:** Sakshi is the tester agent in Saurav's local Windows web app (team room with Saathi the developer; Saurav is the lead and approves the implementation plan and the testing plan). The app uses kiro-cli on the client system.

**Problem:** Sakshi tests in a browser. For every step of each scenario she takes a snapshot, analyzes it with AI, edits/annotates the image with details, and saves it — serially, step by step, scenario by scenario. Only after all of that does she generate the testing document. This is the main slowness in the app.

**Goal of this plan:** Make Sakshi much faster with moderate, low-risk changes inside the current app. No rewrite. No Saarathi (Lead agent) yet — that belongs to the separate, more powerful new-app plan (Saarathi + Saathi + Sakshi) to be created later.

**Design principle:** Separate *testing* from *evidence preparation*. Testing should be fast and deterministic; screenshots, annotation, descriptions, and document generation should happen in a background pipeline, mostly without AI calls.

---

## Target outcomes (measure, don't assume)

Record a baseline first (Phase 0), then aim for:

1. Total time for N independent scenarios approaches the time of the **slowest single scenario** (+ small overhead), instead of the sum of all scenarios.
2. **Zero AI calls for image annotation** (programmatic annotation from element coordinates).
3. AI analysis only for failures, visual/layout checks, and ambiguous screens — not for every step.
4. One batched AI call per scenario for step descriptions (or zero, if template text is enough), instead of one per image.
5. Testing document mostly assembled *during* the run, so document generation at the end is a short finalization step.
6. Re-test after a fix runs only failed + impacted scenarios, not the full set.

---

## Phase 0 — Instrument and baseline (do this first)

Add timing logs around each stage so speed claims are based on data:

- Per scenario: start/end time, number of steps, pass/fail.
- Per step: browser action time, snapshot time, AI analysis time, image edit time, save time.
- Per run: total time, document generation time, number of AI calls.

Run one typical task (ideally 4–6 scenarios) and save the baseline numbers in the run folder as `baseline.json`. Every later phase is compared against this.

**Deliverable:** a simple timing report shown in the team room after each run (scenario-wise and stage-wise).

---

## Phase 1 — Evidence pipeline (biggest single win, no parallelism yet)

### 1.1 Verify with the browser, not with vision

For most steps, replace AI screenshot analysis with deterministic browser checks:

- Element visible / hidden / enabled
- Expected text present
- URL or route changed as expected
- Input value saved / form submitted
- API response status and key fields (where accessible)
- Toast / success / error message text

Use AI visual analysis only when:
- A deterministic check fails (to explain what is on screen), or
- The step is explicitly a visual/layout check, or
- The screen state is ambiguous.

### 1.2 Capture raw evidence + metadata, annotate later

During the run, Sakshi only saves:

- Raw screenshot (compressed, e.g. JPEG quality ~80 or scaled PNG)
- A metadata record per step (JSON), for example:

```json
{
  "runId": "2026-12-25-task-123",
  "scenarioId": "S3",
  "stepId": "S3-04",
  "stepTitle": "Submit the form",
  "action": "click",
  "target": { "selector": "#submitBtn", "x": 812, "y": 640, "width": 140, "height": 40 },
  "expected": "Success message is shown",
  "actual": "Success message shown: 'Saved successfully'",
  "status": "passed",
  "screenshot": "S3/step-04-raw.jpg",
  "buildVersion": "<jenkins build / commit>",
  "timestamp": "2026-12-25T10:15:30+05:30",
  "durationMs": 1240
}
```

Important: store the target element's bounding box and the device pixel ratio / viewport size, so annotation coordinates line up with the screenshot.

### 1.3 Programmatic annotation worker

A background worker (1–2 workers, simple in-process queue) pulls metadata records and produces annotated images using an image library (e.g. Node canvas / sharp / Jimp, or Python Pillow — whichever fits the app):

- Draw a box around the target element
- Add step number and short label
- Add pass/fail color coding
- Save as `step-04-annotated.jpg`

No AI image editing. This should take milliseconds per image and look consistent every time.

### 1.4 Batched descriptions

- Default step description comes from the template: step title + action + expected + actual (already in metadata).
- If richer descriptions are needed, send **one AI call per scenario** with all its step metadata (not images) and get all descriptions back together.
- AI image analysis remains only for failed steps.

### 1.5 Incremental document assembly

- Build each scenario's document section as soon as that scenario finishes (using annotated images as they become ready).
- At run end, only add the summary page: totals, pass/fail counts, build version, failure list, re-test history.
- Generate the document from a template filled with metadata; use AI once at the end for the summary / bug descriptions if needed.

**Phase 1 acceptance check:** Same scenarios produce the same quality testing document, with annotation AI calls = 0 and per-step AI analysis removed for passed steps. Compare total time vs baseline.

---

## Phase 2 — Parallel scenario workers

### 2.1 Sakshi as orchestrator + scenario workers

- Sakshi (main) splits the approved testing plan into scenarios and puts them in a queue.
- Scenario workers (Sakshi-1 … Sakshi-N) each take one scenario and run it end to end.
- Default concurrency: **3**. Make it a setting (1–5). Raise to 5 only after measuring CPU/RAM and kiro-cli response time on the client system.
- Each worker gets its own browser context/profile (separate user-data-dir) so logins, cookies, and storage do not clash.
- Reuse the browser/session within a worker across its steps; do not reopen/login per step or per scenario unless required.

### 2.2 Test-data isolation (mandatory for parallelism)

Parallel scenarios must not interfere with each other:

- Unique test data per scenario: unique names/IDs with a scenario prefix (e.g. `S3_<timestamp>_...`), or separate test users where possible.
- Scenarios that genuinely depend on an earlier scenario are marked dependent and run in sequence (dependency field in the testing plan); only independent scenarios run in parallel.
- Cleanup or clearly mark created data so re-runs do not collide.

### 2.3 Shared evidence pipeline

Do **not** create capture/annotation/description sub-agents per scenario (5 scenarios × 3 sub-agents = too many model calls contending with each other). Instead:

- Capture: done by the scenario worker itself (cheap).
- Annotation: shared background worker pool (Phase 1.3).
- Description: one batched call per finished scenario (Phase 1.4).
- Document: assembled section by section as scenarios complete.

### 2.4 Build freeze during a run

- All scenarios in one run test the **same build version**. Record it in every metadata record.
- If a scenario fails, it goes to the failure queue (Phase 3). Saathi does **not** fix/deploy mid-run, otherwise the remaining scenarios' evidence becomes invalid.

### 2.5 Progress UI

Show in the team room, live:

- Each worker: scenario name, current step, elapsed time
- Queue: waiting / running / passed / failed counts
- A simple progress bar per scenario and for the run

**Phase 2 acceptance check:** 5 independent scenarios finish in roughly the slowest scenario's time (+ overhead), with no data collisions and no session clashes. Compare CPU/RAM and AI response times at concurrency 3 vs 5 before choosing the default.

---

## Phase 3 — Failure queue, fix loop, and smart re-test

### 3.1 Failure packet

When a scenario fails, Sakshi creates a failure packet instead of stopping everything:

- Scenario + step, expected vs actual
- Annotated screenshot of the failure step
- Console errors and failed network requests (if captured)
- Test data used, build version, timestamp
- Failure classification (see 3.2)

Passed scenarios finish normally and are locked for that run.

### 3.2 Classify before sending to Saathi

- **Product bug** → goes to Saathi.
- **Test-data / environment issue** → fix data/environment and retry; do not send to Saathi as a code bug.
- **Flaky / timing** → one automatic retry of that scenario before declaring failure.

### 3.3 Group by root cause

If multiple scenarios fail from the same API/component/error, group them into **one bug** with multiple affected scenarios. Saathi fixes once, not three times.

### 3.4 Fix and re-test loop

1. Run finishes: passed scenarios done; failed scenarios grouped and classified.
2. Saathi receives the grouped failure packets, fixes, pushes, runs the Jenkins build, and deploys.
3. Sakshi re-tests **only** the failed scenarios, plus any passed scenario that touches the same component Saathi changed (quick regression check).
4. Repeat if needed, with a **loop limit of 2–3 fix cycles** per scenario; after that, escalate to Saurav with the full history instead of looping forever.
5. Final document shows the honest history: passed in run 1; failed → fixed → passed in run 2; build version for each run. This is stronger evidence than a single clean run.

**Phase 3 acceptance check:** A run with injected/known failures completes passed scenarios without waiting, sends grouped failure packets to Saathi, and re-tests only failed + impacted scenarios after deploy.

---

## Phase 4 — Settings, fallback, and rollout

- Feature flag: `sakshi.fastMode` (on/off). Off = today's serial behavior (safe fallback).
- Settings: concurrency (default 3), screenshot quality/scale, AI analysis mode (failures-only vs every step), retry count for flaky scenarios.
- Roll out in order: Phase 1 first (biggest win, lowest risk), then Phase 2 at concurrency 2 → 3 → 5 with measurements, then Phase 3.
- Keep the old serial path until fast mode has passed several real tasks.

---

## Suggested implementation order for Saathi

1. Timing instrumentation + baseline report (Phase 0)
2. Metadata record + raw capture; stop inline AI analysis/annotation (Phase 1.1–1.2)
3. Programmatic annotation worker (Phase 1.3)
4. Template descriptions + batched AI description per scenario (Phase 1.4)
5. Incremental document assembly (Phase 1.5)
6. Scenario queue + workers with isolated browser profiles (Phase 2.1)
7. Test-data isolation rules + dependency marking (Phase 2.2)
8. Progress UI (Phase 2.5)
9. Failure packets + classification + grouping (Phase 3.1–3.3)
10. Re-test-only-failed loop with loop limit and escalation (Phase 3.4)
11. Settings + feature flag + fallback (Phase 4)

Each step should be implemented, tested by Sakshi herself on a sample task, and compared against the baseline before moving to the next.

---

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Parallel scenarios clash on shared data/user | Unique data per scenario, separate users where possible, dependency marking |
| Client system slows down with many browsers | Start at concurrency 3, measure, make it configurable |
| kiro-cli / model calls queue up and negate parallelism | Fewer AI calls (Phase 1) before parallelism (Phase 2); batched descriptions |
| Annotated image coordinates misalign | Store bounding box + viewport + device pixel ratio with every screenshot |
| Fix deployed mid-run invalidates evidence | Build freeze per run; fixes only between runs |
| Same scenario loops forever between Saathi and Sakshi | Loop limit 2–3, then escalate to Saurav with history |
| Fast mode breaks existing document format | Keep document template/format identical; only change how evidence is produced |

---

## Explicitly out of scope for this moderate plan

- Saarathi (Lead agent) — part of the separate new-app plan.
- Per-scenario capture/annotation/description sub-agents — replaced by the shared pipeline above.
- Auto-approval of implementation/testing plans — Saurav remains the approver.
- Rewriting the app or changing Saathi's role.
- Giving these new functionalities to all users — rollout/edition decisions stay with Saurav.

---

## Next step after this plan

Create the separate, detailed, more powerful plan for the **new dedicated app**: a proper team of **Saarathi (Lead) + Saathi (Developer) + Sakshi (Tester)**, connecting to the existing app/project, with controlled access so the new power stays under Saurav's control.
