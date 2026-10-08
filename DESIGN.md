# DESIGN.md: sandigautama.github.io

Direction picked by the owner on 2026-10-08: "Bold builder studio", a one-person
studio feel. Work content is shown as training, demo, and personal builds, not
client deliverables. The agent filled in the specific choices below from that
brief. Edit any line you disagree with.

Dial: ENERGY 3 / RHYTHM 3 / MOTION 1

Design Read: personal site for a freelance Odoo / ERP engineer, read by hiring
managers and small-business clients, in a bold workshop-studio language.

## Identity

- Who: Sandi Gautama, software engineer in Jakarta. Six years of electrical
  maintenance in a glass factory, then ten years in software and Odoo ERP.
- Voice: plain, first person, concrete. Say what was built and how. No hype.

## Palette (2 core + 1 accent, neutrals not counted)

| Token | Light | Dark | Reason |
|---|---|---|---|
| paper | #F3EFE6 | #141416 | Warm paper, so the site reads like a workbench notebook instead of a SaaS page |
| ink | #17171B | #ECE7DD | Body text, near black |
| ink-2 | #4A4740 | #A9A398 | Secondary text (8.07:1 / 7.34:1) |
| block | #1E3A34 | #1B302B | Deep green for the one bold feature block per page |
| accent | #B23A0B | #FF8A4C | Safety orange, a nod to the factory floor. Used on links, focus, and one marker per screen |

## Type

- Display: Bricolage Grotesque. Chunky, slightly irregular grotesque that feels hand-built, not corporate.
- Body: IBM Plex Sans. Designed for technical documentation, which is what most of this content is.
- Mono: IBM Plex Mono, only for real technical identifiers (module names, file paths). Never as decoration.

## Identity motif

Every piece of work carries its real technical identifier in mono with an orange
underline (`l10n_id_hr_payroll`, `.github/workflows/staging.yml`). It ties the
studio look back to actual code.

## Layout

- Left-aligned, asymmetric. Sections change composition: ledger rows for numbers,
  one full-width green block, a two-column split for smaller items, a timeline.
- Radii: 4px on cards and images, 999px only on the theme toggle.
- No shadows except the image frames on the Web Studio page (they are screenshots of pages).
- Light theme by default from the system setting, with a working toggle.
