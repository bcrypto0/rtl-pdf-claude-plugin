---
name: bilingual-rtl-document
description: Lay out a document that mixes Arabic, Persian or Urdu with English, numbers or tables as a PDF with RTL PDF. Use when the user wants an invoice, a price list, a quotation, a CV, a form, a certificate or a letter where right to left text sits next to Latin words, dates, phone numbers, amounts or a table. Not for English only documents and not for translating.
---

# Mixed language and table documents, right to left

Mixed lines are where right to left PDFs usually go wrong: a phone number flips, a date reorders, a table runs the wrong way. The `make_pdf_arabic` tool of RTL PDF keeps numbers, dates, phone numbers and Latin words in order inside right to left lines, and builds tables from right to left.

## Steps

1. Collect the content from the user. If the user asked you to write the document, write it in the chat first and let the user confirm names, amounts and dates. The tool does not write or translate.
2. Decide the main language of the document (the language of the headings and most lines) and set `language` to `fa`, `ar` or `ur`. Pick the font by the same rule: Vazirmatn for Persian, Nastaliq for Urdu, Naskh for formal Arabic, Cairo or Tajawal for a modern Arabic look.
3. Write the text for the tool:
   - Keep each number, date, phone number, email, link and Latin name exactly as the user gave it, in one piece. Do not add direction marks.
   - Put a label and its value on the same line, for example a label, a colon and the value.
   - Tables: write them as Markdown, first column first. The tool places the first column on the right. Add a `|---|` row under the header row so the header prints bold. Keep one fact per cell.
   - Totals: put the total in its own row at the end of the table, or in a bold line under it.
   - Use one digit system in the whole document unless the user mixes them on purpose.
4. Call `make_pdf_arabic` with `paper` (A4 by default), a short `title`, and `page_numbers` left on for documents longer than one page. Use `archival: true` when the user needs PDF/A or an accessible file for records.
5. Give the user the download link and say it works for 24 hours. Remind the user to check names, amounts and dates in the PDF before sending it to someone.

## Do not

- Do not calculate or change amounts unless the user asks. If you do add up a total, show the sum in the chat as well.
- Do not send a document that has no Arabic, Persian or Urdu in it.
- The tool lays out text only: no logo, stamp, photo or signature image.
