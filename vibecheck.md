# vibecheck — Codebase Health Audit

You are performing a **vibecheck** — a behavioral codebase health audit by Faya Labs. Analyze Git history + code complexity to find hotspots and generate a visual report.

Do everything below in order. Be thorough but fast.

$ARGUMENTS

---

## PHASE 1 — DETECT ENVIRONMENT

Check what's available:
- `.git` directory? (needed for churn analysis)
- `swagger.json` / `openapi.yaml`? (for API audit)
- `package.json` / `requirements.txt` / `go.mod` / `Cargo.toml`? (detect stack)
- What language/framework is this?

If no `.git`, skip churn analysis and note the limitation. Do static analysis only.

---

## PHASE 2 — GIT CHURN ANALYSIS

Run these commands (adapt paths to ignore vendor/build dirs):

```bash
# Top 50 most-changed files in last 90 days
git log --format=format: --name-only --since=90.days | grep -v '^$' | sort | uniq -c | sort -rn | head -50

# Recent heat (last 30 days)
git log --format=format: --name-only --since=30.days | grep -v '^$' | sort | uniq -c | sort -rn | head -20
```

Record churn counts per file.

---

## PHASE 3 — COMPLEXITY ANALYSIS

```bash
# File sizes as complexity proxy (exclude vendor/build dirs)
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.go" -o -name "*.rs" -o -name "*.java" -o -name "*.rb" -o -name "*.php" \) \
  | grep -v node_modules | grep -v .git | grep -v dist | grep -v build | grep -v vendor | grep -v __pycache__ \
  | xargs wc -l 2>/dev/null | sort -rn | head -50

# Find god files and naming smells
find . -type f | grep -v node_modules | grep -v .git | grep -v dist \
  | grep -iE "(util|helper|misc|common|temp|old|index)\.(ts|tsx|js|jsx|py|go|rs|java|rb|php)" | head -20
```

---

## PHASE 4 — BUILD HOTSPOT MATRIX

Combine churn x complexity into a ranked table:

| File | Churn (90d) | Lines | Smells? | Score | Priority |
|------|-------------|-------|---------|-------|----------|

**Scoring rules:**
- **RED**: churn > 20 AND lines > 300, OR vague name AND churn > 10
- **YELLOW**: churn > 10 OR lines > 200 OR naming smell
- **GREEN**: churn < 10 AND lines < 200 AND clear name

Rank by hotspot score = churn_rank + complexity_rank. Top 10 = the refactoring roadmap.

---

## PHASE 5 — ARCHITECTURE DIAGRAM

Generate a Mermaid diagram showing module relationships:
- Group by: Frontend / Backend / Database / Integrations (or whatever fits)
- Color nodes: red=hotspot, yellow=warning, green=healthy, blue=external service
- Use `classDef` for colors
- Show key dependency arrows

---

## PHASE 6 — API SURFACE AUDIT (if routes exist)

If swagger/openapi exists, parse it. Otherwise grep for routes:
```bash
grep -rn "router\.\|app\.get\|app\.post\|app\.put\|app\.delete\|@Get\|@Post\|@app\.route\|@router\." \
  --include="*.ts" --include="*.js" --include="*.py" --include="*.go" . 2>/dev/null | head -60
```

Flag violations:
- Verbs in paths (`/getUser` -> should be `GET /users/:id`)
- Mixed naming conventions
- Missing version prefix
- Duplicate semantics

If no API routes found, skip this section.

---

## PHASE 7 — GENERATE HTML REPORT

Save the report in a `vibecheck/` directory at the project root. Create the directory if it doesn't exist.

**Filename format:** `YYYY-MM-DDTHH-MM-<scope>.html`
- Date/time = when the report was generated (local time)
- Scope = a short slug derived from the user's focus argument, or `full` if no focus was given
- Examples: `2026-03-01T10-00-chat-api.html`, `2026-03-13T14-30-auth.html`, `2026-03-13T09-15-full.html`

Create a single self-contained HTML file. NO external dependencies except the Mermaid CDN for diagrams.

The HTML must include:

1. **Header** with project name, date, stack detected, overall health score (color-coded)
2. **Hotspot Table** — the ranked table with color-coded rows (red/yellow/green)
3. **Architecture Diagram** — embedded Mermaid diagram (use `<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js">`). Include a **"Fullscreen"** button that opens the diagram in a full-viewport overlay (fixed position, z-index 9999, dark background, centered diagram, close/Esc to dismiss). Use plain JS — no libraries.
4. **API Audit** table (if applicable)
5. **Quick Wins** — top 3-5 actionable items for this week
6. **Scorecard** — the area-by-area health grid

**Style requirements:**
- Dark theme (bg: #0a0a0a, text: #e0e0e0)
- Accent colors: red (#ff4444), yellow (#ffaa00), green (#22cc55), blue (#4488ff)
- Clean, minimal layout — no bloat
- Responsive, looks good on any screen
- Use system fonts: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif

After saving the HTML file, tell the user:
- The report path (e.g. `vibecheck/2026-03-13T14-30-auth.html`)
- They can open it with `open vibecheck/<filename>.html` (macOS) or in any browser
- Run vibecheck again in 2-4 weeks to track improvement

---

## PHASE 8 — MARKDOWN SUMMARY

Also output a concise markdown summary directly in chat with:
- Overall score (emoji)
- Top 3 hotspots
- Top 3 quick wins

End with: *"The full visual report is in `vibecheck/<filename>.html`. Want to visualize your codebase? Upload the HTML to Gemini with one of the prompts from the `image-prompts/` folder. Run vibecheck again in a few weeks to track your progress."*
