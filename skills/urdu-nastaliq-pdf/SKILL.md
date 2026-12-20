---
name: urdu-nastaliq-pdf
description: Make an Urdu PDF set in Nastaliq with RTL PDF. Use when the user asks for a PDF, a printable file, an application, a letter, a notice, a poem or a handout and the text is in Urdu. Not for translating, not for English only documents, not for images or scanned pages.
---

# Urdu PDF in Nastaliq

Use the `make_pdf_arabic` tool of RTL PDF to lay out Urdu text as a PDF. Urdu readers expect Nastaliq, and Nastaliq needs correct letter joins and taller lines, which the tool handles. The tool prints the text exactly as given.

## Steps

1. Take the Urdu text from the user. If the user asked you to write or improve the text, do that first in the chat and let the user see it. The tool itself does not write or translate.
2. Clean the text before sending it:
   - Use Urdu letters, not Arabic look alikes: ی and ے (not ي or ى), ک (not ك), ہ and ھ in their Urdu forms, and ں where the word needs it.
   - Use the Urdu full stop ۔ and the comma ، and question mark ؟
   - Use one digit system in the whole document, following what the user wrote. Keep phone numbers, dates and roll numbers as the user gave them.
3. If the text was copied out of another PDF or looks broken (letters separated, order reversed, boxes), call `check_arabic_text` with `language: "ur"` first and use its fixed text.
4. Structure with light Markdown: `# ` for headings, a blank line between paragraphs, `- ` bullets, `1. ` numbered lists, `| a | b |` tables with a `|---|` row under the header, and `**bold**`. For poetry, put each line of a verse on its own line with a blank line between verses.
5. Call `make_pdf_arabic` with:
   - `language: "ur"`
   - `font: "nastaliq"` unless the user asks for a Naskh style
   - `paper`: A4 unless the user asks for A5 or Letter
   - `title`: a short Urdu title for the file
   - `archival: true` when the user needs PDF/A or an accessible file
   - `bleed: true` only when the file goes to a print shop
6. Give the user the download link and say it works for 24 hours.

## Do not

- Do not change the user's wording, names or numbers while cleaning. If a fix would change meaning, ask first.
- Do not send text that has no Urdu, Arabic or Persian in it.
- If the user needs a logo, a photo or a signature image, say that the tool lays out text only.
