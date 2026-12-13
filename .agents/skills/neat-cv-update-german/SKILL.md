---
name: neat-cv-update-german
description: Proposes changes to the German CV cv/lebenslauf.typ using the blog posts in content/de/posts/ as input. Use when the CV should be updated with new posts, projects, or achievements. Proposals only — no direct changes without user confirmation.
---

# CV: Propose German CV updates from blog posts

Propose changes to `cv/lebenslauf.typ`, using `content/de/posts/` as input.

## Procedure

1. Determine the current state: read `cv/lebenslauf.typ` (structure: Berufserfahrung,
   Forschungsbeitrag, Akademische Erfahrung, Ausbildung).
2. Review `content/de/posts/` — especially posts **newer than the most recent CV
   position** (currently: posts from 2025 onwards, e.g. `2025-2026-pytm.md`,
   `2025-2027.md`) and posts about projects that are missing or weakly represented
   in the CV.
3. For each relevant post extract: time period, role/context, technologies,
   measurable results/contributions (KRITIS, IEC 62443-4-2, CRA, Rust, Yocto, k8s, …).
4. Turn these into concrete proposals in the style of the existing CV:
   - New or updated `entry(...)` blocks / bullets (German, concise, result-oriented,
     technical terms in English).
   - Assignment to the matching position (meteocontrol, ABUS, Factfield, …) or to
     "Forschungsbeitrag"/Interessen/Skills.
5. **Present the proposals as a list (post → proposed CV change)** and wait for
   confirmation. Only after approval apply the changes to `cv/lebenslauf.typ`
   (escape `#` as `\#` in Typst), then point to the English CV
   (`/skill:neat-cv-sync-to-english`).
6. After changes compile: `typst compile cv/lebenslauf.typ /tmp/lebenslauf.pdf`.
