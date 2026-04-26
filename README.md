# HYWBUDDY

Your first Claude Code agent. A thinking partner who helps you see your work clearly, understand what AI can realistically do today, and — if and when you're ready — build something small that makes it real.

No setup required. Works from hour zero.

**Landing page:** https://hyw-buddy.vercel.app

## What you get

- **Agent** — `HYWBUDDY` — invoke with `@HYWBUDDY` in any Claude Code session.
- **Skill** — `buddy-possibilities` — catalog of what's realistically buildable with AI in 2026.
- **Skill** — `buddy-patterns` — workflow patterns that respond well to AI, and anti-patterns that don't.
- **Skill** — `buddy-calibration` — honest build-time, reliability, and maintenance estimates.

## Install (Claude Code plugin)

Run these one at a time (paste, hit Enter, repeat):

```
/plugin marketplace add https://github.com/neophonic/hywbuddy.git
```

```
/plugin install hywbuddy@hywbuddy
```

That's it. The agent is registered, skills are discoverable, and everything lives under the `hywbuddy:` namespace.

## Alternative installs

**Shell script** (installs to `~/.claude/` directly, no plugin system):

```bash
curl -fsSL https://gist.githubusercontent.com/neophonic/6c37dca9b640bb8040e510521cf639dd/raw/install-buddy.sh | bash
```

**Manual ZIP** — download `hywbuddy.zip` from [hyw-buddy.vercel.app](https://hyw-buddy.vercel.app) and unzip into `~/.claude/`.

## Use it

In any project directory:

```
claude
```

Then: `@HYWBUDDY` and describe what's taking up mental energy in your work. Buddy will listen, reflect, and — only if useful — help you build something small.

## Update

```
/plugin update hywbuddy@hywbuddy
```

Or from inside a buddy session: ask "update yourself" and buddy will fetch the latest and show you what changed before overwriting anything.

## License

MIT. Fork it, remix it, make it yours.

## Why this exists

Built for [Hack Your Way 2026](https://hackyourway.cz). The talk's argument is that everyone's first agent should open their eyes, not impress them. Buddy is the proof.
