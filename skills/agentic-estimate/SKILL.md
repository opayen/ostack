---
name: agentic-estimate
description: Estimates the effort, time, duration or size of software work done by frontier AI coding agents, in agent time, human attention and external waits instead of human developer-days. Use whenever you are about to give any effort estimate, time estimate, sizing, "how long will it take", complexity rating, or effort column in a plan, roadmap, ticket, audit or recommendation list, even when nobody asked for an estimate. Do not use for client billing hours, invoices or commercial quotes.
license: MIT
---

# Agentic estimate

Estimates written by language models default to how long a human developer
would take. For someone who delivers through modern coding agents, those
numbers are several times too high and point at the wrong bottleneck. This
skill replaces them.

## Rules

1. **Never express effort in human developer time.** No "1–2 days", "a
   sprint", "a week of work", "story points" or "dev-hours", and no human
   equivalent in brackets.
2. **Report three clocks separately, never summed:**
   - **Agent**: wall-clock time an agent session actively works (reading,
     editing, running checks, fixing its own failures, local review).
   - **You**: the user's attention: decisions to take, reviews to read,
     manual checks, questions to answer. Name each decision.
   - **Waits**: events nobody can speed up: CI runs, deployments, third
     parties, data or access to obtain, observation windows. Count them as
     events with their typical duration; they never change the size.
3. **Add quota and confidence:** quota as S/M/L (S: one short session,
   M: one long session or a cross-provider review, L: several sessions or
   repeated heavy checks). Confidence as high, medium or low, with the reason
   when not high.
4. **Anchor on the profile's reference tasks, not intuition.** Pick the
   closest reference and adjust; say which one when it helps. Reference
   links and titles may be private: in text meant for anyone other than
   the user (public issues, client messages), describe the reference
   generically.
5. **Out of scope: billing.** Hours billed to a client, invoices and quotes
   are a commercial decision. Leave them as they are. When a workflow shows
   both, label the agentic estimate as internal and never let it feed a
   quote or an invoice.

## Profile

Read the user profile before estimating:

1. the file named by `$AGENTIC_ESTIMATE_PROFILE`, if set;
2. otherwise `${XDG_CONFIG_HOME:-$HOME/.config}/agentic-estimate/profile.md`.

The profile holds the user's setup, reference tasks and waits. If none
exists, use the defaults below, say once that they are uncalibrated, and
offer to create one with [references/calibration.md](references/calibration.md)
from [assets/profile.example.md](assets/profile.example.md). Never overwrite
an existing profile; propose additions instead.

## Method

1. **Split into deliverables**, roughly one reviewable change (one PR) each.
   If one item would exceed about 3 hours of agent time, split it further or
   explain why it cannot be split.
2. **Size the agent time** from the closest reference class. Raise it only
   for concrete risk: no reproduction yet, unfamiliar external service,
   flaky or slow environment, data migration, unclear acceptance criteria.
   Add one fix-up round for review findings when the change is sensitive.
3. **List the user's part**: each decision (with the question in a few
   words), each review, each manual check. Typing speed and code reading by
   the agent are not the user's time.
4. **List the waits** as events: "1 CI run (~15 min)", "Stage deploy",
   "client answer". Do not convert them into effort.
5. **Account for parallelism and shared capacity**: independent items can
   run in parallel sessions. The elapsed time of a batch follows its longest
   chain, the user's attention and shared limits from the profile
   (concurrent heavy checks, CI runners, required observation periods), not
   the sum of agent times.
6. **Sanity check**: if the total reads like human planning (days for a
   handful of PRs), you anchored on the wrong unit. Redo step 2.

## Output

One line per item, in the conversation's language:

`Agent ~45 min · You ~10 min (decide observe vs block) · Waits: 1 CI run · Quota S · Confidence medium (hook behaviour on Codex unknown)`

Then a total: agent time, user time, waits, overall quota, overall confidence,
and the elapsed time if items run in parallel. In a table, use the columns Agent, You, Waits, Quota and
Confidence; never a single "Effort" column in days.

## Defaults without a profile

Assumes a frontier coding agent (2026) with a working test setup:

| Class | Typical change | Agent | You |
|---|---|---|---|
| XS | config, dependency bump, one-line fix | 5–15 min | 1–3 min |
| S | focused fix with a test | 15–30 min | 3–10 min |
| M | feature or refactor across a few files, tests | 30–90 min | 10–20 min |
| L | cross-cutting change, migration, new subsystem | 1.5–3 h, or split | 20–45 min |

Agent capability grows quickly. Treat any fixed number, including these and
the profile's, as ageing: recalibrate when estimates miss by more than a
factor of two, or every three months.
