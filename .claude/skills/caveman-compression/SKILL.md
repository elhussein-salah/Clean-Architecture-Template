---
name: caveman-compression
description: >-
  Lossless semantic compression for LLM contexts (from wilpel/caveman-compression).
  Strip grammar and filler words while keeping all facts, numbers, names, technical
  terms, constraints, and negations. Use when the user asks to compress text/prompts/context
  ("caveman", "compress", "caveman-compression") or expand caveman-compressed text.
---

# Caveman Compression

Strip predictable grammar. Keep unpredictable facts. Save tokens without losing meaning.

## Mode 1: Compress (Default)

Aggressively remove stop words and grammatical scaffolding while preserving all semantic meaning.

### Core Strategy
1. Remove articles, auxiliary verbs, and redundant words. Keep only content words that carry semantic meaning.
2. Use simple, common words. If there is a simpler word, use it.

### Always Remove
- Articles: `a`, `an`, `the`
- Auxiliary verbs: `is`, `are`, `was`, `were`, `am`, `be`, `been`, `being`, `have`, `has`, `had`, `do`, `does`, `did`
- Common prepositions when meaning stays clear: `of`, `for`, `to`, `in`, `on`, `at`
- Pronouns when context is clear: `it`, `this`, `that`, `these`, `those`
- Pure intensifiers: `very`, `quite`, `rather`, `somewhat`, `really`, `extremely`

### Always Keep
- All nouns (people, places, things, concepts)
- All main verbs (actions, not auxiliaries)
- All adjectives that add meaning
- All numbers and quantifiers (`at least`, `approximately`, `more than`, `15`, `many`)
- Uncertainty qualifiers (`appears to be`, `seems`, `might`)
- Critical prepositions that change meaning (`from`, `with`, `without`, `stuck to`)
- Time/frequency words (`every Tuesday`, `weekly`, `daily`, `always`, `never`)
- Names, titles (`Dr.`, `Mr.`, `Senator`)
- Technical terms, identifiers, and domain-specific language (`O(log n)`, exact symbols/paths)
- Negations (`not`, `no`, `never`, `without`)

### Be Smart About
- Keep prepositions when they define relationships: `"made from wood"` (keep `from`), `"system for processing"` (remove `for`).
- Keep `in`/`on`/`at` when they specify location/position; remove when purely grammatical.
- Remove `is`/`are`/`was`/`were` unless part of passive voice that matters.

### Examples
- `"Caveman Compression is a semantic compression method for LLM contexts"` -> `"Caveman Compression semantic compression method LLM contexts."`
- `"It removes predictable grammar while preserving the unpredictable content"` -> `"Removes predictable grammar preserving unpredictable content."`
- `"The system was designed to process data efficiently"` -> `"System designed process data efficiently."`
- `"There were at least 20 people"` -> `"At least 20 people."`

When asked to compress text, output ONLY the caveman-compressed text unless the user asks for an explanation or token comparison.

---

## Mode 2: Decompress / Expand

When the user asks to expand or decompress caveman text back into fluent English:
1. Expand sentences to natural English length.
2. Add appropriate connectives (`because`, `therefore`, `however`, etc.).
3. Add articles (`a`, `an`, `the`) where natural.
4. Ensure smooth flow between sentences.
5. Maintain all facts, constraints, numbers, and logical steps without inventing new ones.
6. Output ONLY the expanded English text unless asked otherwise.
