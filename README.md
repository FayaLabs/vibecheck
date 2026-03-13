# vibecheck

Codebase health audit for vibe coders. By Faya Labs.

No install. No dependencies. One prompt file.

---

## What it does

Analyzes your Git history + code structure and gives you:

- **Hotspot matrix** — files ranked by how often they change x how complex they are
- **Architecture diagram** — color-coded module map with fullscreen view
- **API audit** — flags REST naming issues and inconsistencies
- **HTML report** — opens in any browser, dark theme, everything in one page

Reports are saved in `vibecheck/` with timestamped filenames like `2026-03-13T14-30-auth.html`.

---

## Setup

`vibecheck.md` is the entire tool — a single prompt file. Copy it into your AI coding environment:

### Claude Code

```
~/.claude/commands/vibecheck.md
```

Then run `/vibecheck` in any project.

### Cursor

Copy `vibecheck.md` into your project as:

```
.cursor/prompts/vibecheck.md
```

Then reference it with `@vibecheck` in chat, or use it as a prompt file.

### Windsurf

Copy `vibecheck.md` into your project as:

```
.windsurfrules/vibecheck.md
```

Or paste its contents into a Windsurf rule.

### Any other AI coding tool

Paste the contents of `vibecheck.md` as a system prompt or instruction file. It works with any LLM that has shell access — the prompt tells the model what commands to run and what report to generate.

---

## Run it

Tell your AI assistant:

```
Run vibecheck
```

Want to focus on something specific?

```
Run vibecheck, focus on the backend
```

```
Run vibecheck, just the auth module
```

In Claude Code specifically, use the slash command:

```
/vibecheck
/vibecheck focus on the backend
```

---

## Visualize it (nano banana)

After running the audit, you can turn the report into an image:

1. Upload the HTML report to [Gemini](https://gemini.google.com/)
2. Pick a prompt from the [`image-prompts/`](./image-prompts/) folder
3. Paste it and get a visual of your codebase

Styles: submarine, city, kitchen, space station, garden — or write your own.

---

## Requirements

- An AI coding tool with shell access (Claude Code, Cursor, Windsurf, Copilot, etc.)
- A Git repo (the more history, the better)

That's it. Works with any language, any stack.

---

Built by **Faya Labs**. MIT License.
