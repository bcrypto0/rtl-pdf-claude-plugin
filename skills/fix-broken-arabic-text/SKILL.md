---
name: fix-broken-arabic-text
description: Diagnose and repair Arabic, Persian or Urdu text that came out broken with RTL PDF. Use when the user pastes text copied from a PDF and the letters are separated, the order is reversed, or boxes and question marks show, or when they ask why their Arabic, Persian or Urdu text does not search, copy or print correctly. Not for translating or rewriting.
---

# Fix broken Arabic, Persian or Urdu text

Use the `check_arabic_text` tool of RTL PDF. It works with fixed rules and reports what is wrong with the text. It does not rewrite the user's words.

## Steps

1. Send the text to `check_arabic_text` exactly as the user pasted it. Do not tidy it first, because the broken characters are the evidence. Set `language` to `fa`, `ar` or `ur` when you know it, otherwise leave `auto`.
2. Read the result and explain each finding to the user in plain words, in the user's language:
   - Presentation form characters: the letters were stored as fixed shapes, which is why search and copy fail.
   - Reversed order: the text was stored left to right.
   - Mixed letters: Persian or Urdu letters inside Arabic text, or the reverse (for example ی and ي, ک and ك).
   - Hidden direction marks.
   - Mixed digit systems.
   - Characters the fonts cannot print.
3. If the tool returns a fixed text, show it to the user in full so they can read it before using it. Say clearly which changes were made.
4. If the user wants a clean file, offer to lay out the fixed text as a new PDF with `make_pdf_arabic`, using the matching language and font (Vazirmatn for Persian, Nastaliq for Urdu, Naskh for Arabic).

## Do not

- Do not guess a repair the tool did not return. If the tool found a problem with no safe fix, say so and ask the user for the original text.
- Do not change wording, names or numbers.
- The tool reads text, not files. If the user has a scanned page or a picture, say that this needs text first.
