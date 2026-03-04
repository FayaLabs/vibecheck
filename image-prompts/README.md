# Nano Banana — Visualize Your Codebase

Turn your vibecheck audit into an image. See your codebase health as a scene you can actually look at.

## How it works

**1.** Run the audit in Claude Code:

```
/vibecheck
```

This generates `vibecheck-report.html` in your project.

**2.** Open [Gemini](https://gemini.google.com/) and upload `vibecheck-report.html`

**3.** Pick a prompt from this folder and paste it along with the uploaded file.

That's it. You'll get a visual representation of your codebase situation.

## Prompts

Each `.md` file in this folder is a different visual style. Pick whichever speaks to you:

| Prompt | Vibe |
|--------|------|
| `submarine.md` | Submarine control room — each module is a compartment |
| `city.md` | Aerial city view — buildings, roads, neighborhoods |
| `kitchen.md` | Restaurant kitchen during service — stations and chaos |
| `space-station.md` | Orbital space station — connected modules in the void |
| `garden.md` | Botanical garden — healthy plants vs overgrown weeds |

## Tips

- Gemini works best for this because it reads the full HTML
- You can tweak the prompts — add your project name, mention specific modules
- Run it again in a few weeks and compare the images side by side
