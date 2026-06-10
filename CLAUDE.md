# AccessIQ — Project Context for Claude Code

## What this project is
AccessIQ is a WCAG 2.1 web accessibility checker. It accepts raw HTML as input,
runs deterministic JavaScript checks against it, and returns plain-English
explanations and fix recommendations. It is fully bilingual (English / Spanish).

**The product is a single HTML file: `index.html`.**
There is no build system, no npm, no bundler, no backend, no server.
Never add external dependencies. Never suggest installing packages.
Never split into multiple files unless explicitly instructed.

---

## Architecture

### Core constants (top of `<script>` block)
- `SAMPLE` — demo HTML string used by the "Load sample" button
- `CHECKS` — array of check objects (see below)
- `PASS_TITLES` — lookup of positive pass descriptions per check ID
- `T` — bilingual translation object with `T.en` and `T.es`

### Key functions
- `analyzeHTML(html, lang)` — parses HTML string, runs all CHECKS, returns result object
- `renderResults(r)` — takes result object from analyzeHTML, writes to DOM
- `runScan()` — async orchestrator: reads textarea, calls analyzeHTML, calls renderResults
- `printReport()` — existing print/save-as-PDF via window.print() — DO NOT MODIFY
- `toggleLang()` — switches between EN and ES, re-renders all text
- `applyScopeContent()` — populates the scope disclosure section

### Result object shape (returned by analyzeHTML)
```js
{
  level: "non-compliant" | "A" | "AA" | "AAA",
  summary: string,
  passing: number,
  failing: number,
  totalChecks: number,
  issues: Array<{ wcag_level, criterion, severity, title, description, fix, count, samples }>,
  passing_items: string[],   // positive titles of passing checks
  spaShell: boolean,
  recommendations: Array<{ icon, text }>
}
```

### CHECKS array entry shape
```js
{
  id: "snake_case_string",
  wcag_level: "A" | "AA" | "AAA",
  criterion: "X.X.X",
  severity: "critical" | "warning" | "info",
  detect: (doc) => null | { count: N, samples?: string[], ...extras },
  text: {
    en: { title: string|fn, desc: string|fn, fix: string|fn },
    es: { title: string|fn, desc: string|fn, fix: string|fn }
  }
}
```
`detect()` returns `null` if the check passes, `{ count, ...extras }` if it fails.
Adding a new check = one entry in CHECKS + one entry in PASS_TITLES. Nothing else.

---

## Rules that must never be broken

1. **No external libraries, no CDN imports, no npm.** Everything runs in-browser
   from a single file. If you are tempted to import something, find a native
   browser API instead.

2. **Every string visible to the user must be in both `T.en` and `T.es`.**
   If you add a key to T.en, add the equivalent to T.es in the same edit.
   Never ship an untranslated string.

3. **PASS_TITLES must stay in sync with CHECKS.**
   Every check ID in CHECKS must have a corresponding entry in PASS_TITLES.

4. **`printReport()` is not to be touched.**
   It is the existing print feature. New report features get new functions.

5. **Comment the WHY, not just the WHAT.**
   Explain decisions in comments, especially in detect() functions.
   Code should be readable to anyone picking it up cold.

6. **`detect()` must return null for passing, `{ count, ...extras }` for failing.**
   Never return false, 0, or an empty object for a pass.

7. **No regressions.** After any structural change, mentally verify all 29
   existing checks still behave correctly against the SAMPLE HTML in the file.

---

## Translation system
All UI strings live in the `T` object. Access current language strings via `tr()`
which returns `T[lang]`. When adding new strings:
- Add to `T.en` first
- Add Spanish equivalent to `T.es` immediately after, in the same edit
- Use nested objects for grouped strings (see `T.en.beyond.recs` as an example)
- Keys must be unique within each language block — duplicate keys silently
  overwrite each other in JavaScript

If a new feature needs to update text on language toggle, add the re-render
logic to `toggleLang()`.

---

## DOM IDs to know
- `html-in` — the textarea where users paste HTML
- `results` — the results container div (hidden until scan runs)
- `issues-list` — where issue cards are injected
- `passing-section` — the "What's working" section
- `passing-list` — where passing chips are injected
- `spa-banner` — SPA shell warning banner
- `beyond-list` — manual recommendations list
- `scan-btn` — the scan button
- `err-box` — error message display

