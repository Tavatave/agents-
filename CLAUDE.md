# CLAUDE.md

Guidance for Claude Code when working in this repository.

## gstack

This project uses [gstack](https://github.com/garrytan/gstack) — an AI-powered software factory that turns Claude Code into a virtual engineering team.

Use `/browse` from gstack for all web browsing. Never use `mcp__claude-in-chrome__*` tools.

### Available skills

Planning & strategy:
- `/office-hours` — Product interrogation with six forcing questions before coding
- `/plan-ceo-review` — Strategic scope challenge (Expansion, Selective Expansion, Hold, Reduction)
- `/plan-eng-review` — Architecture lock-in: diagrams, data flow, edge cases, test plan
- `/plan-design-review` — Design dimension audit (0–10) with feedback loops
- `/plan-devex-review` — Developer experience assessment across personas and TTHW
- `/autoplan` — One-command review pipeline (CEO → design → eng)

Design:
- `/design-consultation` — Full design system generation with landscape research
- `/design-shotgun` — 4–6 visual mockup variants with taste-learning iteration
- `/design-html` — Convert approved mockups into production-ready HTML
- `/design-review` — Post-ship design audit with atomic fixes and screenshots

Engineering & QA:
- `/review` — Staff engineer code review with auto-fixes
- `/investigate` — Systematic root-cause debugging (max 3 failed fixes)
- `/devex-review` — Live onboarding audit of docs and getting-started flows
- `/qa` — Browser-driven testing with bug fixes and regression tests
- `/qa-only` — QA methodology without code changes
- `/cso` — Security audit covering OWASP Top 10 and STRIDE

Release & operations:
- `/ship` — Release engineer: sync, test, audit coverage, open PRs
- `/land-and-deploy` — Merge PR, monitor CI, deploy, verify production health
- `/canary` — Post-deploy SRE monitoring (console errors, perf regressions)
- `/benchmark` — Performance engineering: page load and Core Web Vitals

Documentation & team:
- `/document-release` — Auto-update docs against shipped changes
- `/document-generate` — Author missing docs using the Diataxis framework
- `/retro` — Team-aware weekly retrospective with per-person trends
