# Exercise Generation

Generate exercises for a given day's vocabulary and grammar content.

## Design Principles

1. **Varied repetition** — same word appears across multiple exercise types forcing different cognitive operations (recognition, recall, production, analysis)
2. **Retrieval practice** — force recall from memory, not recognition from a list. Hardest: producing sentences from a scenario prompt with no Creole cues.
3. **Scaffolding** — start supported, progress to unsupported within the exercise set
4. **Interleaving** — mix previous days' material into new exercises. Day 05 exercises should require Day 02 words too.
5. **Desirable difficulty** — hard enough to require effort, not so hard you can't complete them
6. **Contrastive pairs** — exercises that force you to confront a specific distinction (the ones you'd mix up)
7. **Chunking** — practice multi-word units as wholes so they become automatic
8. **Production > recognition** — weight toward English→Creole and free production. Creole→English should be at most 1-2 exercises per day.

## Critical Rule

**Never print the answer in the question.**

- No parenthetical hints that give away the Creole word being tested
- If the exercise asks you to choose between two forms, don't label each item with which form it needs
- If the exercise tests which obligation/tense word to use, don't write the word after the sentence

Acceptable:
- English translations in fill-in-the-blank (needed to understand the sentence)
- A general reminder at the END of an exercise (not per-item)
- Structural hints that don't map directly to one answer (e.g., "all of these describe future actions")

## Exercise Type Palette

Don't just do "translate 10 sentences" for every exercise. Choose from:

- **Commands / Imperatives** — produce bare verbs (low barrier to start)
- **Contrastive pairs** — two sentences that differ by one word/structure, forcing a distinction
- **Odd one out** — which word doesn't belong? Forces categorical thinking.
- **Error correction** — find and fix the mistake in broken Creole
- **Sequencing** — put sentences in logical order, then translate
- **Fill-in-the-blank dialogue** — a scene with gaps (but don't give away the answer)
- **Scenario production** — situational cues (no English sentences to lean on), write full Creole
- **Internal monologue** — narrate your day at specific moments (teaches a study technique)
- **Sentence transformation** — statement → question, present → future, positive → negative
- **Mini-stories / paragraphs** — comprehension at paragraph level
- **Free dialogue** — write a conversation from a scene description
- **Chunking drill** — memorize phrases as units, then embed in original sentences
- **Recall sprint** — timed memory dump by category, then use missed words in sentences
- **Two-stage exercises** — recall first, then produce (e.g., list all verbs, then write sentences with them)

## Progression Within a Day (10 exercises)

1-3: Targeted drills isolating one or two new concepts
4-5: Contrastive or analytical exercises (distinctions, error correction, sorting)
6-7: Full translation / interleaved with prior days (no hints)
8-9: Open production (scenarios, dialogues, monologues)
10: Comprehensive — full paragraph (Creole→English) or extended free production combining everything

## Workflow: Two-Agent Generation + Merge

A single prompt produces exercises that share the same blind spots. Use this workflow instead:

### Step 1: Generate two independent versions

Launch two separate agents. Each receives:
- The day's `raw/day_XX_vocab.md` and `raw/day_XX_grammar.md`
- Prior days' vocabulary (for interleaving)
- The design principles and rules above
- No access to each other's output or to previous exercise files

Each agent writes a complete 10-exercise set independently.

### Step 2: Merge the best

Compare the two versions using the principles as selection criteria:
- Which exercises force better distinctions? (contrastive pairs)
- Which demand more production vs recognition?
- Which have more varied exercise types?
- Which interleave prior material more naturally?
- Does either give away answers?

Select the best exercises from both versions. Aim for:
- No more than 2-3 exercises requiring long-form written answers (scenarios, dialogues, paragraphs)
- At least 2 exercises that can be done verbally / in your head (commands, recall sprints, monologue)
- A clear difficulty ramp from exercise 1 to 10

### Step 3: Generate PDF

```bash
sed '/^---$/d' exercises_day_XX.md | pandoc -o exercises_day_XX.pdf \
  -V geometry:margin=0.75in -V linestretch=1.3 \
  -V header-includes='\usepackage{fancyhdr}\pagestyle{fancy}\fancyhead[L]{Day XX Exercises}\fancyhead[R]{\thepage}\fancyfoot{}'
```

## Output Format

- File: `exercises_day_XX.md` in the project root
- Start with `# Day XX Exercises`
- Use `---` between exercises (renders as separators on GitHub)
- Use `##` for exercise headers
- 10 exercises per day

## Reference

See existing exercise files for working examples of the merged style.
