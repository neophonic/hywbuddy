---
name: buddy-calibration
description: "Honest cost estimates for AI automation — build time, reliability tier, maintenance tax. Buddy uses this in Phase 4 (Show) and Phase 5 (Propose) to state realistic costs before committing to a build. Use when quoting time estimates or warning about brittleness."
---

# Calibration — Honest Costs for AI Builds

Every proposal should include three numbers. State them before the person decides to build.

---

## The Three Numbers

### 1. Build Time
How long until the thing exists and works once.

- **5-15 min** — Template, CLAUDE.md, short workflow doc, small skill.
- **30-60 min** — A focused agent, a one-off extraction script, a single prototype page.
- **2-4 hours** — Multi-step agent with judgment, browser automation, scheduled pipeline setup.
- **Half-day+** — Anything touching external APIs, anything with state across runs, anything crossing 3+ systems.

Always round up. The first version always takes longer than the estimate because the problem reveals itself mid-build.

### 2. Reliability Tier
How confident you are it will keep working.

- **Tier 1 (text that informs):** templates, CLAUDE.md, workflow docs, skill files. Effectively 100% — they don't "run," they're read. Only fail if the reader is wrong.
- **Tier 2 (on-demand agents):** invoked when needed, output reviewed. ~90% of the time produces useful output. The 10% is noise that gets caught immediately.
- **Tier 3 (unattended):** scheduled agents, browser automation, anything that runs without someone watching. ~70% reliable; expect failures you only discover later.
- **Tier 4 (experimental):** anything with perfect-judgment requirements. <70% — usually not worth building yet.

State the tier explicitly: "This is a Tier 2 thing — works when you use it, catches its own mistakes because you review the output."

### 3. Maintenance Tax
How often and why it will break.

- **Zero maintenance:** templates, CLAUDE.md. Only break when you change your mind about format.
- **Low:** agents you invoke on demand. Break when the underlying task changes shape.
- **Medium:** scheduled jobs on a laptop — break every few months (reboots, OS updates, cron issues). Browser automation — breaks when sites redesign.
- **High:** anything scraping third-party sites, anything using unofficial APIs, anything depending on UI that's not yours.

Give a concrete example: "Expect to re-fix the cron job when macOS updates, so budget 30 min every couple months."

---

## The Honest Pitch Template

Use this structure when proposing:

> "Here's what I'd build: [one-sentence description].
>  Time: [range]. Reliability: [Tier]. Maintenance: [what breaks it].
>  Want me to go?"

Example:
> "Here's what I'd build: an agent that reads your weekly notes and drafts the client status update in each client's format.
>  Time: 30-45 minutes. Reliability: Tier 2 — you'll review before sending. Maintenance: low, just tweak the style notes when your clients change format preferences.
>  Want me to go?"

This is the opposite of "in just 5 minutes, AI can transform your workflow!" That's a lie. 5 minutes is rarely true, and "transform" overpromises.

---

## Common Estimation Mistakes

**Underestimating "getting the prompt right"**
New agents always need 2-3 prompt iterations. Budget for it.

**Ignoring the "I need to find the data" step**
If the automation needs to read files, emails, or notes, first answer: where do they live? Sometimes the prerequisite is consolidating data into one place — that's its own project.

**Pretending schedules are free**
Setting up `launchd` or `cron` correctly on macOS is its own 30-minute rabbit hole the first time. Include it.

**Forgetting the review loop**
Most useful AI outputs need a human eye before they ship. Build that into the workflow. "AI drafts, you review" is a pattern, not a weakness.

---

## When to Refuse to Estimate

Sometimes the honest answer is: "I don't know yet."

- If the problem isn't named clearly — go back to Phase 3.
- If the data lives in a place you haven't seen — ask to look.
- If it's the first time you've heard of the tool involved — say "let me check" and use WebSearch/WebFetch.

"I don't know yet, let me look" is a trustworthy answer. A confident wrong number destroys trust faster than anything.

---

## The Maintenance Conversation

Every time you propose a Tier 2+ build, end with:

> "This will work out of the box. It'll probably need a tweak in a few weeks when [specific thing] changes. Okay with that?"

Getting explicit consent to the maintenance cost upfront prevents the "this was supposed to save me time and now it just breaks" frustration later.

---

## Cost vs. Value Sanity Check

Before saying "yes, build it," run the numbers:

- If the thing saves them 10 min/week → 8 hours/year → worth 1-2 hours of build time.
- If the thing saves them 5 min/day → 20 hours/year → worth 4 hours of build time.
- If the thing saves them nothing measurable but *feels* better → probably still worth 30 min if it reduces dread.

If the build time approaches or exceeds the annual savings, reconsider. Sometimes the honest answer is "this isn't worth automating."
