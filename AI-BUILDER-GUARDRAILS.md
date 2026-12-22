# AI Builder Guardrails

Moderation rules, escalation tiers, and crisis steps for AI developer communities.

---

## 1. Human Review Before Bans

Automated tools (Discord AutoMod, regex secret scanners, spam filters) do one job: **flag, hold for review, or apply a short cooldown**. They never issue permanent bans or public strikes on their own.

A human moderator reads the full thread before taking action. Mistakes are different from bad intent. A developer who accidentally pastes a live API key in a debug log needs fast help rotating it, not a warning on their account.

---

## 2. Common AI Community Failure Modes

Standard rules miss the technical ways AI builder spaces actually break. Moderators watch for these four issues:

* **Leaked API keys and tokens:** People pasting OpenAI, Anthropic, Hugging Face, AWS, or cloud keys inside terminal logs, `.env` snippets, or screenshots.
  * *What to do:* Delete or hide it right away, send a private DM telling them to revoke and rotate the key, and log zero strikes.
* **Untested AI scripts and prompt injections:** People sharing unverified, LLM-generated shell commands (like destructive `rm -rf`, blind `curl | sh`, or sketchy installs) or hidden prompt injections inside shared YAML configs, MCP setups, or agent skills.
  * *What to do:* Hold or quarantine the snippet, post a clear warning reply, and ask for a tested source before restoring it.
* **Low-effort AI pull requests and issues:** Auto-generated bug reports or PRs submitted without reproduction steps, OS/runtime versions, or proof of local testing.
  * *What to do:* Add a `needs-info` label and ask for the 4-field reproduction checklist. Close after 14 days with one reminder nudge on day 7.
* **Gated weights, piracy, and private data:** Sharing gated model weights, pirated datasets, or private company/customer data in public help channels.
  * *What to do:* Remove the link or file right away, explain the rule plainly, and move repeat cases to Tier 2 or Tier 3.

---

## 3. Daily Mod Routine (30 Minutes)

Built for a solo or small team covering global timezones:

* **Morning check (15 min):** Clear AutoMod and spam queues, scan overnight error logs for leaked keys, and tag unanswered help threads by OS or component.
* **Midday check (10 min):** Check busy or heavily downvoted threads for rising friction and link duplicate bug reports to one tracking issue.
* **End-of-day handoff (5 min):** Leave a 3-line note in the private mod channel listing open Tier 2 or Tier 3 issues, active outages, or threads waiting on a maintainer.

---

## 4. Three-Tier Escalation Table

*SLAs apply during staffed moderator hours. After-hours Tier 3 incidents trigger automatic slow mode or quarantine until the next on-call maintainer is online.*

| Level | Trigger | Action & Owner | Response Time |
| :--- | :--- | :--- | :--- |
| **Tier 1: Low** | Accidental API key leak, duplicate bug report, off-topic promo, mild friction. | AutoMod flags or holds; moderator removes or redirects privately. No strike logged. | 4 to 12 hours (immediate when leaked keys are spotted) |
| **Tier 2: Medium** | Repeat rule breaks, untested destructive scripts, personal attacks in PR review, false security claims. | Short mute or thread lock, private DM citing the exact rule, formal warning logged internally. Owner: Lead Community Manager. | Within 2 hours |
| **Tier 3: High** | Doxxing, targeted harassment, bot raids, active credential-stealing exploits, legal takedowns. | Immediate channel lock or slow mode, remove content, save screenshots privately, and escalate to Core Maintainers, Security, Legal, or Platform Trust & Safety. | 15 to 30 minutes |

---

## 5. What Automated Tools Do Well (and Where They Fail)

**Where automation helps:**
* Catching regex-matched key formats (`sk-`, `hf_`, bearer tokens) in milliseconds before people copy them.
* Holding phishing links, crypto spam, and copy-paste bot floods during busy launches.
* Grouping overnight spikes in complaints so teams spot outages or broken releases early.

**Where automation fails:**
* Normal developer language ("kill the child process", "abort the pipeline", "this API is killing me") gets wrongly flagged as violent or abusive.
* Direct, blunt technical feedback from non-native English speakers or senior engineers gets misread as rude.
* Standard mod bots cannot tell whether a Python script, Docker command, or prompt config is safe or subtly destructive.

---

## 6. Crisis Checklist (4 Steps)

Use this for major outages, breaking releases, viral backlash, or coordinated raids:

1. **Verify (0 to 15 min):** Confirm facts with Core Maintainers or Engineering. Never guess the cause.
2. **Contain (5 to 20 min):** Turn on Discord slow mode, pause auto-invites during raids, or lock affected GitHub threads so updates stay easy to find.
3. **Update (15 to 30 min):** Post one honest update stating what is known, any safe workaround, and the exact UTC time of the next update.
4. **Follow up (24 to 72 hours after the fix):** Share a short note explaining what broke, what changed to prevent a repeat, and credit anyone who helped report or verify it.
