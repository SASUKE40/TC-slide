# TC-slide

Sprint 1 and final presentations for the Technical Credit (TC) Detector, built with [Slidev](https://sli.dev) from the [slide-tpl](https://github.com/SASUKE40/slide-tpl) scaffold.

Live decks: https://edward40.com/TC-slide/ (Sprint 1) and https://edward40.com/TC-slide/final/ (final)

Final deck PDF: https://edward40.com/TC-slide/final/final-presentation.pdf · Speaker script: [`notes/final-presentation-script.md`](notes/final-presentation-script.md)

## Run

```bash
pnpm install
pnpm dev        # opens the deck at http://localhost:3030
pnpm build      # static site in dist/
pnpm export     # PDF (needs Playwright Chromium: pnpm exec playwright install chromium)
pnpm exec slidev final.md                 # the final deck
pnpm exec slidev export final.md          # its PDF
```

`mise.toml` pins pnpm. Pushes to `main` build the deck and deploy it to GitHub Pages (`.github/workflows/pages.yml`).

## Layout

- `slides.md`: the Sprint 1 deck
- `final.md`: the final deck (footer label from its `deckLabel` headmatter; demo crops in `public/images/final/`, backup video in `public/video/`)
- [`notes/final-presentation-script.md`](notes/final-presentation-script.md): speaker script for the final deck (not built into either deck)
- `pdf/final-presentation.pdf`: PDF export of the final deck; the Pages workflow copies it into `dist/final/` only
- `deck.ts`: footer label and the five parts shown on section dividers
- `layouts/`: `cover` and `divider` layouts
- `components/Bar.vue`: horizontal bar for metric comparisons
- `public/images/`: VS Code screenshots from the Sprint 1 feature and regression tests

## Sources

Numbers come from the Sprint 1 pilot in [SASUKE40/technicalcredit](https://github.com/SASUKE40/technicalcredit): `study/sprint-1-results.md` (results), `study/README.md` (pre-registration), and the VS Code feature test report.
