---
name: staged-audit
description: >
  Stack-agnostic, multi-stage audit and hardening skill for web apps, APIs,
  mobile apps, and software projects. Covers line-by-line security fixes,
  high-concurrency stability (1,000-3,000+ users without freezing), skeleton
  loading, legal and compliance readiness, and pre-launch self-testing in
  controlled stages to keep token usage low.
---

# staged-audit

Run audits and fixes in controlled stages so token usage stays minimal and
changes remain clean, accurate, and verifiable across any stack.

## Operating Rules
- **One stage at a time by default:** Execute only the requested stage (or Stage 1 when starting a new audit) unless all stages are explicitly requested.
- **Minimal, targeted changes:** Fix root causes cleanly without adding unrequested features, abstractions, or verbose filler.
- **Stack-agnostic adaptation:** Adapt every check to the project's actual language, framework, runtime, database, and hosting environment.
- **Honest verification:** Distinguish clearly between what was verified directly in code or config and what requires runtime execution, load testing, or external infrastructure checks.

## Audit Stages
1. **Stage 1: Security and Line-by-Line Vulnerability Remediation** (`references/stage-1-security.md`)
   - Audit files point by point and line by line, fixing vulnerabilities immediately as found.
2. **Stage 2: High-Load Performance and Zero-Freeze Engineering** (`references/stage-2-scale-and-stability.md`)
   - Eliminate blocking paths and bottlenecks for 1,000 to 3,000+ concurrent users, and validate with staged load tests.
3. **Stage 3: Skeleton UI, Legal and Pre-Launch Readiness** (`references/stage-3-ui-and-compliance.md`)
   - Add skeleton loading, privacy policy, terms and conditions, cookie consent, asset license checks, and a pre-launch self-attack pass.

## Workflow
1. Detect or ask for the target project scope, stack, and environment if unclear.
2. Confirm which stage to run first and read only that stage's reference file.
3. Present concise findings, exact fixes applied, and any remaining runtime or deployment items.
