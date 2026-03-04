# vibecheck

Codebase health audit for vibe coders. A Claude Code skill by Faya Labs.

No install. No dependencies. One file.

---

## Setup

**1.** Download [`vibecheck.md`](./vibecheck.md) from this repo

**2.** Put it here:

```
~/.claude/commands/vibecheck.md
```

Done.

---

## Run it

Open Claude Code in any project:

```
/vibecheck
```

Want to focus on something specific?

```
/vibecheck focus on the backend
```

```
/vibecheck just the auth module
```

---

## What it does

Analyzes your Git history + code structure and gives you:

- **Hotspot matrix** — files ranked by how often they change x how complex they are
- **Architecture diagram** — color-coded module map
- **API audit** — flags REST naming issues and inconsistencies
- **HTML report** — opens in any browser, dark theme, everything in one page

---

## Visualize it (nano banana)

After running the audit, you can turn the report into an image:

1. Upload `vibecheck-report.html` to [Gemini](https://gemini.google.com/)
2. Pick a prompt from the [`image-prompts/`](./image-prompts/) folder
3. Paste it and get a visual of your codebase

Styles: submarine, city, kitchen, space station, garden — or write your own.

---

## Requirements

- Claude Code
- A Git repo (the more history, the better)

That's it. Works with any language, any stack.

---

Built by **Faya Labs**. MIT License.
