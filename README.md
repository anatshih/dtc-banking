# Supervisor page

One page for the supervisor. It answers his review comment by comment, then shows the errors found and corrected, the model, the method, the full paper, the instrument, and what is still open.

- Course: Research Seminar I
- Supervisor: Dr. Husam Al-Rajoub
- Programme: PhD, Palestine Polytechnic University
- Researcher: Ahmad Awni Al-Natsheh

The paper and the questionnaire open and close with a click, so the page stays short until something is needed.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page. All styles and script are inside it. |
| `archive_versions/` | Earlier pages, kept as a record and not linked from the page. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

Behind the page: the paper, both versions of the questionnaire, and the item workbook. Clean copies of those, without version numbers in their filenames, are kept separately for sending.

## What is on the page

1. **Reply to your comments** — every comment, what was asked, what changed, and where. Entries that need something from the supervisor are marked.
2. **Errors found and corrected** — including one error in the model itself and two references removed after reading them.
3. **Question and model** — the figure, with clickable boxes giving each construct's scale, item count, referent and format.
4. **Method in brief** — design, frame, sample size, estimator, clustering, validation, timing, and the participant flow figure.
5. **The paper in full.**
6. **The instrument** — the English questionnaire, the Arabic questionnaire, and the source register with the CHECK flags.
7. **Still open** — the items that are bracketed in the paper and the questionnaire.

## Rules

- No version numbers on the page. It reads as one thing: the review, and what changed in response.
- Keep every page the supervisor has read. Copy the old one into `archive_versions/` and put the new one at `index.html`.
- The page is generated from the Word files. Regenerate it after any change to the paper or the questionnaire.
- Do not upload PDFs of papers behind a paywall. Link the publisher page or a legal free copy.
- Anything not yet confirmed is marked on the page. Change the mark only after it has been confirmed.

## Publishing

- Repository: `https://github.com/anatshih/dtc-banking`
- Live page: `https://anatshih.github.io/dtc-banking/`
- `git push` is blocked from the working environment, so uploads go through the repository's web interface: Add file → Upload files → commit directly to `main`.
