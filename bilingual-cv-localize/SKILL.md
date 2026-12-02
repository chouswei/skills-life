---
name: bilingual-cv-localize
description: >-
  Use this when producing or revising a Traditional Chinese (zh-TW) or English
  professional CV from a paired source while keeping layout parity -- patents and
  foreign degree lines stay in original language unless the user overrides.
metadata:
  pattern: pipeline
  version: "1.0"
---
# Bilingual CV localize

## When
Localizing a role-tailored CV between English and Traditional Chinese (`zh-TW`), or reviewing a bilingual CV pair for consistency.

## Defaults (override only if the user says so)
- **Patents** -- keep grant text / titles in the original language (usually English USPTO wording).
- **UK / non-local degrees** -- keep official English degree line; local (e.g. Taiwan) degrees may use Chinese.
- **Paper titles** -- keep published English titles; journals stay as published.
- **Company legal names** -- keep as on the source CV unless a standard local form is confirmed.
- **Tone** -- formal and precise; technical acronyms (SysML, FPGA, MQTT) may stay Latin-script with Chinese gloss on first heavy use in a section.

## Pipeline
1. **Lock source** -- identify canonical Markdown/HTML and the target language.
2. **Inventory** -- sections: summary, skills, experience, projects, education, patents, publications, languages.
3. **Translate / adapt** -- human formal prose; do not invent roles or metrics.
4. **Preserve blocks** -- patents, foreign degrees, DOIs, URLs, emails, phones unchanged in substance.
5. **Layout** -- match A4 margins, section order, and date placement of the source template.
6. **Render** -- HTML -> PDF with a CJK-capable font for zh-TW (e.g. Noto Sans CJK TC); Latin-capable stack for English.
7. **Diff check** -- every bullet on the source has a counterpart; no NDA-hidden lines leaked.

## Emit
- Localized HTML and/or PDF
- Short note: what stayed untranslated and why
