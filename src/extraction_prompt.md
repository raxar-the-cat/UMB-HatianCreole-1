# Vocab & Grammar Extraction

Extract vocabulary and grammar from photos of book pages and organize them into structured markdown files for language study.

## Source Material

Photos are in `photos/` and named:
- `photo_vocab_day_XX.png`, `photo_vocab2_day_XX.png`, etc. — vocabulary pages
- `photo_grammar_day_XX.png` — grammar explanations and example sentences

## Outputs

For each day, produce:
- `raw/day_XX_vocab.md` — vocabulary organized by part of speech
- `work/day_XX_grammar.md` — grammar rules and examples (only if grammar photos exist for that day)

## Workflow (Two-Pass)

### Pass 1 — Transcribe, Verify & Propose

1. **Read all photos** for the target day before writing anything.
2. **Transcribe everything raw** — all words, grammar rules, footnotes, margin notes, bottom-of-page explanations. Don't discard anything.
3. **Fix and flag:**
   - Fix obvious errors (wrong accent marks, clear OCR-type misreads, misspellings against standard Haitian Creole orthography).
   - Flag low-confidence corrections to the user — e.g., "The photo seems to say X but I think it should be Y — confirm?"
4. **Categorize** each word/expression by part of speech (top-level grammatical category).
5. **Propose subcategory groupings** within each top-level category. Present the proposed groupings to the user for approval.

### Pass 2 — Write

6. After user approves groupings (and resolves any flagged items), write `day_XX_vocab.md` and `day_XX_grammar.md`.
7. **Cross-check** against photos — no words, rules, or notes should be missing from the final files.

## Vocab File Structure

### Top-level Categories (H2 headings)

These are grammatical (part-of-speech) categories. Use whichever apply to the day's material:

- `## VERBS`
- `## NOUNS`
- `## PREPOSITIONS`
- `## ADJECTIVES`
- `## ADVERBS`
- `## CONJUNCTIONS`
- `## STATES`
- `## OTHER`
- `## PHRASES`

If a category has very few entries (2-3 items), combine it with a related category (e.g., `## ADJECTIVES / ADVERBS`). Use your judgment — the goal is useful groupings, not empty sections.

### Subcategories (H3 headings)

Within each top-level category, group words into subcategories.

**Guiding principle:** Group words that could fill the same role in a sentence — words a learner would choose between. Each subcategory is a palette of options for one slot. This serves two purposes:

1. **Associative memory** — words in the same group reinforce each other through shared meaning.
2. **Sentence construction** — when building a sentence, the learner scans across groups ("I need a verb from Movement, a preposition from Spatial, a noun from Places") and picks one from each palette.

Subcategory names should be short and descriptive of the shared function.

If a top-level category has fewer than ~5 entries total, subcategories are optional.

### Table Format

```
| Creole | English |
|--------|---------|
| mot | translation |
```

- Use proper Haitian Creole orthography (è, ò, etc.).
- Alternate forms: separate with ` / ` (e.g., `genyen / gen`).
- Uncertain translations: append `(?)`.
- Don't bold anything — formatting is handled by the PDF generator.

### Notes

If a category has usage notes that don't fit in a table row (e.g., "an" vs "nan" distinction), add a `### Notes` sub-section at the end of that category with bullet points.

## Grammar File Structure

`day_XX_grammar.md` captures rules, patterns, and usage notes from grammar photos.

```markdown
# Day XX Grammar

## Topic Name (e.g., "Using SE and YE", "Verb Tense Markers")

Brief explanation of the rule or pattern.

| Creole | English | Note |
|--------|---------|------|
| Li malad. | She's sick. | predicate adjective |
| Kay la gwo. | The house is big. | |

- Bullet points for additional usage rules or exceptions.
- Include "when to use X vs Y" distinctions.
```

- Name topics after what the book calls them.
- Use a three-column table (Creole / English / Note) for examples. The Note column is optional per row.
- Preserve all footnotes and explanatory text from the source.

## Extraction Rules

1. **Categorize by part of speech**, not by where the word appeared on the page. A word from an "IDIOMS" or "OTHERS" section on the page still goes under its correct grammatical category.
2. **Multi-word expressions** go in PHRASES unless they function as a single part of speech (e.g., `ane pwochèn` → noun under Time).
3. **Duplication is fine** — a word can appear in the vocab file and also be used in grammar file examples. They serve different purposes.
4. **Preserve everything** — footnotes, margin notes, and bottom-of-page explanations often contain the most useful distinctions.

## Reference

See `raw/day_02_vocab.md` and `raw/day_03_vocab.md` for working examples of the vocab output format.
