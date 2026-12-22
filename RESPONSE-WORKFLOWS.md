# Moderation & Incident Response Workflows

Step-by-step workflows for the four most common moderation events in an AI developer community. Each workflow lists the trigger, exact action steps, and a short message written the way a real community manager talks.

---

## Workflow 1: Accidental API Key or Secret Leak

* **Trigger:** A live API key, bearer token, or `.env` snippet shows up in logs, screenshots, or PR diffs.
* **Steps:**
  1. Delete or hide the post right away (edit revision history if posted on GitHub).
  2. Log zero strikes on the user's account.
  3. Send the private DM below.
  4. Check the thread if they repost cleaned logs to make sure no secret remains.
* **Message (Private DM):**
  > Hi, quick heads up. I removed your last message because it had an unredacted API key in the log. Per our `SECURITY.md`, we treat accidental leaks as urgent fixes rather than rule breaks, so there is no warning on your account.
  >
  > Please revoke and rotate that key in your provider dashboard right away since anything posted publicly should be treated as exposed. Once you swap it out and strip the key from the log, feel free to repost your question and we will help debug it.

---

## Workflow 2: Unverified AI PR or Destructive Script Removal

* **Trigger:** An auto-generated PR missing local testing, a duplicate issue lacking reproduction steps, or an untested destructive shell command.
* **Steps:**
  1. Add a `needs-info` label (or quarantine the snippet if there is executable risk).
  2. Post a short reply acknowledging the effort, asking for the missing details, and explaining the 14-day window.
  3. Leave one friendly reminder nudge on day 7.
  4. Close automatically on day 14 if there is no reply.
* **Message (Public Reply):**
  > Hey, thanks for putting this together. I have paused review on this for now because we need to verify it safely before merging or running it, per our `CONTRIBUTING.md`.
  >
  > Could you add your OS, tool version, and quick proof that you tested this locally (with any keys removed)? I have added the `needs-info` label. We will leave one reminder on day 7 and close this on day 14 if there is no reply, and you are always welcome to reopen once those details are in.

---

## Workflow 3: Technical Conflict De-Escalation

* **Trigger:** A PR review, GitHub Issue, or Discord thread shifts from code feedback to personal remarks.
* **Steps:**
  1. Turn on a short cooldown or temporarily lock the thread.
  2. Acknowledge the technical disagreement, tie the boundary back to `CODE_OF_CONDUCT.md`, and explain how to reopen the conversation.
  3. Follow up privately only if the behavior repeats after the thread reopens (Tier 2).
* **Message (In-Thread Reply):**
  > I'm stepping in here because the conversation is shifting away from the code. Technical disagreement is completely welcome, and we want those tradeoffs debated, just without personal remarks per our `CODE_OF_CONDUCT.md`.
  >
  > I'm locking this thread for an hour so everyone can reset. When it reopens, let's keep replies focused on the technical question, with benchmarks or a repro case if you have them.

---

## Workflow 4: Active Outage or Coordinated Incident Update

* **Trigger:** A confirmed service outage, breaking release, security issue, or coordinated channel raid.
* **Steps:**
  1. Verify the facts with Engineering or Core Maintainers (0 to 15 min).
  2. Turn on slow mode or lock affected channels so updates stay visible.
  3. Post one clear update acknowledging the issue, sharing any safe workaround, and giving a real UTC time for the next update (never guess a fix ETA).
  4. Share a short recap 24 to 72 hours after the fix noting what broke and what changed.
* **Message (Public Update):**
  > Hey everyone, sharing a quick status update. We are seeing confirmed errors on [affected endpoint or feature] and Engineering is actively investigating. Thanks to everyone who flagged logs early.
  >
  > Per our `SECURITY.md`, we are holding temporary [channel restriction or safe workaround] so updates stay clear while we dig in. We do not have a fix time yet, so we will post the next update by **HH:MM UTC** even if investigation is still underway. You can follow progress in the linked tracking issue.
