# PDF Study Sheet Generator

Generate one-page PDF study sheets from `work/day_XX_vocab.md` and `work/day_XX_grammar.md` files.

## Design Principles

- **Tufte-inspired typography**: Let hierarchy come from font weight, size, and whitespace — not borders, boxes, or color.
- **Serif body font** (Palatino) for readability at study-card distance.
- **Small-caps** for category labels, giving quiet structure without shouting.
- **Bold Creole / regular English** — the eye finds the target language first.
- **Thin rules** only under major section headers (Verbs, Nouns, etc.) to divide the page into regions.
- **Generous spacing above sections** — section headings need breathing room from the content above (14pt before, 2pt after).
- **Fit one page** — adjust column count, font size, and spacing to suit the amount of content. Don't force a fixed layout; let the data determine the grid.
- **Accent marks**: Use proper Haitian Creole orthography (è, ò) via LaTeX escapes (`\`e`, `\`o`).

## Base Settings

These are the defaults. Only deviate if content overflows one page.

```latex
\documentclass[9pt,letterpaper]{article}
\usepackage[margin=0.5in]{geometry}    % tighten to 0.4in only if needed
\renewcommand{\arraystretch}{0.9}
\setlength{\columnsep}{2em}            % tighten to 1.5em only if needed
\titlespacing{\section}{0pt}{14pt}{2pt}
```

If content overflows: first reduce `\columnsep`, then reduce `\arraystretch`, then reduce margin. Reduce font size (to 8pt) only as a last resort.

## Vocab Sheet Layout

- Use `multicols` with as many columns as the content needs to fill the page without dead space (typically 2–3).
- Stack short categories in a single column; give tall ones their own.
- Use `\columnbreak` to control balance.
- Subcategory labels use `\cat{}` (footnotesize small-caps).
- Vocab entries: `\textbf{creole} & english \\` in a tabular.
- Phrases section can be full-width if it reads better that way.
- Notes (grammar tips, footnotes, `*` markers) go at the bottom in footnote-size italic.
- Practice exercises are optional — include if space permits.

## Grammar Sheet Layout

Grammar sheets have a different rhythm than vocab sheets:

- **Mostly full-width** — grammar examples are sentences, not single words, so they need horizontal room.
- **Three-column tables** for examples: Creole / English / Note (note column optional per row).
- **Brief explanatory text** (footnotesize) above example tables to state the rule.
- **Multicols only when content is short** (e.g., a summary table of article forms).
- **Practice section** at the bottom with fill-in-the-blank exercises.

## Workflow

1. Read the `raw/day_XX_vocab.md` or `raw/day_XX_grammar.md` file.
2. Create a `.tex` file in `work/` — organize by the markdown headings, choose a layout that fits.
3. Compile: `pdflatex day_XX_vocab.tex` (or `day_XX_grammar.tex`).
4. Check: must be 1 page. If it overflows, tighten spacing before cutting content.
5. Move the PDF to the project root directory.
6. Clean up `.aux` and `.log` files.

## Exercise Sheet PDF

Exercise files (`work/exercises_day_XX.md`) are written in markdown for GitHub rendering. To generate a printable PDF:

```bash
sed '/^---$/d' exercises_day_XX.md | pandoc -o exercises_day_XX.pdf \
  -V geometry:margin=0.75in -V linestretch=1.3 \
  -V header-includes='\usepackage{fancyhdr}\pagestyle{fancy}\fancyhead[L]{Day XX Exercises}\fancyhead[R]{\thepage}\fancyfoot{}'
```

- The `sed` strips `---` horizontal rules (they look good on GitHub but awkward in print — section headings provide enough separation).
- 0.75in margins — tighter than pandoc default but roomy enough for handwritten answers.
- 1.3 line stretch for readability.
- No tex file needed — pandoc handles it directly.

## Output Naming

- Vocab: `day_XX_vocab.pdf`
- Grammar: `day_XX_grammar.pdf`
- Exercises: `exercises_day_XX.pdf`

## Reference

- `day_02_vocab.tex` — dense vocab sheet (~100 words), 3-column layout, 0.4in margin
- `day_03_vocab.tex` — medium vocab sheet, 3-column layout, 0.5in margin
- `day_04_vocab.tex` — lighter vocab sheet with notes section
- `day_04_grammar.tex` — grammar sheet (SE/YE), mostly full-width tables with practice
- `day_05_vocab.tex` — dense vocab sheet (numbers, time), mixed layouts
- `day_05_grammar.tex` — grammar sheet (articles), 2-column for rules + full-width practice
