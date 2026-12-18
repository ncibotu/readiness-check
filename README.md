# readiness-check
Data and AI readiness check

`index.html` is the live version (published to www.datagrow.org/ai-readiness-check).
Older versions are kept in their own folders so they can still be opened and compared.

| Version | Folder | Notes |
|---|---|---|
| 2.7.1 | `/` (live) | Current version: DataCrece colours on the PDF |
| 2.7 | `v2.7/` | DataCrece look (pink, logo, Lexend) |
| 2.6.1 | `v2.6.1/` | DataCrece booking link |
| 2.6 | `v2.6/` | DataCrece brand (`brand=datacrece`) |
| 2.5 | `v2.5/` | Spanish added |
| 2.4 | `v2.4/` | Optional page banner (`banner=1`) |
| 2.3 | `v2.3/` | Reminder link to the main English page |
| 2.2 | `v2.2/` | Fixed-price next steps (€49 / €290) |
| 2.1 | `v2.1/` | Reminder links per language |
| 2.0 | `v2/` | First v2 release |
| 1.0 | `v1/` | Original 9-question check, kept unchanged |

## How to release a new version
1. Copy the current `index.html` into a new folder (e.g. `v2/`) before changing it.
2. Make the changes in `index.html` and bump `VERSION` near the top of the script.
3. Add a line to the changelog below.
4. Commit to `main`. This publishes it live straight away.

## Changelog

### 2.7.1 (December 2026)
- DataCrece PDF colours: section headings are charcoal instead of cyan, and the small labels, the current step of the path and the step numbers are DataCrece pink instead of green. Set with `pdfHeadRGB` and `pdfAccentRGB` in `BRANDS`. DataGrow's PDF is unchanged.
- 2.7 kept in `v2.7/`.

### 2.7 (December 2026)
- **DataCrece look.** With the DataCrece brand the check now matches datacrece.fr: always light (white background, even when the visitor's device is in dark mode), charcoal text, DataCrece pink #FF1493 for the title, buttons and highlights, leaf green for "under control", and the Lexend font. The terracotta title and the dark green theme are gone for DataCrece.
- The dc logo now shows on the page and on the PDF (taken from the DataCrece web banner). The PDF button is DataCrece pink.
- Fixed the French reminder link: it now goes to www.datacrece.fr/fr/test-donnees-ia (the page that exists).
- DataGrow is unchanged.
- 2.6.1 kept in `v2.6.1/`.

### 2.6.1 (December 2026)
- DataCrece now books through its own Google Calendar booking page (https://calendar.app.google/DdDTryCSdP37HGyF7) instead of the DataGrow Calendly link, on the page and on the PDF. DataGrow is unchanged.
- 2.6 kept in `v2.6/`.

### 2.6 (December 2026)
- **Two brands, one tool.** The check shows DataGrow by default, exactly as before. Add `brand=datacrece` to the tool's address (for example `?brand=datacrece&lang=fr`) to show **DataCrece** instead. A page on datacrece.fr that embeds the tool is also detected automatically.
- With DataCrece: every text and file name says DataCrece; the contact email is niko@datacrece.fr (page, footer, offer emails and PDF); the title and PDF button use terracotta (#c2562f) instead of DataGrow pink; the logo is hidden on the page and the PDF until DataCrece has one; the 30-day reminder links to datacrece.fr pages.
- Brand settings live in `BRANDS` near the top of the script. The DataCrece reminder pages are www.datacrece.fr/test-donnees-ia, /en/data-ai-check and /es/test-datos-ia: create them on the site (each embedding the tool with `?brand=datacrece&lang=…`) or change the addresses there.
- 2.5 kept in `v2.5/`.

### 2.5 (December 2026)
- **Spanish version.** An ES button joins EN and FR, and `?lang=es` opens the check in Spanish. Visitors whose browser is set to Spanish get Spanish automatically. Everything is translated: questions, answers, results, next steps, the two fixed-price offers, the reminder and the PDF (A4, like French). Written with "usted", so it suits both Spain and Latin America.
- The Spanish 30-day reminder links to www.datagrow.org/es/test-datos-ia. That page needs to exist on the Google Site, with the tool embedded using `?lang=es`.
- Restored the missing `v2.3/` folder from the repo's history and kept 2.4 in `v2.4/`.

### 2.4 (December 2026)
- Optional page banner: add `banner=1` to the tool's address (for example `?lang=fr&banner=1`) to show a header with the logo, the page title ("Test données & IA" / "Data & AI check"), three short facts and the Clean up → Automate → Add AI path. It uses the tool's own colours, so it switches between light and dark with the visitor's setting. When the banner is on, the tool's own heading, intro text and logo are hidden so nothing is repeated. Without `banner=1` the tool looks exactly as before.

### 2.3 (December 2026)
- The English 30-day reminder now links to the main page, www.datagrow.org/ai-readiness-check, instead of www.datagrow.org/en/ai-readiness-check, which duplicated it and is being retired. The French link (www.datagrow.org/fr/test-donnees-ia) is unchanged.

### 2.2 (December 2026)
- The results page offers the two fixed-price next steps in place of the "data clean-up pass": **Quick file review / Avis express (€49, optional)** and **Quick data review / Bilan express (€290, before every project, credited against it)**. Each button opens an email with the visitor's stage and section scores filled in. The free 30-minute call stays as it was.

### 2.1 (December 2026)
- The 30-day reminder now links to the site page for the visitor's language: www.datagrow.org/en/ai-readiness-check or www.datagrow.org/fr/test-donnees-ia. It used to add `?lang=`, which the site page ignores.

### 2.0 (December 2026)
- **Q9 flipped** so "Yes" means a problem, like every other question (EN + FR). Its scoring flag was removed.
- **Q5 quantified**: "several hours a week" is now "3 hours or more a week" (EN + FR).
- **New section "AI today" / "L'IA aujourd'hui"** (Q10–12), multiple choice so the questions don't lead:
  - Q10 What kind of information goes into public AI tools? (general only / sometimes customer, employee or financial details / not sure / we don't use AI)
  - Q11 How do you decide what goes into AI tools? (written guidance / I decide for myself / I ask my manager or supervisor / we don't use AI)
  - Q12 Is there a validation process for AI outputs that contain data? (yes, a defined check / informal / no / we don't use AI with our data)
  - Risk answers: sensitive details, not sure, deciding for yourself, informal or no validation. Scored with its own bar (Fine / Some gaps / Needs ground rules). Option order and risk answers are set in `AI_ORDER` and `AI_RISK`.
- **The path is now shown**: Clean up → Automate → Add AI, with "You are here" on the visitor's stage. A warning appears when AI is in use without rules.
- **One AI next step** is added to the three next steps whenever an AI answer flags a risk.
- **30-day retake reminder**: Google Calendar link or .ics file. No data is collected.
- **Fixed-price offer** (data clean-up pass) under the booking call. Set `CLEANUP_PRICE` to show a price; it's empty for now, which shows "quoted after a quick look at your file".
- **PDF**: adds the path, the AI row and the AI answers, and still fits on one page (tested in EN/Letter and FR/A4).
- Version number shown in the footer and on the PDF.

### 1.0
- Original check: 9 Yes/No questions (Manual work, Data quality), verdict, next steps, PDF, EN + FR.
