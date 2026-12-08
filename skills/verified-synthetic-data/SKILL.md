---
name: verified-synthetic-data
description: Create extra training or teaching data for a low-resource language (or any domain with few examples) without letting a model invent it. Use when data is scarce and someone suggests "just have the LLM generate more".
---

# Synthetic data that can be checked

A model writing text in a language it barely knows produces fluent errors. Measured: a frontier model writing Tuareg from
English scored 17 chrF++ plain and 34 with examples and vocabulary, below a small fine-tuned model; training on its output
would have made the student worse. Generate instead from things that are already verified.

## Sources of verified pieces

- **Tables**: conjugation and declension tables, read from grammar books and self-tested (the template must reproduce the
  book's own printed paradigm before it is used for other words).
- **Rules with page references**: affixes, sound changes, word order, each written down with the book page it comes from.
- **Dictionary entries**: headword, plural, gender, meanings.
- **Real sentences**: printed examples and transcripts, with their human translations.

## Ways to combine them

1. **Cell swaps**: in a real sentence whose verb is a known table cell, swap the person/aspect for another cell of the
   same table; rewrite only the English subject. Everything inserted is a table cell.
2. **Rule-built short phrases**: verb + object pronoun, noun + possessive, built by rules whose output you can check
   against printed examples first.
3. **Splits**: cut long parallel pairs only where both sides break at the same punctuation and every piece's anchor words
   are found in its own translation.
4. **Dictionary hints** in the input (`word [meaning]`) for rare words the analyser resolves to one meaning only.

## Measure

Hold out a test set from human sources only. Compare with/without each kind of synthetic data. Keep kinds that help,
weight them down if they swamp real sentences (they usually outnumber them 10:1), drop kinds that hurt.
