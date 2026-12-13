---
name: neat-cv-sync-to-english
description: Syncs cv/cv.typ (English CV) based on the current state of cv/lebenslauf.typ (German master version). Use when the English CV needs to be updated, translated, or aligned with the German CV.
---

# CV: Sync English from German master

Sync `cv/cv.typ` (English) with `cv/lebenslauf.typ` (German, master version).

## Procedure

1. Read `cv/lebenslauf.typ` and `cv/cv.typ` completely and compare section by section
   (Über mich/About me, Berufserfahrung/Professional Experience, Ausbildung/Education, etc.).
2. Transfer every content deviation that exists only in `lebenslauf.typ` as an
   **English translation** into `cv.typ`:
   - Faithful to the original and concise, recruiting style (bullets, strong verbs:
     Led, Contributed, Designed).
   - Do not invent new content; return ambiguities as questions instead of guessing.
3. Translation rules:
   - Technical terms stay English (also in the German version): Rust, Axum, Yocto,
     Threat Modelling, BDD & TDD, KRITIS, IEC 62443-4-2, CRA, k8s, FluxCD, DevOps,
     DataOps, Data Lake, Edge Gateway.
   - Keep names/products/URLs unchanged (meteocontrol, ABUS, bluelog-neo, TECTIQ, …).
   - Translate German month abbreviations: Jan.→Jan, Feb.→Feb, März→March,
     Okt.→Oct, Dez.→Dec, Sep.→Sep.
   - "Deutschland" → "Germany", "Heute" → "Today".
   - Typst: escape `#` as `\#` (e.g. `C\#`); translate quotes/„…" naturally,
     no literal word-for-word translations.
4. `#set text(lang: ...)` stays: `en` in `cv.typ`, `de` in `lebenslauf.typ`.
5. Verify by compiling: `typst compile cv/cv.typ /tmp/cv.pdf` (warnings about locally
   missing fonts can be ignored). Report changed sections compactly.
