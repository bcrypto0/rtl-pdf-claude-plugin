---
name: persian-pdf
description: Make a correctly shaped Persian (Farsi) PDF with RTL PDF. Use when the user asks for a PDF, a printable file, a letter, a CV, a price list, an invoice or a handout and the text is in Persian. Not for translating, not for English only documents, not for images or scanned pages.
---

# Persian (Farsi) PDF

Use the `make_pdf_arabic` tool of RTL PDF to lay out Persian text as a PDF. The tool prints the text exactly as given, so the quality of the PDF depends on the text you send.

## Steps

1. Take the Persian text from the user. If the user asked you to write or improve the text, do that first in the chat and let the user see it. The tool itself does not write or translate.
2. Clean the text before sending it:
   - Use Persian letters, not Arabic look alikes: ی (not ي or ى) and ک (not ك).
   - Keep the half space (zero width non joiner) in words such as می‌شود, خانه‌ها and کتاب‌ها. Do not replace it with a full space and do not delete it.
   - Use one digit system in the whole document. Persian digits (۰ to ۹) are the usual choice; keep Latin digits if the user wrote them that way on purpose, for example in a phone number or an order number.
   - Use Persian punctuation: ، ؛ ؟ and « » for quotes.
3. If the text was copied out of another PDF or looks broken (letters separated, order reversed, boxes), call `check_arabic_text` with `language: "fa"` first and use its fixed text.
4. Structure with light Markdown: `# ` for headings, a blank line between paragraphs, `- ` bullets, `1. ` numbered lists, `| a | b |` tables with a `|---|` row under the header, and `**bold**`.
5. Call `make_pdf_arabic` with:
   - `language: "fa"`
   - `font: "vazirmatn"` (the usual face for Persian documents) unless the user names another font
   - `paper`: A4 unless the user asks for A5 or Letter
   - `title`: a short Persian title for the file
   - `justify: true` for long letters and reports
   - `archival: true` when the user needs PDF/A or an accessible file
   - `bleed: true` only when the file goes to a print shop
6. Give the user the download link and say it works for 24 hours.

## Do not

- Do not change the user's wording, names or numbers while cleaning. If a fix would change meaning, ask first.
- Do not send text that has no Persian, Arabic or Urdu in it.
- Do not promise a look you cannot check. If the user needs a logo, a photo or a signature image, say that the tool lays out text only.
