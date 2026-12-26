---
name: word-document
description: >-
  Convert handwritten photos, PDFs, or text of exam questions (in Telugu, English, or Hindi) into two print-ready Microsoft Word (.docx) files — a Teacher Copy with answers and a Student Copy without answers. Uses real Microsoft Word auto-numbering (so moving/cutting/adding questions renumbers automatically), A4 2-column layout with double outer page border and vertical center divider line, repeating header (Title centered over Col 1 + Dt: DD-MM-YYYY right-aligned), Page footer, Noto Sans Telugu 11 pt, native Word OMML math equations (stacked and mixed fractions at 14 pt; powers stay 11 pt), natural AP/TS competitive-exam Telugu transcreation (keeping key English symbols/terms like SI, CI, f, LCM, A, B, C), and zero AI citations inside the documents. Use when asked to make a Word document, question paper, docx, Telugu paper, teacher/student copy, or convert uploaded question photos or PDFs.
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
4. **Question numbers MUST be real Microsoft Word auto-numbering (`word/numbering.xml` + `<w:numPr>`).** NEVER hardcode `"1."`, `"2."`, `"3."` text inside question stems — copy the verbatim Python helpers in Section 2 so cutting, moving, deleting, or inserting a question in Word renumbers everything automatically.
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

## 2. Exact Word Layout & Verbatim Python Helpers (`python-docx`)
Always start from a fresh `Document()`. Keep questions in a compact Python list using inline math markers (`[[frac:1|3]]`, `[[mfrac:1|1|2]]`, `[[pow:x|2]]`, `[[sqrt:2]]`) parsed by one reusable OMML helper.

**Copy and reuse these exact helper functions verbatim** (do NOT rewrite header tabs, borders, columns, or auto-numbering from scratch — this prevents hidden Word center-tab bugs, corruption popups, and fake hardcoded question numbers):

```python
from docx.oxml import OxmlElement, parse_xml
from docx.oxml.ns import qn, nsdecls
from docx.shared import Mm, Pt, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH, WD_TAB_ALIGNMENT, WD_LINE_SPACING
from docx.enum.table import WD_TABLE_ALIGNMENT, WD_ALIGN_VERTICAL

FONT = "Noto Sans Telugu"
BLACK = RGBColor(0x00, 0x00, 0x00)

def style_run(run, size_pt=11, bold=False, font=FONT):
    run.font.name = font
    run.bold = bold
    run.font.color.rgb = BLACK
    run.font.size = Pt(size_pt)
    rPr = run._r.get_or_add_rPr()
    rFonts = rPr.find(qn("w:rFonts"))
    if rFonts is None:
        rFonts = OxmlElement("w:rFonts")
        rPr.insert(0, rFonts)
    for attr in ("w:ascii", "w:hAnsi", "w:cs", "w:eastAsia"):
        rFonts.set(qn(attr), font)
    if bold:
        b_el = rPr.find(qn("w:b"))
        if b_el is not None and rPr.find(qn("w:bCs")) is None:
            b_el.addnext(OxmlElement("w:bCs"))
    sz_el = rPr.find(qn("w:sz"))
    if sz_el is not None and rPr.find(qn("w:szCs")) is None:
        szCs = OxmlElement("w:szCs")
        szCs.set(qn("w:val"), sz_el.get(qn("w:val")))
        sz_el.addnext(szCs)

def setup_page_border_and_cols(section):
    section.page_width, section.page_height = Mm(210), Mm(297)
    section.left_margin = section.right_margin = Mm(13)   # 184 mm usable; 88 mm/col
    section.top_margin, section.bottom_margin = Mm(23), Mm(18)
    section.header_distance = section.footer_distance = Mm(11)
    sectPr = section._sectPr
    pgMar = sectPr.find(qn("w:pgMar"))
    pgBorders = parse_xml(
        f'<w:pgBorders {nsdecls("w")} w:offsetFrom="page" w:display="allPages">'
        + "".join(
            f'<w:{s} w:val="double" w:sz="6" w:space="24" w:color="000000"/>'
            for s in ("top", "left", "bottom", "right")
        )
        + "</w:pgBorders>"
    )
    old_b = sectPr.find(qn("w:pgBorders"))
    if old_b is not None:
        sectPr.remove(old_b)
    pgMar.addnext(pgBorders)  # XSD: strictly after pgMar, before cols
    cols = sectPr.find(qn("w:cols"))
    if cols is None:
        cols = OxmlElement("w:cols")
        pgBorders.addnext(cols)
    cols.set(qn("w:num"), "2")
    cols.set(qn("w:space"), "454")       # ~8 mm gap
    cols.set(qn("w:equalWidth"), "1")
    cols.set(qn("w:sep"), "1")           # vertical divider line between columns

def setup_header_footer(section, title, date_str):
    hdr = section.header
    hdr.is_linked_to_previous = False
    # 2-cell borderless table avoids Word Header style's hidden center tab stop
    tbl = hdr.add_table(rows=1, cols=2, width=Mm(184))
    tbl.alignment = WD_TABLE_ALIGNMENT.CENTER
    tbl.autofit = False
    tblPr = tbl._tbl.tblPr
    old_tb = tblPr.find(qn("w:tblBorders"))
    if old_tb is not None:
        tblPr.remove(old_tb)
    borders = parse_xml(
        f'<w:tblBorders {nsdecls("w")}>'
        '<w:top w:val="none"/><w:left w:val="none"/><w:right w:val="none"/>'
        '<w:insideH w:val="none"/><w:insideV w:val="none"/>'
        '<w:bottom w:val="single" w:sz="8" w:space="0" w:color="000000"/>'
        '</w:tblBorders>'
    )
    tbl_look = tblPr.find(qn("w:tblLook"))
    if tbl_look is not None:
        tbl_look.addprevious(borders)
    else:
        tblPr.append(borders)
    for gcol in tbl._tbl.tblGrid.findall(qn("w:gridCol")):
        gcol.set(qn("w:w"), "5216")  # exact 92 mm + 92 mm
    c0, c1 = tbl.rows[0].cells
    c0.width = c1.width = Mm(92)
    c0.vertical_alignment = c1.vertical_alignment = WD_ALIGN_VERTICAL.CENTER
    for c in (c0, c1):
        tcPr = c._tc.get_or_add_tcPr()
        tcW = tcPr.find(qn("w:tcW"))
        if tcW is not None:
            tcW.set(qn("w:w"), "5216")
            tcW.set(qn("w:type"), "dxa")
        tcMar = parse_xml(
            f'<w:tcMar {nsdecls("w")}>'
            '<w:top w:w="0" w:type="dxa"/><w:left w:w="0" w:type="dxa"/>'
            '<w:bottom w:w="60" w:type="dxa"/><w:right w:w="0" w:type="dxa"/>'
            '</w:tcMar>'
        )
        va = tcPr.find(qn("w:vAlign"))
        if va is not None:
            va.addprevious(tcMar)
        else:
            tcPr.append(tcMar)
    p0 = c0.paragraphs[0]
    p0.alignment = WD_ALIGN_PARAGRAPH.CENTER   # centered over Col 1 (matches AGES PDF)
    p0.paragraph_format.space_before = p0.paragraph_format.space_after = Pt(0)
    style_run(p0.add_run(title.upper()), size_pt=16, bold=True)
    p1 = c1.paragraphs[0]
    p1.alignment = WD_ALIGN_PARAGRAPH.RIGHT    # strictly right-aligned
    p1.paragraph_format.space_before = p1.paragraph_format.space_after = Pt(0)
    style_run(p1.add_run(f"Dt: {date_str}"), size_pt=16, bold=True)
    for sp in hdr.paragraphs:  # collapse spare empty header paragraph to 1 pt
        sp.paragraph_format.space_before = sp.paragraph_format.space_after = Pt(0)
        sp.paragraph_format.line_spacing_rule = WD_LINE_SPACING.EXACTLY
        sp.paragraph_format.line_spacing = Pt(1)

    ftr = section.footer
    ftr.is_linked_to_previous = False
    fp = ftr.paragraphs[0]
    fp.alignment = WD_ALIGN_PARAGRAPH.RIGHT
    fp.paragraph_format.space_before = fp.paragraph_format.space_after = Pt(0)
    style_run(fp.add_run("Page: "), size_pt=10)
    for xml in (
        f'<w:fldChar {nsdecls("w")} w:fldCharType="begin"/>',
        f'<w:instrText {nsdecls("w")} xml:space="preserve"> PAGE </w:instrText>',
        f'<w:fldChar {nsdecls("w")} w:fldCharType="separate"/>',
    ):
        r = fp.add_run()
        style_run(r, size_pt=10)
        r._r.append(parse_xml(xml))
    style_run(fp.add_run("1"), size_pt=10)
    r_end = fp.add_run()
    style_run(r_end, size_pt=10)
    r_end._r.append(parse_xml(f'<w:fldChar {nsdecls("w")} w:fldCharType="end"/>'))

def setup_autonumbering(doc, total_q):
    numbering = doc.part.numbering_part.element
    abs_ids = [int(el.get(qn("w:abstractNumId"))) for el in numbering.findall(qn("w:abstractNum"))]
    num_ids = [int(el.get(qn("w:numId"))) for el in numbering.findall(qn("w:num"))]
    abs_id = max(abs_ids, default=-1) + 1
    num_id = max(num_ids, default=0) + 1
    L_mm = 10.0 if total_q >= 85 else 8.0
    L_tw = 567 if total_q >= 85 else 454
    abstract = parse_xml(
        f'<w:abstractNum {nsdecls("w")} w:abstractNumId="{abs_id}">'
        '  <w:nsid w:val="4A7B1C2D"/>'
        '  <w:multiLevelType w:val="singleLevel"/>'
        '  <w:lvl w:ilvl="0">'
        '    <w:start w:val="1"/>'
        '    <w:numFmt w:val="decimal"/>'
        '    <w:suff w:val="tab"/>'
        '    <w:lvlText w:val="%1."/>'
        '    <w:lvlJc w:val="left"/>'
        f'    <w:pPr><w:ind w:left="{L_tw}" w:hanging="{L_tw}"/></w:pPr>'
        f'    <w:rPr><w:rFonts w:ascii="{FONT}" w:hAnsi="{FONT}" w:cs="{FONT}" w:eastAsia="{FONT}"/>'
        '      <w:color w:val="000000"/><w:sz w:val="22"/><w:szCs w:val="22"/></w:rPr>'
        '  </w:lvl>'
        '</w:abstractNum>'
    )
    first_num = numbering.find(qn("w:num"))
    if first_num is not None:
        first_num.addprevious(abstract)  # XSD: all abstractNum before num
    else:
        numbering.append(abstract)
    numbering.append(parse_xml(
        f'<w:num {nsdecls("w")} w:numId="{num_id}">'
        f'  <w:abstractNumId w:val="{abs_id}"/>'
        '</w:num>'
    ))
    return num_id, L_mm

def new_q_stem(doc, num_id, has_followup=True):
    p = doc.add_paragraph()
    numPr = p._p.get_or_add_pPr().get_or_add_numPr()
    ilvl = OxmlElement("w:ilvl")
    ilvl.set(qn("w:val"), "0")
    numId = OxmlElement("w:numId")
    numId.set(qn("w:val"), str(num_id))
    numPr.append(ilvl)
    numPr.append(numId)
    pf = p.paragraph_format
    pf.space_before, pf.space_after = Pt(0), Pt(2.5)
    pf.line_spacing_rule, pf.line_spacing = WD_LINE_SPACING.MULTIPLE, 1.15
    pf.keep_together = True
    pf.keep_with_next = has_followup
    pf.tab_stops.add_tab_stop(Mm(88), WD_TAB_ALIGNMENT.RIGHT)  # ONLY right tab!
    return p
```

Additional mandatory formatting rules:
- **Normal style default:** Also set `Noto Sans Telugu` `11 pt` (`w:sz`/`w:szCs="22"`) on `doc.styles["Normal"]` so paragraph marks and table defaults never fall back to `Calibri`.
- **Single continuous `num_id`:** Reuse the ONE `num_id` returned by `setup_autonumbering()` across ALL question stems in the paper (never use `style='List Number'`, never type `"1."` or leading `\t` inside `<w:t>`, never attach `<w:numPr>` to MCQ option rows, subheadings, directions, or table cells).
- **Do NOT override stem indent:** Never set `left_indent`, `first_line_indent`, or a left tab stop on question stems returned by `new_q_stem()`.
- **Header length:** Keep title ≤ ~30 chars so it stays cleanly on 1 line centered over Column 1.
- **Native Word Equations (OMML — `Alt + =` style, inline `<m:oMath>`, NEVER `<m:oMathPara>`):**
  - Use full namespace `M_NS = "http://schemas.openxmlformats.org/officeDocument/2006/math"` (do NOT call `qn('m:...')` — `'m'` is unregistered and raises `KeyError`).
  - Inside `<m:r>`: strict child order is optional `<m:rPr>` → sibling `<w:rPr>` → `<m:t>` (NEVER put `w:sz` inside `<m:rPr>`).
  - **Stacked fractions (`<m:f>`) & mixed numbers (`[[mfrac:W|N|D]]`, e.g. `1 1/2`) at `14 pt` (`w:sz="28"`, `w:szCs="28"`):**
    - Keep the whole mixed number (whole integer + `<m:f>`) inside **one single `<m:oMath>`** and set **all** `<m:r>` runs inside it to `Cambria Math` with `w:sz="28"` and `w:szCs="28"`.
    - Include `<m:fPr><m:type m:val="bar"/><m:ctrlPr><w:rPr><w:rFonts w:ascii="Cambria Math" w:hAnsi="Cambria Math"/><w:sz w:val="28"/><w:szCs w:val="28"/></w:rPr></m:ctrlPr></m:fPr>` inside `<m:f>`, and apply `w:sz="28"` / `w:szCs="28"` recursively to any nested `<m:r>` or `<m:ctrlPr>` inside `<m:num>` and `<m:den>`.
    - Use inline `14 pt` `<m:oMath>` inside fractional Teacher Copy answers too.
  - **Standalone non-fraction math (powers `<m:sSup>` like `x²`, `x³`, and standalone roots `<m:rad>`):** Keep at **`11 pt`** (`w:sz="22"`, `w:szCs="22"`).
- **Line spacing & pagination:** Always `WD_LINE_SPACING.MULTIPLE` (`1.15–1.20`) on body/option paragraphs (NEVER `EXACTLY`, or Telugu vattulu and `14 pt` fractions clip!). Set `keep_together = True` on every paragraph; **CRITICAL:** set **`keep_with_next = False`** on the **FINAL paragraph of every question** (the stem for Direct Qs, the last option row for MCQs, or the last row of a trailing table).
- **Right-aligned Answer (`Teacher Copy` ONLY):** Append `\t(<answer>)` at the end of the **question stem** — e.g., `\t(28)`, `\t(5 : 3)`, `\t(C)`. For MCQs, `(A)/(B)/(C)/(D)` MUST sit at the end of the **question stem**, NOT after options. In `Student Copy`, omit `\t(<answer>)` completely.
- **MCQ Options (11 pt ALWAYS; NEVER `3 + 1` wrapping — ONLY 1 row, 2×2, or 4 rows!):**
  Let `L = 8.0` or `10.0 mm`, `usable = 88 - L`. Estimate width conservatively (ignore Telugu combining marks `U+0C3E–0C4D`, `0C55–0C56`, `0C62–0C63`; count Telugu base glyphs `1.25`, `= + - :` `1.3`, digits/Latin `1.0`, `14 pt` `<m:f>` as `max(len(num), len(den))*1.1 + 1.5`, plus `len(whole)*1.3` for mixed numbers):
  - **1 row** (`left_indent = Mm(L)`, tabs at `L + usable*0.25`, `L + usable*0.50`, `L + usable*0.75`): **ONLY** when EVERY option is `<= 5.5` units and contains NO `=`, `+`, `-`, fractions, or Telugu words (e.g., pure numbers like `A) 15  B) 16  C) 17  D) 18`).
  - **2 rows (2×2)** (`left_indent = Mm(L)`, tab at **`L + usable*0.50`** — `48.0 mm` for `L=8`, `49.0 mm` for `L=10`): when EVERY option is `<= 14` units.
  - **4 rows** (1 option per line, sub-hanging indent `left_indent = Mm(L + 5.5)`, `first_line_indent = Mm(-5.5)`): otherwise.
- **Data Tables & Shared Directions:** Fit compactly inside `88 mm` (`Noto Sans Telugu` 11 pt, tight cell padding, `<w:cantSplit/>` on every `<w:trPr>`, subtle `#F2F2F2` shading optional on header row). Put shared directions and bold `11 pt` model subheadings with `keep_with_next = True` above the first linked question without breaking the single `num_id`.

## 3. Fast Verification & Friendly Output to the Teacher
Run a fast Python XML sanity check on **both** generated `.docx` files (do NOT run slow LibreOffice conversions, which lack `Noto Sans Telugu` in the sandbox):
- Both files open cleanly in `python-docx`; `w:pgBorders` (`val="double"`) precedes `w:cols` (`sep="1"`) inside `w:sectPr`; only one `w:cols` exists.
- Inside `section.header`: table has 2 cells (`c0` centered, `c1` right-aligned) and zero raw tabs.
- Inside `numbering.xml`: all `<w:abstractNum>` precede all `<w:num>`; `<w:nsid>` matches between Teacher and Student copies; zero stems begin with hardcoded `^\d+\.` or leading `\t`; all stems share the single `num_id > 0`; zero options/subheadings/directions carry `<w:numPr>`.
- Zero `<m:oMathPara>` elements; every `<m:f>` has `<m:ctrlPr>` and every `<m:f>` / mixed-number `<m:oMath>` run uses `w:sz="28"` / `w:szCs="28"` (`14 pt`); standalone `<m:sSup>` / `<m:rad>` stay `w:sz="22"` (`11 pt`).
- Zero AI citation leaks (`\[\d+\](?=\s|$)`, `turn\d+`, `cite`, `source:` — do NOT flag valid BODMAS `[ ]` brackets!).
- Question counts match expected input count and match identically between Teacher and Student copies; Student Copy has zero appended answer tabs.

Then reply in warm, zero-jargon language (simple English, or Telugu if the teacher writes in Telugu; never mention XML, Python, or scripts):
1. Share both clearly labeled download links:
   - **Teacher Copy (with answers):** `<TOPIC_NAME>_TEACHER_COPY_<DD-MM-YYYY>.docx`
   - **Student Copy (no answers):** `<TOPIC_NAME>_STUDENT_COPY_<DD-MM-YYYY>.docx`
2. Add **only if needed** a tiny bullet list titled **`Please double-check:`** (max 3–5 short plain bullets for blurry handwriting, skipped numbers, solved-from-scratch answers, or suspected typos/answer mismatches).
3. Close with 1 friendly line: *"Want to change the title, date, wording, or any answer — or add more pages? Just tell me!"*

## 4. Fallback (Only If File Creation Is Unavailable)
If this chat mode cannot create `.docx` files, say so in 1 plain line (do NOT dump raw Python or XML code) and suggest turning on Gemini's standard chat with code/file generation — or offer clean formatted Telugu text temporarily.
