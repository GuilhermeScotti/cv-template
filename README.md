# CV Template — ATS-Optimized, Forkable

A single-page résumé template implemented as plain HTML/CSS, built to look polished on screen **and** extract cleanly through ATS (Applicant Tracking System) parsers when exported to PDF.

No build step, no framework. Fork, edit `cv/index.html`, deploy via GitHub Pages.

---

## Why this exists

Most CV tools produce PDFs that look fine to humans but parse badly through ATS: hyphenated mid-word breaks (`Blu\nmenau`), letter-spacing that splits glyphs into separate text runs, invisible text-ordering issues, pills that extract as space-separated soup. Recruiters never see the parse damage — the ATS filters candidates out before they do.

This template tackles those problems directly in the print CSS.

## Features

- **Single HTML file** — no framework, no build step, zero JS dependencies
- **Dual rendering mode** — pill-styled tags on screen, flat comma-separated text in the PDF
- **ATS-clean PDF extraction** — verified by pasting the exported PDF into a plain-text editor (no mid-word breaks, no out-of-order text, no glyph runs)
- **Print-optimized CSS** — 0.5" page margins, light theme forced for print, decorative backgrounds stripped
- **GitHub Pages deploy** — push to `main` and the included Action ships it
- **Export to PDF** via the browser's print dialog (`window.print()`) — works everywhere

## ATS Optimizations (the interesting bits)

These are the specific CSS tricks that make the difference between "looks nice" and "actually parses":

### 1. Preserve PDF text runs
Chrome's print-to-PDF splits styled text into per-glyph text runs, which copy-paste then re-joins with newlines. Fixed in `@media print`:
```css
* {
  letter-spacing: normal !important;
  font-kerning: none !important;
  font-feature-settings: normal !important;
  font-family: Arial, Helvetica, sans-serif !important;
}
```
Arial has predictable PDF metrics; disabling kerning and letter-spacing prevents glyph-run splitting.

### 2. Non-breaking hyphens in compound words
`real-time` with a regular hyphen wraps at line-end in the PDF, so ATS sees `real-` on one line and `time` on the next. Use the Unicode non-breaking hyphen (`real‑time`, U+2011) — visually identical, no wrap.

### 3. Invisible commas for keyword extraction
Pills on the screen render as styled chips; in the PDF they extract as space-separated tokens, which strict ATS parsers sometimes mis-chunk. Solution: invisible comma separators in print only:
```css
@media print {
  .tags li:not(:last-child)::after {
    content: ', ';
    color: transparent;
  }
}
```
PDF text layer captures the commas (extraction reads the text stream, not the visuals); the rendered output stays pill-clean.

### 4. Inline-flow experience headers
Flex-wrap creates flex-item-sized chunks that the PDF renderer positions as separate text runs — extraction reads them out of source order. Switching the header wrapper from `display: flex` to inline text flow keeps tokens in reading order.

### 5. `@page` margin compliance
ATS guides recommend 0.5"–1" margins. Browser print defaults can land below 0.5". Explicit:
```css
@page { margin: 12.7mm; } /* exactly 0.5" */
```

### 6. `page-break-inside: avoid` — intentionally NOT used
A common suggestion is to wrap experience cards with `page-break-inside: avoid` to stop bullets splitting across pages. In practice this wastes half-pages of vertical space. Removed; we accept the occasional bullet mid-page break in exchange for a denser, shorter PDF.

## Quick start (fork or template)

**Option A — "Use this template"** (recommended)
1. Click the green **"Use this template"** button at the top of this repo
2. Name your new repo (e.g. `my-cv`) and create it
3. In your new repo: **Settings → Pages → Source → GitHub Actions**
4. Edit `cv/index.html` — replace the placeholder content with yours
5. Push to `main` — the included Action builds and deploys
6. Your CV is live at `https://<your-username>.github.io/<repo-name>/`

**Option B — fork**
Same as above but use "Fork" instead. You'll share the fork graph with upstream.

**Option C — clone locally**
```bash
git clone <this-repo-url> my-cv
cd my-cv
rm -rf .git && git init
# ...edit content, push to your own remote
```

## Customization map

| File | What's in it |
|---|---|
| `cv/index.html` | All content — header, summary, technologies, competencies, experience, education, languages |
| `cv/styles.css` | All visual styling, including the print/ATS rules in `@media print` and `@page` |
| `cv/favicon.ico` + `favicon-96x96.png` | Favicons (swap with your own) |
| `.github/workflows/deploy-cv.yml` | GitHub Pages deploy automation |

Non-obvious style levers in `styles.css`:
- **Light/dark theme**: CSS variables at the top (`:root` + `@media (prefers-color-scheme: dark)`)
- **Pills**: `.tags` and `.tags li`
- **Experience card**: `.experience-item`
- **Print-only rules**: inside `@media print { ... }` — change cautiously, these are the ATS-critical ones

### Placeholder content to replace

The shipped `index.html` uses classic placeholder names (Jane Doe, Acme Corp, Globex, Initech) to make it obvious nothing is real. Replace:
- Name, title, subtitle specializations
- Location, phone, email, LinkedIn, GitHub
- Summary paragraph
- Technologies and Core Competencies pills
- All Experience entries (companies, roles, dates, bullets, stack)
- Education entries
- Languages

Sections you don't need (e.g. Languages if you're monolingual, or the Core Competencies list) can be deleted outright.

## How to verify ATS-cleanness after your changes

1. Open `cv/index.html` in Chrome
2. Click **Export to PDF** → save the PDF
3. Open the PDF and **Cmd+A, Cmd+C** (or Ctrl+A, Ctrl+C) to copy all text
4. Paste into a plain-text editor (VS Code, TextEdit, Notepad)
5. Scan for:
   - Mid-word line breaks (`Blu\nmenau`, `produ\nction`) — glyph run issue
   - Out-of-order text in any section — extraction order issue
   - Missing punctuation or run-together keywords — separator issue

If any of the above appear, a print-CSS rule has regressed.

## License

MIT — see [LICENSE](./LICENSE). The code and structure are free to reuse. Replace the placeholder content in `index.html` with your own.

## Acknowledgments

Originally extracted from my personal CV repository — the ATS engineering was developed iteratively while trying to pass real parsers.
