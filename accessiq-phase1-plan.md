# AccessIQ Phase 1 — Build Plan (Architect Revision)
**Goal:** Transform v8 into a paid-ready product at $49 one-time.
**Stack:** Single HTML file. No backend. No build system. Pure browser.
**Sessions:** 7 total (one per feature + audit + deploy).

---

## Before You Open Claude Code

### Step 1 — Create the project folder
```bash
mkdir accessiq
cd accessiq
git init
```

Copy `accessiq_v8.html` into this folder and rename it `index.html`.
Copy `CLAUDE.md` into the same folder (already in your AccessIQ folder).

Your folder must look like this before anything else:
```
accessiq/
├── index.html
├── CLAUDE.md
└── .gitignore
```

`.gitignore` contents:
```
.DS_Store
*.log
node_modules/
```

### Step 2 — Install Claude Code
```bash
npm install -g @anthropic/claude-code
```

From inside `accessiq/`:
```bash
claude
```

### Step 3 — Session discipline (read before every session)
Each session follows this exact pattern. Do not deviate.

1. Start Claude Code in the `accessiq/` folder
2. Claude Code reads `CLAUDE.md` automatically — this is your safety net
3. Paste the prompt for that session
4. After edits: paste the verification prompt at the end of each section
5. Open `index.html` in a browser and manually verify
6. **Before closing:** `git add . && git commit -m "feat: [name]"`

**One feature per session. Never combine.** This is not a preference — it is
how you prevent Claude Code from making two conflicting edits to the same
function in the same context window and silently corrupting one of them.

---

## Session 0 — CLAUDE.md Confirmation (5 minutes)
Before writing any code, verify Claude Code is reading the project context.

**Prompt:**
```
Read the CLAUDE.md in this project and summarize:
1. What the three key functions are and what each one does
2. What the rule is about external libraries
3. What the shape of a CHECKS array entry looks like
4. Who Christian is

Do not edit any files. This is a confirmation check only.
```

If the summary is wrong or vague, stop and fix CLAUDE.md before proceeding.
Only continue to Session 1 when Claude Code accurately reflects the project.

---

## Session 1 — Compliance Report Export

### What we're building
A formal compliance document that opens in a new browser window when the user
clicks "Download Compliance Report". This is DIFFERENT from the existing
`printReport()` function which already exists and does a basic browser print
of the current page. Do not touch `printReport()`.

The new report is a standalone HTML document with formal structure, a
timestamp, WCAG criterion numbers, and a disclaimer — formatted to look
like a legal compliance record that can be saved as PDF via the browser
print dialog.

### Why this is the hardest feature
It builds a full HTML document string in JavaScript and opens it in a new
window. The `window.open()` call must happen synchronously inside the click
handler or popup blockers will silently kill it. It also touches both
`renderResults()` (to add the button) and creates a new function, so there
are two edit locations. This is why it gets its own session.

### Claude Code prompt
```
Read CLAUDE.md first so you understand the architecture.

I want to add a compliance report export feature. Important context before
you start:

- There is already a function called printReport() around line 2187 that
  does a basic browser print of the current page. DO NOT modify it.
- I want a NEW, separate function called downloadComplianceReport() that
  opens a new window with a more formal standalone document.
- These are two different features that will coexist.

PART 1 — New function downloadComplianceReport():

Add this function near printReport(). It should:

1. Gather current scan data from the DOM:
   - Current date/time: new Date().toLocaleString(lang === 'es' ? 'es-MX' : 'en-US')
   - Compliance level: document.getElementById('level-badge').textContent
   - Failing count: document.getElementById('stat-failing').textContent
   - Passing count: document.getElementById('stat-passing').textContent
   - Total checks: document.getElementById('stat-checks').textContent
   - All issue cards: read from document.getElementById('issues-list')
   - All passing chips: read from document.getElementById('passing-list')

2. Build a complete HTML string for the report document. The document contains:

   Header section:
   - Title: EN "AccessIQ Accessibility Compliance Report" / ES equivalent
   - "Scan Date:" + formatted date/time
   - "Standard: WCAG 2.1 Level AA | ADA IFR (April 2026)"
   - "Prepared by: _______________" (blank line user fills by hand before printing)

   Result section:
   - Overall compliance level (text only, styled with color)
   - "X of Y automated checks passed. Z issues require attention."

   Findings section (only if failing > 0):
   - Heading: EN "Automated Findings" / ES equivalent
   - Extract issue data by reading the DOM's issues-list innerHTML,
     or re-use the last scan result if stored in a variable. Use whichever
     approach you determine is cleaner given the existing code structure.

   Passing section:
   - Heading: EN "Checks Passed" / ES equivalent
   - Simple comma-separated list from passing-list chips

   Manual Testing Required section:
   - Heading: EN "Required Manual Verification" / ES equivalent
   - These four items always appear regardless of scan results:
     * Color contrast: Full stylesheet contrast must be verified with
       WebAIM Contrast Checker (webaim.org/resources/contrastchecker).
       Automated analysis covers inline styles only.
     * Screen reader: Test with NVDA (Windows, free) or VoiceOver (Mac/iOS).
     * Keyboard navigation: Tab through every interactive element. Every
       element must be reachable and show a visible focus indicator.
     * Dynamic content: JavaScript-rendered content is not visible to
       static analysis. Test the live rendered page with axe DevTools.

   Footer:
   - "This report was generated by AccessIQ on [date]. Automated scanning
     covers static HTML analysis of [N] WCAG 2.1 success criteria. This
     report does not constitute a legal conformance certification. A full
     manual audit by a certified professional may be required for legal
     compliance purposes."

3. Open the report in a new window:
   - Call window.open() SYNCHRONOUSLY inside the click handler.
   - window.open() must NOT be inside a Promise, setTimeout, fetch callback,
     or any async context — popup blockers will kill it if it is.
   - Write the HTML into the new window using newWin.document.write(html)
     then newWin.document.close()
   - Add a "Print / Save as PDF" button at the top of the report that calls
     newWin.print() and is hidden in @media print

4. Style the report for print:
   - White background, black text, system serif font, clean margins
   - No decorative UI — this is a formal document
   - The compliance level should use inline color (green/blue/orange/red)
     to match its severity meaning

PART 2 — Add the button to the UI:

In renderResults() (around line 2038), find the print row section where
the existing printReport() button lives (look for id="print-btn" or the
print-row area). Add a new "Download Compliance Report" button next to it.

The button must:
- Only appear after a scan has run (it lives inside the results div which
  is hidden by default — this is already handled)
- Call downloadComplianceReport() directly on click (onclick attribute or
  addEventListener — whichever matches the existing button pattern)
- NOT be async — the click handler is synchronous

Button text:
- EN: "Download Compliance Report"
- ES: "Descargar Reporte de Cumplimiento"

Add these strings to T.en and T.es in the translation object.

PART 3 — toggleLang() update:

The new button text must update when the user switches languages.
In toggleLang(), add the same update pattern used for the existing
print button text.
```

### Verification prompt (paste after Claude Code finishes)
```
Before I test in the browser, answer these four questions by reading
the code you just wrote:

1. Show me the exact line where window.open() is called. Is it inside
   a click handler directly, or inside any async context?
2. Is printReport() unchanged? Show me its first and last line to confirm.
3. Where in toggleLang() does the new button text update?
4. Are the new translation keys present in both T.en and T.es?
   Show me both entries.
```

### Manual browser verification
- Run the sample HTML, confirm the "Download Compliance Report" button appears
- Click it — a new window should open immediately (no delay)
- Confirm date/time in the report matches now
- Confirm issue titles appear with their WCAG criterion numbers
- Click "Print / Save as PDF" inside the report window
- Switch to Spanish, re-run, confirm button text and report are in Spanish

### Commit
```bash
git add . && git commit -m "feat: compliance report export (downloadComplianceReport)"
```

---

## Session 2 — Scan History

### What we're building
Save the last 5 scans to localStorage automatically. Show a "Recent Scans"
panel between the input area and results. Clicking a saved scan re-displays it.

### The one architectural trap
`localStorage` throws in private browsing mode, when storage quota is exceeded,
and when the user has disabled storage in browser settings. If we don't catch
these errors, a localStorage write failure will prevent the scan result from
ever rendering. **Every single localStorage call must be wrapped in try/catch.**

### Claude Code prompt
```
Read CLAUDE.md first.

Add a scan history feature to index.html using localStorage.
No external libraries. All localStorage calls must be wrapped in try/catch
as described below — this is not optional.

PART 1 — Saving scans:

In the runScan() function (around line 2003), after renderResults(result)
is called successfully, add a saveToHistory(result) call.

Write a new saveToHistory(result) function that:

1. Builds a history record object:
   {
     id: Date.now(),
     timestamp: new Date().toISOString(),
     level: result.level,
     passing: result.passing,
     failing: result.failing,
     totalChecks: result.totalChecks,
     issues: result.issues.map(i => ({
       id: i.id || '',
       title: i.title,
       criterion: i.criterion,
       wcag_level: i.wcag_level,
       severity: i.severity
     }))
   }

2. Reads existing history from localStorage key "accessiq_history":
   - MUST be wrapped in try/catch
   - If reading fails or the value is invalid JSON, start with an empty array
   - Parse with JSON.parse()

3. Prepends the new record, keeps only the most recent 5 (slice(0, 5))

4. Writes back to localStorage:
   - MUST be wrapped in try/catch
   - If writing fails, silently continue — do not throw, do not alert

Pattern to use for ALL localStorage operations:
   try {
     // localStorage read or write here
   } catch(e) {
     // silently continue — storage may be unavailable
   }

PART 2 — Displaying history:

Add a "Recent Scans" section to the HTML. Place it between the scan input
card (the card containing the textarea and scan button) and the results div
(id="results").

The section is hidden with display:none when localStorage has no history.
On page load, call a loadHistory() function that reads localStorage and
renders the section if records exist.

Each history row displays:
- Formatted date: use toLocaleString() matching current lang
  (lang === 'es' ? 'es-MX' : 'en-US')
- A grade badge using the same CSS classes as the main result badges
  (level-aaa, level-aa, level-a, level-nc)
- Text: "[N] issues found" or "All checks passed" if failing is 0

Clicking a row calls a showHistoryScan(record) function that:
- Calls renderResults() with a reconstructed result object from the record
- Shows a banner above the results:
  EN: "Viewing saved scan from [date]. Run a new scan to update."
  ES: "Viendo escaneo guardado del [date]. Ejecuta un nuevo escaneo para actualizar."
- The banner uses the amber/yellow styling (same as the existing scope/info
  components in the file)

Add a "Clear history" link at the bottom of the section:
- EN: "Clear history"
- ES: "Borrar historial"
- On click: removes "accessiq_history" from localStorage (in try/catch),
  hides the history section

PART 3 — Translation strings:

Add all new visible strings to T.en and T.es. Suggested keys (use nested
under a new "history" key in each language):
- title, noItems, issuesFound, allPassed, clearBtn, viewingBanner

In toggleLang(), re-render the history section text if it is currently visible.
```

### Verification prompt
```
Answer these before I test in the browser:

1. Show me the try/catch wrapper around the localStorage.setItem call.
2. Show me the try/catch wrapper around the localStorage.getItem call.
3. Where is saveToHistory() called in runScan()? Show me the surrounding
   two lines.
4. Are the new translation keys in both T.en.history and T.es.history?
   List all keys present in each.
5. If localStorage throws on both read and write, does the scan still
   complete and display results? Walk me through the execution path.
```

### Manual browser verification
- Run two scans (use the sample, then modify it slightly)
- Confirm history panel appears with both entries
- Refresh the page — confirm history persists
- Click a history row — confirm results re-display with the banner
- Click "Clear history" — confirm panel disappears
- Open DevTools → Application → Local Storage — confirm the key is gone
- Open an Incognito window, run a scan — confirm no error occurs even though
  localStorage may be restricted

### Commit
```bash
git add . && git commit -m "feat: scan history with localStorage"
```

---

## Session 3 — Lawsuit Risk Badges

### What we're building
A small amber badge on 5 specific issue cards: "Frequently cited in ADA
complaints." Only on: img_alt, input_label, div_button, video_captions,
empty_button.

### The architectural trap this session
The `lawsuit_risk` property lives on CHECKS entries. But `renderResults()`
receives issue objects built by `analyzeHTML()` — and `analyzeHTML()` does
NOT currently copy `lawsuit_risk` from the check definition into the issue
object. The prompt must handle this in both places or the badge will never
render.

### Claude Code prompt
```
Read CLAUDE.md first.

Add lawsuit risk badges to specific issue cards. This requires changes
in two places: CHECKS array and analyzeHTML(). Read both carefully before
editing.

PART 1 — CHECKS array:

Add the property lawsuit_risk: true to these five checks. Find them by
their id field:
- img_alt
- input_label
- div_button
- video_captions
- empty_button

Do not add this property to any other check.

PART 2 — analyzeHTML() (around line 1578):

Find the issues.push({...}) block inside analyzeHTML() where issue objects
are constructed. It currently looks like:
  issues.push({
    wcag_level: check.wcag_level,
    criterion:  check.criterion,
    severity:   check.severity,
    title, description: desc, fix,
    count: result.count,
    samples: result.samples || []
  });

Add lawsuit_risk to this object:
  lawsuit_risk: check.lawsuit_risk || false,

This passes the property through to renderResults() so the badge can
be rendered there.

PART 3 — renderResults() (around line 2038):

Find the issues.map(iss => {...}) template literal that builds each issue
card HTML. Inside the template literal, find the <span class="issue-title">
element. Immediately AFTER that span (but still inside the issue-top div),
add a conditional lawsuit risk badge:

  ${iss.lawsuit_risk ? `<span class="badge-lawsuit">${t.lawsuitRisk}</span>` : ''}

PART 4 — CSS:

Add a style rule for .badge-lawsuit:
  background: #FEF3C7;
  color: #92400E;
  font-size: 11px;
  padding: 3px 8px;
  border-radius: 20px;
  font-weight: 500;
  white-space: nowrap;

Place it near the existing .badge styles.

PART 5 — Translations:

Add to T.en: lawsuitRisk: "⚠ Frequently cited in ADA complaints"
Add to T.es: lawsuitRisk: "⚠ Citado frecuentemente en quejas de la ADA"

In toggleLang(), update any currently-visible lawsuit risk badge text.
(Simplest approach: after language switch, re-query all .badge-lawsuit
elements and update their textContent to t.lawsuitRisk.)
```

### Verification prompt
```
Answer these before I test in the browser:

1. List the five check IDs that now have lawsuit_risk: true.
   Confirm no others were modified.
2. Show me the lawsuit_risk line inside the issues.push({}) block
   in analyzeHTML().
3. Show me the conditional badge template literal inside
   the issues.map() in renderResults().
4. Show me T.en.lawsuitRisk and T.es.lawsuitRisk.
5. Does a check WITHOUT lawsuit_risk: true render the badge?
   Walk through the conditional for, say, the html_lang check.
```

### Manual browser verification
- Run the sample HTML
- Confirm the amber badge appears on: img_alt, input_label, div_button,
  video_captions, empty_button issue cards
- Confirm NO badge on: html_lang, heading_skip, tabindex_positive, etc.
- Switch to Spanish — confirm badge text updates
- If a check passes (not in issues), confirm no badge appears anywhere
  for that check (it won't be rendered at all)

### Commit
```bash
git add . && git commit -m "feat: lawsuit risk badges on high-risk checks"
```

---

## Session 4 — Contrast Check Reframe

### What we're building
Two surgical changes:
1. Remove `low_contrast` from the "What's Working" section (it currently
   appears as passing when no inline style violations are found, creating
   false confidence)
2. Always show a "Contrast: Manual Review Required" card after every scan —
   regardless of whether inline violations were found

### Why this is precise work
The change to `analyzeHTML()` is a one-line conditional addition inside
the existing `passing_items` populate logic. Getting the location wrong
means either the fix doesn't work or it breaks other passing items.
The prompt must reference the exact variable and logic.

### Claude Code prompt
```
Read CLAUDE.md first.

This session makes two precise changes to handle the low_contrast check
correctly. Read the existing code carefully before editing.

CHANGE 1 — analyzeHTML() passing_items exclusion:

In analyzeHTML() (around line 1578), find the else branch of the
CHECKS.forEach loop — the branch that runs when detect() returns null
(i.e., the check passed). It currently looks like:

  } else {
    passing++;
    const pt = PASS_TITLES[check.id];
    if (pt) passing_items.push(pt[langCode] || pt.en);
  }

Add a guard condition so that low_contrast is NEVER added to passing_items,
even when it passes:

  } else {
    passing++;
    // low_contrast is excluded from passing items even when it passes.
    // A null result means "no inline style violations found" — it does
    // NOT mean contrast is confirmed passing. Stylesheet colors (which
    // cover 99% of real sites) are invisible to static analysis.
    // Showing this as passing creates false legal confidence.
    if (check.id !== 'low_contrast') {
      const pt = PASS_TITLES[check.id];
      if (pt) passing_items.push(pt[langCode] || pt.en);
    }
  }

Do NOT change anything else in this block. Do NOT change the passing++
counter — it should still increment for low_contrast when it passes.
Only the passing_items.push is being gated.

CHANGE 2 — renderResults() permanent contrast card:

In renderResults() (around line 2038), find the section that renders the
"What's working" passing-section block. It ends around:

  document.getElementById("results").scrollIntoView(...)

After that scrollIntoView call (so it renders as the last element before
scrolling), insert a call to a new function renderContrastCoverageCard().

Write the renderContrastCoverageCard() function:

  function renderContrastCoverageCard() {
    // This card always renders after every scan.
    // It is not an issue card and does not affect passing/failing counts.
    // It communicates that automated contrast coverage is limited to
    // inline styles — the most common source of false confidence.
    const t = tr();
    const existing = document.getElementById('contrast-coverage-card');
    if (existing) existing.remove(); // prevent duplicates on re-scan

    const card = document.createElement('div');
    card.id = 'contrast-coverage-card';
    card.className = 'card contrast-coverage-card';
    card.innerHTML = `
      <div class="contrast-badge">${t.contrastCard.badge}</div>
      <div class="contrast-title">${t.contrastCard.title}</div>
      <div class="contrast-body">${t.contrastCard.body}</div>
    `;

    // Insert after the results div's last child
    document.getElementById('results').appendChild(card);
  }

CSS for the card (add near existing .card styles):
  .contrast-coverage-card {
    border-left: 3px solid #F59E0B;
    background: #FFFBEB;
  }
  .contrast-badge {
    display: inline-block;
    background: #FEF3C7;
    color: #92400E;
    font-size: 11px;
    padding: 3px 10px;
    border-radius: 20px;
    font-weight: 500;
    margin-bottom: 10px;
  }
  .contrast-title {
    font-weight: 600;
    font-size: 15px;
    margin-bottom: 8px;
    color: #1A1A1A;
  }
  .contrast-body {
    font-size: 13px;
    color: #555;
    line-height: 1.6;
  }

Translation strings to add to T.en and T.es:

T.en.contrastCard:
  badge: "Manual Review Required"
  title: "Color Contrast: Limited Automated Coverage"
  body: "This scan checks inline style colors only. Most production sites
    define colors in stylesheets, which static analysis cannot read. This
    result does NOT confirm your site passes WCAG 1.4.3. Verify all text
    using the WebAIM Contrast Checker at
    webaim.org/resources/contrastchecker — aim for 4.5:1 minimum for
    normal text, 3:1 for large text (18pt+ or 14pt+ bold)."

T.es.contrastCard:
  badge: "Revisión Manual Requerida"
  title: "Contraste de Color: Cobertura Automatizada Limitada"
  body: "Este escaneo solo verifica colores en estilos en línea. La mayoría
    de sitios definen colores en hojas de estilo, que el análisis estático
    no puede leer. Este resultado NO confirma que tu sitio cumple WCAG 1.4.3.
    Verifica todo el texto con WebAIM Contrast Checker en
    webaim.org/resources/contrastchecker — apunta a 4.5:1 mínimo para texto
    normal, 3:1 para texto grande (18pt+ o 14pt+ negrita)."

Finally, in toggleLang(), if the contrast-coverage-card exists in the DOM,
update its text content:
  const cc = document.getElementById('contrast-coverage-card');
  if (cc) {
    cc.querySelector('.contrast-badge').textContent = t.contrastCard.badge;
    cc.querySelector('.contrast-title').textContent = t.contrastCard.title;
    cc.querySelector('.contrast-body').textContent = t.contrastCard.body;
  }
```

### Verification prompt
```
Answer these before I test in the browser:

1. Show me the exact modified else block in analyzeHTML() with the
   check.id !== 'low_contrast' guard.
2. Does passing++ still run for low_contrast when it passes?
   The stat-passing counter should still count it. Confirm.
3. Show me where renderContrastCoverageCard() is called in renderResults().
4. If the user scans twice (re-scan), does the card duplicate?
   Show me the line that prevents this.
5. Show me T.en.contrastCard and T.es.contrastCard.
```

### Manual browser verification
- Paste HTML with NO inline styles (e.g. just `<h1>Hello</h1>`)
  → low_contrast should NOT appear in "What's Working"
  → amber contrast card SHOULD appear at the bottom of results
- Run the sample HTML (which has an inline low-contrast element)
  → low_contrast issue card appears in findings
  → amber contrast card ALSO appears
- Switch to Spanish mid-results — confirm amber card text updates
- Scan again — confirm only ONE amber card exists (no duplicates)

### Commit
```bash
git add . && git commit -m "feat: contrast check reframe — exclude from passing, add coverage card"
```

---

## Session 5 — Audit: T{} Duplicates + Regression Check

### Why this session exists
Four sessions of edits to a 1,200+ line single file means ~20 new
translation keys added in separate contexts. JavaScript objects silently
overwrite duplicate keys — last one wins. One duplicate key in T.en can
break an entire feature without throwing an error.

The regression check also verifies all 26 original checks still fire
correctly after structural changes to analyzeHTML() and renderResults().

### Claude Code prompt
```
Read CLAUDE.md first. This is an audit session — read the code carefully,
do not make any changes unless I explicitly approve them after your report.

AUDIT 1 — Translation key duplicates:

Scan the entire T.en object and list every key that appears more than once
at any nesting level. Do the same for T.es. Format your output as:
  T.en duplicates: [list or "none found"]
  T.es duplicates: [list or "none found"]

AUDIT 2 — Regression check (structured output required):

For each of the 26 check IDs in the CHECKS array, output exactly one line:
  [check_id]: FIRES | PASSES on sample HTML — [one sentence reason]

Use the SAMPLE HTML constant in the file as your test case. Be specific —
"FIRES because the sample has <img> without alt" not just "FIRES".

AUDIT 3 — Phase 1 feature integrity:

Answer each question by reading the actual code, not from memory:

1. localStorage: Is every localStorage call (read and write) wrapped in
   try/catch in the history feature? Show each wrapper.
2. window.open(): Is window.open() called synchronously inside the
   downloadComplianceReport click handler? Show the calling context.
3. Contrast exclusion: Does the check.id !== 'low_contrast' guard exist
   in analyzeHTML()? Show the surrounding code.
4. Contrast card: Does renderContrastCoverageCard() remove any existing
   card before appending a new one? Show that line.
5. lawsuit_risk passthrough: Is lawsuit_risk copied from the check
   definition into the issue object in analyzeHTML()'s issues.push()?
   Show that line.

Report findings. Wait for my approval before fixing anything.
```

### After the audit
Review the report. For any duplicate keys or failed checks, paste:
```
Fix the following issues found in the audit: [list specific issues].
After fixing, confirm each fix by showing me the corrected code.
```

### Commit
```bash
git add . && git commit -m "audit: fix T{} duplicates and regression issues"
```

---

## Session 6 — Deploy to Netlify

### Step 1 — Push to GitHub
Create a new repository at github.com named `accessiq`.

```bash
git add .
git commit -m "AccessIQ Phase 1 complete"
git remote add origin https://github.com/YOURUSERNAME/accessiq.git
git branch -M main
git push -u origin main
```

### Step 2 — Deploy on Netlify
1. Go to netlify.com, sign up free
2. "Add new site" → "Import an existing project"
3. Connect GitHub → select `accessiq` repo
4. Build settings: leave ALL fields empty (no build command, no publish dir)
5. Click "Deploy site"

Live URL appears in ~60 seconds.

### Step 3 — Future deploys (automatic)
```bash
# Make changes in Claude Code
git add . && git commit -m "fix: [description]"
git push
# Netlify auto-deploys within 30 seconds
```

### Step 4 — Custom domain (optional, ~$14/year)
Good options: `accessiq.app`, `accessiq.io`, `useaccessiq.com`

Buy from Namecheap or Cloudflare Registrar.
In Netlify: Site configuration → Domain management → Add custom domain.
Follow DNS instructions (up to 24 hours to propagate).

---

## Session Summary

| Session | Task | Risk | Est. Time |
|---------|------|------|-----------|
| 0 | CLAUDE.md confirmation | None | 5 min |
| 1 | Compliance report export | Medium-high | 45-60 min |
| 2 | Scan history (localStorage) | Medium | 30-45 min |
| 3 | Lawsuit risk badges | Low-medium | 20-30 min |
| 4 | Contrast reframe | Low | 20 min |
| 5 | T{} audit + regression | None | 20 min |
| 6 | Netlify deploy | None | 20 min |

**Total: ~3 hours across 7 sessions.**

---

## Quick Reference — Key Functions

| Function | Location | Purpose |
|----------|----------|---------|
| `analyzeHTML(html, lang)` | ~line 1578 | Runs all 26 checks, returns result object |
| `renderResults(r)` | ~line 2038 | Renders result object to DOM |
| `runScan()` | ~line 2003 | Async orchestrator — reads input, calls both above |
| `printReport()` | ~line 2187 | Existing print feature — DO NOT TOUCH |
| `toggleLang()` | ~line 1943 | Language switch — update here for any new text |
| `T.en / T.es` | ~line 1647 | All visible strings — always add to both |
| `CHECKS` | ~line 641 | All 26 check definitions |
| `PASS_TITLES` | ~line 1545 | Positive pass descriptions per check |
