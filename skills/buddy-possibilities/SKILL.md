---
name: buddy-possibilities
description: "Curated catalog of what's realistically buildable with AI in 2026 — real examples, rough time budgets, reliability caveats. Buddy reads this in Phase 4 (Show) to ground proposals in concrete shapes instead of vague abstractions. Use when someone asks 'is X possible?' or 'what could AI do for this?'"
---

# What's Actually Possible in 2026 — A Grounded Catalog

Each entry: what it is, what it replaces, rough build time, what breaks it, what maintenance tax it carries. All examples assume Claude Code + filesystem unless noted.

---

## Text & Writing

### Weekly client status drafter
- **What:** Agent that reads a week's worth of project notes and drafts a status update in the client's preferred format.
- **Shape:** `~/.claude/agents/status-drafter.md`
- **Time to build:** 20-30 min
- **Works because:** Text in → text out is AI's strongest surface.
- **Breaks when:** The source notes are scattered across 4 apps. Works best when notes live in one place (Obsidian, Notion export, plain files).
- **Maintenance:** ~Zero. Tweak the prompt as your client list changes.

### Meeting notes cleaner
- **What:** Takes raw meeting notes or Otter/Granola transcripts, produces structured summary + action items.
- **Shape:** Template + skill, or a dedicated agent.
- **Time:** 15 min for the template, 30 for an agent.
- **Works because:** Structured extraction from unstructured text is well-solved.
- **Breaks when:** Transcripts are very long (>50k tokens) or poorly formatted.
- **Maintenance:** Low. Occasional tweaks when your format preferences change.

### Content repurposing
- **What:** Take one blog post, produce LinkedIn, Twitter, and newsletter variants.
- **Shape:** Agent with a style guide attached.
- **Time:** 45 min (mostly getting the style guide right).
- **Works because:** Rewriting for format is easy for LLMs.
- **Breaks when:** You need platform-native formatting (LinkedIn carousels, Twitter threads with images). Those need additional tooling.
- **Maintenance:** Low.

---

## Email & Communication

### Email triage notes
- **What:** Paste emails in, get back: "ignore / respond quickly / needs thought / defer to later". Not auto-reply — just triage.
- **Shape:** Skill with triage rules.
- **Time:** 20 min.
- **Works because:** Classification from natural language is reliable.
- **Breaks when:** You don't have clear rules. The skill works only as well as the rules you write down.
- **Maintenance:** You'll update the rules every few weeks as edge cases surface. Good — that's the system learning.

### Draft response library
- **What:** Templates for the 10 emails you write repeatedly (intro email, decline, follow-up, etc.).
- **Shape:** Markdown templates in a folder.
- **Time:** 10-30 min depending on how many you write up front.
- **Works because:** Templates were always the right answer; AI just makes them adaptive.
- **Breaks when:** You forget to use them. Real risk — capture habit matters more than tooling.
- **Maintenance:** Continuous. Add new templates as they come up.

---

## Research & Analysis

### One-off data extraction
- **What:** "Read these 50 product pages and give me a spreadsheet of price, features, company size."
- **Shape:** Python script or agent that uses WebFetch.
- **Time:** 45-90 min depending on how clean the pages are.
- **Works because:** Structured extraction is a core AI strength.
- **Breaks when:** Pages require JavaScript rendering (use Chrome-in-Claude) or login. Anti-bot measures kill it entirely.
- **Maintenance:** Zero — it's one-off. If you need it recurring, that's a bigger build.

### Company research brief
- **What:** "Give me a 1-page brief on this company: positioning, competitors, recent news."
- **Shape:** Agent with WebSearch + a brief template.
- **Time:** 30 min.
- **Works because:** Search + synthesis is one of the most valuable AI shapes.
- **Breaks when:** The company is small and has thin web presence. Output degrades gracefully — you still get something useful.
- **Maintenance:** Low.

---

## Personal Ops

### Morning brief
- **What:** Every morning: calendar for today + yesterday's open loops + one thing to focus on.
- **Shape:** Scheduled agent via launchd or cron.
- **Time:** 60 min (most of it is setting up the schedule).
- **Works because:** Routine + synthesis is scheduled-agent sweet spot.
- **Breaks when:** Your calendar lives somewhere without an MCP and you have to manually paste it in. Google Calendar MCP is now stable — worth setting up.
- **Maintenance:** Medium. The cron breaks on laptop reboots; expect to fix it every few months.

### Decision journal
- **What:** Prompt that helps you write down a decision + prediction + review date, then reviews old decisions.
- **Shape:** Template + an agent that reads the journal.
- **Time:** 20 min for the template.
- **Works because:** Structured reflection is easy to scaffold.
- **Breaks when:** You stop using it after 2 weeks. Tool won't save you — habit will. Start with the template only; add the agent when you've used it for a month.
- **Maintenance:** Almost zero.

---

## Code & Development

### Project CLAUDE.md
- **What:** A CLAUDE.md at the root of your project that gives Claude context about the codebase, conventions, your preferences.
- **Shape:** Single markdown file.
- **Time:** 15-30 min.
- **Works because:** This is the single highest-leverage file you can write for any Claude Code project. Pays off every session.
- **Breaks when:** Never. Just update it when things change.
- **Maintenance:** Periodic — review every few months or when architecture changes.

### Code review agent
- **What:** Agent that reviews your PR diff against a checklist you define.
- **Shape:** `~/.claude/agents/reviewer.md` + a checklist skill.
- **Time:** 45 min.
- **Works because:** Checklists + pattern matching is reliable.
- **Breaks when:** Your checklist is vague. Be specific — "no raw SQL in controllers" beats "good security practices."
- **Maintenance:** Update the checklist as your team's patterns evolve.

---

## Prototyping

### Single-file web prototype
- **What:** One HTML/Next.js file, one interaction. To *feel* if an idea has legs.
- **Shape:** `index.html` or `app/page.tsx`.
- **Time:** 15-60 min.
- **Works because:** UI from a description is now a solved problem.
- **Breaks when:** You mistake the prototype for a product. Disposable is the point.
- **Maintenance:** None — throw it away after you learn what you needed.

### Chrome automation script
- **What:** "Open 5 tabs, fill in this form, submit, close." Via Chrome-in-Claude.
- **Shape:** Script file or a skill.
- **Time:** 30-60 min.
- **Works because:** Most browser tasks are recordable and repeatable.
- **Breaks when:** The site changes its HTML. Selector-based automation is brittle.
- **Maintenance:** Medium — expect to fix it when sites redesign.

---

## What NOT to Build First

Worth flagging loudly. These sound appealing and usually disappoint:

- **A full email auto-responder.** Needs perfect judgment. You'll turn it off after one embarrassing reply.
- **A general-purpose "assistant."** Too vague. Build the specific thing; the assistant emerges from use.
- **Voice interfaces.** Fun to demo, rarely useful day-to-day, high maintenance.
- **A dashboard that aggregates everything.** The aggregation is easy; deciding what to look at is the hard part, and a dashboard doesn't help with that.
- **A multi-agent system on day one.** The coordination tax eats the value. Start with one agent; add more only when the one is load-bearing.

---

## Reliability Tiers (use this when proposing)

- **Tier 1 — rock solid:** templates, CLAUDE.md, workflow docs, skill files. These don't "run" — they're text that informs. ~100% reliable.
- **Tier 2 — mostly works:** agents invoked on demand, one-off scripts. ~90% reliable. Worth building.
- **Tier 3 — works if you watch it:** scheduled agents, browser automation, anything that runs unattended. ~70% reliable. Build only when the value justifies the babysitting.
- **Tier 4 — experimental:** anything requiring perfect judgment on noisy inputs. Usually not worth building yet.

Always state the tier when proposing.
