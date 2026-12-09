# CV Project — Rules for All Agents

This directory (`C:\workspace\source\html`) is a **CV / résumé project**. The single source of truth is **`CV.html`** — a self-contained HTML résumé page (inline `<style>`, no external assets except one embedded base64 photo). Every agent working here — main session and subagents — must follow the rules below.

## Rule 1 — NEVER change the format or styling

The visual design of `CV.html` is fixed. Do not alter it in any way:

- Do **not** edit the `<style>` block, the CSS custom properties (`--paper`, `--ink`, `--accent`, `--rule`, `--muted`, `--chip-*`, `--serif`, `--mono`), the light/dark theme rules, or the `@media print` block.
- Do **not** change fonts, colors, spacing, layout, or the class-based structure (`.sheet`, `.header`, `.header-photo`, `.main-section`, `.main-label`, `.lede`, `.comp-grid`, `.comp-row`, `.chip`, `.timeline`, `.job`, `.project`, `.tag-row`, `.edu-list`, `footer.note`).
- Do **not** remove, resize, or alter the embedded base64 photo, or restructure the markup.
- Do **not** "improve," redesign, restyle, or reformat anything.

Only edit **content** — text, dates, job entries, skills, contact details — *within the existing structure*. If a requested change would require touching styling or structure, stop and ask instead of doing it.

**Exception:** print-layout fixes inside `@media print` are permitted **only with the candidate's explicit approval** (as on 2026-12-09 — see "PDF generation & layout verification"). The on-screen design stays frozen; approved print rules must not be reverted.

## Rule 2 — Back up before updating, then overwrite `CV.html`

- Before **any** edit, back up the original `CV.html` (e.g., copy it to `CV-original.html`). Never lose the pristine version. On repeated updates, use a dated copy (e.g., `CV-original-YYYY-MM-DD.html`) so an earlier backup is not clobbered.
- Then update **`CV.html` in place** with the new content. The updated `CV.html` is the live deliverable; the backup preserves the original.

## Rule 3 — Regenerate `CV.md` once `CV.html` is finalized

Edit `CV.html` directly during iterations; do **not** sync `CV.md` with every change. When `CV.html` is complete, regenerate `CV.md` as a faithful Markdown mirror of the CV content (contact/header, summary, skills, experience, education) for **LLM consumption**. `CV.md` contains **no HTML, CSS, or styling** — plain Markdown content only.

## Rule 4 — Be ambitious (but truthful)

When writing CV content — the professional summary, role descriptions, and positioning — be **ambitious and confident**. Aim high: convey scope, ownership, leadership, and impact (e.g., architect-level work, end-to-end delivery, leading initiatives). Prefer strong, outcome-oriented wording over modest or hedged phrasing.

But ambition must stay truthful: **never fabricate.** Every claim must be supported by the candidate's actual experience already present in `CV.html`. Be ambitious in *wording*, accurate in *facts*. Do not invent titles, metrics, or accomplishments that aren't in the CV.

## Rule 5 — Exercise judgment; minimize questions

Make sensible decisions and act. For wording, placement, ordering, and minor choices, decide and apply — note your choice briefly rather than asking the user to confirm each detail. Reserve questions for genuinely consequential or ambiguous decisions where guessing wrong would be costly (e.g., dropping content, personal-data claims, structural changes). Bias toward action; state assumptions concisely instead of interrogating.

## Workflow summary

1. Read `CV.html`.
2. Back up the original (`CV-original.html`, or a dated copy on re-updates).
3. Edit content in `CV.html` only — never touch styling or structure.
4. Run the **Final quality check** below.
5. When `CV.html` is finalized, regenerate `CV.md` mirroring the content.
6. Generate a PDF from `CV.html` and verify its page breaks (section below).
7. Deliver the updated `CV.html` + `CV.md` + the verified PDF.

## Project state — decisions already made (do not relitigate)

These were settled with the candidate; respect them in future sessions instead of re-debating:

- **Positioning:** AI application developer / architect-level work. Ambitious wording, truthful facts. The tagline says "Software Engineer" (deliberately *not* "Senior"); the summary says **"over a decade"** — intentionally conservative (actual span 2008–2026). Never write "15+ years".
- **Tagline:** "Software Engineer | Full-Stack, Enterprise Systems & AI Solutions".
- **Contact grid:** Location (Kathmandu, Nepal) + DOB (27 Dec 1974). Full address was removed on employers' advice. LinkedIn and GitHub links were verified real (`github.com/binodbdrchand`).
- **Skills:** 12 curated categories; AI split into **GenAI / Agentic Systems / AI Platforms**. Standing preference: when both JavaScript and TypeScript exist, write **JavaScript/TypeScript** (TypeScript preferred).
- **Chip curation principle — "list what we know":** the candidate is sensitive about dropped tech. Before removing any chip, cross-check `CV-original.html`. Legacy chips (PHP, Perl, Objective-C, Django, Vue.js, TFS, SVN, SSIS, SSRS, etc.) may stay in job tag-rows even though they are not in the Skills summary — Skills is a curated top-list, and that divergence is acceptable.
- **APLX sub-block names (settled):** "Document Extraction Pipeline", "End-to-End Invoice Extraction & Mapping System", "Additional Responsibilities".
- **Education line (settled):** "B.E., Computer Engineering — Kathmandu University, Nepal (2006)" — Banepa removed.
- **Backups on disk (as of 2026-12-09):** the candidate cleaned the folder; only `CV-original.html` remains, holding the state *before* the "Kathmandu University, Nepal" edit. The pristine original no longer exists on disk — treat `CV-original.html` as the baseline, never overwrite it, and make dated copies (`CV-original-YYYY-MM-DD.html`) before further edits. Do not assume older backups exist.
- **Delivery set (final, 2026-12-09):** `CV.html` (live CV), `CV.md` (regenerated Markdown mirror), `CV.pdf` (headless-printed, break-verified, 4 pages), `CV-original.html` (backup), `CLAUDE.md` (rules). Regenerate `CV.md` and `CV.pdf` together after any content change.

## Final quality check — run before regenerating `CV.md` and delivering

Run this review over the whole `CV.html` when the candidate says it is final (and after any substantial edit):

1. **Language is technical, not amateur.** Strong, outcome-oriented verbs; specific tools named instead of vague phrases (e.g., "a broad set of Python libraries" → name them: Camelot, PyMuPDF, pdfplumber); no hedging or filler words.
2. **No chip-vs-skills discrepancy for current tech.** Every technology in a job tag-row is either covered by the Skills section or is defensibly legacy/niche. Current tech (e.g., TypeScript) must appear in Skills.
3. **No contradictions.** Timeline consistent against today's date; DOB/age consistent with positioning; summary claims ("over a decade") match the actual span. Note unexplained gaps (e.g., 2018–2021) and prepare a truthful explanation for the candidate.
4. **Honest hiring verdict.** Answer plainly: would this CV earn interviews/preference for the target roles (AI / full-stack / enterprise)? State caveats truthfully (DOB/age bias in some markets, employment gaps, absence of hard metrics — metrics may only be added if real).
5. **Structural integrity.** No styling/structure changes made; markup valid; embedded photo intact; all sections present.
6. Only when 1–5 pass: regenerate `CV.md` as a faithful plain-Markdown mirror (contact/header, summary, skills, experience, education).

## PDF generation & layout verification

After regenerating `CV.md`, produce a PDF and verify its page breaks before delivery:

1. **Print headlessly with Edge:**
   `msedge --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=<out.pdf> file:///C:/workspace/source/html/CV.html`
   (Edge lives at `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` or `C:\Program Files\Microsoft\Edge\Application\msedge.exe`.)
2. **Render and inspect:** PyMuPDF (`pymupdf`, installed) — open the PDF, render each page to PNG at ~100 dpi, and *look at* every page. Text extraction may return empty; judge the breaks visually.
3. **Break criteria — all must hold:**
   - No stranded chip rows (a `.tag-row` alone at the top of a page, separated from its bullets).
   - No orphaned job titles/dates stranded at the bottom of a page.
   - No bullet split mid-sentence across a page break.
   - Each job and each named sub-project whole, or split only at bullet boundaries.
   - Page 1 = header + summary + skills; Professional Experience starts on its own page.
4. **If a break is bad,** fix it with the *minimal print-block rule* (see below), re-print, re-render, re-check. Never restructure content to chase page breaks.

**Print-CSS rules settled on 2026-12-09 (candidate-approved, print-block only — do not revert):**
- `.project { break-inside: avoid; page-break-inside: avoid; }` — sub-projects stay whole.
- `.role-row` included in the `break-after: avoid` rule — job heads never strand.
- `.job + .job { margin-top: 1.1rem; }` — breathing room between work items.
- `li { break-inside: avoid; page-break-inside: avoid; }` — bullets never cut mid-line.
- Pre-existing and kept: `.job-keep { break-inside: avoid }`, `.tag-row { break-inside: avoid }`, `@page { margin: 0.4in 0.5in }`, and the `break-before: page` on the Professional Experience label.

**Print-dialog notes for the candidate:** enable **Background graphics** and keep margins at **Default**, or chips/accents print washed out.

## Environment / tooling notes

- The built-in `WebSearch` tool returns **empty results** in this environment: the session runs against a local gateway (`ANTHROPIC_BASE_URL=127.0.0.1:8080`) serving a custom model, and that gateway does not implement the server-side web-search backend. Do not rely on `WebSearch`; fixing it requires gateway/routing changes outside this project.
- Working routes for live web data: `WebFetch` for known URLs, and `curl` via Bash against public APIs — especially the **GitHub API** (`/repos/<owner>/<repo>`, `/search/issues?q=repo:...+label:"good first issue"`), which returns live issue counts and activity. Generic search-engine scraping (e.g., DuckDuckGo HTML) is blocked/challenged.
- PyMuPDF (`pymupdf`) is installed for PDF rendering and break verification.