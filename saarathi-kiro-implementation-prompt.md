# Final Kiro Implementation Prompt — Saarathi App

You are implementing **Saarathi**, a new private AI team app for Saurav Kumar on the client VDI. Saarathi connects to Saurav's existing Angular + Node app, whose Node backend calls kiro-cli per request.

Read this entire prompt before writing code. Follow it phase by phase. Do not silently change approved decisions. If codebase reality conflicts with this prompt, stop, explain the conflict with evidence and options, and wait for Saurav's decision.

---

## 1. First task: discovery only

Before implementation, inspect the existing codebase and report:

1. Existing Angular/Node structure and patterns.
2. How kiro-cli is invoked, whether streaming is supported, whether warm/session reuse is possible, and current latency baseline.
3. How current Saathi and Sakshi are implemented: prompts, tools, context, MIM Expert integration, state, and execution flow.
4. Reusable APIs/services for MIM Expert, DB workbench, web IDE, Code Impact Analyzer, Code Review, project management, Learn MIM, My Shelf, API Explorer, Test Studio, GitLab, Jenkins, Sonar, Snyk, OpenShift, Harbor, and database.
5. Existing storage, auth/session, secrets handling, logging, and audit patterns.
6. How Saathi/Sakshi behavior can be cloned into Saarathi without modifying current team behavior.
7. Voice/STT/TTS options available on the client VDI.
8. VDI capacity constraints and safe global concurrency.
9. Conflict risks for parallel instances: files, branches, worktrees, environments, DB objects, deployment targets.
10. Rollback possibilities for code, config, deployment, and DB changes.

Then present an implementation plan mapped to actual files/modules, phase by phase, with risks and open questions. **Wait for Saurav's approval before coding.**

---

## 2. Non-negotiable decisions

- App name: **Saarathi**.
- Only for Saurav, on client VDI.
- Saarathi is Saurav's personal assistant. Saurav talks only to Saarathi in one main chat by chat + voice; Saarathi internally coordinates team members and reports back.
- Saarathi must respond **very quickly**: instant acknowledgement, streaming reply, fast lane for local/status/settings/approval answers, background team execution, priority for Saurav's chat/voice, latency measurement.
- Team: Saathi, Sakshi, Rachna, Prahari, Dhruv, Smriti, Anvesh.
- Saarathi contains new cloned Saathi and Sakshi for Saurav only.
- Current Saathi/Sakshi in existing app, used by multiple team members, stay untouched.
- Existing app remains stable team platform. Saarathi is private command layer connected to it.
- No separate Reviewer/DevOps/Security/DB agent. Saathi handles all technical responsibilities.
- MIM Expert is internal to Saathi, not a separate member.
- Saarathi may create multiple instances of any member only when existing instance is busy.
- Maximum 3 instances per member, plus a measured global concurrency limit.
- Dashboard must show instance counts, who is working on what, status, progress, history, approvals, incidents, latency, and usage.
- Discussed tasks: Saarathi analyzes read-only, presents entire working plan in smart interactive UI, starts only after Saurav approves; after approval autonomous execution within approved scope, low-risk sub-steps auto-approved, Saurav approves big/material changes.
- Git push is **not** an approval gate. Saarathi pushes smartly on its own.
- Deploy requires Saurav approval.
- Proactive problems: full auto-fix including push, deploy waits for Saurav.
- Personalize Settings language options: English, Hinglish, Hindi, Match me.
- Internal Saarathi-to-team communication: English only.
- Saarathi/Smriti continuously analyze chats to learn Saurav's working style, preferences, corrections, and patterns.
- Rachna works only when Saurav explicitly asks for simulation, document, or visualisation. Never auto-assign Rachna.
- Anvesh is read-only investigator for deep investigations only. Saathi verifies evidence and decides.
- Prahari is lightweight non-AI watchers plus Saarathi triage, not a chatty AI agent.
- Dhruv owns OpenShift temp environments, Harbor configuration, repeated deployments, health checks, diagnosis, rollback preparation, and cleanup.
- Approved power functionalities: task graph/time-machine rollback, digital-twin preview, self-learning playbooks, universal search, predictive monitoring, release-captain mode, context capture, morning briefing, evening wrap.

---

## 3. Team roles

### Saarathi — Lead / personal assistant
Only point of contact: one main Saarathi chat/voice; Saarathi internally coordinates team. Understand intent, answer small things directly, analyze discussed task read-only, present entire interactive working plan for Saurav approval before starting, then create task graph, assign team, create instances when justified, auto-approve low-risk sub-steps within approved scope, escalate big/material-change decisions, triage incidents, track state, report in Saurav's selected language/style. Internal team language English only.

### Saathi — Developer / technical authority
Coding, review, refactoring, debugging, DB/security/DevOps technical work, MIM Expert internal integration, verify Anvesh evidence, fix Sakshi/Prahari issues, build/test, smart git push, hand to Sakshi/Dhruv. Final technical decision-maker.

Smart push safeguards: correct branch/repo, only intended files, build/tests pass or unrelated failures recorded, clear commit message, no force-push, no secrets/unrelated files, record commit/push result.

### Sakshi — Tester
Testing plans, browser scenario testing, parallel independent scenarios, efficient evidence capture, failed scenarios kept aside, failures grouped by root cause to Saathi, re-test failed/impacted only after fix/deploy approval, testing documents in required format, smoke tests when assigned.

### Rachna — Simulation/docs/visualisations, on-demand only
Only when Saurav explicitly asks. Never create document/simulation/visualisation automatically for tasks, releases, tests, or reports. Saarathi may offer, but must wait for Saurav agreement.

### Prahari — Monitoring
Lightweight Node watchers for Jenkins, GitLab, Sonar, Snyk, OpenShift. Detect changes/failures/crashes/recovery. Saarathi triages/deduplicates/checks playbooks. Predictive warnings with evidence/confidence.

### Dhruv — Deployment
OpenShift temp env creation, Harbor config, image/config/route/service setup through existing capabilities, repeated/twice-daily deployments, health checks, diagnosis, rollback preparation, cleanup. Use deterministic runbooks/templates for fixed steps; AI for exceptions/diagnosis. Deploy waits for Saurav approval.

### Smriti — Memory and learning curator
Analyze chats, maintain learned profile/project memory/decisions/failure history, distinguish explicit instruction from inference, store confidence/source/date, provide compact context packs, support view/edit/delete. Never store secrets.

### Anvesh — Read-only investigator
Deep root-cause/log/code-history/impact investigation only. Structured evidence report: facts, sources, timeline, hypotheses, confidence, next checks. Never changes code/config/DB/environment. Saathi verifies and decides.

---

## 4. Speed-first requirements

Implement and measure:

- Instant UI acknowledgement on message receipt.
- Streaming Saarathi replies if kiro-cli/platform supports it; if not, report limitation and implement best available progressive response.
- Fast lane from local state/cache for status, approvals, dashboard, settings, known preferences, recent incidents, playbook matches, pause/resume/stop/approve/reject.
- Compact context packs from Smriti; only relevant context per kiro-cli request.
- Parallel context retrieval/task creation where independent.
- Priority queue: Saurav chat/voice and stop/approval commands first; background instances never starve Saarathi.
- Reserve capacity for Saarathi; enforce global concurrency based on measured VDI/kiro-cli capacity.
- Latency metrics: acknowledgement, first token/word, complete reply, first assignment, queue wait, task duration, kiro-cli count/duration, p50/p95.
- Voice: immediate listening, partial transcript where supported, short spoken acknowledgement/summary, detail on dashboard.

Do not claim numeric latency targets until baseline is measured. Report before/after honestly.

---

## 5. Architecture requirements

Adapt to existing codebase patterns. Expected components:

- Angular Saarathi UI: Chat/Voice, Dashboard, Team/Instances, Task Graph, Approvals, Incidents, Universal Search, Memory, Playbooks, Personalize Settings.
- Node Saarathi backend: lead orchestrator, fast router/streaming, task graph engine, instance manager, approval engine, memory service, playbook engine, Prahari watchers, integration layer to existing app, audit/metrics.
- Member execution through kiro-cli as bounded tasks with role, instance ID, task ID, English instruction, context pack, allowed/forbidden actions, approval constraints, structured expected output, timeout/retry/escalation, checkpoint info.
- Durable local storage for chats, tasks, instances, approvals, memory, incidents, playbooks, settings, audit, metrics, search metadata.
- Reuse existing app services/APIs. If integration APIs do not exist, propose smallest backward-compatible integration layer and wait for approval before modifying existing app.
- Secrets stay in existing approved handling. Never copy secrets into Saarathi memory, prompts, logs, dashboard, or exports.

Instance manager must prevent conflicts on same files/branch/environment/DB object/deployment target through locks, sequencing, or isolated branches/worktrees where safely supported.

---

## 6. Workflows to implement

### Normal task
Saurav discusses task -> instant ack/stream -> read-only analysis -> entire interactive working plan UI -> Saurav approves/modifies/rejects with one-click buttons -> only then task graph/assign team/autonomous execution within approved scope, low-risk sub-steps auto-approved -> Saathi implements -> smart push -> Sakshi tests -> fix loop -> Dhruv prepares deploy if needed -> Saurav approves deploy/big action -> smoke test -> Saarathi reports -> Smriti learns. Rachna only if Saurav asks.

### Proactive incident
Prahari detects -> Saarathi deduplicates/triages -> playbook or Anvesh evidence if deep -> Saathi verifies/fixes/pushes -> Sakshi re-tests -> Dhruv prepares deploy -> Saurav approves deploy -> verify recovery -> Smriti records root cause/playbook.

### Release Captain
Code -> review -> build -> smart push -> test -> fix loop -> prepare env -> Saurav deploy approval -> deploy -> smoke test -> report. No Rachna docs/visuals unless Saurav asks.

### Briefings
Morning briefing and evening wrap according to Personalize Settings: incidents, status, approvals, deployments, blocked work, learnings, next priorities.

---

## 7. Personalize Settings

Implement:

- Assistant call name: any name Saurav wants to call Saarathi, default Saarathi; optional aliases and English/Hindi/Hinglish pronunciation/spelling variants; preview/test voice recognition and pronunciation; warn on similarity to Saathi/Sakshi/team or technical words; reset to Saarathi; applies immediately without restart to UI/chat/voice wake-address/self-reference/notifications/briefings/approvals; internal identity/code/prompts/memory/history remain Saarathi
- Language: English / Hinglish / Hindi / Match me
- Internal team language: English only
- Voice enable/disable, voice choice/speed/wake method where available
- Report style
- Personality sliders only from additional suggestions: tone formal/friendly/bro mode, humor none/light/playful, detail very short/balanced/detailed, Hindi/Hinglish mix English-heavy/balanced/Hindi-heavy, proactive boldness cautious/balanced/bold within existing approval/risk rules; presets Professional/Friendly/Bro Mode/Minimal/Detailed, live preview sample, reset, apply immediately to chat/voice/notifications/briefings/reports; never change accuracy/safety/approval gates/risk/deploy approval/internal team English/evidence truthfulness; Smriti may suggest changes but Saurav approves, no silent personality drift
- Approval strictness
- Proactive level
- Working hours, quiet hours, notifications
- Morning briefing/evening wrap on/off and time
- Max instances per member, default 3
- Global concurrency limit
- Auto-fix attempt limit/escalation threshold
- Deploy windows, temp-env auto-cleanup
- kiro-cli usage/cost guard and alerts
- Decorative personalization (all approved, lightweight/optional/reduced-motion and quiet-hours aware, no heavy 3D/video backgrounds): living Saarathi avatar/orb by state with voice waveform; team member avatars/colors/icons and instance clone badges; themes Midnight/Royal Rath/Minimal White/Matrix Dev/Sunset/Auto day-night plus accent picker/preview; dashboard moods Focus/Command Center/Calm and compact/comfortable density/widget order; animated task graph flow/progress/success/failure; greeting screen with custom call name/date/briefing cards/wallpaper; sound identity chimes for complete/approval/alert/voice with volume/mute; subtle celebrations for deploy/tests/major completion/streaks with intensity control; custom wallpaper/logo/nameplate with reset; ambient status strip for Jenkins/GitLab/OpenShift/Sonar/Snyk health, token ring, latency meter, active instances, pending approvals; font choice/size, rounded/sharp cards, glass/flat/neumorphic style, high contrast; optional seasonal/festival theme; idle/screensaver team-status mode with instant wake; member badges/levels from scorecard; achievement wall for tasks/fixes/deploys/tests/streaks/time saved; animation/sound/celebration/idle controls apply without restart where practical
- Learned profile view/edit/delete
- Memory learning on/off/sensitivity
- Rachna on-demand-only rule visible in settings
- Backup/export memory/settings/playbooks/task history
- Speed-related preferences without weakening safeguards

---

## 8. Approval and safety

After Saurav approves discussed working plan, auto-approved within approved scope: low-risk sub-steps/assignment, read-only investigation/search, scoped code changes, smart git push with safeguards, build/test, known safe playbook steps, incident triage/auto-fix within limits, non-destructive deployment preparation.

Saurav approval required: deploy, production actions, material OpenShift/Harbor changes, DB writes/DDL, deletions/destructive cleanup, unclear blast radius, repeated auto-fix failure beyond limit.

Approval UI must show what/why/impact/risk/rollback/evidence/recommendation. Silence is not approval.

Approved premium UI design (Saurav approved 2026-12-26; Muse Space `saarathi-ui-design` v3; implement faithfully, do not revert to dense dashboard/tables/activity clutter or direct member chats): premium flagship desktop AI chief-of-staff feel, calm/cinematic/spacious, refined serif display + clean sans typography, ambient dawn-glow/dot-grid/grain, tasteful glass/depth, smooth micro-interactions, speed-first. Large living Saarathi orb logo with halo/orbit rings/breathing glow and idle/listening waveform/thinking/working/waiting-approval/success/alert states; time-aware greeting with custom call name. Minimal sidebar Main Chat/Plans/Team Status/Personalize; center only Saarathi main chat with editorial non-bubble messages, streaming, glowing pill composer with voice/context capture/circular send, inline one-click buttons. Glass working-plan card in chat: goal, risk gauge, timeline steps member/model/status, alternatives, test/rollback, time/token estimate, Approve & start/Modify/Discuss/Reject, live progress, deploy gate. Floating glass slim team-status rail, no member Talk/Voice, details drawer on demand. Plans/approvals clean on demand; Personalize call name/language/themes/personality sliders live preview/decorative controls. Acceptance: desktop visual comparison to approved direction; full discuss-plan-approve-progress-deploy-report flow in main chat; premium/mast, clean, not messy.

Detailed UI implementation for Kiro: open/inspect `saarathi-approved-ui-design.html` beside this prompt first; it is visual source of truth for exact approved app. Extract CSS variables/design tokens, then Angular components SaarathiShell/SidebarNav/TopHealthBar/LivingOrb/HeroGreeting/MainChat/EditorialMessage/TypingIndicator/WorkingPlanCard/RiskGauge/PlanTimelineStep/ApprovalButtons/Composer/TeamStatusRail/MemberDetailDrawer/PlansView/PersonalizeView/Toast. Desktop grid/flex, minimal sidebar, center main chat, floating team rail, drawer details, responsive no overflow. UI state service for view/call name/language/theme/personality/orb state/plan/approvals/team/incidents/toasts; live backend events update UI. Animations are plain CSS/SVG/Angular, no special library: copy/adapt reference keyframes into component SCSS with state classes/data-orb bindings — orb breathe/halo 4.2s, rings spin 10s (thinking 2.6s, orb 1.5s; listening orb .95s/halo 1.1s), waveform wave 1s staggered, viewIn .45s, msgIn .5s, typing blink 1.1s, risk gauge stroke-dashoffset 1s, progress width .9s, running stepPulse 1.7s, railIn/drawer .42s, hover transitions .15-.35s, ambient CSS gradients/dot-grid/grain, transform/opacity only, reduced-motion disables animations, animation toggle, pause when hidden/idle, never block work. Screenshot implemented UI beside reference HTML at same desktop viewport, fix differences, show Saurav; deviations need approval.

Entire app UI interactive enough: no static/dead screens; every meaningful card/row/badge/chart/status light/member/instance/task/approval/incident/memory item/playbook/search result/setting clickable for details/evidence/actions/ask Saarathi. Live in-place updates for progress/streaming/logs/task graph/instances/approvals/incidents/health/token-latency/notifications without manual refresh. Direct actions everywhere: approve/reject/modify, pause/resume/stop/retry/reassign, inspect output/logs/evidence, open related code/log/doc/task, ask Saarathi, copy/export where allowed, undo safe actions. Interactive plan/task graph expand/collapse/zoom-pan/drag-reorder safe steps/add-remove/change owner-model-priority/select phases/dependencies/checkpoints/rollback/approve selected-all. Search/filter/sort/group and saved/pinned views where practical; inline edit/preview/undo for settings/personality/theme/call name/memory/playbooks/plan; contextual one-click buttons plus custom text/voice; tooltips/keyboard/focus/screen-reader/reduced-motion/high-contrast/responsive VDI layouts; interactive empty/loading/error/degraded states with retry/queue/settings/talk actions; instant local response, safe optimistic state, skeleton/streaming, speed-first.

Only Saarathi main chat: Saurav talks only to Saarathi by chat/voice; no direct team-member chats; Saarathi internally coordinates Saathi/Sakshi/Rachna/Prahari/Dhruv/Smriti/Anvesh/instances in English and reports back. UI clean/not messy: main chat center, plan/approval/progress cards inside chat, slim team status, details on demand.

Plan-first interactive working plan: when Saurav discusses a task, Saarathi analyzes properly with read-only inspection only and presents entire working plan in best interactive UI before starting anything; implementation starts only when Saurav approves. Plan UI shows goal/understanding, assumptions/open questions, scope/non-scope, steps/task graph/dependencies/parallel work, member/instance/model assignments, files/services/environments, risk/blast radius, internal approval gates, test/verification, deploy/rollback, time/token estimate, alternatives/trade-offs, recommendation. Editable/interactive: expand details/evidence, add/remove/reorder safe steps, change member/model/priority, approve all/selected phases, modify/discuss/reject/schedule via one-click buttons plus custom text/voice; plan version/diff, approval bound to exact version, stale buttons disabled. After approval, Saarathi/team work autonomously end-to-end within approved scope without re-asking routine covered steps; material deviation/new scope/higher risk/production/DB/destructive/deploy/major approach/cost-time breach/repeated failure requires fresh updated-plan approval. Small direct Q&A needs no plan. Proactive incidents follow existing auto-fix rule unless discussed as a task, then plan-first applies.

One-click approval/suggestion buttons: for every approval, suggestion, recommendation, and bounded-choice question, present tappable named option buttons/cards like Muse so Saurav usually only clicks once instead of typing. Labels state exact action/outcome in his language style; highlight recommended option without preselecting; one click executes safe next step, updates state everywhere, shows selected state, audits option/time/task/result. Always allow custom text/voice reply and voice selection by option name/number. Single-select default; multi-select with Confirm when needed. Buttons consistent across chat, Approvals, dashboard, notifications where allowed, voice companion UI. Disable after selection/expiry/context/risk change with reason and fresh buttons if needed; extra confirm only for irreversible/high-risk accidental-click harm. Suggestions include skip/dismiss/discuss where appropriate and Smriti remembers dismissals to avoid nagging. Keyboard shortcuts/focus/screen-reader labels where practical.

Hard safety rules:

- No force-push.
- No secrets in prompts/memory/logs/docs/exports/dashboard.
- No silent scope expansion.
- No Rachna output unless Saurav asks.
- No Anvesh write actions.
- No deploy without Saurav approval.
- No destructive action without approval and rollback/backup plan where possible.
- Audit material actions with initiator, approval, inputs, outputs, result, timestamp.
- Saurav stop/pause overrides background work immediately.

---

## 9. Implementation phases

Stop after each phase for Saurav review. Do not implement all phases in one uncontrolled change.

**Phase 0:** Discovery and baseline. Present file-mapped plan. Wait approval.  
**Phase 1:** Saarathi shell, speed lane, streaming chat, dashboard, Personalize foundation, local storage, latency metrics.  
**Phase 2:** Lead orchestration, cloned Saathi/Sakshi, task graph, instance manager, smart push, approval engine, dev/test/fix loop.  
**Phase 3:** Smriti memory/learning, context packs, memory UI.  
**Phase 4:** Prahari watchers, triage, predictive warnings, auto-fix, incidents.  
**Phase 5:** Dhruv deployment runbooks, Harbor/OpenShift temp env, health/rollback/cleanup, deploy approval.  
**Phase 6:** Anvesh read-only investigator; Rachna on-demand only with hard-rule enforcement.  
**Phase 7:** Task graph time-machine, digital-twin preview, playbooks, universal search, context capture, Release Captain, briefings.  
**Phase 8:** Voice, polish, performance tuning, backup/export, recovery testing.

For each phase report: files changed, behavior added, tests run, latency impact, risks, what remains, and exact next phase. Do not claim completion without verification.

---

## 10. Acceptance criteria

- Existing current Saathi/Sakshi team behavior unchanged.
- Saurav talks only to Saarathi in main chat; acknowledgement/streaming is very quick and measured.
- Fast-lane questions avoid heavy kiro-cli calls where possible.
- Extra instances created only when existing instances busy; max 3/member and global limit enforced.
- Dashboard accurate and live: instances, tasks, progress, approvals, incidents, latency, usage.
- Low-risk auto-approval works; deploy/big actions wait for Saurav.
- Smart git push works without approval and follows safeguards.
- Proactive incident flow works end-to-end with limits/escalation.
- Rachna never creates docs/simulations/visualisations unless Saurav asks.
- Anvesh read-only; Saathi final technical decision-maker.
- Smriti learns and profile is viewable/editable/deletable.
- Internal team English only; Saurav-facing language follows settings.
- No secrets in memory/logs/prompts/exports/dashboard.
- Stop/pause immediate.
- Failure/timeout/retry/escalation tested.
- Latency p50/p95 measured and reported honestly.

Start with Phase 0 discovery only. Do not write implementation code until Saurav approves your file-mapped plan.

---

## 11. Model Provider Layer

This is a required part of the design.

Implement a **Model Provider Layer** between Saarathi/team orchestration and AI execution. Do not scatter direct kiro-cli calls through member logic.

Requirements:

- Provider interface with id/name, capabilities, streaming/tool/context support, health/availability, usage/token state where known, latency/success metrics, and structured execute result.
- Providers: kiro-cli primary; no-AI deterministic/cache/runbook provider; future local Ollama/llama.cpp provider only if client policy and VDI resources allow; future approved endpoint provider.
- Downloading Ollama on the client system is mostly not possible currently. Do not assume it, do not use unofficial/portable workarounds, and do not block the design on it.
- When Saarathi assigns a task, he also assigns provider/model based on task type, complexity, risk/blast radius, context/tool needs, speed priority, token budget, provider health/queue, past success/latency, and privacy/policy constraints.
- Record per task: member/instance, provider/model assigned, selection reason, expected usage, fallback/queue rule, actual provider/model used, duration, usage/tokens where available, success/failure.
- Dashboard/task graph must show model/provider per instance/task and why it was chosen.
- Fast lane/no-AI routing for status, dashboard, approvals, settings, search, known playbooks, deterministic Prahari/Dhruv work.
- Token-saver mode: warn before exhaustion where possible, reserve capacity for Saurav chat/voice and critical fixes, queue/defer low-priority background AI work, compact Smriti context packs, cache/playbook reuse, focused smaller calls.
- Degraded mode when kiro tokens are utilised/down: UI/dashboard/approvals/settings/memory/search/task graph/audit remain available; new tasks queue with context; deterministic watchers/runbooks continue; AI steps wait clearly; resume from checkpoints on recovery with idempotency against duplicate push/deploy/actions; never pretend queued AI work completed.
- If local/alternate provider is later approved, switch suitable tasks, reduce global concurrency to protect VDI, label provider/model in results, and require stronger verification for high-risk work done by weaker models.
- Personalize Settings: provider order, token-saver threshold/behavior, reserve capacity, allow/disallow local provider if later approved, per-member default model/provider, degraded/local concurrency, dashboard model-detail visibility.
- Track per-provider/model success, latency, usage, retry rate, and task type for routing improvement.
- Phase 0 discovery must report: kiro-cli model selection options, streaming support, token/usage visibility, rate-limit behavior, error signals for exhausted tokens, and any client-approved alternate/local AI options.

---

## 12. Must-have powers

These are required:

1. **Risk/blast-radius score** before auto-approval, smart push, deployment preparation, DB/environment change, or proactive auto-fix. Score files/services/APIs/schema/DB/env/production impact, test coverage/Sakshi result, dependencies, reversibility/rollback, history, uncertainty. Show score, reasons, impact, verification, rollback, approval decision. Low risk flows; high/unclear/production/DB/destructive/weak-rollback goes to Saurav. Git push remains smart/automatic at acceptable risk, not a blanket gate. Deploy remains Saurav-approved.
2. **Self-evaluation scorecard:** task/auto-fix success and repeats, Sakshi false-failure/flaky/retest rates, latency, token/provider/model usage and success, approval overturns, rollbacks, Saurav corrections. Smriti uses it to improve playbooks/routing/prompts/context. New auto-fix/playbook behavior may start shadow/propose-only and promote only after proven success. Dashboard shows trends/regressions.
3. **Prompt/playbook versioning:** version member prompts, routing policies, playbooks, skills, templates, runbooks with source/date/reason/diff/evaluation/rollback. Record versions per task. Detect regression after changes and recommend/perform safe rollback under approval rules. No silent prompt changes.
4. **Test-data/mock-data factory:** shared capability for Sakshi, Saathi, and Rachna simulation. Templates/schemas/seeded deterministic generators/domain rules/API mocks/approved DB seed-cleanup/edge-negative-volume data. Avoid real sensitive/production data unless explicitly approved and masked. Trace data to scenario/task, isolate per parallel Sakshi instance, clean up after testing. Initially implement as shared capability/skill plus deterministic generators, not a separate team member: Sakshi requests, Saathi validates domain rules, Rachna uses mock data only when Saurav asks for simulation. Reconsider dedicated member only if volume/complexity becomes bottleneck.
5. Later phase: skill library and shadow-mode promotion policy. Nice-to-have only: command palette, dependency/tech-debt hunter beyond Prahari Sonar/Snyk watching, full environment drift/resource optimizer.

---

## 13. Learning and adaptive team

Required: **all team members must be smart enough to learn and be adaptive.** Smriti curates shared memory, but learning is not only Smriti's job.

Implement per-member learning loops:

- Saarathi: Saurav style/language/approvals/report detail/priorities/routing/model/instance scaling/ask-vs-act.
- Saathi: codebase/MIM patterns, fix/review/build lessons, coding preferences, rework causes.
- Sakshi: flaky/false-failure/selector/timing patterns, evidence level, test-data templates, impacted scenarios, speed bottlenecks.
- Rachna: document/visualisation/simulation style and templates; still on-demand only.
- Prahari: normal vs abnormal signals, flaky jobs, thresholds, deduplication, prediction accuracy, valued alerts.
- Dhruv: Harbor/OpenShift config/deployment failure/environment template/cleanup/rollback lessons.
- Smriti: memory quality, confidence calibration, stale detection, context-pack usefulness.
- Anvesh: investigation paths/evidence quality/confirmed-rejected hypotheses; still read-only.

Instances share approved learnings via Smriti/playbooks; task context stays isolated. Capture outcome, Saurav corrections, success/failure, latency, token/model use, risk accuracy, reusable lesson per meaningful task. Convert lessons to memory/playbook/template/routing/test-data/prompt change only with evidence. Measure adaptation with self-evaluation scorecard; promote learning changes after evaluation/shadow success where risk warrants; version and rollback prompts/playbooks/policies.

Guardrails: no silent behavior drift; major autonomy/approval/safety/personality changes need Saurav approval; separate explicit instruction from inference with source/date/confidence; Saurav can view/correct/delete/disable learnings; never store secrets or self-expand permissions; corrections override older learnings immediately; rollback on regression.

---

## 14. North star — Simple prompt, complete outcome

This is the acceptance test for every phase:

Saurav gives a simple prompt; Saarathi understands what he actually wants; team does everything; task completes quickly; Saurav does almost nothing.

Requirements:

- Infer intent from simple/incomplete prompts using chat context, Smriti profile/project memory, dashboard/task state, code/integration evidence, past decisions, learned preferences.
- Fill obvious gaps with sensible defaults. Ask only for consequential ambiguity: unclear business outcome, high risk, production/DB/destructive action, deploy approval, conflicting instructions, undiscoverable missing information. Ask one focused question with recommendation.
- Saarathi owns decomposition, member/instance/model assignment, parallel execution, verification, failure recovery, smart push, test/re-test loop, deployment preparation, status, final report. Saurav must not coordinate members, repeat context, chase status, or manually connect steps.
- Low-risk auto-approve/flow; big/risky to Saurav with evidence/risk/recommendation/rollback; deploy Saurav-approved; Rachna on-demand only; Anvesh read-only/deep only.
- Immediate acknowledgement, streaming progress, chat/voice priority, safe parallelism, fast lane/cache/playbooks/token-saver routing, concise outcome-first report.
- Acceptance examples: "Fix Jenkins failure", "Test this change", "Deploy to temp", "Why is pod crashing?" must each become complete end-to-end workflows with verification and only necessary Saurav decision.
- Measure success by fewer Saurav prompts/questions/manual steps per completed task, faster completion, high first-time success, low correction/rollback rate in self-evaluation scorecard.

---

## 15. Voice integration mode

Do not build Skydive-like screen control. Build voice integration so Saurav can simply talk to Saarathi.

Requirements:

- Saurav talks only to Saarathi in one main voice/chat; internal team communication remains English only.
- English/Hinglish/Hindi/Match-me voice from Personalize Settings. Recognize and use Saurav's chosen custom call name/aliases for Saarathi (default Saarathi) in voice address, wake/activation where feasible, STT custom vocabulary, and spoken self-reference.
- Push-to-talk; optional wake/activation only if client policy and approved speech services allow.
- Streaming STT, live transcript, immediate acknowledgement, streaming TTS, interruption/barge-in, correction flow.
- Simple spoken prompt triggers north-star end-to-end execution and concise spoken outcome.
- Voice status, approvals, pause/resume/stop, priority, report detail, follow-ups.
- Dashboard/chat retain transcript/task graph/approvals/evidence/report.
- Deploy/big/risky voice approval only after Saarathi reads action/risk/impact/rollback and Saurav explicitly confirms. Silence/unclear/low-confidence audio is never approval. Sensitive actions may require dashboard confirmation. No password/credential dictation/storage. Mic mute/listening indicator/transcript correction/voice disable required.
- Phase 0 discovery: VDI mic/speaker, approved STT/TTS, browser/native constraints, latency, Hinglish/Hindi quality, wake feasibility, privacy, chat fallback.

- Powerful Hindi/Hinglish/English/code-switching understanding and transcription of Saurav's natural speech; no special command format. Auto language detection/Match-me, original transcript plus internal English intent, Indian accent handling, pauses/fillers/incomplete/corrected sentences, custom vocabulary/context biasing for MIM/team/Jenkins/GitLab/OpenShift/Harbor/Sonar/Snyk/services/branches/environments/recent tasks, streaming partial transcript, punctuation/confidence/context correction/editable transcript, learn from corrections with versioned rollback, noise/echo handling, confirm only low-confidence/consequential parts. Phase 0 benchmark approved STT options on Saurav-style technical Hindi/Hinglish/English for accuracy/latency/code-switching/custom vocabulary/privacy/VDI fit; route STT/TTS through Model Provider Layer for swapping.

---

## 16. Final instruction

Treat this as the final Saarathi design for Phase 0 discovery. Do not add Sampark, a dedicated mock-data member, Jira integration, Ollama/local AI, or Skydive-like screen control unless Saurav explicitly changes the decision. Present discovery findings and a file-mapped phased plan first; wait for Saurav approval before coding.
