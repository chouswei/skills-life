---
name: cv-role-tailor
description: >-
  Use this when turning canonical CV content sources into a role-specific draft
  (e.g. systems engineer) or tightening a role CV against a target job without
  inventing experience.
metadata:
  pattern: pipeline
  version: "1.0"
---
# CV role tailor

## When
Building or revising a role-tailored CV from canonical `content`-style sources (profile, experience, education, skills, publications, patents) toward a named role or job description.

## Rules
- Facts only from sources the user provided or linked; no invented employers, titles, dates, metrics, or publications.
- Prefer expanding thin recent roles with concrete, publishable mechanisms over padding old roles.
- Respect NDA / `publish=false` markers -- never surface hidden client or product identity.
- Formal, precise bullets; lead with outcome then mechanism.

## Pipeline
1. **Inputs** -- canonical content files + optional target job text + existing role draft.
2. **Gap map** -- which requirements the sources support; list unsupported asks as gaps (do not fabricate).
3. **Summary** -- 3--5 line professional summary aimed at the role; stack and years only if sourced.
4. **Experience** -- reorder or weight bullets toward the role; keep chronology honest.
5. **Skills** -- group by systems / embedded / protocols / languages / hardware / domains as fits the role.
6. **Proof** -- patents and selected publications that support the claim; keep titles/numbers accurate.
7. **Emit** -- role Markdown (and HTML/PDF if a template exists) plus a short "gaps vs job" note.

## Done when
The draft is usable for applications in that role, every claim traces to a source, and gaps are explicit.
