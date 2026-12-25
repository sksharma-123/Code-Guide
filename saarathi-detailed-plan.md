# Saarathi — Final Detailed Implementation Plan

**Owner:** Saurav Kumar  
**Date:** 25 December 2026  
**Status:** Design approved by Saurav; implementation not started  
**Audience:** Only Saurav, on the client VDI  
**Relationship to existing app:** New private app connected to the existing Angular + Node app. The existing app and its current Saathi/Sakshi remain untouched for the team.

---

## 1. Vision

Saarathi is Saurav's private personal assistant and team command center for office/project work.

Saurav talks only to Saarathi in one main chat by chat or voice; Saarathi internally coordinates team members and reports back. Saarathi understands the request, analyzes it properly, presents the entire working plan in smart interactive UI for Saurav approval before starting discussed work, then autonomously executes the approved plan by breaking it into work, assigning it to his team, creating extra instances when needed, monitoring progress, auto-approves low-risk sub-steps within approved scope, asks Saurav for big/material-change decisions, and reports the final result.

The goal is not another chatbot. The goal is a reliable AI team that can complete work end-to-end, run many tasks in parallel, proactively detect and fix problems, remember the project and Saurav's preferences, and keep getting better through learned playbooks.

### Core promises

1. **One instruction, complete outcome.** Code, test, document only when asked, deploy after approval, smoke-test, report.
2. **Parallel by default.** Independent work runs simultaneously through multiple member instances.
3. **Proactive, not reactive.** Jenkins, GitLab, Sonar, Snyk, and OpenShift are watched continuously; failures are triaged and auto-fixed where safe.
4. **Deep memory.** Project knowledge, decisions, failures, preferences, working style, and playbooks persist across sessions.
5. **Controlled autonomy.** For discussed tasks, Saarathi first analyzes and presents the entire working plan in interactive UI; work starts only after Saurav approves the plan. After approval, Saarathi/team work autonomously within approved scope, auto-approve low-risk sub-steps, push code smartly, and Saurav approves deploy, big/risky actions, and material plan changes.
6. **Private power.** New capabilities stay in Saarathi for Saurav only. The existing team app remains stable and unchanged except separately approved fixes such as Sakshi speed improvements.

---

## 2. Non-negotiable design decisions

These decisions were made by Saurav and must not be changed silently during implementation:

- App name: **Saarathi**.
- Saarathi is Saurav's personal assistant. Saurav talks only to Saarathi in one main chat; Saarathi internally coordinates team members and reports back.
- Saarathi has a complete team: Saathi, Sakshi, Rachna, Prahari, Dhruv, Smriti, and Anvesh.
- The new app connects to Saurav's existing app and reuses its platform capabilities where possible.
- Saarathi contains new cloned Saathi and Sakshi members for Saurav only.
- Current Saathi and Sakshi in the existing app, used by multiple team members, stay untouched.
- No separate Reviewer, DevOps, Security, or DB agent. Saathi handles those technical responsibilities.
- MIM Expert is not a separate team member because Saathi is already integrated with MIM Expert internally.
- Saarathi may create multiple instances of any team member, but only when an existing instance is busy.
- Maximum **3 instances per team member**.
- A proper dashboard must show instance counts, who is working on what, status, progress, and details.
- Discussed task flow: Saarathi analyzes read-only, presents entire working plan in smart interactive UI, and starts implementation only after Saurav approves. After plan approval, Saarathi works autonomously within approved scope, auto-approves low-risk sub-steps, and Saurav approves big things/material changes.
- **Git push is not an approval gate.** Saarathi pushes smartly on its own.
- Deploy requires Saurav's approval.
- Proactive problems should receive full auto-fix including push, with deploy still requiring approval.
- Interaction is chat + voice.
- Personalize Settings must include English, Hinglish, Hindi, and Match me language options.
- Saarathi talks internally to all team members in English only, for consistency.
- Saarathi continuously analyzes chats with Saurav to understand his working style, preferences, and style. Smriti curates this learning.
- Rachna is on-demand only. She must not always create documents, simulations, or visualisations; she works only when Saurav asks.
- Anvesh is a read-only investigator for deep investigations only. Saathi verifies evidence and remains final technical decision-maker.
- Prahari is primarily lightweight non-AI watchers plus Saarathi triage, not a chatty AI agent.
- Dhruv owns OpenShift temp-environment creation, Harbor configuration, repeated deployments, health checks, diagnosis, and cleanup.
- All approved power functionalities are in scope: task graph/time-machine rollback, digital-twin preview, self-learning playbooks, universal search, predictive monitoring, release-captain mode, context capture, morning briefing, and evening wrap.

---

## 3. Existing platform context

Saurav's existing app is a local Windows web app built with Angular and Node. Its Node backend calls kiro-cli per request.

Existing capabilities include:

- Main MIM Expert Agent
- Saathi developer assistant
- Sakshi testing assistant
- AI-powered DB workbench
- Web IDE
- Code Impact Analyzer
- Code Review
- Full project management from the app: run, build, git push/pull
- AI-powered Learn MIM tutorial creator
- My Shelf for stored information
- Smart AI-powered API Explorer
- Test Studio
- Integrations with OpenShift, GitLab, database, Jenkins, Sonar, Snyk, and more

Saarathi should reuse these capabilities through an integration layer instead of rebuilding them. Kiro must first inspect the existing codebase and identify reusable APIs/services. If reusable APIs do not exist, Kiro should propose the smallest safe integration layer and wait for Saurav's approval before modifying the existing app.

### Separation rule

- Existing app = shared team platform, stable.
- Saarathi = Saurav's private command layer.
- Saarathi may call existing services/APIs.
- Saarathi must not change current Saathi/Sakshi behavior for other team members.
- Saarathi's memory, settings, task history, playbooks, and private team state must be stored separately.
- Any required change inside the existing app must be backward-compatible, feature-flagged where practical, and explicitly approved by Saurav.

---

## 4. Team structure

```text
Saurav
  |
  v
Saarathi — Lead / Personal Assistant
  |-- Saathi   — Developer / all-round technical authority
  |-- Sakshi   — Tester
  |-- Rachna   — Simulation, documents, visualisations (on-demand only)
  |-- Prahari  — Monitoring watchers + triage feed
  |-- Dhruv    — Deployment / OpenShift / Harbor
  |-- Smriti   — Memory and learning curator
  `-- Anvesh   — Read-only investigator
```

Each member except Saarathi may have up to 3 instances: for example Saathi-1, Saathi-2, Saathi-3. Saarathi creates an extra instance only when existing instances are busy and parallel work will help. A global concurrency limit must also protect the VDI and kiro-cli capacity.

### 4.1 Saarathi — Lead and personal assistant

Responsibilities:

- Only point of contact for Saurav: one main chat/voice with Saarathi; Saarathi internally coordinates team.
- Understand intent, ask only necessary clarifying questions, and preserve Saurav's exact constraints.
- Break work into a task graph with dependencies, owners, checkpoints, and approval gates.
- Assign work to team members and create extra instances when justified.
- Present entire working plan for Saurav approval before starting discussed work; after approval, auto-approve low-risk sub-steps/actions within approved scope.
- Escalate big/risky decisions to Saurav with a clear recommendation and impact.
- Triage Prahari alerts, deduplicate incidents, and start auto-fix workflows.
- Track all active, queued, blocked, failed, and completed work.
- Report progress and final outcomes in Saurav's selected language and report style.
- Inherit the helpful, chatty quality Saurav likes in Saathi, while remaining a decisive lead.
- Talk to team members internally in English only.
- Never assign Rachna automatically; only when Saurav explicitly asks for simulation, document, or visualisation work.
- Assign Anvesh only for deep/long investigations where parallel evidence collection helps.

Saarathi should answer small questions directly instead of delegating everything.

### 4.2 Saathi — Developer and technical authority

Responsibilities:

- Implementation planning and coding.
- Code review, refactoring, debugging, DB-related technical work, security fixes, DevOps-related code/config changes, and other technical work.
- Use internal MIM Expert integration.
- Verify Anvesh evidence before deciding root cause or fix.
- Fix bugs found by Sakshi or Prahari.
- Run builds/tests available through the existing platform.
- Push code smartly without asking Saurav, following smart-push safeguards.
- Hand work to Sakshi for testing and Dhruv for deployment preparation.
- Remain final technical decision-maker.

Smart-push safeguards:

- Correct branch and repository.
- Only intended files included.
- Build/tests pass or known unrelated failures are explicitly recorded.
- Clear commit message.
- No force-push.
- No secrets, credentials, client-sensitive data, or unrelated generated files.
- Push result and commit reference recorded in the task graph.

### 4.3 Sakshi — Tester

Responsibilities:

- Create testing plans for Saarathi/Saurav approval according to risk.
- Test scenarios in browser, preferably parallel where independent.
- Capture evidence efficiently, using the improved Sakshi speed approach from the moderate plan.
- Keep failed scenarios aside while passed scenarios finish.
- Send all failures with actual reasons, grouped by root cause, to Saathi.
- After fix and deployment approval, re-test failed and impacted scenarios only.
- Generate testing documents according to the existing required format.
- Smoke-test environments prepared by Dhruv when assigned.

Sakshi in Saarathi is a private clone. Current Sakshi for the team remains untouched.

### 4.4 Rachna — Simulation, documents, visualisations

Responsibilities, only when Saurav explicitly asks:

- Simulations of code or process changes using mock data.
- Documents, presentations, summaries, and structured reports.
- Visualisations using Node libraries or existing app capabilities.
- Convert approved evidence/results into polished documents when requested.

Hard rule: Saarathi must not invoke Rachna automatically for every task, release, test run, or report. If a document/visualisation might help but Saurav did not ask, Saarathi may offer it briefly, but must not create it until Saurav agrees.

### 4.5 Prahari — Monitoring member

Implementation model:

1. Lightweight non-AI Node watchers poll or receive events from Jenkins, GitLab, Sonar, Snyk, and OpenShift.
2. Watchers detect state changes, failures, new issues, pod crashes, and recovery.
3. Saarathi triages severity, deduplicates, checks known/flaky issues and playbooks, then assigns work.
4. Anvesh investigates deep cases when needed.
5. Saathi fixes and pushes.
6. Sakshi re-tests when needed.
7. Dhruv prepares deployment; Saurav approves deploy.
8. Smriti records incident, root cause, fix, and playbook updates.

Predictive monitoring should warn before likely failure where evidence supports it, for example repeated flaky tests, rising Sonar issues, resource pressure, image-pull risk, or configuration drift. Predictions must show evidence and confidence; they must not be presented as certainty.

### 4.6 Dhruv — Deployment member

Responsibilities:

- Create OpenShift temp environments.
- Perform Harbor configuration through approved templates/runbooks.
- Configure image references, pull secrets, config, routes/services, and environment variables through existing platform capabilities.
- Prepare repeated deployments, including Saurav's twice-a-day deployment pattern.
- Run health checks and collect deployment evidence.
- Diagnose pod crashes, image-pull failures, config mismatches, and rollout failures.
- Clean up old temp environments according to settings and approval rules.
- Prepare rollback before deployment.
- Wait for Saurav's approval before deploy actions that require it.

Dhruv should use deterministic runbooks/templates for fixed steps and AI only for diagnosis, exceptions, and recovery planning. This is faster, cheaper, and more reliable than asking an AI agent to rediscover deployment steps every time.

### 4.7 Smriti — Memory and learning curator

Responsibilities:

- Continuously analyze Saarathi–Saurav chats to learn working style, preferences, corrections, and recurring patterns.
- Maintain Saurav's learned profile with confidence, source, date, and edit/delete controls.
- Maintain project memory: architecture, decisions, constraints, important files/services, environment details, and known issues.
- Maintain failure history and link incidents to fixes and playbooks.
- Distinguish explicit instructions from inferred preferences.
- Detect contradictions and ask Saarathi/Saurav to resolve important ones.
- Supply relevant context to Saarathi and team members without dumping unrelated history.
- Never store secrets, passwords, tokens, or credentials in memory.

Learning examples:

- Saurav prefers short, direct reports.
- Git push should be smart and automatic.
- Deploy needs approval.
- Rachna only when asked.
- Short, modern Hindi names aligned with task are preferred for team members.
- Deployment work happens repeatedly, often twice a day.

### 4.8 Anvesh — Read-only investigator

Responsibilities:

- Deep root-cause investigation.
- Log analysis, code archaeology, Git history review, impact research, and evidence collection.
- Produce structured evidence reports: facts, sources, timeline, hypotheses, confidence, and recommended next checks.
- Work in parallel while Saathi continues other technical work.

Hard rules:

- Read-only. Anvesh never changes code, config, database, or environment.
- Used only for deep/long investigations, not small tasks.
- Saathi verifies evidence and makes the final technical decision.
- Saarathi must avoid coordination overhead where direct Saathi investigation is faster.

---

## 5. Speed-first design

Saarathi must respond very quickly. Speed is a core requirement and an acceptance criterion, not a later optimization.

### 5.1 Response model

Every user message follows this flow:

1. **Instant acknowledgement** in the UI as soon as the message is received.
2. **Fast intent routing** to decide whether Saarathi can answer directly, needs local state, needs team delegation, or needs approval.
3. **Streaming reply** so Saurav sees Saarathi's response forming immediately.
4. **Background execution** for team work. Chat and voice never block waiting for Saathi, Sakshi, Dhruv, or other members to finish.
5. **Progress updates** through dashboard and concise Saarathi messages only when meaningful.

### 5.2 Fast lane

These must be answered from local state/cache wherever possible, without a heavy kiro-cli call:

- Task and instance status
- Pending approvals
- Dashboard data
- Known settings and learned preferences
- Recent incidents and playbook matches
- Simple commands such as pause, resume, stop, approve, reject, and status
- Universal-search results already indexed locally

### 5.3 Context efficiency

- Smriti maintains a compact, always-ready Saarathi context pack: Saurav profile, current project summary, active tasks, recent decisions, approval rules, and relevant playbooks.
- Each kiro-cli request receives only task-relevant context, not full chat history.
- Context retrieval, memory lookup, and task creation run in parallel where independent.
- Repeated system/member instructions should be templated and reused.
- Kiro must investigate whether kiro-cli supports warm/session reuse. If it does, Saarathi should keep a warm lead path. If it does not, the design must minimize per-request startup and prompt size.

### 5.4 Priority and capacity

- Saurav's chat/voice has highest priority.
- Approval responses and stop/pause commands are urgent.
- Background member instances must never starve Saarathi.
- Reserve capacity for Saarathi even when many instances are active.
- Enforce both per-member max 3 and a global concurrency limit based on measured VDI/kiro-cli capacity.
- Queue lower-priority background work instead of slowing the lead conversation.

### 5.5 Latency measurement

Record and show:

- Time to acknowledgement
- Time to first streamed token/word
- Time to complete Saarathi reply
- Time to first team assignment
- Task completion time by member/instance
- Queue wait time
- kiro-cli call count and duration

Dashboard should show p50/p95 response latency and flag regressions. Exact numeric targets must be set after measuring current kiro-cli baseline on the client VDI; do not promise unrealistic numbers before measurement. The design target is near-instant acknowledgement and fast first response.

### 5.6 Voice speed

- Start listening/transcribing immediately.
- Show partial transcript while Saurav speaks where supported.
- Give short spoken acknowledgement for long tasks.
- Do not read long reports aloud by default; summarize and show detail on dashboard.
- Voice approval must be explicit and unambiguous for deploy/big actions.

---

## 6. Architecture

### 6.1 Recommended shape

```text
Angular Saarathi UI
  |-- Chat + Voice
  |-- Dashboard / Task Graph
  |-- Approvals
  |-- Universal Search
  `-- Personalize Settings
          |
          v
Node Saarathi Backend
  |-- Lead Orchestrator (Saarathi)
  |-- Fast Router + Streaming
  |-- Task Graph Engine
  |-- Instance Manager
  |-- Approval Engine
  |-- Memory Service (Smriti)
  |-- Playbook Engine
  |-- Prahari Watchers
  |-- Integration Layer to Existing App
  `-- Audit / Metrics / Latency Tracking
          |
          +--> kiro-cli member execution
          +--> Existing Angular/Node app services
          +--> GitLab / Jenkins / Sonar / Snyk / OpenShift / Harbor / DB
          `-- Local Saarathi storage
```

Kiro must adapt this to the actual codebase and existing patterns. Do not introduce a new framework or database without explaining why existing options are insufficient and getting Saurav's approval.

### 6.2 Member execution

Because the existing Node backend calls kiro-cli per request, each member task should be a bounded execution unit with:

- Member role and instance ID
- Task ID and parent task graph ID
- English internal instruction
- Relevant context pack
- Allowed tools/actions and forbidden actions
- Approval constraints
- Expected structured output
- Timeout, retry limit, and escalation rule
- Checkpoint/rollback information where relevant

Member outputs must be structured enough for Saarathi to verify, display, and pass to the next member without relying only on free-text chat.

### 6.3 Instance manager

Responsibilities:

- Maintain member registry and instance states: idle, busy, queued, blocked, failed, paused, stopped.
- Create extra instance only when existing instance is busy and parallel work helps.
- Enforce max 3 per member and global concurrency limit.
- Prevent conflicts: same files, branch, environment, database object, or deployment target must be locked or sequenced.
- Prefer isolated branches/worktrees/workspace copies for parallel Saathi instances if the existing platform supports them safely.
- Record instance history, current task, progress, output, errors, and kiro-cli usage.
- Allow Saurav to pause, stop, reassign, or inspect an instance from dashboard.

### 6.4 Storage

Saarathi needs durable local storage for:

- Chats and voice transcripts
- Tasks and task graphs
- Instances and execution history
- Approvals and decisions
- Learned profile and project memory
- Incidents and failure history
- Playbooks and runbooks
- Settings
- Audit log and latency metrics
- Search index metadata

Kiro must inspect what storage the existing app already uses and propose the safest local option. Secrets must remain in existing approved secret handling and must never be copied into Saarathi memory, prompts, logs, or exports.

---

## 7. Core workflows

### 7.1 Normal task

1. Saurav gives instruction by chat/voice.
2. Saarathi acknowledges instantly and streams a short understanding/plan.
3. Saarathi creates task graph and assigns members.
4. Saarathi presents entire working plan in smart interactive UI; Saurav approves/modifies/rejects with one-click buttons. No implementation starts before approval.
5. Saathi implements; Anvesh investigates only if deep evidence is needed.
6. Saathi pushes smartly.
7. Sakshi tests; failures return to Saathi with reasons.
8. Dhruv prepares environment/deployment if needed.
9. Saurav approves deploy/big action.
10. Sakshi smoke-tests if assigned.
11. Saarathi reports result, evidence, links, and remaining risks.
12. Smriti updates memory/playbooks.
13. Rachna is invoked only if Saurav asks for document/simulation/visualisation.

### 7.2 Proactive incident

1. Prahari detects Jenkins/GitLab/Sonar/Snyk/OpenShift problem.
2. Saarathi deduplicates and triages severity.
3. Known playbook is applied where safe.
4. Anvesh collects evidence for deep/unknown cases.
5. Saathi verifies, fixes, builds/tests, and pushes.
6. Sakshi re-tests failed/impacted areas.
7. Dhruv prepares deployment.
8. Saurav approves deploy.
9. Saarathi verifies recovery and reports.
10. Smriti records root cause and updates playbook.

Auto-fix limits, retry limits, and escalation thresholds must be configurable. Repeated failure must escalate to Saurav instead of looping forever.

### 7.3 Release Captain mode

One command runs the approved release path:

```text
Code -> Review -> Build -> Smart Push -> Test -> Fix Loop -> Prepare Env
     -> Saurav Deploy Approval -> Deploy -> Smoke Test -> Report
```

Rachna documentation/visualisation is not part of the default release path unless Saurav explicitly asks.

### 7.4 Morning briefing and evening wrap

Morning briefing:

- Overnight incidents and auto-fixes
- Build/test/deploy status
- Pending approvals
- Today's likely deployment needs
- Blocked tasks and risks

Evening wrap:

- Completed work
- Pending/blocked work
- Deployments and environment cleanup status
- New learnings/playbooks
- Tomorrow's suggested priorities

Timing, quiet hours, and format are controlled in Personalize Settings.

---

## 8. Power functionalities

### 8.1 Task graph and time machine

- Visual graph of tasks, dependencies, owners, instances, status, approvals, and outputs.
- Checkpoint before risky steps.
- One-click rollback where the underlying system supports it: code branch/commit, config version, environment state, deployment version, or task state.
- Clear warning where rollback is not truly possible, especially database writes/DDL and external side effects.

### 8.2 Digital twin / preview mode

- Preview code, config, DB, or deployment changes using mock/safe data before real application.
- Show expected impact, affected files/services, risks, and approval needs.
- Rachna simulation is used only when Saurav asks; system preview checks by Saathi/Dhruv/Sakshi can still run as part of safe execution.

### 8.3 Self-learning playbooks

- Every successful fix, deployment, test recovery, and repeated task can become a playbook.
- Playbooks include trigger, evidence, steps, safeguards, approval gates, rollback, and success criteria.
- Smriti proposes playbook creation/update; Saarathi applies known playbooks automatically only within approved risk limits.
- Playbooks are visible, editable, versioned, and deletable.

### 8.4 Universal search

One search across:

- Code and Git history
- Logs and incidents
- Documents and My Shelf
- Past tasks and decisions
- Playbooks
- Test evidence
- Deployment history

Results must show source, date, relevance, and link/action. Search must respect existing access controls and must not expose secrets.

### 8.5 Predictive monitoring

Prahari/Saarathi should identify likely failures from trends and repeated patterns, with evidence and confidence. Predictions create warnings or preventive tasks, not silent risky changes.

### 8.6 Context capture

Saurav can drop or paste screenshot, file, log, error, clipboard text, or link. Saarathi identifies context, creates task, assigns team, and reports back. Captured content must be stored only as needed and secrets must be redacted from logs/memory.

---

## 9. Dashboard and UI

Approved UI direction (Saurav approved premium design on 2026-12-26, Muse Space `saarathi-ui-design` v3): clean desktop flagship, only one Saarathi main chat center, minimal sidebar, slim floating team-status rail, details on demand. Real UI full-screen, fast, spacious, not messy/content-heavy.

Required views:

- **Main Chat + Voice:** one clean Saarathi chat only, streaming replies, context capture, quick actions, interactive plan/approval/progress cards inside chat.
- **Dashboard:** morning briefing, active instances, member cards, task status, incidents, approvals, latency, kiro-cli usage.
- **Team/Instances:** count per member, instance state, current task, progress, history, pause/stop/inspect controls.
- **Task Graph:** dependencies, checkpoints, rollback, outputs, evidence.
- **Approvals:** deploy and big actions with impact, risk, recommendation, and one-click option buttons like Muse (approve/reject/modify/details or exact named choices), plus custom text/voice reply.
- **Incidents:** Prahari alerts, triage, auto-fix progress, root cause, playbook link.
- **Universal Search:** code, logs, docs, shelf, tasks, decisions, playbooks.
- **Memory:** what Smriti learned, project memory, edit/delete, confidence/source.
- **Playbooks:** view, edit, enable/disable, version history.
- **Personalize Settings:** all settings below.

Dashboard must update live without manual refresh where practical, using existing app patterns such as polling or websockets if already available.

### 9.1 Entire app UI must be interactive enough

The entire Saarathi app UI should be interactive enough, not static screens with dead cards/text. Every meaningful item should let Saurav inspect, act, decide, or navigate from where he is.

Requirements:

- Every card, row, badge, chart, status light, member/instance, task, approval, incident, memory item, playbook, search result, and setting is clickable/tappable where meaningful, opening details, evidence, actions, or ask Saarathi about it.
- Live interactive state: progress, streaming replies/logs, task graph flow, instance state, approvals, incidents, health lights, token/latency meters, and notifications update in place without manual refresh; changed items highlight briefly without stealing focus.
- Direct actions everywhere: approve/reject/modify, pause/resume/stop/retry/reassign, inspect output/logs/evidence, open related code/log/doc/task, ask Saarathi, copy/export where allowed, undo safe actions.
- Interactive plan/task graph: expand/collapse, zoom/pan where useful, drag/reorder safe steps, add/remove steps, change owner/model/priority, select phases, view dependencies/checkpoints/rollback, approve selected/all with one-click buttons.
- Search/filter/sort/group on dashboard, tasks, incidents, approvals, memory, playbooks, search results, history; saved views/pinned widgets/widget order/density where practical.
- Inline editing with preview/undo for settings, personality sliders, themes/call name, memory/learned profile, playbooks, plan steps; changes apply immediately where practical and show saved state.
- Contextual one-click buttons for approvals, suggestions, bounded choices, next actions, and recovery options throughout app, with custom text/voice always available.
- Hover/focus tooltips, keyboard navigation/shortcuts, visible focus, screen-reader labels, reduced-motion support, high contrast, responsive layout for VDI window sizes.
- Empty/loading/error/degraded states are interactive too: clear reason, retry/queue/open settings/talk to Saarathi actions, never blank dead screen.
- Interactivity must stay fast: instant local UI response, optimistic state only where safe, skeleton/streaming for slow data, no heavy animation blocking work, speed-first guardrail.
- Acceptance test: Saurav can complete core flows from main chat without hunting menus: discuss/approve plan, inspect task evidence, act on incident/approval, change setting/personality/theme, search/open result, pause/retry/reassign work, recover from error/degraded state.

### 9.2 Approved premium UI design

Saurav approved this UI design on 2026-12-26 after rejecting earlier messy/content-heavy versions. Kiro must implement this design direction faithfully in Angular, adapting only where client VDI/browser constraints require, and must not revert to dense dashboard/tables/activity clutter or direct member chats.

Approved design specification:

- **Overall feel:** premium flagship AI chief-of-staff desktop app, calm and cinematic, spacious, strong hierarchy, refined typography (serif display for greeting/headings + clean sans for UI), ambient dawn-glow background with subtle dot grid/grain, tasteful glass/depth, smooth micro-interactions, speed-first.
- **Logo/presence:** large living Saarathi orb logo with halo/orbit rings and breathing glow; orb states for idle, listening (faster pulse + waveform), thinking (rings faster), team working/running, waiting approval, success, alert/error. Time-aware greeting with custom call name, e.g. late-night greeting in Saurav's language style.
- **Layout:** minimal left sidebar (Main Chat, Plans, Team Status, Personalize), center spacious Saarathi main chat, floating glass team-status rail, subtle top health indicators. No dense KPI/table/activity dashboard on home.
- **Main chat:** only Saarathi chat/voice; editorial messages without boxy bubbles; streaming replies; glowing pill composer with voice, attach/context capture, circular send; one-click suggestion/approval buttons inline; custom text/voice always available.
- **Working plan card:** elegant glass card inside main chat with goal, risk gauge/score, timeline steps with member/model/status, alternatives, test/rollback, time/token estimate, Approve & start / Modify / Discuss / Reject; after approval live step progress and deploy gate card.
- **Team status:** slim floating rail showing Saathi, Sakshi, Rachna, Prahari, Dhruv, Smriti, Anvesh instances/status/current work/progress; no Talk/Voice/direct chat actions; member details on demand in clean drawer.
- **Plans/Personalize:** plans/approvals clean list/detail on demand; personalize call name, language English/Hinglish/Hindi/Match me, 4+ themes, personality sliders with live preview, decorative controls.
- **Interaction:** entire UI interactive enough, live updates, clickable details/actions/ask Saarathi, keyboard/accessibility/reduced-motion, interactive empty/error/degraded states; animations lightweight and never block work.
- **Acceptance:** desktop screenshot comparison against approved design direction; Saurav can discuss -> plan card -> approve -> progress -> deploy approval -> report entirely in main chat; UI feels premium/mast, clean, not messy.

### 9.3 Detailed UI implementation plan for Kiro (exact approved design)

Reference file: `saarathi-approved-ui-design.html` (proper standalone HTML export of approved Space `saarathi-ui-design` v3, kept beside this plan and on GitHub). Kiro must open/inspect this HTML first, use it as visual source of truth, and recreate exact same app in Angular. Do not invent a different dashboard UI.

How Kiro should implement it:

1. **Extract design tokens first:** colors/glow/good/warn/risk, background layers, glass surfaces, borders, radii, shadows, spacing scale, typography (serif display + clean sans; use approved/local fonts if Google Fonts blocked on VDI), themes as CSS variables on root/body data attributes.
2. **Component mapping:** `SaarathiShell`, `SidebarNav`, `TopHealthBar`, `LivingOrb`, `HeroGreeting`, `MainChat`, `EditorialMessage`, `TypingIndicator`, `WorkingPlanCard`, `RiskGauge`, `PlanTimelineStep`, `ApprovalButtons`, `Composer`, `TeamStatusRail`, `MemberDetailDrawer`, `PlansView`, `PersonalizeView`, `Toast`. Keep only Saarathi main chat; no direct member chat components.
3. **Layout:** desktop-first CSS grid/flex: minimal sidebar, center chat column with max readable width, floating glass team rail, subtle top health strip; responsive collapse for smaller VDI windows/phone preview without overflow; details in drawer/on-demand panels.
4. **State model:** UI state service/store for view, call name, language, theme, personality, orb state, plan state/version, approvals, team instances/status, incidents, toasts. Backend/task events update state; UI reacts live without refresh.
5. **Animations — how Kiro will add them:** animations are plain CSS/SVG/Angular, no special library required. Copy/adapt keyframes and transitions from reference HTML into component SCSS, driven by state classes/data attributes:
   - Orb breathe: `@keyframes breathe` scale/glow 4.2s ease-in-out infinite; halo `@keyframes halo` opacity/scale 4.2s; orbit rings `@keyframes spin` 10s linear infinite, thinking state ring duration 2.6s and orb 1.5s, listening orb .95s/halo 1.1s, running halo full opacity. Orb component input `state: idle|listening|thinking|running|waiting|success|alert`; host binding sets `data-orb` / classes.
   - Voice waveform bars: `@keyframes wave` 1s ease-in-out infinite with staggered delays, active only listening/thinking.
   - View/message entry: `viewIn` .45s and `msgIn` .5s cubic-bezier fade/translate; typing dots `blink` 1.1s staggered.
   - Plan card: glass surface, SVG risk gauge stroke-dashoffset transition 1s, timeline step pulse `stepPulse` 1.7s for running step, progress width transition .9s, approve button shine sweep/hover transition, status color transitions .2-.35s.
   - Team rail/drawer/toast: `railIn` .42s, drawer transform .42s cubic-bezier, hover/focus transitions .15-.28s, live pulse 1.2s.
   - Ambient background: CSS radial gradients + dot grid + grain overlay; optional lightweight canvas only if already present, otherwise pure CSS. No heavy 3D/video.
   - Angular implementation: component SCSS keyframes + `[class]`/`[attr.data-orb]` bindings; Angular Animations API only for enter/leave/drawer/toast if useful. Use `transform`/`opacity` only for smooth GPU-friendly motion; avoid animating layout properties except progress/gauge.
   - Accessibility/performance: `@media (prefers-reduced-motion: reduce)` disables orb/ring/halo/wave/message/step animations; animation toggle in Personalize; pause ambient animation when tab hidden/idle; no animation blocks input, approval, streaming, or task execution.
6. **Exactness check:** Kiro must screenshot implemented desktop UI beside `saarathi-approved-ui-design.html` at same viewport, compare layout/colors/typography/orb/plan card/team rail/composer, fix differences, and show Saurav before calling UI done. Any intentional deviation needs Saurav approval.
7. **Data wiring after visual shell:** connect mock states to real task graph/approvals/team instances/model provider/health/memory/settings APIs phase by phase, preserving approved visuals and interactions.

---

## 10. Personalize Settings

Required settings:

- Assistant call name: any name Saurav wants to call Saarathi, default **Saarathi** (see 10.1)
- Language: English / Hinglish / Hindi / Match me
- Internal team language: English only, fixed for consistency
- Voice: enable/disable, voice choice where available, speed, wake/activation method
- Report style: short summary / detailed / ask each time
- Entire app UI interactive enough: every meaningful card/row/chart/status/member/task/approval/incident/memory/playbook/search result/setting clickable with details/actions/ask Saarathi, live updates, direct actions, interactive plan/task graph, search/filter/sort, inline edit/preview/undo, contextual buttons, keyboard/accessibility, interactive empty/error/degraded states, speed-first.
- Approved premium UI design (2026-12-26, Space `saarathi-ui-design` v3): living orb, editorial main chat, glass plan card/risk gauge/timeline, floating team-status rail, premium composer, minimal sidebar, clean/not messy.
- Only Saarathi main chat: Saurav talks only to Saarathi; no direct team-member chats; Saarathi internally coordinates team and reports back; team status visible slim/on demand, UI clean/not messy.
- Plan-first interactive working plan: discussed tasks analyzed read-only, entire plan presented in smart interactive UI, implementation only after Saurav approval, then autonomous execution within approved scope; material changes need fresh approval.
- One-click approval/suggestion buttons: approvals, suggestions, and bounded choices presented as tappable named options like Muse, recommended option highlighted, custom text/voice always allowed, stale/expired protection, audit/state sync across chat/dashboard/notifications.
- Personality sliders: tone, humor, detail, Hindi/Hinglish mix, proactive boldness (see 10.3)
- Approval strictness: low-risk auto-approval boundaries
- Proactive level: silent / normal / aggressive
- Working hours, quiet hours, notification timing
- Morning briefing on/off and time
- Evening wrap on/off and time
- Max instances per member, default 3
- Global concurrency limit
- Auto-fix attempt limit and escalation threshold
- Deploy windows and temp-environment auto-cleanup period
- kiro-cli daily usage/cost guard and alert threshold
- Decorative personalization: themes, avatar/orb, team avatars/colors, dashboard mood/layout, animations, sounds, wallpaper/logo/nameplate, greeting, celebrations, ambient status, fonts/cards, seasonal theme, idle/screensaver, badges/achievements (see 10.2)
- Learned profile view/edit/delete
- Memory learning on/off and learning sensitivity
- Rachna mode: on-demand only, fixed by Saurav's instruction unless he changes it
- Backup/export of memory, settings, playbooks, and task history
- Speed mode preferences where meaningful, without sacrificing required safeguards

Settings changes must take effect without restarting the app where practical.

### 10.1 Custom assistant call name

Saurav must be able to call Saarathi by any name he wants, changed anytime from Personalize Settings. Default remains **Saarathi**; examples he may choose include Rex, Bandhu, or any other name.

Requirements:

- Settings fields: primary call name, optional additional aliases, and optional pronunciation/spelling variants in English, Hindi, and Hinglish.
- The chosen call name applies immediately, without restart, to app header/title where practical, chat identity, voice wake/address recognition, Saarathi self-reference, notifications, morning briefing/evening wrap, approvals, and spoken replies.
- Voice/STT custom vocabulary must bias recognition toward the chosen name and aliases, including Saurav's natural pronunciation; Smriti learns pronunciation/transcript corrections for the name.
- Provide preview/test: Saurav can type or speak the name, hear how Saarathi will pronounce/respond, and confirm recognition before saving.
- Warn if chosen name is too similar to a team member name (for example Saathi/Sakshi) or common technical words, because voice confusion may increase; Saurav may still keep it.
- Reset to Saarathi anytime. Changing call name must not rename internal code, prompts, team structure, memory, playbooks, task history, or audit records; internal identity remains Saarathi, display/address name is personalized.
- Acceptance test: set call name to Rex, then Bandhu, then reset to Saarathi; chat, dashboard, notifications, and voice recognition/self-reference update correctly each time without restart or data loss.

### 10.2 Decorative personalization features

Saurav approved all decorative features below. Beauty must serve clarity and speed: lightweight CSS/SVG/canvas effects only, no heavy 3D/video backgrounds that slow the client VDI. Every decorative feature must be optional, respect reduced-motion/quiet-hours settings, and never hide task, risk, approval, or error information.

- **Living Saarathi avatar/orb:** animated orb/avatar changes by state — idle, listening, thinking, team working, waiting approval, success, alert/error; voice waveform inside orb during listening/speaking.
- **Team member avatars and colors:** Saathi, Sakshi, Rachna, Prahari, Dhruv, Smriti, and Anvesh each have distinct icon/color/avatar style; extra instances show as small clone badges with instance number and state.
- **Themes:** Midnight, Royal Rath, Minimal White, Matrix Dev, Sunset, and Auto day/night; accent color picker; theme preview before applying.
- **Dashboard moods and layout:** Focus mode, Command Center mode, Calm mode; compact/comfortable density; card size and dashboard widget order where practical.
- **Animated task graph:** glowing flow lines Saarathi -> member -> task, progress pulse, checkpoint markers, success tick animation, failure/alert highlight.
- **Greeting screen:** time-aware greeting for Saurav, date, custom assistant call name, morning/evening briefing cards, optional wallpaper/background image.
- **Sound identity:** soft distinct chimes for task complete, approval needed, alert/incident, and voice start/stop; volume, mute, and quiet-hours controls.
- **Celebration moments:** subtle confetti/glow/success animation for deploy success, all tests pass, major task completion, and streaks; frequency/intensity setting, never during urgent incidents.
- **Custom wallpaper, logo, and nameplate:** Saurav can set background image, app logo, and display nameplate using chosen assistant call name; reset to defaults anytime.
- **Ambient status strip:** Jenkins/GitLab/OpenShift/Sonar/Snyk health lights, token/usage ring, latency/speed meter, active instance count, pending approval badge.
- **Typography and card style:** font choice/size, rounded/sharp cards, glass/flat/neumorphic style where performance allows, high-contrast/accessibility option.
- **Seasonal/festival theme:** optional seasonal/festival visual theme toggle with preview; off by default unless Saurav enables it.
- **Idle/screensaver mode:** after configurable idle time, calm team-status screensaver with Saarathi orb, active tasks, incidents, pending approvals, and next briefing; wakes instantly on interaction/voice.
- **Member badges and levels:** personality/role badges and levels derived from self-evaluation scorecard (tasks, success rate, speed, reliability), shown decoratively without changing routing/safety decisions by themselves.
- **Achievement wall:** tasks completed, auto-fixes, successful deploys, tests passed, streaks, estimated time saved, milestones; share/export only if Saurav asks.
- **Decorative settings controls:** animation on/off/intensity, reduced motion, sound on/off/volume, celebration on/off/intensity, wallpaper/logo reset, theme schedule, idle timeout; changes apply without restart where practical.
- **Acceptance test:** switch themes/moods, change wallpaper/logo/nameplate, trigger listening/thinking/success/alert orb states, complete a task and deploy-approval flow, enable idle mode, and verify visuals update without slowing chat/voice or hiding approvals/errors.

### 10.3 Personality sliders

Saurav approved personality sliders only from the additional suggestions list. Personalize Settings must include sliders, with presets and live preview sample response, for:

- **Tone:** formal <-> friendly <-> bro mode.
- **Humor:** none <-> light <-> playful.
- **Detail:** very short <-> balanced <-> detailed explanation.
- **Hindi/Hinglish mix:** English-heavy <-> balanced Hinglish <-> Hindi-heavy, within selected language/Match-me behavior.
- **Proactive boldness:** cautious/ask more <-> balanced <-> bold/act more within existing approval and risk rules.

Requirements:

- Sliders apply immediately without restart to Saarathi chat, voice replies, notifications, briefings, and reports.
- Presets: Professional, Friendly, Bro Mode, Minimal, Detailed; Saurav can customize after choosing preset and reset anytime.
- Preview shows same sample update in current slider settings before saving/applying.
- Personality never changes accuracy, safety, approval gates, risk scoring, deploy approval, internal team English communication, or evidence/report truthfulness. Proactive boldness only changes initiative within already-approved autonomy limits.
- Smriti may suggest slider adjustments from Saurav corrections/preferences, but must not silently change personality settings; Saurav approves changes.
- Acceptance test: switch Professional -> Bro Mode -> Minimal, verify chat/voice/notification wording changes while task execution, approvals, and internal team messages remain unchanged.

---

## 11. Approval and safety model

### Auto-approved by Saarathi

- Low-risk plans and task assignment
- Read-only investigation and search
- Code changes within approved task scope
- Smart git push following safeguards
- Build/test execution
- Known safe playbook steps
- Incident triage and auto-fix within configured limits
- Temp-environment preparation steps that do not deploy or destroy resources

### Saurav approval required

- Deploy
- Production actions
- OpenShift changes with material impact
- Harbor configuration changes with material impact
- Database writes/DDL
- Deletions and destructive cleanup
- Merge or release actions if Saurav later decides they are big actions
- Any action with unclear blast radius
- Any repeated auto-fix failure beyond configured limit

Approval request must show: what will happen, why, impact, risk, rollback, evidence, and Saarathi recommendation. Approval must be explicit. Silence is not approval.

### One-click approval and suggestion buttons

For approvals, suggestions, and bounded-choice questions, Saarathi must ask the way Muse does with tappable option buttons: Saurav should usually only click/tap one button, not type a reply.

Requirements:

- Every approval, suggestion, recommendation, and bounded-choice question in chat/dashboard must include clear one-click buttons/cards for the realistic choices, for example Approve deploy / Reject / Modify plan / Show details, Add feature / Skip / Discuss first, or the exact named options Saarathi is suggesting.
- Button labels must state the action/outcome in Saurav's language style, not vague Yes/No when a specific label is clearer. Highlight Saarathi's recommended option without preselecting it.
- One click executes the chosen next step immediately where safe, updates task/approval state, shows selected state, and records audit entry with option, timestamp, task/context, and resulting action.
- Always allow custom reply by text or voice alongside buttons; buttons are convenience, not a forced choice. Voice users can also say the option name/number.
- Support single-select by default and multi-select with Confirm button when multiple choices can apply. Keep options small and readable; group or paginate only when necessary.
- Buttons must appear consistently in chat, Approvals tab, dashboard cards, notifications where platform allows, and voice companion UI; clicking in one place updates/dismisses the same decision everywhere.
- Prevent accidental/stale decisions: disable buttons after selection/expiry/context change, show why expired, require fresh buttons if risk/impact/evidence changes, and use a clear confirm step only for irreversible/high-risk actions where one accidental click could cause harm.
- Suggestions must include decline/dismiss or discuss option when appropriate, without nagging; dismissed suggestions are remembered by Smriti so Saarathi does not repeatedly ask the same thing.
- Keyboard accessibility: number keys/shortcuts and focus navigation for buttons where practical, visible focus state, screen-reader labels.
- Acceptance test: deploy approval, feature suggestion, bounded-choice question, multi-select choice, custom text/voice override, stale/expired approval, and notification-button click all work with one click and correct audit/state update.

### Plan-first interactive working plan approval

When Saurav discusses a task with Saarathi, Saarathi must analyze it properly and present the entire working plan very smartly with best interactive UI before starting anything. Saarathi starts working on a discussed plan only when Saurav approves it. After plan approval and implementation has started, Saarathi/team work autonomously within the approved plan.

Requirements:

- Before approval, Saarathi may do read-only analysis only: understand intent, inspect relevant code/logs/docs/memory/integrations, estimate impact/risk, and prepare plan. No code/config/DB/environment changes, push, deploy, external messages, or implementation steps before approval.
- Small direct questions/answers that require no task execution do not need a working plan.
- Interactive working plan UI must show, in one smart view: goal/understanding, assumptions and open questions, scope and non-scope, step-by-step plan/task graph with dependencies and parallel work, assigned member/instance/model per step, files/services/environments likely touched, risk/blast-radius score, approvals needed inside plan, test/verification plan, deploy/rollback plan where relevant, estimated time/token usage, alternatives/trade-offs, and Saarathi recommendation.
- Plan UI must be editable/interactive: expand/collapse steps, view evidence/details, add/remove/reorder steps where safe, change member/model/priority, approve all, approve selected phases/steps, modify plan, discuss, reject, or schedule start; one-click buttons like Muse for decisions, plus custom text/voice changes.
- Plan versions/diffs: every modification creates a new plan version with visible diff; approval applies only to exact approved version/scope. Stale approval buttons disable if plan/risk/context changes.
- After Saurav approves, Saarathi/team execute autonomously end-to-end within approved scope: assignment, parallel instances, low-risk sub-step auto-approval, smart push, build/test/fix/re-test loops, deployment preparation, progress reporting, and final outcome, without asking again for routine steps already covered by approved plan.
- Material deviation requires fresh approval with updated interactive plan/diff: new scope, higher risk/blast radius, production/DB/destructive action, deploy, major architecture/approach change, cost/time limit breach, or repeated failure beyond limit.
- Proactive incidents follow existing proactive auto-fix rule unless Saurav discusses/turns the incident into a task with Saarathi; once discussed as a task, plan-first approval applies before starting that discussed work.
- Acceptance test: Saurav discusses a task; Saarathi does read-only analysis, presents complete interactive plan, does not change anything before approval, Saurav edits/approves with one click, team then executes autonomously, and material deviation returns with updated plan approval buttons.

### Only Saarathi main chat

Saurav talks only to Saarathi in one main chat/voice. He does not talk directly to team members; Saarathi internally coordinates the team and reports back.

Requirements:

- One clean main Saarathi chat is primary surface; working plan, approvals, suggestions, progress, incidents, and final reports appear as interactive cards inside main chat.
- No separate Saathi/Sakshi/Rachna/Prahari/Dhruv/Smriti/Anvesh chats, Talk buttons, or direct member voice in normal UI.
- Team visibility is slim status only: who/instance is doing what, progress, health, pending approval; details open on demand in drawer/panel, not all content at once.
- UI must not feel messy/content-heavy: breathing room, strong hierarchy, few KPIs, minimal sidebar, dashboard/search/memory/playbooks/settings on demand.
- Saarathi internally talks to team in English, assigns task/member/instance/model, follows plan-first approval, autonomous execution after approval, role/safety/deploy rules, and summarizes outcome to Saurav.
- Acceptance test: Saurav completes discuss -> plan card -> approve -> progress -> deploy approval -> final report entirely in Saarathi main chat, with team status visible but no direct member chat needed.

### Safety rules

- No force-push.
- No secrets in prompts, memory, logs, documents, or exports.
- No silent scope expansion.
- No Rachna document/visualisation unless Saurav asks.
- No Anvesh write actions.
- No deploy without Saurav approval.
- No destructive action without approval and rollback/backup plan where possible.
- Audit every material action: who/what initiated it, approval, inputs, outputs, result, and timestamp.
- Stop/pause command from Saurav overrides background work immediately.

---

## 12. Implementation phases

Kiro must implement phase by phase, stopping for Saurav review after each phase. Do not build everything in one uncontrolled change.

### Phase 0 — Discovery and baseline

- Inspect existing Angular/Node codebase, kiro-cli invocation, Saathi/Sakshi implementation, MIM Expert integration, storage, auth/session, integrations, and reusable APIs.
- Measure current response latency and kiro-cli startup/call duration.
- Identify how to clone Saathi/Sakshi behavior without modifying current team behavior.
- Identify integration points for GitLab, Jenkins, Sonar, Snyk, OpenShift, Harbor, DB, My Shelf, API Explorer, Test Studio, and other modules.
- Present implementation plan mapped to actual files/modules.
- Wait for Saurav approval.

### Phase 1 — Saarathi shell, speed lane, dashboard

- New private Saarathi app shell connected to existing app.
- Chat UI with instant acknowledgement and streaming.
- Fast router and local status answers.
- Dashboard with member/instance cards.
- Personalize Settings foundation with language options.
- Local storage for settings, chats, tasks, instances, approvals, audit, metrics.
- Latency instrumentation.

### Phase 2 — Lead orchestration and cloned Saathi/Sakshi

- Saarathi lead prompt/orchestrator in English internally, user language externally.
- Cloned private Saathi and Sakshi.
- Task graph creation, assignment, instance manager, max 3/member, global concurrency.
- Smart-push workflow and approval engine.
- Basic end-to-end dev/test/fix loop.

### Phase 3 — Smriti memory and learning

- Learned profile, project memory, decision/failure history.
- Chat analysis and correction learning.
- Context pack generation for fast Saarathi/member requests.
- Memory UI with view/edit/delete and source/confidence.

### Phase 4 — Prahari proactive monitoring and auto-fix

- Watchers for Jenkins, GitLab, Sonar, Snyk, OpenShift.
- Deduplication, triage, known/flaky handling, predictive warnings.
- Auto-fix workflow with limits and escalation.
- Incident dashboard and morning briefing data.

### Phase 5 — Dhruv deployment runbooks

- Temp-environment creation templates.
- Harbor configuration runbooks.
- Deployment preparation, health checks, rollback, cleanup.
- Deploy approval flow and twice-a-day deployment support.

### Phase 6 — Anvesh and Rachna

- Anvesh read-only investigator with structured evidence reports.
- Rachna on-demand simulation/document/visualisation only.
- Enforce hard rules in orchestrator and tests.

### Phase 7 — Power functionalities

- Task graph time-machine/checkpoints/rollback.
- Digital-twin preview.
- Self-learning playbooks.
- Universal search.
- Context capture.
- Release Captain mode.
- Morning briefing/evening wrap automation.

### Phase 8 — Voice and polish

- Voice input/output, partial transcript, spoken summaries, voice approvals with safeguards.
- UI polish, accessibility, theme/layout settings.
- Performance tuning against latency budgets.
- Backup/export and recovery testing.

---

## 13. Testing and acceptance criteria

Implementation is acceptable only when:

- Existing app current Saathi/Sakshi behavior for team members is unchanged.
- Saurav talks only to Saarathi in main chat and gets very quick acknowledgement/streaming response.
- Saarathi answers status/settings/approval questions through fast lane where possible.
- Saarathi delegates work correctly and creates extra instances only when existing instances are busy.
- Max 3 instances per member and global concurrency limit are enforced.
- Dashboard accurately shows instances, tasks, progress, approvals, incidents, latency, and usage.
- Discussed work starts only after Saurav approves interactive working plan; after approval low-risk sub-steps auto-approve and flow, deploy/big/material-change actions wait for Saurav.
- Smart git push works without approval and follows safeguards.
- Proactive incident flow detects, triages, fixes, pushes, re-tests, prepares deploy, and waits for approval.
- Rachna never creates document/simulation/visualisation unless Saurav asks.
- Anvesh remains read-only and Saathi makes final technical decisions.
- Smriti learns preferences/corrections and Saurav can view/edit/delete learned profile.
- Internal team communication is English only; Saurav-facing language follows Personalize Settings.
- No secrets appear in memory, logs, prompts, exports, or dashboard.
- Stop/pause works immediately.
- Failure, timeout, retry, and escalation paths are tested.
- Latency p50/p95 is measured before/after and reported honestly.

---

## 14. Risks and open questions for Kiro discovery

Kiro must answer these from codebase/VDI reality before implementation:

- What reusable APIs/services already exist in the existing app?
- How exactly is kiro-cli invoked, and does it support streaming or warm sessions?
- What is current kiro-cli latency baseline?
- How are Saathi/Sakshi prompts, tools, and MIM Expert integration structured?
- What storage is already available and approved on client VDI?
- How are credentials/secrets handled today?
- Which integrations are direct APIs, CLI calls, or UI-only flows?
- What OpenShift/Harbor steps can be safely templated?
- What voice/STT/TTS options are available on client VDI?
- What global concurrency can the VDI handle without slowing Saarathi chat?
- How will parallel Saathi instances avoid file/branch/environment conflicts?
- What rollback is truly possible for code, config, deployment, and DB changes?

If any answer conflicts with this plan, Kiro must stop and report the conflict with options instead of silently changing direction.

---

## 15. Team summary

```text
Saurav
  -> Saarathi (personal assistant / lead, chat + voice, very quick response)
       -> Saathi   (technical authority, cloned private version)
       -> Sakshi   (testing, cloned private version)
       -> Rachna   (simulation/docs/visuals, only when Saurav asks)
       -> Prahari  (monitoring watchers + triage)
       -> Dhruv    (OpenShift/Harbor deployment)
       -> Smriti   (memory and learning)
       -> Anvesh   (read-only deep investigator)
```

Saarathi is Saurav's private, speed-first AI team: proactive, parallel, memory-rich, controlled by clear approval gates, and connected to the existing platform without disturbing the team edition.

---

## 16. Model Provider Layer and token-saver routing


Saarathi must include a **Model Provider Layer**. When Saarathi assigns a task to a team member, he also assigns the model/provider for that task based on the nature of the work.

### 16.1 Provider abstraction

Team/member logic must not call kiro-cli directly everywhere. All AI execution goes through a provider interface, for example:

```text
ModelProvider
  - id / display name
  - capabilities: chat, coding, reasoning, vision, tool use, streaming, context size
  - health / availability
  - token or usage budget state where known
  - latency and success metrics
  - execute(task, context, constraints) -> structured result
```

Providers may include:

- **Kiro provider:** primary provider through kiro-cli.
- **Local provider:** future Ollama/llama.cpp/local model only if client policy and VDI resources allow. Downloading Ollama is mostly not possible currently, so this must not be assumed.
- **Approved endpoint provider:** any future client-approved AI endpoint.
- **No-AI/deterministic provider:** scripts, watchers, runbooks, cache, search, and local state for work that does not need AI.

### 16.2 Model assignment per task

For every task node, Saarathi records:

- Assigned member and instance
- Assigned provider and model, where model selection is available
- Reason for selection
- Task complexity and risk
- Expected token/usage cost where estimable
- Latency requirement
- Fallback provider/model or queue rule
- Actual provider/model used, duration, tokens/usage where available, success/failure

Dashboard and task graph must show which model each instance is using and why.

### 16.3 Routing policy

Saarathi chooses model/provider based on:

- Task type: chat, coding, testing, investigation, memory, deployment diagnosis, document/visualisation only when Saurav asks
- Complexity and blast radius
- Required context size and tool use
- Speed requirement; Saurav chat/voice has priority
- Token budget remaining and reset timing where known
- Provider health, rate limits, and queue length
- Past success/latency for similar tasks
- Privacy/client-policy constraints

Examples:

- Status/settings/approval/dashboard/search/known playbook: no-AI fast lane.
- Simple summary/classification/log triage/test-data: smallest capable approved model or deterministic logic.
- Complex coding/root-cause/architecture: strongest available kiro model/provider.
- Deep investigation evidence collection: capable reasoning model, read-only constraints enforced outside the model.
- Deployment fixed steps: Dhruv deterministic runbooks; AI only for diagnosis/exceptions.
- Rachna: only when Saurav asks, regardless of model availability.

### 16.4 Token-saver mode

When kiro usage is high or tokens are near exhaustion:

- Warn Saurav before exhaustion where usage data allows.
- Reserve remaining capacity for Saurav chat/voice and critical fixes.
- Queue or defer low-priority background AI work.
- Increase cache/playbook reuse and compact context packs from Smriti.
- Split tasks into focused calls; avoid repeating large context.
- Prefer deterministic Prahari/Dhruv automation over AI calls.
- Show token/usage state, queue, and expected resume behavior on dashboard.

### 16.5 Degraded mode when kiro tokens are utilised

If kiro is exhausted, rate-limited, or down and no approved local/alternate provider is available:

- Saarathi UI, dashboard, approvals, settings, memory, search, task graph, and audit remain available from local storage.
- New tasks are accepted, prioritized, and queued with context; work is not lost.
- Prahari watchers and deterministic Dhruv checks continue where integrations allow.
- AI-dependent steps wait with clear status instead of failing the whole task.
- On recovery/token reset, queued work resumes from checkpoints with idempotency protection against duplicate push/deploy/actions.
- Saarathi must never pretend AI work completed when it only queued.

If a local/approved alternate provider becomes available later, Saarathi may switch suitable tasks to it, reduce global concurrency to protect VDI resources, label results with provider/model used, and require stronger verification for high-risk work completed by a weaker model.

### 16.6 Settings and evaluation

Personalize Settings must include model-routing controls:

- Preferred provider order
- Token-saver threshold and behavior
- Reserve capacity for chat/critical work
- Allow/disallow local provider if later approved
- Per-member default model/provider where available
- Maximum concurrency in local/degraded mode
- Show/hide model details on dashboard

Smriti/self-evaluation should track per-provider/model success rate, latency, token use, retry rate, and task type so routing improves over time.

---

## 17. Must-have powers


### 17.1 Risk and blast-radius score

Before auto-approval, smart git push, deployment preparation, database/environment change, or proactive auto-fix, Saarathi must calculate a risk/blast-radius score.

Inputs include files/services/modules touched, API/schema/DB changes, environment, production impact, test coverage and Sakshi result, dependency changes, reversibility/rollback quality, historical failure rate, and uncertainty/confidence.

Output must show score/level, reasons, impacted areas, required verification, rollback plan, and approval decision. Low risk may flow under existing autonomy rules. High risk, unclear blast radius, production/DB/destructive impact, or weak rollback must come to Saurav. Git push remains smart/automatic for acceptable risk; it is not a blanket approval gate. Deploy remains Saurav-approved.

### 17.2 Self-evaluation scorecard

Saarathi must measure team performance continuously: task success, auto-fix success/repeat rate, Sakshi pass/false-failure/flaky rate, retest cycles, response and completion latency, token/provider usage, model/provider success, approval overturn rate, rollback rate, and Saurav corrections.

Smriti uses scorecard evidence to improve playbooks, routing, prompts, and context packs. New auto-fix/playbook behavior may start in shadow/propose-only mode and be promoted to automatic only after proven success under configured thresholds. Dashboard must show scorecard trends and regressions.

### 17.3 Prompt and playbook versioning

Every member prompt, routing policy, playbook, skill, template, and runbook must be versioned with author/source, date, change reason, diff/summary, evaluation result, and rollback to previous version.

A task must record prompt/playbook/policy versions used. Saarathi must detect performance regression after a version change and recommend or perform safe rollback under approval rules. No silent prompt changes.

### 17.4 Test-data and mock-data factory

Saarathi must include a shared **Test-Data Factory** capability for Sakshi, Saathi, and Rachna simulation work.

It should generate safe, repeatable, scenario-specific mock/test data using templates, schemas, seeded deterministic generators, domain rules, API mocks, DB seed/cleanup scripts where approved, edge-case/boundary data, negative cases, and volume data where needed. It must avoid real sensitive/production data unless explicitly approved and safely masked. Generated data must be traceable to scenario/task, isolated per parallel Sakshi instance where needed, and cleanable after testing.

Initial design: this is a shared capability/skill plus deterministic generators, not automatically a separate team member. Sakshi requests data, Saathi validates domain/technical rules, Rachna uses mock data for simulations only when Saurav asks. A dedicated mock-data member should be reconsidered only if data generation volume/complexity becomes a bottleneck.

### 17.5 Later-phase items

Skill library and shadow-mode promotion are important later-phase items; shadow mode is initially a policy within self-evaluation. Command palette, dependency/tech-debt hunter beyond Prahari Sonar/Snyk watching, and full environment drift/resource optimizer are nice-to-have later items, not core plan requirements.

---

## 18. Every team member must learn and adapt

All team members must be smart enough to learn and be adaptive.

Learning is not only Smriti's job. Smriti curates shared memory, but **every member has its own learning loop** in its domain, and Saarathi adapts orchestration itself.

### 18.1 Per-member learning

- **Saarathi:** learns Saurav's working style, language preference, approval patterns, report detail preference, task priorities, routing/model choices, instance scaling, and when to ask vs act.
- **Saathi:** learns codebase patterns, MIM domain rules, successful fix patterns, review findings, build failures, Saurav's coding preferences, and which approaches caused rework.
- **Sakshi:** learns flaky scenarios, false-failure patterns, selector/timing issues, useful evidence level, test-data templates, impacted-scenario selection, and speed bottlenecks.
- **Rachna:** learns Saurav's preferred document/visualisation styles, templates, and simulation patterns — but remains on-demand only.
- **Prahari:** learns normal vs abnormal signals, flaky jobs, alert thresholds, deduplication, predictive warning accuracy, and which alerts Saurav values.
- **Dhruv:** learns Harbor/OpenShift configuration patterns, deployment failure modes, environment templates, cleanup rules, and rollback success.
- **Smriti:** learns what to remember, confidence calibration, preference inference accuracy, stale-memory detection, and context-pack usefulness.
- **Anvesh:** learns investigation paths, evidence quality, useful sources/logs, and which hypotheses were confirmed or rejected. Remains read-only.

Instances of the same member share approved learnings through Smriti/playbooks, while task-specific context remains isolated to avoid cross-task contamination.

### 18.2 Learning loop

For every meaningful task, capture outcome, Saurav correction/feedback, success/failure, latency, token/model use, risk score accuracy, and reusable lesson. Convert lessons into memory, playbook, template, routing rule, test-data generator, or prompt improvement only when evidence supports it.

Adaptation must be measurable through the self-evaluation scorecard. A learning change is promoted only after evaluation/shadow-mode success where risk warrants it. Prompt/playbook/policy versions record every adaptation and allow rollback.

### 18.3 Guardrails

- No silent behavior drift: major autonomy, approval, safety, or personality changes need Saurav approval.
- Distinguish explicit Saurav instruction from inferred preference; store source, date, confidence.
- Saurav can view, correct, delete, or disable learned profile/memory/playbooks in Personalize Settings.
- Learning must never store secrets/credentials or expand permissions by itself.
- Corrections override older learnings immediately.
- If learning makes performance worse, scorecard detects regression and Saarathi rolls back versioned prompt/playbook/policy.

---

## 19. North star — Simple prompt, complete outcome, almost nothing for Saurav


Saurav's core expectation: he gives a simple prompt, Saarathi understands what he actually wants, team does everything, task completes quickly, and Saurav has to do almost nothing.

This is the product north star and acceptance test for every phase.

### 19.1 Intent understanding

Saarathi must infer intent from simple/incomplete prompts using conversation context, Smriti profile/project memory, current task/dashboard state, code/integration evidence, past decisions, and learned preferences. Saarathi should fill obvious gaps with sensible defaults instead of asking repeated questions.

Ask Saurav only when ambiguity is consequential: unclear business outcome, high risk/blast radius, production/DB/destructive action, deploy approval, conflicting instructions, or missing information that cannot be discovered. Prefer one focused question with recommended option.

### 19.2 End-to-end ownership

For an accepted task, Saarathi owns decomposition, member/instance/model assignment, parallel execution, verification, failure recovery, smart push, test/re-test loop, deployment preparation, status, and final report. Saurav should not need to coordinate members, repeat context, chase status, or manually connect steps.

For discussed tasks, Saarathi analyzes and presents the entire working plan first; implementation starts only after Saurav approval. After approval, Saarathi/team execute autonomously within approved scope and low-risk sub-steps auto-approve and flow. Big/risky/material-change work comes to Saurav with evidence, risk score, recommendation, and rollback. Deploy remains Saurav-approved. Rachna remains on-demand only. Anvesh remains read-only/deep-investigation only.

### 19.3 Speed and communication

Saarathi acknowledges immediately, streams progress, prioritizes Saurav chat/voice, parallelizes safely, uses fast lane/cache/playbooks/token-saver routing, and reports concise outcome first. Final report states what was done, verification evidence, risk/rollback where relevant, and only the decision still needed from Saurav.

### 19.4 Acceptance examples

- "Fix Jenkins failure" -> Prahari/Anvesh evidence as needed, Saathi fix, Sakshi verify, smart push, Dhruv prepare env, deploy approval request with risk/rollback.
- "Test this change" -> Saarathi presents testing working plan for Saurav approval, then Sakshi executes autonomously after approval, test-data factory data, parallel scenarios, failures grouped to Saathi, retest impacted/failed, evidence/report.
- "Deploy to temp" -> Dhruv prepares Harbor/OpenShift temp env, health checks, Sakshi smoke test if assigned, approval where required, rollback ready.
- "Why is pod crashing?" -> Anvesh/Saathi evidence, root cause, fix proposal or auto-fix under risk rules, verification.

Success metric: fewer Saurav prompts/questions/manual steps per completed task, faster completion, high first-time success, low correction/rollback rate, measured in self-evaluation scorecard.

---

## 20. Voice integration mode — Talk to Saarathi

Saurav decided to leave Skydive-like screen control and build voice integration so he can simply talk to Saarathi.

### 20.1 Experience

- Saurav talks only to Saarathi in one main voice/chat; Saarathi commands team internally in English and reports back.
- Voice supports English, Hinglish, Hindi, and Match-me from Personalize Settings.
- Saurav can address Saarathi by his chosen custom call name/aliases from Personalize Settings (default Saarathi); voice recognition and self-reference must use that name.
- Push-to-talk and optional wake/activation method subject to client VDI policy and available approved speech services.
- Streaming speech-to-text with live transcript, immediate acknowledgement, streaming text-to-speech response, and interruption/barge-in so Saurav can stop/correct Saarathi mid-sentence.
- Simple spoken prompt must trigger north-star behavior: intent understanding, end-to-end team execution, quick completion, concise spoken outcome.
- Voice commands include status, approvals, pause/resume/stop task, priority change, report detail, and follow-up questions.
- Dashboard/chat show transcript, task graph, approvals, evidence, and final report; voice is not the only record.

### 20.2 Safety and approvals

- Voice approval allowed only with clear confirmation flow for deploy/big/risky actions: Saarathi reads action, risk, impact, rollback, then Saurav confirms explicitly.
- Silence, unclear audio, or low transcription confidence is never approval.
- Sensitive actions may require dashboard confirmation under settings/policy.
- No password/credential dictation or storage.
- Mic mute, listening indicator, transcript correction, and voice disable in settings.

### 20.3 Technical discovery

Phase 0 must verify client VDI microphone/speaker access, approved STT/TTS options, browser/native constraints, latency, Hinglish/Hindi quality, wake-word feasibility, privacy/data handling, and fallback to chat. Do not build Skydive-like screen control in this plan.

### 20.4 Powerful Hindi/Hinglish/English understanding and transcription

Voice must easily understand and transcribe Saurav's natural language in Hindi, Hinglish, English, and mixed code-switching within the same sentence. Saurav should not need to speak in a special command format.

Requirements:

- Automatic language detection per utterance and Match-me response language; preserve original transcript and produce accurate internal English intent/task for team.
- Strong handling of Indian English/Hindi accents, natural pauses, fillers, incomplete sentences, corrections mid-sentence, names, and technical vocabulary such as MIM, Saathi, Sakshi, Saarathi, Jenkins, GitLab, OpenShift, Harbor, Sonar, Snyk, Angular, Spring Boot, branch/service/environment names.
- Custom vocabulary/context biasing from project memory, team names, services, branches, environments, recent tasks, and Smriti learned corrections.
- Streaming partial transcript, punctuation, confidence per segment, context-aware correction, and editable transcript before consequential action.
- Learn from Saurav transcript corrections and repeated phrases; adaptation versioned and reversible.
- Noise handling, echo cancellation where available, mic quality indicator, and graceful fallback to chat/push-to-talk.
- Confirm only low-confidence or consequential parts; do not slow normal conversation with repeated confirmation.
- Phase 0 must benchmark approved STT options with Saurav-style Hindi/Hinglish/English technical sentences for accuracy, latency, code-switching, custom vocabulary, privacy, and VDI compatibility. Choose provider through Model Provider Layer so STT/TTS can be swapped.

---

## 21. Finalization checklist

This plan is final for Kiro Phase 0 discovery and phased implementation, subject to codebase/client-policy findings.

Final scope includes:

- Separate Saarathi app only for Saurav on client VDI, connected to existing app; existing team Saathi/Sakshi untouched.
- Saarathi lead/personal assistant; Saathi, Sakshi, Rachna, Prahari, Dhruv, Smriti, Anvesh; max 3 instances per member, only when busy.
- Simple prompt -> intent understanding -> end-to-end execution -> quick verified outcome; Saurav does almost nothing.
- Chat + voice integration; English/Hinglish/Hindi/Match-me for Saurav, English internally; custom assistant call-name setting so Saurav can call Saarathi by any name he wants, default Saarathi.
- Speed-first fast lane, streaming, priority, compact context, latency measurement.
- Model Provider Layer with per-task model assignment, token-saver and degraded modes; no Ollama assumption.
- Risk/blast-radius score, self-evaluation scorecard, prompt/playbook versioning, test-data/mock-data factory.
- Every member learns and adapts with guardrails and rollback.
- Proactive monitoring/auto-fix, smart git push, deploy approval, Release Captain, task graph/rollback, digital twin, playbooks, universal search, predictive monitoring, context capture, briefings.
- Rachna on-demand only; Anvesh read-only/deep-investigation only; no Jira integration assumption; no Skydive-like screen control.
- Personality sliders: tone formal/friendly/bro, humor, detail, Hindi/Hinglish mix, proactive boldness; presets/preview/reset; never affects safety/accuracy/approvals/internal English.
- Decorative personalization: living orb/avatar, team avatars/colors, themes/accent, dashboard moods/layout, animated task graph, greeting screen, sound identity, celebrations, wallpaper/logo/nameplate, ambient status strip, typography/card style, seasonal theme, idle/screensaver, member badges/levels, achievement wall; lightweight, optional, reduced-motion/quiet-hours aware, speed-first.

Kiro must start with Phase 0 discovery, present file-mapped implementation plan, and wait for Saurav approval before coding.
