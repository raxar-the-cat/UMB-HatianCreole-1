# Next Agent Handoff

## What this project is

Haitian Creole study materials: vocabulary sheets, grammar sheets, exercises, and PDFs for printing. All generated from photos of textbook pages.

## Current state

### Source material
- `photos/` — photos of book pages (vocab + grammar) for days 04 and 05
- `raw/day_XX_vocab.md` — extracted/organized vocabulary (days 02–05 done)
- `raw/day_XX_grammar.md` — extracted grammar rules (days 04–05 done)

### Prompts (instructions for agents)
- `src/extraction_prompt.md` — how to extract vocab/grammar from photos
- `src/pdf_generator_prompt.md` — how to generate PDFs (vocab, grammar, and exercises)
- `src/exercises_prompt.md` — how to generate exercises (principles, rules, workflow)
- `src/weekly_consolidation_notes.md` — future plan for weekly situational lessons (not built yet)

### Generated outputs
- `day_XX_vocab.pdf` — one-page vocab study sheets (days 02–05)
- `day_XX_grammar.pdf` — one-page grammar study sheets (days 04–05)
- `exercises_day_XX.md` — exercise files (days 02–05)
- `exercises_day_XX.pdf` — printable exercise PDFs with headers (days 02–05)

### LaTeX sources
- `src/day_XX_vocab.tex` and `src/day_XX_grammar.tex` — tex files for vocab/grammar PDFs

## What needs to happen now

**Regenerate exercises for days 04 and 05 using the two-agent workflow:**

1. Read `src/exercises_prompt.md` for the full methodology
2. For each day (04 and 05), launch TWO independent agents that:
   - Receive only the vocab/grammar source (`raw/day_04_vocab.md`, `raw/day_04_grammar.md`, etc.)
   - Receive prior days' vocabulary for interleaving
   - Receive the design principles and rules from `src/exercises_prompt.md`
   - Have NO access to the existing exercise files
   - Each write a complete 10-exercise set
3. Merge the best exercises from both versions using the principles as selection criteria
4. Generate PDFs with the pandoc command (see `src/pdf_generator_prompt.md` for the full command with headers)

### Key constraints
- Never print the answer in the question (no parenthetical hints that give away the Creole word)
- No more than 2-3 exercises requiring long-form written answers
- At least 2 exercises that can be done verbally
- Clear difficulty ramp from exercise 1 to 10
- Interleave prior days' material (days 02 and 03 vocab should appear in day 04/05 exercises)

### Prior days' vocabulary (for interleaving context)

The agents need prior vocab to write interleaved exercises. Read these files to provide that context:
- `raw/day_02_vocab.md`
- `raw/day_03_vocab.md`
- `raw/day_04_vocab.md` (for day 05 exercises)
- `raw/day_04_grammar.md` (for day 05 exercises)

## Files to ignore

- `exercises_day_04_v2.md` — old draft, can be deleted
- `exercises_day_02_v2.md`, `exercises_day_03_v2.md` — old drafts from comparison, can be deleted
