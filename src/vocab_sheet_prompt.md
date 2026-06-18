# Vocab Sheet Generator

Generate a one-page PDF study sheet from a `day_XX_vocab.md` file.

## Design Principles

- **Tufte-inspired typography**: Let hierarchy come from font weight, size, and whitespace — not borders, boxes, or color.
- **Serif body font** (Palatino or similar) for readability at study-card distance.
- **Small-caps** for category labels, giving quiet structure without shouting.
- **Bold Creole / regular English** — the eye finds the target language first.
- **Thin rules** only under major section headers (Verbs, Nouns, etc.) to divide the page into regions.
- **Fit one page** — adjust column count (2, 3, or 4), font size, and spacing to suit the amount of content. Don't force a fixed layout; let the data determine the grid.
- **Accent marks**: Use proper Haitian Creole orthography (è, ò).

## Layout Guidance

- Use `multicols` with as many columns as the content needs to fill the page without dead space.
- Stack short categories in a single column; give tall ones their own.
- Use `\columnbreak` to control balance, not to enforce a rigid grid.
- Phrases section can be full-width if it reads better that way.
- Notes (grammar tips, usage clarifications) go at the bottom in footnote-size italic.

## Workflow

1. Read the `day_XX_vocab.md` file
2. Create a `.tex` file — organize by the markdown headings, choose a column layout that fits
3. Compile: `pdflatex day_XX_vocab.tex`
4. Check: must be 1 page. If it overflows, tighten spacing or reduce font before cutting content.
5. Output: `day_XX_vocab.pdf`

## Reference

See `day_02_vocab.tex` for a working example of this style applied to ~100 words.
