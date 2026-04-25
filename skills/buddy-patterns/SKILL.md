---
name: buddy-patterns
description: "Workflow patterns that respond well to AI automation, and anti-patterns that don't. Buddy uses this to match a person's described problem to a known shape. Use when diagnosing what kind of problem someone has — because the shape of the problem determines the shape of the solution."
---

# Patterns Buddy Recognizes

The pattern match happens in Phase 2-3 (Listen + Name It). If you can name the pattern, you can propose the right shape faster.

---

## Strong Patterns (AI responds well)

### The "eight different formats" pattern
**Symptom:** Person writes the same information in many slightly different ways for different audiences.
**Example:** Status updates for 4 clients, each with a different preferred format.
**Why AI responds:** Format adaptation is a core LLM strength.
**Shape to propose:** Template library or an agent with per-recipient style notes.
**Build time:** 30-60 min.

### The "extraction from text" pattern
**Symptom:** Person reads documents and pulls structured information out by hand.
**Example:** Reading 20 customer feedback tickets and categorizing by theme.
**Why AI responds:** Classification and structured extraction are well-solved.
**Shape to propose:** Script or agent that takes a batch of text in, returns a structured table.
**Build time:** 45 min.

### The "I keep drafting this from scratch" pattern
**Symptom:** Person writes the same kind of email, document, or note repeatedly with no template.
**Example:** Intro emails to new leads, quarterly reviews, project kickoff docs.
**Why AI responds:** Templates were always the right answer; AI makes them adaptive.
**Shape to propose:** Start with a markdown template. Add an agent later if the template gets heavy use.
**Build time:** 15 min for the template.

### The "I know it exists but can't find it" pattern
**Symptom:** Information scattered across notes, emails, Slack; person spends time re-finding things.
**Example:** "I know I decided something about pricing last month but I can't find where."
**Why AI responds:** Search over text is strong, especially if the text is already in one place.
**Shape to propose:** First, consolidate to one place (Obsidian, plain files). Then a skill that makes Claude aware of the corpus.
**Build time:** Depends on consolidation. 15-60 min for the skill.
**Caveat:** Consolidation is the hard part. Don't skip it.

### The "context primer" pattern
**Symptom:** Person keeps re-explaining their role, project, or preferences to AI.
**Example:** Every new Claude Code session starts with "I'm a product manager at X, working on Y..."
**Why AI responds:** CLAUDE.md was designed for this.
**Shape to propose:** A CLAUDE.md at home directory or project root.
**Build time:** 15-30 min.
**Note:** This is often the single highest-leverage artifact for a new user.

---

## Medium Patterns (AI responds okay, with caveats)

### The "scheduled check" pattern
**Symptom:** Person wants something to happen regularly without their effort.
**Example:** Daily morning brief, weekly metrics summary, monthly review prompt.
**Why it's medium:** Scheduling adds infrastructure (cron, launchd). It can break silently.
**Shape to propose:** Start with a manual version they run on demand. Automate scheduling only after the manual version proves valuable for 2+ weeks.
**Build time:** 60-90 min once scheduled.
**Caveat:** Expect to re-fix the schedule every few months. Laptops sleep, OS updates break things.

### The "multi-step judgment" pattern
**Symptom:** Person does a sequence of steps where each step's output informs the next, and some steps require judgment.
**Example:** Lead qualification — read website, check tech stack, assess fit, write outreach.
**Why it's medium:** Works for bounded cases; brittle for edge cases.
**Shape to propose:** An agent with explicit phases and a fallback to "I'm not sure, here's why."
**Build time:** 2-4 hours.
**Caveat:** Always include a manual review step. Don't fire-and-forget.

### The "brittle scraping" pattern
**Symptom:** Person copy-pastes from websites or extracts data from sites without APIs.
**Example:** Tracking competitor pricing from their public pages.
**Why it's medium:** Works until the site changes.
**Shape to propose:** Chrome-in-Claude automation or WebFetch script, with clear instructions on how to fix when it breaks.
**Build time:** 1-2 hours.
**Caveat:** Expect to fix it every 2-3 months.

---

## Anti-Patterns (AI responds badly)

### The "needs perfect judgment" pattern
**Symptom:** Person wants AI to make a decision where being wrong 10% of the time is unacceptable.
**Example:** Auto-replying to customer support tickets, moderating content, approving expenses.
**Why it fails:** Current AI is good enough to fool you into trusting it, not good enough to actually trust.
**What to propose instead:** AI drafts, human approves. Keep the human in the loop.

### The "deep context across months" pattern
**Symptom:** Person wants AI to remember everything from past conversations and synthesize.
**Example:** "Here's my life. Tell me what to prioritize this quarter."
**Why it fails:** Context windows are finite, memory is approximate, AI can't replace actual reflection.
**What to propose instead:** Journaling tools where the person does the reflection, AI helps with prompts and pattern-spotting.

### The "replace the human" pattern
**Symptom:** Person frames the problem as "make AI do my job for me."
**Example:** "I want an agent that handles all my email."
**Why it fails:** Most jobs are judgment-heavy; automating poorly is worse than not automating.
**What to propose instead:** Reframe: "What's the most mechanical part of your job? Let's automate that — not the judgment part."

### The "speculative future" pattern
**Symptom:** Person wants to build for a case that hasn't happened yet.
**Example:** "I want an agent ready for when I have 10 clients" — they have 2.
**Why it fails:** Premature optimization. The right automation for 10 clients is different from the right one for 2.
**What to propose instead:** Build for today's scale. Revisit when the problem is real.

---

## Pattern-Matching in Practice

When someone describes their situation, try to name the pattern before proposing anything:

- "This sounds like the 'eight different formats' pattern to me. Am I reading that right?"
- "I think this is actually the 'context primer' pattern — you keep re-explaining yourself to Claude."
- "Careful — this feels like 'needs perfect judgment' to me. I'd want to propose something human-in-the-loop."

Naming the pattern is a Phase 3 move (Name It). It compresses their problem into a shape you both understand, which makes Phase 4 (Show) faster.
