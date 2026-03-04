# Contributing to vibecheck

vibecheck is built by vibe coders, for vibe coders.

## The Most Valuable Thing You Can Do

**Run `/vibecheck` on your codebase and share what happened.**

Open a GitHub Discussion or Issue with:
- Your stack
- What the hotspot output looked like (redact filenames if needed)
- Whether the results were accurate / surprising / useful

This feedback shapes the tool more than any code contribution.

## Ways to Contribute

### Image prompts
Add a new visual style to `image-prompts/`. Follow the format of the existing ones — the prompt must start with `Generate an image ... based on the attached HTML that represents the last audit`.

### Skill improvements
If you found a way to make `vibecheck.md` produce better results — more accurate hotspot scoring, better Mermaid diagrams, smarter complexity detection — open a PR with the change and explain what improved.

### Examples
Share your `vibecheck-report.html` output (anonymized if needed) or screenshots of generated images. These help others see what the tool does.

## PR Guidelines

- Keep PRs focused (one change per PR)
- No external dependencies — vibecheck must stay zero-config
- Test your changes by running `/vibecheck` on a real project

## Code of Conduct

Be kind. We're all figuring this out together.
