# How vibecheck Works

## The Problem With Vibe Coding

When you build with AI tools — Claude Code, Cursor, Copilot — you ship fast. Really fast. But AI assistants don't have architectural memory. They regenerate what they can't find. They create new files when they should reuse existing ones. After 3 months of this, you have:

- Duplicated logic in 4 different files
- `utils.ts` that does 12 unrelated things
- API routes named 3 different ways
- Files nobody calls anymore
- No clear boundary between modules

Traditional linters can't detect this. They look at code *today*. They can't tell you that a file is dangerous because your team touches it constantly and it's getting harder to understand every week.

## The Insight: Behavioral Analysis

The core idea behind vibecheck:

> **The files that change most often are where your team spends most of its time. If those files are also complex — that's where bugs live, that's where velocity dies, that's your highest-priority refactoring target.**

Two files can have the same complexity score. But one is touched 3 times a year, the other is touched 3 times a week. The second one is a hotspot. The first one doesn't matter yet.

## The Hotspot Matrix

```
         HIGH CHURN (touched constantly)
              │
   🟡 Monitor │ 🔴 Hotspot ← HIGHEST PRIORITY
   Watch for  │ Tech debt with
   drift      │ compound interest
              │
   ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ 
              │
   🟢 Ignore  │ 🟡 Someday
   Stable,    │ Complex but
   untouched  │ rarely touched
              │
         LOW CHURN
    LOW COMPLEXITY ──────── HIGH COMPLEXITY
```

Anything in the top-right quadrant is costing you velocity today.

## What vibecheck Measures

### Churn
Extracted directly from Git history with a single command:
```bash
git log --format=format: --name-only --since=90.days \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -50
```
No external tools needed. Every repo has this data.

### Complexity (proxy)
Without running a full static analysis tool, vibecheck uses:
- **File length** (lines of code) — a strong proxy for complexity
- **Naming smells** — files named `utils`, `helpers`, `misc`, `common` are structurally suspicious
- **Import count** — files imported by many others are high-coupling risk
- **Vague responsibilities** — detected through name + structure patterns

This is intentionally simple. You don't need cyclomatic complexity scores to know that a 900-line `utils.ts` touched 47 times is a problem.

### API Health
REST APIs have well-established naming conventions. Inconsistency in API naming is a signal of inconsistent thinking — usually multiple people (or AI sessions) implementing the same thing differently. vibecheck flags:
- Verbs in resource paths (`/getUser` → `/users/:id`)
- Mixed conventions in the same API
- Duplicate semantics
- Undocumented endpoints

## Who vibecheck Is For

- Solo founders and indie hackers
- Vibe coders who need a quick health check, not an enterprise dashboard
- Teams who want to understand their codebase fast

Free, open source, zero config.

## Running It Regularly

Architecture health is a trend, not a snapshot. Run vibecheck every 2–4 weeks and track:
- Are hotspots growing or shrinking?
- Are new red nodes appearing?
- Is the API surface getting more consistent?

The goal isn't a perfect score. It's to catch problems before they become rewrites.
