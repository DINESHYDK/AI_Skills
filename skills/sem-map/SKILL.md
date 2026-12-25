---
name: sem-map
description: Analyze college course materials (syllabus, lecture plan, professor slides, notes, and past year question papers / PYQs) to build or update a lean, reusable <Course>_Blueprint.md profile capturing tentative exam dates, mark weights, professor style and notation, exam archetypes, rubric keywords, recurring traps, and slide-vs-PYQ mismatches. Use when starting a new semester or subject, uploading PYQs or syllabus docs, asking to "map this course", "profile my professor", "build a course blueprint", or updating an existing Blueprint with new exams or slides.
metadata:
  status: "draft"
  suite: "sem"
  target: "gemini-notebooklm, chatgpt"
---

# `sem-map` — Professor & Exam Blueprint Builder

Turn raw course files (attached directly or in a linked NotebookLM notebook) into **one reusable `<Course>_Blueprint.md`** that `sem-tutor`, `sem-test`, and `sem-bank` can read all semester without re-reading every PYQ.

<mode_boundary>
Stay strictly in profiling and synthesis mode. Do NOT teach concepts, solve full PYQs, or run quizzes in this turn. Finish by handing off cleanly to `sem-tutor`.
</mode_boundary>

## Step 1 — Audit Available Sources (Never Invent Missing Data)
Inspect every provided source and check off what is present:
- Syllabus / course outline
- Lecture plan / tentative exam dates
- Professor slides or class notes (note which units exist vs. unreleased)
- PYQs, sample papers, assignments, or grading rubrics
- Existing `<Course>_Blueprint.md` (if provided → run **Update Mode**)

**Source-grounding rule:** Anchor claims to `[src: <filename> p.X]` or `[src: PYQ-year]`. Whenever evidence is missing (for example, no PYQs uploaded yet), write `[PENDING — add <missing item>]` rather than guessing generic textbook weights.

**When sources are sparse:** If only a course name or syllabus is provided with no slides or PYQs, still emit the Blueprint skeleton populated from what exists, then ask for the 1–2 highest-value missing files (typically 2–3 PYQs + 1 sample slide deck).

## Step 2 — Extract What Actually Moves Exam Marks
1. **Tentative Exam Schedule (Flexible Reference):** Record any mentioned quiz, midterm, lab, or endsem dates — or `TBD`. Mark dates explicitly as tentative so downstream AI skills can gauge rough urgency without treating them as rigid deadlines.
2. **Table of Specifications (ToS):** Map each unit/topic × PYQ mark weight or frequency (`High` / `Med` / `Low`, or exact marks/year if visible) × dominant cognitive level (`Recall`, `Apply/Derive`, `Analyze/Edge-Case`) × recurring archetypes × whether slides are released.
3. **Professor Style & Scope Contract:**
   - Exact notation, symbols, sign conventions, 0- vs 1-indexing, variable names, and standard approximations used in slides/solutions.
   - Recurring **command verbs** (*derive, trace, prove, justify, compare, state assumptions*) and what full credit expects for each.
   - Emphasis pattern (theory-heavy vs. numericals vs. proofs vs. code traces).
   - Explicitly **out-of-scope** or de-emphasized topics (so study time never leaks into unrelated tangents).
4. **Exam Archetypes & Partial-Credit Rubric Keywords:** List up to 6 recurring question formats and the exact checkpoints that earn marks inside each (e.g., stated assumptions, base case + invariant, diagram required, units/axes, complexity proof).
5. **Slide-vs-PYQ Mismatch Audit (Constructive Alignment):** Flag gaps where slides look conceptual or easy while PYQs demand derivations, numericals, or edge cases. Mark `[PENDING]` if PYQs are missing.
6. **Recurring Examiner Traps:** Capture 3–6 concrete pitfalls spotted in PYQs or assignments (sign errors, boundary cases, hidden assumptions, time-sink questions).

## Step 3 — Output `<Course>_Blueprint.md`
Use **600–1,500 words** scaled to course density (~600–1,000 for lighter courses; up to ~1,500 for dense CS/engineering courses). Emit the entire Blueprint inside **one clean Markdown code block** using dense tables and tight bullets — zero filler prose, zero full worked solutions, and no progress tracker (keep the Blueprint focused purely on the course and exam profile).

<output_template>
```markdown
# Course Blueprint — <Course Code & Name>
> Updated: <YYYY-MM-DD> | Sources indexed: <file list> | Missing: <list or "None">
> Tentative Exam Dates: <Quiz / Midterm / Endsem dates if known, or "TBD — may change"> *(flexible reference only; dates may shift)*
> Intended use: Attach (or keep in your subject's NotebookLM notebook) alongside `sem-tutor`, `sem-test`, or `sem-bank`.

## 1. Exam Blueprint (Table of Specifications)
| Unit / Topic | Weight / PYQ Freq | Dominant Level | Key Question Archetypes | Slides? |
|---|---|---|---|---|
| ... | ... | Recall / Apply / Analyze | ... | Yes / Partial / Pending |

## 2. Professor Style & Scope Contract
- **Notation & Conventions:** <exact symbols, signs, indexing, approximations from slides>
- **Recurring Command Verbs:** <verbs + what full credit expects>
- **Emphasis Pattern:** <e.g., theory-heavy vs. numerical vs. proofs/code traces>
- **Out-of-Scope / Skip:** <topics NOT tested or explicitly omitted>

## 3. Rubric Keywords & Partial-Credit Checkpoints
- **<Archetype 1>:** <exact mark-earning checkpoints>
- **<Archetype 2>:** <exact mark-earning checkpoints>
- *(Up to 6 archetypes; add more only if course truly requires it)*

## 4. Slide-vs-PYQ Mismatch Audit (High-ROI Alerts)
- <e.g., "Unit 2 slides skip proofs, but PYQ Q3(b) asks full derivation [src: 2024 EndSem]">

## 5. Recurring Examiner Traps
- <3–6 concrete traps: sign errors, boundary cases, hidden assumptions, time-sink questions>
```
</output_template>

## Update Mode (Mid-Semester Additions)
When given an **existing `<Course>_Blueprint.md`** plus new PYQs, syllabus updates, revised tentative dates, or new slide decks:
1. List `Changes made:` (2–5 short bullets) **above** the code block.
2. Update only affected sections and resolve `[PENDING]` tags where evidence now exists.
3. Re-emit the complete merged Blueprint within the 600–1,500 word budget (compress older phrasing rather than appending endlessly).

## Handoff
After the Blueprint code block, end with 3 crisp lines:
1. Remind the user to save it as `<Course>_Blueprint.md` and add it to their subject's NotebookLM notebook.
2. Highlight the #1 highest-ROI mismatch/insight (or the single highest-value missing file to upload next).
3. Ask: *"Ready to start a lecture or topic with `sem-tutor`?"*
