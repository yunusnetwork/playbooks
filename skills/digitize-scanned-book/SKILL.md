---
name: digitize-scanned-book
description: Turn a scanned book (printed or handwritten) into structured, searchable data with a vision LLM, cheaply and with automatic checks. Use when asked to OCR, transcribe, parse or digitise a PDF, page images or an Internet Archive item, especially dictionaries, tables or text with diacritics.
---

# Digitise a scanned book

Work in this order. Each step decides the next; do not skip to "send every page to a model".

## 1. Triage what already exists (free)

- **Text layer?** Open the PDF with PyMuPDF and dump page 10 and page 200. If the text is clean, parse it directly; a model
  is only needed for what the text layer gets wrong (often: special letters, dots below, accents, Ɛ/ə, ɣ/y).
- **Internet Archive item?** It ships `*_hocr.html` (Tesseract with per-word confidence), `*_djvu.txt`, page images (JP2)
  and `page_numbers.json`. Download those, not the PDF.
- **Measure the OCR.** Mean word confidence and the share of words ≥ 80. Above ~75% good words: repair only the doubtful lines.
  Below ~40% (handwriting, unusual scripts): read whole pages.
- **Find a reference for checking.** Even a noisy text layer can measure completeness (share of its words found in your
  transcription). Keep it; step 6 needs it.

## 2. Pick the technique by what fails

| Situation | Technique | Why |
|---|---|---|
| Good OCR, a few bad lines | Crop doubtful lines, stack ~30 numbered crops per image, re-read | 1 request per 30 lines |
| Small print, diacritics | Two overlapping halves, enlarged 1.6 to 2.6x, joined by overlap | the model resolves dots below letters |
| Handwriting / no usable OCR | Whole page, strongest model, structured JSON out | cheaper models invent text |
| Tables / paradigms | Ask for rows/cells as JSON; verify by rebuilding known cells | layouts collapse in plain text |

Always give the model the OCR line text numbered "for orientation only (the image decides)" and ask for every number back.
Unchanged lines must be copied: then a missing number means the model skipped it, not "no change".

## 3. Write the guide prompt from the book itself

List the author's alphabet, symbols and conventions (read the front matter). Say explicitly: transcribe exactly, no
translation, no normalising, no merging or splitting lines. Ask for NFC Unicode.

## 4. Pilot (see the pilot-then-batch skill)

3 to 20 pages spread over the whole book, live. Build a local review page (crop | old text | new text) and look at it.
Compare two techniques on the same pages if unsure. Forecast the full cost from the pilot's token counts.

## 5. Run the bulk by batch API

Half price. Record every job in a state file before starting the next. Collect is idempotent.

## 6. Gate, then parse

- Replace an old reading only if a check says the new one is better (coverage against the reference rises and clears a
  floor, e.g. 0.85). Log accepted/rejected counts.
- Parse structure (entries, senses, examples) as a separate, re-runnable step from the raw readings. Never parse inside
  the model call: you will want to change the parser ten times and the readings zero times.
- Keep the raw readings forever (they are the expensive part).

## Pitfalls seen in practice

- Two cheap readings agreeing proves little: both miss the same dots.
- Running heads, footnotes and page numbers get glued to entries: drop them by position, not by text.
- Right-to-left scripts and sideways pages: rotate before sending; tell the model the direction.
- `\b` inside a heredoc-written Python string becomes a backspace. Write patch scripts with a file tool or raw strings.

Library with all of the above: https://github.com/yunusnetwork/pagewise
