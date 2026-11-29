# Supervisor page

One page for my supervisor. It holds two views of the same study, with a button at the top to switch between them.

- **Before** — the first submission, exactly as he reviewed it: the paper in full and the 40-item questionnaire. Nothing in it is corrected.
- **After** — the revised study: points to discuss, the answer to each of his ten review points, the errors an outside audit found, the seven decisions taken, the paper in full, the questionnaire in full (Arabic, English and the researcher register), and the measures, sources, limits and references.

The paper and the questionnaire open and close with a click, so the page is short until something is needed.

- Course: Research Seminar I
- Supervisor: Dr. Hussam Rajoub
- Programme: PhD, Palestine Polytechnic University
- Author: Ahmad Awni Nutsheh

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page. Two views, before and after. All styles and script are inside it. |
| `archive_versions/` | Earlier pages, kept as a record and not linked from the page: `v1.html`, `v2.html`, `v3.html` and `index_v4_detail.html`. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

Behind the page: the paper `../01_Submissions/Paper_DTC_ITG_Banking_v4_formatted.docx`, the questionnaire `../02_Instrument/Questionnaire_v4_formatted.docx`, and the item workbook `../02_Instrument/DTC_Items_v9.xlsx`.

## Rules

- Keep every page the supervisor has read. Move the old one into `archive_versions/` and put the new one at `index.html`.
- The two views must stay in step with the Word files: the page is generated from them, so regenerate the page after any change to the paper or the questionnaire.
- Do not upload PDFs of papers behind a paywall. Link the publisher page or a legal free copy.
- Anything not yet checked is marked on the page. Change the mark only after the source has been opened.

## Publishing

- Repository: `https://github.com/anatshih/dtc-banking`
- Live Page: `https://anatshih.github.io/dtc-banking/`
