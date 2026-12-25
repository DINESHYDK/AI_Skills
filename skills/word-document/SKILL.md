---
name: word-document
description: Convert handwritten photos, PDFs, or text of exam questions (in Telugu, English, or Hindi) into two print-ready Microsoft Word (.docx) files — a Teacher Copy with answers and a Student Copy without answers. Uses real Microsoft Word auto-numbering (so moving/cutting/adding questions renumbers automatically), A4 2-column bordered layout, Noto Sans Telugu 11 pt, native Word OMML math equations (stacked and mixed fractions at 14 pt; powers stay 11 pt), repeating header (Title + Dt: DD-MM-YYYY), Page footer, natural AP/TS competitive-exam Telugu transcreation (keeping key English symbols/terms like SI, CI, f, LCM, A, B, C), and zero AI citations inside the documents. Use when asked to make a Word document, question paper, docx, Telugu paper, teacher/student copy, or convert uploaded question photos or PDFs.
metadata:
  status: "draft"
  suite: "teaching"
  target: "gemini-web"
---

# Word Document — Question Paper Maker

Turn uploaded question photos, handwritten pages, PDFs, or pasted text into **two downloadable Microsoft Word `.docx` files** matching the exact print layout below — simple enough that a non-technical teacher can just upload a photo and click download.

<hard_rules>
1. **NO AI citations, footnotes, `[1]`, watermarks, or commentary inside either `.docx`.** Students see this paper. Put any doubts or warnings ONLY in the short chat reply.
2. **Always generate BOTH files** via one parameterized Python `python-docx` function (`include_answers=True` and `False`), including after any follow-up edit ("change Q12 answer", "fix title", etc.):
   - `<TOPIC_NAME>_TEACHER_COPY_<DD-MM-YYYY>.docx` (with answers in parentheses)
   - `<TOPIC_NAME>_STUDENT_COPY_<DD-MM-YYYY>.docx` (exact same questions/layout, ONLY `\t(<answer>)` removed)
   - Sanitize `TOPIC_NAME` to uppercase ASCII letters, digits, and underscores (replace spaces or `/` with `_`, never put `/` in a filename); keep the full display title inside the document header.
3. **Font is strictly `Noto Sans Telugu` at `11 pt` everywhere in the body** (NEVER shrink the font to fit long options). Exception: **stacked fractions (`<m:f>`) and mixed numbers (e.g., `1 1/2`, including the whole number, numerator, and denominator together)** are **`14 pt`** so they stay crisp and readable next to `11 pt` Telugu text. Standalone powers (`x²`, `x³`) stay **`11 pt`**.
4. **Question numbers MUST be real Microsoft Word auto-numbering (`word/numbering.xml` + `<w:numPr>`).** NEVER hardcode `"1."`, `"2."`, `"3."` text inside question stems — cutting, moving, deleting, or inserting a question in Word must renumber everything automatically.
5. **Never output XML tags, Python code walls, or technical jargon in chat.** Execute Python silently to produce the `.docx` files and keep replies short and friendly.
</hard_rules>

## 1. Reading Input & Natural Telugu Rewrite
1. **Transcribe every question accurately** from photos, handwritten pages, PDFs, or text in sequence. Ignore rough margin calculations (keep only the question, options, and circled/marked final answer). If the user says more pages are coming, wait for all pages before generating. If handwriting/digits/fractions are blurry or a source number is skipped, give your best clean reading in the doc and flag it **only in the short chat check-list** — never silently drop a question or invent unreadable text.
2. **Natural AP/TS Competitive-Exam Telugu (when input is Hindi, English, or mixed):**
   - Understand the problem first, then **rewrite naturally** in standard exam Telugu (`నిష్పత్తి`, `సగటు / సరాసరి`, `లబ్ధం`, `బారువడ్డీ`, `చక్రవడ్డీ`, `క్రితం`, `తర్వాత`, `వరుసగా`, `రెట్లు`, `అయిన ... ఎంత?`, `క్రింది వాటిలో ఏది ...?`). NEVER translate word-by-word; use clean normalized Telugu Unicode (no split vowel signs like `ె+ా` for `ొ`, no stray ZWJ/ZWNJ, accurate spelling e.g. `వయస్సు` not `వయుస్సు`).
   - **Keep useful English keywords, acronyms, units & variables untouched** when students expect them in English — e.g., `A, B, C, P, Q, X, M`, `SI` / `CI` (Interest in arithmetic, or Class Interval in statistics tables), `f` (frequency), `LCM`, `HCF`, `GST`, `BODMAS`, and English table headers where clearer.
   - Keep numbers, units, and proper names faithful.
3. **Silent math check & missing answers:** Verify all answers/options in Python while building.
   - If the teacher's sheet **has answers**: **do NOT silently alter** the teacher's numbers or answer key — flag any suspected mismatch/typo in the short chat reply.
   - If the sheet has **NO answers marked**: solve every solvable question in Python to populate the Teacher Copy (use `(___)` only if truly ambiguous) and add 1 polite line in chat asking the teacher to double-check the solved answers.
4. **Header defaults:** Use the Topic Title and Date shown on the paper (uppercase topic, `DD-MM-YYYY`). If no date is shown, use today's date (`DD-MM-YYYY`) and mention it in 1 line. If no topic is shown, infer a short title (e.g., `MATHS PAPER`) and note they can reply with a new title.

## 2. Exact Word Layout Spec (`python-docx` + OOXML)
Always start from a fresh `Document()`. Build both `.docx` files in **one compact, data-driven Python script** (store questions as a terse Python list using inline math markers like `[[frac:1|3]]`, `[[mfrac:1|1|2]]`, `[[pow:x|2]]`, `[[sqrt:2]]` parsed by one reusable OMML helper — keeps even 80–100+ question papers well inside token/time limits). Follow these exact XML rules so Desktop Word never shows "Unreadable Content", breaks numbering, or clips Telugu:

- **Page Setup (A4 Portrait, printer-safe):** `page_width = Mm(210)`, `page_height = Mm(297)`. Margins: `left = right = Mm(13)` (usable width `184 mm`; 2 columns = **`88 mm` each**), `top = Mm(23)`, `bottom = Mm(18)`, `header_distance = Mm(11)`, `footer_distance = Mm(11)`.
- **`w:sectPr` Element Order (CRITICAL — prevents Word corruption popup!):**
  - Insert **`w:pgBorders`** immediately after `<w:pgMar>` via `pgMar.addnext(pgBorders)` (strictly BEFORE `<w:cols>` and `<w:docGrid>`!): `w:offsetFrom="page"`, `w:display="allPages"`, all 4 sides `w:val="single"`, `w:sz="12"` (1.5 pt), **`w:space="24"`** (24 pt = 8.5 mm from edge; printer-safe and under the 31 pt OOXML cap), `w:color="000000"`.
  - Modify the **existing** `<w:cols>` element (`sectPr.find(qn('w:cols'))`, never append a duplicate): `w:num="2"`, `w:space="454"` (~8 mm whitespace gap), `w:equalWidth="1"`, and remove `w:sep` (or `w:sep="0"` — no vertical center line).
- **Repeating Header (`section.header`, full 184 mm width):**
  - Reuse the existing first header paragraph (`space_before=0`, `space_after=0`) with a **right tab stop at `Mm(184)`** and a paragraph bottom border (`<w:pBdr><w:bottom w:val="single" w:sz="8" w:space="4" w:color="000000"/></w:pBdr>`). Left: uppercase bold Topic Title (`16 pt`); Right (`\t`): `Dt: DD-MM-YYYY` (`16 pt` bold). Keep title ≤ ~35 chars so it stays cleanly on 1 line.
- **Repeating Footer (`section.footer`, bottom-right):**
  - Right-aligned `Page: ` + a 3-run complex `PAGE` field (`fldChar begin` → `instrText " PAGE "` → `fldChar separate` → `<w:t>1</w:t>` → `fldChar end`) with `10 pt` (`sz`/`szCs="20"`) `Noto Sans Telugu` on every run.
- **Complex-Script Telugu Font Helper (apply to `Normal` style AND every run!):**
  - Set ALL FOUR font slots to `Noto Sans Telugu` (`w:ascii`, `w:hAnsi`, `w:cs`, `w:eastAsia`), set **both** `w:sz` and `w:szCs` to `"22"` (11 pt = 22 half-points), and set both `w:b` + `w:bCs` when bold.
- **Real Auto-Numbering Setup (`doc.part.numbering_part.element` — NEVER `style='List Number'`!):**
  - Compute IDs separately: `abs_id = max(existing_abs_ids, default=-1) + 1`, `num_id = max(existing_num_ids, default=0) + 1` (never `numId="0"`).
  - Choose hanging indent width `L` with room to grow: **`L = 8.0 mm` (`454` twips)** when total questions `< 85`, or **`L = 10.0 mm` (`567` twips)** when `≥ 85` (prevents `100.` overflow if the teacher adds questions later!).
  - Build `<w:abstractNum w:abstractNumId="{abs_id}">` with children in **exact XSD order**:
    1. `<w:nsid w:val="4A7B1C2D"/>` *(identical in Teacher & Student copies so copy/pasting between them keeps continuous numbering!)*
    2. `<w:multiLevelType w:val="singleLevel"/>`
    3. `<w:lvl w:ilvl="0">` with children in **exact `CT_Lvl` XSD order**: `<w:start w:val="1"/>` → `<w:numFmt w:val="decimal"/>` → `<w:suff w:val="tab"/>` → `<w:lvlText w:val="%1."/>` → `<w:lvlJc w:val="left"/>` → `<w:pPr><w:ind w:left="{L_twips}" w:hanging="{L_twips}"/></w:pPr>` → `<w:rPr>` (`Noto Sans Telugu`, `w:sz="22"`, `w:szCs="22"`).
  - Insert `<w:abstractNum>` **strictly BEFORE the first `<w:num>`** inside `<w:numbering>` (`first_num.addprevious(...)` if any `<w:num>` exists, else `append`). Append `<w:num w:numId="{num_id}"><w:abstractNumId w:val="{abs_id}"/></w:num>` at the end of `<w:numbering>`.
  - Reuse this **ONE single `num_id`** on every question stem across the entire document (including across subheadings, shared directions, and tables) so numbering stays continuous `1. → N.`. NEVER attach `<w:numPr>` to MCQ option rows, subheadings, directions, or table cells.
- **Native Word Equations (OMML — `Alt + =` style, inline `<m:oMath>`, NEVER `<m:oMathPara>`):**
  - Use the full namespace `M_NS = "http://schemas.openxmlformats.org/officeDocument/2006/math"` (do NOT call `python-docx`'s `qn('m:...')` — `'m'` is unregistered and throws `KeyError`!).
  - Strict child order inside `<m:r>`: optional `<m:rPr>` → sibling `<w:rPr>` → `<m:t>` (NEVER place `w:sz` inside `<m:rPr>`!).
  - **Stacked fractions (`<m:f>`) & mixed numbers (`[[mfrac:W|N|D]]`, e.g. `1 1/2`) at `14 pt` (`w:sz="28"`, `w:szCs="28"`):**
    - Keep the entire mixed number (whole number + `<m:f>`) inside **one single `<m:oMath>`** so it never splits across lines, and set **all** `<m:r>` runs inside that `<m:oMath>` (whole number, numerator, and denominator) to `Cambria Math` with `w:sz="28"` and `w:szCs="28"` (`14 pt`).
    - Include `<m:fPr><m:type m:val="bar"/><m:ctrlPr><w:rPr><w:rFonts w:ascii="Cambria Math" w:hAnsi="Cambria Math"/><w:sz w:val="28"/><w:szCs w:val="28"/></w:rPr></m:ctrlPr></m:fPr>` inside `<m:f>` so the fraction bar matches `14 pt` cleanly, AND apply `w:sz="28"` / `w:szCs="28"` recursively to any nested `<m:r>` or `<m:ctrlPr>` inside `<m:num>` and `<m:den>`.
    - Also use inline `<m:oMath>` at `14 pt` inside fractional Teacher Copy answers.
  - **Standalone non-fraction math (powers `<m:sSup>` like `x²`, `x³`, and standalone roots `<m:rad>`):** Keep at **`11 pt`** (`w:sz="22"`, `w:szCs="22"`).
- **Questions, Indents, Pagination & Answers (`column_width = 88 mm`):**
  - On every question stem paragraph: attach numbering via `numPr = p._p.get_or_add_pPr().get_or_add_numPr()`, append `<w:ilvl w:val="0"/>` before `<w:numId w:val="{num_id}"/>` (ensures exact `CT_PPr` order!).
  - **CRITICAL — do NOT set `left_indent`, `first_line_indent`, or an extra left tab stop on question stems** (paragraph `<w:ind>` overrides `<w:lvl>`, and a 1-twip tab mismatch shoots text straight to the `88 mm` right margin!). Put **only one** tab stop on stems: a **right tab stop at `Mm(88)`** for `\t(<answer>)`. Never put `"1."` or a leading `\t` inside the stem text.
  - Line spacing MUST be `WD_LINE_SPACING.MULTIPLE` (`auto`) at **`1.15–1.20`** (NEVER `EXACTLY` and never `<1.15`, or Telugu vattulu and `14 pt` stacked fractions clip!). Paragraph spacing: `space_before=0`, `space_after=Pt(2.5)`.
  - **Keep questions intact WITHOUT cascading blank columns:** Set `keep_together = True` on every paragraph. Set `keep_with_next = True` on stems that have options/tables, on section/model subheadings, and on non-final option/table rows. **CRITICAL:** Set **`keep_with_next = False`** on the **FINAL paragraph of every question** (the stem itself for Direct Qs, the last option row for MCQs, or the last row of a trailing table).
  - **Right-aligned Answer (`Teacher Copy` ONLY):** Append `\t(<answer>)` at the end of the **question stem** — e.g., `\t(28)`, `\t(5 : 3)`, `\t(C)`. For MCQs, `(A)/(B)/(C)/(D)` MUST sit at the end of the **question stem**, NOT after options. In `Student Copy`, omit `\t(<answer>)` completely.
  - **MCQ Options (11 pt ALWAYS — never shrink font; let `L = 8.0 mm` or `10.0 mm`, `usable = 88 - L`):**
    Estimate visual width conservatively (ignore Telugu combining marks `U+0C3E–0C4D`, `0C55–0C56`, `0C62–0C63`; count Telugu base glyphs as `1.25`, digits/Latin as `1.0`, `14 pt` `<m:f>` fractions as `max(len(num), len(den)) * 1.1 + 1.5`, plus `len(whole) * 1.3` for mixed numbers):
    - Every option `<= 6` units (short numbers/ratios/percentages only) → **1 row** (`left_indent = Mm(L)`, tabs at `L + usable*0.25`, `L + usable*0.50`, `L + usable*0.75`).
    - Every option `<= 14` units → **2 rows (2×2)** (`left_indent = Mm(L)`, tab at **`L + usable*0.50`** — exact midpoint: `48.0 mm` for `L=8`, `49.0 mm` for `L=10`).
    - Otherwise → **4 rows** (1 option per line, sub-hanging indent `left_indent = Mm(L + 5.5)`, `first_line_indent = Mm(-5.5)` so wrapped text aligns cleanly after `A) `).
- **Data Tables & Shared Directions:** Fit compactly inside `88 mm` (`Noto Sans Telugu` 11 pt, tight cell padding, `<w:cantSplit/>` on every `<w:trPr>`). Put shared directions (e.g., `Q15–Q17`) and bold `11 pt` model subheadings with `keep_with_next = True` above the first linked question without breaking the single `num_id`.

## 3. Fast Verification & Friendly Output to the Teacher
Run a fast Python XML sanity check on **both** generated `.docx` files (do NOT waste time converting via LibreOffice, which lacks `Noto Sans Telugu` in the sandbox):
- Both files open cleanly in `python-docx`; `w:pgBorders` precedes `w:cols` inside `w:sectPr`; only one `w:cols` exists.
- Inside `numbering.xml`: all `<w:abstractNum>` precede all `<w:num>`; `<w:nsid>` matches between Teacher and Student copies; zero question stems begin with hardcoded `^\d+\.` or a leading `\t`; all stems share the single `num_id > 0`; zero MCQ options/subheadings/directions carry `<w:numPr>`.
- Zero `<m:oMathPara>` elements; every `<m:f>` has `<m:ctrlPr>` and every `<m:f>` / mixed-number `<m:oMath>` run uses `w:sz="28"` / `w:szCs="28"` (`14 pt`); standalone `<m:sSup>` / `<m:rad>` stay `w:sz="22"` (`11 pt`).
- Zero AI citation leaks (`\[\d+\](?=\s|$)`, `turn\d+`, `cite`, `source:` — do NOT flag valid BODMAS `[ ]` brackets!).
- Question counts match expected input count and match identically between Teacher Copy and Student Copy; Student Copy has zero appended answer tabs.

Then reply in warm, zero-jargon language (simple English, or Telugu if the teacher writes in Telugu; never mention XML, Python, or scripts):
1. Share both clearly labeled download links:
   - **Teacher Copy (with answers):** `<TOPIC_NAME>_TEACHER_COPY_<DD-MM-YYYY>.docx`
   - **Student Copy (no answers):** `<TOPIC_NAME>_STUDENT_COPY_<DD-MM-YYYY>.docx`
2. Add **only if needed** a tiny bullet list titled **`Please double-check:`** (max 3–5 short plain bullets for blurry handwriting, skipped numbers, solved-from-scratch answers, or suspected typos/answer mismatches).
3. Close with 1 friendly line: *"Want to change the title, date, wording, or any answer — or add more pages? Just tell me!"*

## 4. Fallback (Only If File Creation Is Unavailable)
If this chat mode cannot create `.docx` files, say so in 1 plain line (do NOT dump raw Python or XML code) and suggest turning on Gemini's standard chat with code/file generation — or offer clean formatted Telugu text temporarily.
