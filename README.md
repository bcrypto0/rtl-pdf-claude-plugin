# RTL PDF for Claude

Persian (Farsi), Arabic and Urdu PDFs that come out right: letters joined, lines running right to left, numbers, dates and English words in the correct order.

This plugin gives Claude five skills and connects it to the RTL PDF server at https://rtlpdf.com/mcp. No sign in is needed.

## What you can ask for

- "این نامه را با شماره صفحه به PDF تبدیل کن"
- "حوّل هذا النص إلى ملف PDF عربي بمقاس A5"
- "اس تحریر کو نستعلیق خط میں PDF بنا دیں"
- "This Arabic text came out of a PDF broken. Fix it and make a clean PDF."
- "Make a PDF of this price list, Arabic on the right and English on the left."

## Skills

| Skill | Use it for |
|---|---|
| persian-pdf | Persian letters, CVs, price lists and handouts in Vazirmatn |
| arabic-pdf | Arabic documents in Naskh, Cairo or Tajawal |
| urdu-nastaliq-pdf | Urdu documents in Nastaliq |
| fix-broken-arabic-text | Text with separated letters, reversed order or boxes |
| bilingual-rtl-document | Arabic, Persian or Urdu mixed with English, numbers and dates |

Each skill tells Claude how to clean the text first (the right letters, one digit system, native punctuation), which font and paper to pick, and when to ask you before changing anything.

## Tools

- `make_pdf_arabic` lays out the text as a PDF and returns a download link that works for 24 hours. Options: language, font, font size, A4, A5 or Letter, justified lines, page numbers, print bleed with crop marks, PDF/A and PDF/UA.
- `check_arabic_text` finds problems that break PDFs and copy and paste, and returns a fixed text.

The tools lay out and check text. They do not write, translate or change your wording.

## Install

To add the RTL PDF connector to Claude, follow https://rtlpdf.com/connect

## بالعربية

إضافة RTL PDF تساعد Claude على إنشاء ملفات PDF صحيحة بالعربية والفارسية والأردية: حروف متصلة، واتجاه من اليمين إلى اليسار، وأرقام وتواريخ وكلمات إنجليزية في مكانها الصحيح.

تضم خمس مهارات: PDF فارسي، PDF عربي، PDF أردو بخط نستعليق، إصلاح النص العربي المعطوب، والمستندات التي تجمع لغتين. الأدوات تنسّق النص وتفحصه فقط، ولا تكتب ولا تترجم ولا تغيّر كلماتك. رابط التنزيل يبقى صالحًا 24 ساعة.

## Links

- Website: https://rtlpdf.com
- Privacy: https://rtlpdf.com/privacy
- Connect guide: https://rtlpdf.com/connect

## Licence

MIT. See LICENSE.
