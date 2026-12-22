# AI Builder Governance Kit

Files for moderating and running AI and developer communities across GitHub, Discord, and social channels.

These docs handle the everyday problems that show up when developers share logs, scripts, and pull requests in public: leaked API keys, untested code snippets, incomplete bug reports, technical arguments, and service outages.

---

## What Is Inside

| File | What It Does |
| :--- | :--- |
| [`AI-BUILDER-GUARDRAILS.md`](./AI-BUILDER-GUARDRAILS.md) | Lists AI-specific failure modes, a 30-minute daily mod routine, a 3-tier escalation table with staffed-hours SLAs, limits of automated tools, and a 4-step crisis checklist. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Sets clear rules for bug reports, local testing, a 14-day stale-issue window, and AI-assisted pull requests. |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Sets behavior standards and requires a human moderator to review context before any ban or formal strike. |
| [`SECURITY.md`](./SECURITY.md) | Routes private vulnerability reports, treats accidental API key leaks as urgent fixes instead of rule breaks, and sets response times. |
| [`RESPONSE-WORKFLOWS.md`](./RESPONSE-WORKFLOWS.md) | Four repeatable steps for handling leaked keys, unverified PRs or scripts, technical conflicts, and active outages. |

---

## How to Use

1. Drop `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md` into your repo root or `.github/` folder.
2. Keep `AI-BUILDER-GUARDRAILS.md` and `RESPONSE-WORKFLOWS.md` in your moderator docs or handbook.
3. Turn on GitHub Private Vulnerability Reporting under **Settings > Code security and analysis** so `SECURITY.md` keeps reports private.
4. Pair these docs with simple automation (like GitHub `actions/stale` for 14-day timeouts and Discord AutoMod regex rules for secret detection) set to flag and hold posts for human review instead of auto-banning. Ready-to-use YAML and regex configs live in the companion repo `community-ops-automation-workflows`.

---

## Case Studies (`case-studies/`)

This folder will hold before-and-after rewrites of live open-source AI and developer tools. Each study covers what works today, what is missing, and the updated version using these files.

---

## About

Created by **Anita Umoren** ([github.com/anitaumoren](https://github.com/anitaumoren)).
