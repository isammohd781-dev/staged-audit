# staged-audit

A lightweight, stack-agnostic, multi-stage audit and hardening skill for AI coding agents such as Claude Code. Built to keep token usage low while covering line-by-line security fixes, high-concurrency stability (1,000-3,000+ users without freezing), skeleton loading, legal and compliance readiness, and pre-launch self-testing.

## Overview

Running a large security, performance, UI, and compliance checklist all at once inflates context and wastes tokens. `staged-audit` divides work into focused stages so the agent loads only the reference needed for the active stage.

## Audit Stages

1. **Stage 1: Security** (`references/stage-1-security.md`)
   Line-by-line vulnerability review and immediate fixes across secrets, transport security, authentication, authorization, input validation, SQL safety, file uploads, rate limiting, permissions, dependencies, logging, and headers or CORS.
2. **Stage 2: Scale and Stability** (`references/stage-2-scale-and-stability.md`)
   Eliminating freezes and bottlenecks for 1,000-3,000+ concurrent users through non-blocking execution, database and pool tuning, caching, timeouts and backpressure, and staged load testing.
3. **Stage 3: UI and Compliance** (`references/stage-3-ui-and-compliance.md`)
   Skeleton loading, privacy policy, terms and conditions, cookie consent banner, media license and copyright verification, and a pre-launch self-attack check.

## Installation

### Via `skills` CLI

~~~bash
npx skills add isammohd781-dev/staged-audit
~~~

### Manual Installation (Claude Code)

~~~bash
git clone https://github.com/isammohd781-dev/staged-audit.git
~~~

Copy the `staged-audit` directory into `~/.claude/skills/staged-audit`.

## Usage

Invoke `staged-audit` in your agent prompt and specify which stage you want to run. By default, work proceeds one stage at a time starting with **Stage 1**, followed by **Stage 2** and **Stage 3**.

## License

This project is licensed under the [MIT License](LICENSE).
