---
name: arabic-pdf
description: Make a correctly shaped Arabic PDF with RTL PDF. Use when the user asks for a PDF, a printable file, a letter, a notice, an invitation, a certificate, a menu or a handout and the text is in Arabic. Not for translating, not for English only documents, not for images or scanned pages.
---

# Arabic PDF

Use the `make_pdf_arabic` tool of RTL PDF to lay out Arabic text as a PDF. The tool prints the text exactly as given.

## Steps

1. Take the Arabic text from the user. If the user asked you to write or improve the text, do that first in the chat and let the user see it. The tool itself does not write or translate.
2. Clean the text before sending it:
   - Use Arabic letters, not Persian or Urdu look alikes: ي and ك (not ی or ک), and ة and ى where the word needs them.
   - Keep the user's diacritics (tashkeel) exactly as written. Do not add or remove them.
   - Use one digit system in the whole document: either ٠ to ٩ or 0 to 9, following what the user wrote. Keep phone numbers, dates and reference numbers as the user gave them.
   - Use Arabic punctuation: ، ؛ ؟
3. If the text was copied out of another PDF or looks broken (letters separated, order reversed, boxes), call `check_arabic_text` with `language: "ar"` first and use its fixed text.
4. Structure with light Markdown: `# ` for headings, a blank line between paragraphs, `- ` bullets, `1. ` numbered lists, `| a | b |` tables with a `|---|` row under the header, and `**bold**`.
5. Call `make_pdf_arabic` with:
   - `language: "ar"`
   - `font`: `naskh` for letters, contracts, reports and anything formal; `cairo` or `tajawal` for a modern look such as a menu, a flyer or a notice; use the font the user names if they name one
   - `paper`: A4 unless the user asks for A5 or Letter
   - `title`: a short Arabic title for the file
   - `justify: true` for long letters and reports
   - `archival: true` when the user needs PDF/A or an accessible file
   - `bleed: true` only when the file goes to a print shop
6. Give the user the download link and say it works for 24 hours.

## Do not

- Do not change the user's wording, names or numbers while cleaning. If a fix would change meaning, ask first.
- Do not send text that has no Arabic, Persian or Urdu in it.
- If the user needs a logo, a photo or a signature image, say that the tool lays out text only.
