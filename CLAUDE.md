# Notes for Claude: updating Grade 5C

- Lessons are data in `content.json` → `subjects[].lessons[]`. Each lesson has `id`, `label`, `template` (`vocab` | `hamza` | `khabar`), a unique `storage_key_final` (`tuter-grade5-{subject}-{lesson}-final-v1`), and `activities` shaped like the existing lesson of the same template.
- Copy lesson text verbatim from what the parent sends. Never invent meanings, example sentences, reasons or explanations. If something is missing or unreadable, ask.
- Never rename existing storage keys (it would unlock or lose finished tests).
- A new subject: append `{ id, label, dir, lang, lessons }`. Subjects with no lessons are hidden.
- A new kind of lesson needs a new template in `index.html` (lesson view, practice, and a builder in `FINAL_BUILDERS`); reuse the shared final engine, result screen, send-to-Dad bar and parent reset.
- UI to the pupil: Arabic, feminine address, Eastern Arabic numerals. Results go to Dad via Messages (sms:), never WhatsApp. Times: Asia/Dubai, «توقيت الإمارات».
- Before pushing: validate JSON, serve locally and click through the new lesson (practice + final).
