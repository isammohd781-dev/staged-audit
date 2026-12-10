# staged-audit

A lightweight, stack-agnostic, multi-stage audit and hardening skill for AI coding agents (such as Claude Code). Designed to keep token usage low while covering line-by-line security fixes, high-concurrency stability (1,000-3,000+ users without freezing), skeleton loading, legal/compliance items, and pre-launch self-testing.

## Stages
1. **Stage 1 — Security (`references/stage-1-security.md`):** Line-by-line vulnerability review and immediate fixes.
2. **Stage 2 — Scale & Stability (`references/stage-2-scale-and-stability.md`):** Eliminating freezes and bottlenecks for 1,000-3,000+ concurrent users.
3. **Stage 3 — UI & Compliance (`references/stage-3-ui-and-compliance.md`):** Skeleton loading, privacy policy, terms and conditions, cookie consent banner, copyright check, and pre-launch self-attack verification.

## Installation

### Option 1: Install via `skills` CLI
$repo = "$env:USERPROFILE\staged-audit"
New-Item -ItemType Directory -Force -Path "$repo\references" | Out-Null

@'
# staged-audit

A lightweight, stack-agnostic, multi-stage audit and hardening skill for AI coding agents (such as Claude Code). Designed to keep token usage low while covering line-by-line security fixes, high-concurrency stability (1,000-3,000+ users without freezing), skeleton loading, legal/compliance items, and pre-launch self-testing.

## Stages
1. **Stage 1 — Security (`references/stage-1-security.md`):** Line-by-line vulnerability review and immediate fixes.
2. **Stage 2 — Scale & Stability (`references/stage-2-scale-and-stability.md`):** Eliminating freezes and bottlenecks for 1,000-3,000+ concurrent users.
3. **Stage 3 — UI & Compliance (`references/stage-3-ui-and-compliance.md`):** Skeleton loading, privacy policy, terms and conditions, cookie consent banner, copyright check, and pre-launch self-attack verification.

## Installation

### Option 1: Install via `skills` CLI
~~~bash
npx skills add isammohd781-dev/staged-audit
~~~

### Option 2: Manual install (Claude Code)
~~~bash
git clone https://github.com/isammohd781-dev/staged-audit.git
~~~
Copy `staged-audit` into `~/.claude/skills/staged-audit`.

## License
MIT
