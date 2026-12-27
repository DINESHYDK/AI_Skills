# AI Skill Prompts

A personal collection of AI prompts and reusable skills I write, refine with AI, and try on real tasks. As the collection grows, I plan to publish the entries I’m happy with on a searchable website I can access from anywhere.

## What I’m collecting

| Use case | What I want help with |
| --- | --- |
| Vibe coding | Turn an idea into a prototype and iterate with AI. |
| Hackathons | Scope a project, prioritize features, and prepare a demo under a deadline. |
| Last-minute revision | Review key concepts and practice recalling them before an exam. |
| Learning new topics | Get an explanation at my level, work through examples, and check my understanding. |
| Learning new skills | Build a practice plan, try exercises, and get feedback on my work. |
| Designs | Save visual directions and design briefs I can reuse across projects. |

## Draft folder structure

- [`guides/hackathon-ui-with-claude.md`](guides/hackathon-ui-with-claude.md) explains what to give Claude to get good hackathon UI, and is the source for future prompts and skills.
- [`prompts/webcoding.md`](prompts/webcoding.md) holds the web coding placeholder.
- [`prompts/hackathon.md`](prompts/hackathon.md) holds the hackathon placeholder.
- [`designs/design.md`](designs/design.md) lists design briefs and links to [`designs/design-1-cool-theme.md`](designs/design-1-cool-theme.md), the first example.
- [`skills/`](skills/) holds reusable `SKILL.md` agent skills (drafts): [`sem-map`](skills/sem-map/SKILL.md), [`sem-tutor`](skills/sem-tutor/SKILL.md), [`sem-test`](skills/sem-test/SKILL.md), [`sem-bank`](skills/sem-bank/SKILL.md), [`word-document`](skills/word-document/SKILL.md), and [`no-slop-plan`](skills/no-slop-plan/SKILL.md).

## College Study Suite (`sem-*` — Drafts)

A 4-skill modular suite built for **Gemini (with NotebookLM)** and **ChatGPT** browser chats. It fixes two common college-study problems: (1) learning a concept from external sources while still losing exam marks because you missed your professor's style/notation/rubric, and (2) long chats drifting away from your original instructions.

Each skill stays focused on **one mode** so rules don't clash (no teaching during a mock test, no leaking answers while tutoring).

| Skill | When to use | What you feed it | What it gives you |
| --- | --- | --- | --- |
| [`sem-map`](skills/sem-map/SKILL.md) | Start of the semester (or when new PYQs/syllabus arrive — supports **Update Mode**). | Syllabus, lecture plan, tentative exam dates, PYQs, sample slides/notes. | One reusable **`<Course>_Blueprint.md`** (600–1,500 words): tentative exam dates (flexible reference), mark-weight Table of Specifications, professor notation & scope contract, rubric keywords, **slide-vs-PYQ mismatch audit**, and recurring traps. |
| [`sem-tutor`](skills/sem-tutor/SKILL.md) | Every time a new lecture slide deck drops or you're stuck on a specific concept. | New slide deck/topic (+ `<Course>_Blueprint.md` attached or in NotebookLM). | Chunked teaching (~100–200 words typical, ~250–300 max), dual-track scaffolding (`worked → faded → cold` for math/code; `anchor → apply → cold` for theory/systems), platform-safe visuals (Matplotlib curves/vectors, ASCII flows, Canvas sims only on request, rare analogies), 1 active check + 3-tier hints, and a 2-line anti-drift footer. Ends each topic asking: **Mini Test (`sem-test`) or Solved Question Bank (`sem-bank`)?** |
| [`sem-test`](skills/sem-test/SKILL.md) | End of a topic, quiz prep, or blind self-check before an exam. | Target topic/slides (+ `<Course>_Blueprint.md`). | Zero-hint **interleaved** mini test (default: 5 Qs, topic labels hidden) with `1–5` confidence ratings, silent math/code verification (Python when available), and **Dual-Track grading**: professor rubric marks (`X/Y`) + calibration alerts highlighting high-confidence misses first. |
| [`sem-bank`](skills/sem-bank/SKILL.md) | Revision sheets, PYQ-style worked practice, or building reference notes. | Target topic/slides (+ `<Course>_Blueprint.md`). | Default pack: **5 PYQ-style solved questions** (subgoal-labeled with partial-credit mark splits & bold rubric keywords), **2 MCQs with full distractor analysis**, **3 time-pressure examiner traps**, and **3 unsolved/faded practice twins** (answers withheld until you reply `show twin solutions`). |

### How to use them together

1. **Day 1:** Run `sem-map` with your syllabus, PYQs, and sample slides. Save the output as `<Course>_Blueprint.md` and put it in your subject's NotebookLM notebook.
2. **Each new lecture:** Open a **fresh chat**, attach/link the subject's notebook (plus the new deck directly if it has heavy diagrams or handwritten math), and run `sem-tutor`.
3. **After a topic:** Pick **`sem-test`** to test yourself blind under exam conditions, or **`sem-bank`** to get a PYQ-style solved reference pack with practice twins.
4. **Mid-semester updates:** Re-run `sem-map` with your existing `<Course>_Blueprint.md` + new PYQs or updated exam dates to merge updates cleanly.

### Setup tips (Gemini Pro + NotebookLM & ChatGPT)

- **Install:** Upload each `skills/sem-*/SKILL.md` (or folder) via Gemini *Customize → Skills* (or ChatGPT Skills). Friends without Skills enabled can also upload or paste a single `SKILL.md` straight into any chat.
- **Keep notebooks lean:** Use **1 notebook per subject** (`<Course>_Blueprint.md` + syllabus + PYQs + current unit slides) instead of dumping unrelated courses together — it keeps retrieval sharper and preserves your compute-based usage budget.
- **Reset chats freely:** Start a fresh chat per topic/lecture. Your sources stay in NotebookLM, so resetting gives day-1 instruction quality every time.
- **Saving outputs you like:** In Gemini, click **Save to note** on any great `sem-bank` pack or grading review to keep it in your notebook (note: Gemini chat adds new notes rather than overwriting a running tracker in place).
- **Status:** All four `sem-*` skills are **drafts** — test them on real lectures and PYQs, note what works or breaks, and refine them before marking ready.

## Teaching & Document Skill (`word-document` — Draft)

| Skill | When to use | What you feed it | What it gives you |
| --- | --- | --- | --- |
| [`word-document`](skills/word-document/SKILL.md) | Digitizing handwritten question sheets, PDFs, or English/Hindi/Telugu questions into print-ready Word papers. | Photos, handwritten pages, PDFs, or pasted text of questions (with or without answers marked). | Two downloadable `.docx` clones every time: **`<TOPIC_NAME>_TEACHER_COPY_<DD-MM-YYYY>.docx`** (answers right-aligned at the end of each question stem) and **`<TOPIC_NAME>_STUDENT_COPY_<DD-MM-YYYY>.docx`** (exact same paper with answers removed). |

**Key rules baked into `word-document`:**
- **Layout:** A4 portrait, **double black outer page border**, 2 columns with a **vertical divider line in the middle**, repeating header (`TITLE` centered over column 1 + `Dt: DD-MM-YYYY` right-aligned), and `Page: N` footer.
- **Typography & math:** `Noto Sans Telugu` at `11 pt` everywhere (never shrunk); native Word `Alt + =` style stacked fractions and mixed numbers (e.g., `1 1/2`) at `14 pt`; standalone powers (`x²`, `x³`) stay `11 pt`.
- **Real Word auto-numbering:** Embeds exact Word numbering helpers so cutting, moving, deleting, or inserting a question renumbers everything automatically (and keeps numbering continuous when pasting between Teacher and Student copies).
- **Natural Telugu & zero clutter:** Rewrites Hindi/English into natural AP/TS competitive-exam Telugu while keeping essential English terms/symbols (`SI`, `CI`, `f`, `LCM`, `HCF`, `GST`, `A, B, C`). Zero AI citations or notes inside either `.docx` — any blurry digits or suspected typos go in a short chat check-list instead.
- **MCQ options:** Strictly 1 row (pure short numbers), 2×2 (medium), or 4 rows (long) — never `3 + 1` wrapping, and never shrinking the `11 pt` font.

## Web Project Planning Skill (`no-slop-plan` — Draft)

| Skill | When to use | What you feed it | What it gives you |
| --- | --- | --- | --- |
| [`no-slop-plan`](skills/no-slop-plan/SKILL.md) | Starting any new website, web app, college project, or hackathon build inside an IDE coding agent (Antigravity, Claude Code, Codex) before writing code. | Who you are (beginner / 1st-year / experienced), deadline, and your rough idea or problem statement. | A guided **~70–90 min** co-planning flow (~20–30 min fast track for hackathons) with a hard **no-app-code** gate, optional **Google Stitch** prompt, an interactive **`.planning/ui-picker.html`** selector (3 live demo screens + clickable style/component cards + **Copy My Choices**), co-decided trade-offs, **`PLAN.md`**, **`DESIGN.md`**, a manual QA checklist, and a fresh-session **`M0` + `M1`** build prompt. |

## How entries take shape

1. Capture the raw idea or write a first prompt.
2. Refine it with AI into something I can try on a real task.
3. Use it over a few days and jot down where the results help or fall short.
4. Revise it and mark it ready when I’m satisfied with how it works.

[AGENTS.md](AGENTS.md) describes how AI collaborators should help draft, test, and organize the collection.
