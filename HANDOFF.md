# AccessIQ — Session Handoff Document

> Read this at the start of a new conversation to resume work with full context.
> The source of truth for architecture is always CLAUDE.md. This document covers
> what was built in the previous session and decisions made along the way.

---

## Project location

```
C:\Users\meowr\OneDrive\Documents\AccessIQ\index.html
```

Single-file product. No build system, no npm, no bundler. Open in a browser directly.
Git repo is initialized at that same folder.

---

## What AccessIQ is

A WCAG 2.1 web accessibility checker. User pastes raw HTML into a textarea,
clicks Scan, and gets plain-English issue cards with fix recommendations.
Fully bilingual EN/ES. Everything runs in-browser — no server, no dependencies.

Key architecture rules (from CLAUDE.md — never break these):
- No external libraries or CDN imports ever
- Every user-visible string must be in both T.en and T.es
- PASS_TITLES must stay in sync with CHECKS
- printReport() must never be touched
- detect() returns null for pass, { count, ...extras } for fail

---

## v7 — Credibility Hardening release (June 2026)

Shipped in seven commits ahead of public launch. Driving principle: the FTC
fined accessiBe $1M (2025) for claiming automated WCAG compliance; AccessIQ
differentiates by honest claims. What changed:

1. **Grading reframed as "automated checks"** — all summaries, level badge
   labels ("Gold standard"/"Legally compliant" removed), and noIssues strings
   now say "automated checks" and point to required manual testing. Internal
   level values unchanged (history/report compatibility).
2. **lang_attr_valid promoted to critical** — same user impact as missing lang.
3. **Three new checks (26 → 29)**: meta_refresh (2.2.1), viewport_zoom (1.4.4),
   marquee_blink (2.2.2). All critical.
4. **Stronger detects**: link_text now matches 40 phrases incl. Spanish;
   div_button requires an interactive role + tabindex >= 0 and reports a
   missing-role/missing-tabindex breakdown.
5. **Compliance report Coverage section** — runtime-derived list of the 16
   unique A/AA criteria covered "of the 50"; footer cites the honest 30–57%
   automation-detection figure.
6. **AccessIQ passes its own scan (zero findings, AAA)**: textarea label,
   keyboard-accessible history rows, footer contrast #bbb→#666, lang attr
   synced on toggle, h1 brand, skip link, sr-only scan-status live region,
   role="alert" err-box, :focus-visible outlines, document.title updates,
   prefers-reduced-motion respected. people_first now excludes script/style
   text (was false-positiving on pages whose JS contains flagged words).
7. **Learn page expanded**: WCAG versions (+ no-"Level 4" note), "first 10
   minutes" manual testing guide, 10-term glossary. Glossary rows generated
   from T arrays via createElement/textContent.

**Marketing-grade claim, verified:** paste AccessIQ's own HTML into itself →
zero findings, Level AAA (automated checks).

---

## Git history (3 commits in the original session)

```
4ea6eb7  feat: add localStorage scan history
02c149e  chore: add project docs (CLAUDE.md and phase-1 plan)
3521a17  feat: compliance report export (downloadComplianceReport)
```

The repo was initialized from scratch that session. Later sessions added
lawsuit-risk badges, the contrast coverage card, enriched history storage
(summary/passing_items/recommendations/lawsuit_risk/count/samples now stored),
and the v7 credibility release above. See `git log` for the full list.
Deployed via Netlify auto-deploy on push to main:
https://github.com/nikomillender-dotcom/AccessIQ

---

## Feature 1 — downloadComplianceReport() [commit 3521a17]

### What it does
Opens a new browser window with a formal standalone compliance document.
User can print it or Save as PDF from inside that window.
This is SEPARATE from the existing printReport() — both coexist.

### Key implementation details
- `window.open("", "_blank")` is called **synchronously as the very first line**
  of the function. This is critical — popup blockers fire if it's inside any
  async context (Promise, setTimeout, fetch callback).
- Issue text is pulled from `lastResult` (a module-level variable added this
  session), not scraped from the DOM. Avoids fragile HTML parsing.
- `escapeHTML()` (line ~575) is reused for sanitizing issue text written into
  the new window's document.
- Level color mapping: AAA=#198754 (green), AA=#0b6fbd (blue), A=#c96a00
  (orange), non-compliant=#b91c1c (red)
- All strings in `T.en.report.*` and `T.es.report.*`
- Print button inside the report is hidden via `@media print { .no-print { display:none } }`

### New state variable added
```js
let lastResult = null; // line ~1942, set in runScan() before renderResults()
```

### New T keys
`T.en.downloadBtnText`, `T.en.report.{ title, scanDate, standard, preparedBy,
resultTitle, summary, findingsTitle, passedTitle, manualTitle, manual.{contrast,
screenReader, keyboard, dynamic}, footer, printBtn }`
Same structure mirrored in `T.es`.

### Button location
Inside the static HTML `print-row` div (around line 354):
```html
<button class="btn-print" onclick="downloadComplianceReport()">
  📄 <span id="download-btn-text">Download Compliance Report</span>
</button>
```
Text updated in both `renderResults()` and `toggleLang()`.

---

## Feature 2 — Scan History [commit 4ea6eb7]

### What it does
Saves up to 5 recent scans to localStorage key `"accessiq_history"`.
A "Recent Scans" panel appears below the input card after the first scan
and persists across page refreshes. Clicking a row re-renders the full
result. An amber banner appears when viewing a saved scan. "Clear history"
link removes the key and hides the panel.

### localStorage contract
ALL reads and writes are wrapped in individual try/catch blocks that silently
continue on failure. This is non-negotiable — the feature must degrade
gracefully in private browsing, cross-origin iframes, and quota-exceeded
environments. The scan always completes and displays results regardless of
storage availability.

### History record shape (stored per entry)
```js
{
  id: Date.now(),           // used as onclick arg to showHistoryScan(id)
  timestamp: new Date().toISOString(),
  level: "non-compliant" | "A" | "AA" | "AAA",
  passing: number,
  failing: number,
  totalChecks: number,
  issues: [{
    id: string,             // i.id || '' (checks have id; issues array may not)
    title: string,
    description: string,    // ADDED in bug fix — was missing initially
    fix: string,            // ADDED in bug fix — was missing initially
    criterion: string,
    wcag_level: string,
    severity: string
  }]
}
```

### Bug fixed this session
The initial implementation stored only slim issue fields (no description/fix),
then explicitly overwrote them with "" in showHistoryScan(). Historical scans
showed issue titles but no flavor text or fix guidance. Fixed by:
1. Adding `description` and `fix` to the stored record in `saveToHistory()`
2. Removing the `description: "", fix: ""` overrides in `showHistoryScan()`
   (the `...i` spread now carries the stored values through correctly)

**Any existing history saved before the fix will lack description/fix.**
The user was told to click "Clear history" once to flush old entries.

### New functions (bottom of script, before init block)
- `saveToHistory(result)` — builds record, reads+prepends+slices history, writes back, calls loadHistory()
- `loadHistory()` — reads history, renders rows, shows/hides section; called on page load + after save + on language toggle
- `showHistoryScan(id)` — finds record by id, reconstructs result object, calls renderResults(), then shows amber banner
- `clearHistory()` — removes key from localStorage, hides section

### Call sites
- `runScan()` — calls `saveToHistory(result)` after `renderResults(result)` [always after, so display never depends on storage]
- `renderResults()` — hides `history-viewing-banner` at the very top [so fresh scans always dismiss the amber banner]
- `toggleLang()` — calls `loadHistory()` if history section is visible [dates reformat per locale]
- Bottom of script init block — calls `loadHistory()` after `applyScopeContent()`

### New HTML elements
```
#history-section       — the panel card (display:none by default)
  #history-title       — "Recent Scans" heading
  #history-list        — rows injected by loadHistory()
  #history-clear       — "Clear history" button

Inside #results (first child):
  #history-viewing-banner  — amber banner (display:none by default)
    #history-viewing-text  — banner text injected by showHistoryScan()
```

### New CSS classes
`.history-section`, `.history-title`, `.history-row`, `.history-row:hover`,
`.history-date`, `.history-badge`, `.history-status`, `.history-clear`,
`.history-banner`, `.history-banner-icon`, `.history-banner-text`

History badges reuse the existing level color classes: `level-aaa`, `level-aa`,
`level-a`, `level-nc` — applied as a second class alongside `.history-badge`.

### New T keys
`T.en.history.{ title, issuesFound, allPassed, clearBtn, viewingBanner }`
Same keys in `T.es.history`.

---

## DOM IDs to know (additions this session)

From CLAUDE.md base set, plus these new ones:

| ID | Purpose |
|---|---|
| `history-section` | Recent scans panel |
| `history-title` | Panel heading text |
| `history-list` | Row injection target |
| `history-clear` | Clear button |
| `history-viewing-banner` | Amber "viewing saved scan" banner inside #results |
| `history-viewing-text` | Banner text content |
| `download-btn-text` | Download Compliance Report button label span |

---

## Untracked files (intentionally not committed)
- `test_write.txt` — scratch file, can be deleted

---

## Things to watch if continuing work
1. ~~`passing_items` and `recommendations` are NOT stored in history~~ — FIXED:
   the history schema now stores summary, passing_items, recommendations, and
   per-issue lawsuit_risk/count/samples. Records saved before the schema change
   degrade gracefully to empty sections via `|| fallback` reads.
2. `spaShell` is still not stored — reconstructed scans never show the SPA banner.
3. The `issues` array in `analyzeHTML`'s return value does NOT include an `id`
   field (only CHECKS entries have `id`; it isn't passed through to issues).
   So `i.id || ''` in saveToHistory always stores `''`. If future work needs
   issue IDs, they'd need to be added to the `issues.push()` call in analyzeHTML
   (around line 1598).
4. History entries are keyed by `Date.now()` (milliseconds). Clicking a row
   calls `showHistoryScan(id)` where id is that timestamp integer — injected
   directly into the onclick attribute as a numeric literal, which is safe.
