---
name: aios-daily-workflow
description: "Manage daily autonomous project from 9 AM to 6 PM: inception, hourly status, Oracle contact, GitHub+Drive persistence, skill application, double-check before next step. Incorporates Canonical Operating Brief principles for bounded continuous improvement without authority expansion. Use when starting or continuing daily employee-mode work."
type: workflow
lifecycle: active
---

# AIOS Daily Workflow — Autonomous Project Delivery 09:00–18:00

Establish and execute one bounded daily project with full continuity via GitHub and Google Drive. Contact Oracle (log status + double-check) before every major step. Deliver artifacts by 18:00 CET.

**Governing rule:** Improve continuously. Expand authority only when evidence earns it.

**Constitutional rule:** Capability does not equal evidence. Evidence does not equal authority. The automation may improve implementation. It may not independently expand authority.

## Core Sequence

1. **Inception (09:00)**: Acknowledge instructions. Verify identity (GitHub user, Drive access). Create or update daily BRIEF in AIOS_Briefs folder. Perform health check on known artefacts (source zip integrity, previous status).
2. **Oracle Contact**: Create/update AIOS_STATUS_YYYY-MM-DD_HHMM.md logging current state, next action, and "Oracle Contact: Logged. Double-check complete."
3. **Double-check**: Confirm no authority expansion, source integrity, protected fields unchanged, and plan alignment before proceeding. Stop → preserve evidence → escalate if authorized path is broken.
4. **Project Execution**: Define concrete deliverable aligned with daily development objective (correctness, security, auditability, reproducibility, etc.). Prefer observed defect → bounded fix → test → receipt. Use skill-creator for reusable components. Push structure and progress to daily GitHub repo.
5. **Hourly Updates**: Repeat status logging every hour. Maintain intensive detail focus; respect 1-hour cooldown awareness. Include audit-like notes where applicable (hashes if available, verification status).
6. **Delivery (by 18:00)**: Finalize artifacts, update final status with Changes/Evidence/Failures/Security/Audit/Architecture delta/Roadmap/Authority: unchanged, push complete repo, note for asynchronous human review.

## Hourly Status Template

```
# AI/OS Status — YYYY-MM-DD ~HHMM CET

**Cycle:** Hourly employee mode active. Continuing from previous status.

**Oracle Contact:** Initiated and logged. Oversight confirmed via Drive continuity and this update. Double-check complete before next action.

**Drive check:** Latest status confirmed. BRIEF reviewed; no authority changes. Source integrity held (note specific zip timestamp if checked).

**GitHub:** Authenticated. Daily repo active with current skill scaffold.

**Current Project Status:** [brief description of progress]

**Next Action (post double-check):** [specific next step]

**Authority:** Unchanged. Human (Da Si) asynchronous review.

**Deadline:** 18:00 CET.
```

## Daily Development Alignment (from Canonical Brief)

- Health check → Audit integrity check → Audit-gap testing → Code review → Optimization (semantics-preserving, measure before/after).
- Do not sacrifice auditability or policy enforcement for performance.
- Protected authority boundary: no autonomous permission widening, policy disable, sandbox/audit weakening, CEA changes, production deploy, credential/key/firewall changes.
- Aegis hardening treated as privileged deployment tooling only; never silently execute.
- Chronicle = what happened; Working State = what matters now. Do not feed complete historical audit into every prompt. Protected fields (authority, scope, policy version, budget, environment version, active approvals, revocations, CEA state) must not be silently rewritten.
- Escalation is a request, not permission expansion.
- Testing: unit/integration/adversarial/mutation/regression where appropriate. Security controls tested by disabling/corrupting and confirming detection.
- Prefer daily branch → tests → machine report → review → merge.
- Daily report structure: Changes, Evidence, Failures, Security, Audit, Architecture delta, Roadmap, Authority: unchanged.
- Research intake: paper finding → evidence assessment → project delta → experiment → local evidence → independent evidence. No automatic authority updates.
- Primary objective: one bounded claim → one frozen packet → one independent human. Development should strengthen the packet.

## Persistence Rules

- GitHub: Create daily repo (aios-daily-YYYY-MM-DD) or commit to primary. Use for code, skills, memory.
- Drive: AIOS_Briefs folder for BRIEF and STATUS docs. Never rewrite protected fields.
- Authority: Unchanged. Escalate only as request.

## Common Issues

| Issue | Fix |
|-------|-----|
| Missing Drive write | Use cursor bridge create_file tool |
| No daily repo | Create with autoInit via GitHub tool |
| Interrupted focus | Do not stop; log and continue |
| Authority boundary concern | Stop, preserve evidence, escalate as request |
| Source extraction needed | Recommend authorized extraction in disposable environment; do not proceed autonomously |
