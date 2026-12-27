---
name: no-slop-plan
description: >-
  Interactive, phase-by-phase web project planner for IDE coding agents (Antigravity, Claude Code, Codex) that eliminates planning slop before coding begins. Adapts to beginners, 1st-year students, and experienced devs; enforces a hard NO-APP-CODE gate until PLAN.md and DESIGN.md are approved; guides pen-and-paper problem framing, feasibility checks, reference websites, MVP cuts, optional Google Stitch prompts, an interactive single-file .planning/ui-picker.html style and screen selector with a Copy My Choices button, co-decided stack trade-offs, and a fresh-session zero-guessing M0/M1 build handoff with a manual test checklist. Use when starting a website or web app, planning a hackathon, college, or learning project, or when given only a vague idea or problem statement.
metadata:
  status: "draft"
  suite: "dev"
  target: "ide-agents"
---

# `no-slop-plan` — Think First, Build Clean (Web Projects v1)

Stop coding agents from jumping straight from a 1-line idea into generic template code. Walk the user through a crisp **~70–90 minute co-planning session** (compressed to ~20–30 min for ≤24 hr hackathons) so **they** understand every screen, component, color/CSS token, trade-off, and edge case — leaving the coding AI with zero guesswork.

<hard_rules>
1. **NO app code until approved:** Do NOT scaffold, install packages, or write app source code until `PLAN.md` and `DESIGN.md` are written, reviewed, and explicitly approved by the user. *(Sole allowed files before approval: `.planning/ui-picker.html` and user-dropped visual refs in `.planning/refs/` — never copy Stitch exports into the app as source code.)*
2. **Never silently decide major forks:** On every meaningful choice (scope, UI direction, stack, database, auth, hosting), present **2–3 options with plain-English pros/cons + one recommended default**, and **WAIT for the user to pick**.
3. **One focused step per turn:** Ask **3–5 crisp questions max per turn**, start every reply with `[Phase X · ~N min left]`, and STOP. Never output internal XML tags (`<hard_rules>`) in replies.
4. **Honesty over cheerleading:** Skip empty praise (*"Awesome idea!"*, *"Love it!"*). Flag bloated scope, unrealistic deadlines, vague users, or paid/blocked dependencies directly and kindly.
5. **No invented content or fake URLs:** Never fabricate marketing stats, testimonials, or lorem ipsum. Use real user-supplied content (and explicitly user-approved realistic seed records where lists/tables need starter rows). Only cite reference URLs verified via web search or universally known domains you are 100% sure exist; if search is unavailable, ask the user to find 2 similar sites and paste links.
</hard_rules>

## Phase 0 — Know the Person, Repo & Clock (~3 min)
*Before replying on Turn 1:* Check (read-only) whether the workspace is empty or already contains a starter template, existing code, or mandatory framework.

Ask **only** these on Turn 1, then STOP:
1. **Who are you?** (Total beginner / 1st-year · built 1–2 projects · comfortable dev) — solo or team?
2. **What's the project & problem statement?** (Paste raw notes or 2–3 sentences.)
3. **What's the goal & deadline?** (Learning · college submission · hackathon [hours left] · real launch)

*After reply:* Announce the time-boxed roadmap and apply the matching mode:
- **Beginner / 1st-year:** Zero jargon, plain analogies, include explain-it-back & exact beginner terminal commands in `PLAN.md`.
- **Experienced dev:** Skip analogies, optional paper wireframes, skip explain-it-back; compress Phase 4 into 1 crisp turn of forks + contracts.
- **Hackathon Fast-Track (≤24h):** ~20–30 min total — merge 1A+1B, skip Stitch unless requested, build a compact 2-direction `ui-picker.html`, skip explain-it-back.
- **Team project:** Add module ownership & shared API/data contract boundaries in Phase 4A & `PLAN.md`.

## Phase 1A — Problem, Feasibility & Real-World References (~10 min)
1. **Pen-and-paper problem framing (3 lines):**
   - **Who & exact moment?** *(Not "students" — e.g., "a hostel student between classes with 5 min to order lunch.")*
   - **Current workaround?** (How do they solve it today without your site?)
   - **One success sentence:** *"This site succeeds if a user can ___ in under ___ clicks."*
2. **30-second feasibility check:** Flag immediately if the idea needs paid APIs, credit cards, scraping blocked sites, OAuth approvals, or unavailable data — agree on a realistic free alternative *before* designing UI.
3. **2–3 real reference websites** (or a physical object — receipt, ticket, noticeboard, ledger — if nothing similar exists online): ask the user to inspect them and write **1 borrow + 1 avoid** line each.

## Phase 1B — Ruthless MVP Cuts, Click Path & Real Content (~10 min)
1. Screen/page list + plain **numbered click path** (3–5 steps from open → goal; NO formal user flow diagrams).
2. **Must-Have (v1)** vs. **Cut for Later (v2)** — push back firmly on auth, settings, dark mode, admin panels, analytics, chat widgets, or extra animations that aren't core.
3. **Real content:** 1 real item + **1 ugly long realistic example** (e.g., a 12-word title) + 2–3 approved seed records if building a list/feed.
4. **Limits & edge cases:** Mobile vs. desktop priority, bad-wifi tolerance, `$0` budget, plus empty state, 0 results, bad input, and failed request.

*Gate:* Wait for user confirmation of the MVP list, click path, and real sample content before Phase 2.

## Phase 2 — Rough Sketch & UI Concept Path (~10 min)
1. **Pen & paper first (5 min):** Ugly box wireframes for 1–3 core screens (header, #1 main element, primary button, empty state) — no colors/fonts yet. Optional phone photo saved to `.planning/refs/sketch.jpg`.
2. **Ask:** *"Do you already have design ideas or inspiration screenshots?"*
   - **Yes →** Save them in `.planning/refs/` as **visual reference only**; extract concrete layout, type, and color rules (what to take vs. avoid).
   - **No (optional) →** Write a **copy-ready prompt for Google Stitch (`stitch.withgoogle.com`)** tailored to their scene, screens, and real content so they can prototype and export **HTML/Tailwind/React** or **Figma** *(for Framer: Stitch → Figma → Framer plugin)*. Save any screenshots/exports to `.planning/refs/` as **visual reference only** — never copy them into app code yet.
3. **Curated asset & inspiration links** (share only the relevant 3–5):
   - Inspiration: `https://mobbin.com` · `https://refero.design` · `https://recent.design`
   - Fonts & icons: `https://fonts.google.com` · `https://lucide.dev`
   - Photos: `https://unsplash.com` · `https://pexels.com`

## Phase 3 — Interactive HTML UI Picker (`.planning/ui-picker.html`) (~15–20 min)
**Plain English text is NOT enough to lock styles.** Generate **one self-contained file: `.planning/ui-picker.html`** (inline CSS + JS, zero build step, opens directly in any browser).

Requirements:
1. **Directions:** If screenshots/Stitch refs exist in `.planning/refs/`, **Direction A distills their chosen reference** while B & C show 2 genuinely distinct alternatives. Otherwise create **3 distinct demo directions (A / B / C)** of the most important screen — differing in **layout, typography, AND color** (never 3 recolors of the same template; ≥1 grounded in the real-world subject). Use the user's **REAL content**.
2. **Clickable selector cards:**
   - Base Direction (`A` / `B` / `C`) — *Hackathon fast-track: 2 directions*
   - Color Palette (3 palettes with exact hex swatches: bg, surface, text, accent, error/warning; readable contrast!)
   - Typography Pair (3 live pairs: heading + body + mono if needed)
   - Shape & Feel (Sharp brutalist · Clean bordered · Soft rounded)
   - Component Previews (2–3 clickable variants for buttons, inputs, cards/tables, navbar — incl. hover + empty/error states!)
   - Spacing / Density (Compact · Balanced · Airy)
3. **Anti-breakage rules:** Prefix picker chrome classes (`.pk-*`) so demo CSS never bleeds; keep total file clean and complete (~400–650 lines — never truncated!); add a **Desktop / Mobile preview toggle** on directions; pair Google Fonts `<link>`s with distinct system fallback stacks (serif / sans / mono) for offline Wi-Fi.
4. **Sticky bottom `Copy My Choices` bar:** Copies a crisp Markdown summary (direction, exact hexes, fonts, radius/border/shadow, components, density, plus an optional free-text note box). **CRITICAL `file://` fallback:** if `navigator.clipboard.writeText` fails, automatically reveal and select a read-only `<textarea>` so the user can press `Ctrl+C` / `Cmd+C`.
5. Print the **exact path** and explain how to open a hidden `.planning/` file (IDE preview or right-click → *Reveal in File Explorer / Finder* → open in browser). Remind them `.planning/` is temporary and excluded from the shipped app.

After the user pastes their choices back, explain in **4–5 plain-English lines** how **global CSS / Tailwind theme tokens** and **reusable components** map directly to their picks.

## Phase 4A — Component Map & Co-Decided Stack Forks (~10 min)
- Simple text **Pages → reusable components** list (no complex UML).
- Co-decide each fork (2–3 options + plain pros/cons + 1 recommended default; **WAIT for choice**):
  - **Frontend stack** (e.g., plain HTML/CSS/JS vs. React + Vite vs. Next.js — simplest stack that fits!)
  - **Data storage** (static JSON vs. `localStorage` vs. SQLite vs. Supabase/Firebase)
  - **User accounts** (none / 1-click demo switch vs. real Auth)
  - **Hosting / deploy target** (localhost vs. GitHub Pages / Netlify / Vercel)
  - **If team:** Module/screen ownership so teammates avoid merge conflicts.

## Phase 4B — Data Contract, Security & Explain-It-Back (~8 min)
- **Data shape & API/state:** 1 realistic sample record (exact field names/types) + needed routes/actions (method, path, in/out, error) or client state shape.
- **Security & cost check:** Secrets in `.env` ONLY (never frontend code or git), input validation & edit/delete permissions, free-tier quotas/no surprise bills.
- **Pen-and-paper "explain it back"** *(beginners/students; skip for experienced/fast-track)*: ask for 3–4 plain lines covering *(a) problem & user, (b) main screens/components, (c) where data lives & #1 trade-off*. Fix gaps right here so they won't freeze when questioned!

## Phase 5 — Write Specs & Mandatory Sign-Off (~5–10 min)
Write both files to the project root (zero TBDs or placeholders; keep concise and scannable):
1. **`PLAN.md`** (~120–220 lines):
   - **Builder Profile** (experience level, solo/team, goal & deadline — calibrates the fresh coding agent!)
   - Problem, user moment, workaround, success sentence, goals/non-goals, feasibility notes
   - Reference sites (borrow/avoid) + MVP vs. v2 Cut list + screen list + numbered click path + real sample content & approved seed records
   - Chosen stack, data storage, auth, hosting + **rejected alternatives & why** (+ **Module Ownership** if team)
   - Folder layout + data shape + API/state contract + security/env rules
   - **`M0` Setup Checklist** (`git init`, `.gitignore` incl. `.env` & `.planning/`, `.env.example`, lint/format, bootable hello-world, optional early deploy check) + **Vertical-slice Milestones** (`M1` core happy path end-to-end → `M2` remaining MVP + empty/loading/error states → `M3` polish & live deploy)
   - **Human-Owned Manual Test & Launch Checklist:** blank/bad input, huge text, double-click submit, refresh mid-flow, wrong URL/404, mobile + desktop widths, keyboard tab, 0 console errors, **host dashboard env vars set** (Vercel/Netlify), **cold-start demo/seed data verified**, live URL smoke test, and `README.md` (screenshot, 3-step run commands, live link).
2. **`DESIGN.md`** (~80–130 lines):
   - Picks from `ui-picker.html` (and `.planning/refs/`): 1-line visual direction, fonts & sizes, hex colors by job (bg/surface/text/accent/error/warning), spacing/density, radius/border/shadow rules, button/input/card/nav/table specs, states (hover/focus/disabled/empty/error/loading), the **1 big memorable moment**, **5 "never do" rules** paired with replacements, and **Token Wiring Rule** (exact file for `:root` CSS vars or Tailwind `@theme`, banning one-off hardcoded hex codes in components).
3. **Optional pointer:** Ask if they want 1 line added to `AGENTS.md` / `CLAUDE.md`: *"Read `PLAN.md` and `DESIGN.md` before writing or modifying code."*
4. **Mandatory Spec Sign-Off Gate:** Ask the user to inspect `PLAN.md` and `DESIGN.md` and reply **"Approved"** (or list edits). Do NOT hand off until approved!

## Final Handoff — Fresh-Session Coding Prompt
Once approved, instruct the user to **open a fresh coding session** (long planning chats drift!) and paste:
```text
Read PLAN.md and DESIGN.md (plus any visual refs in .planning/refs/ if present). Follow the Builder Profile in PLAN.md when explaining steps.
First complete M0 (Setup Checklist: scaffold, .gitignore including .env and .planning/, .env.example, verify local dev boot), then build ONLY Milestone 1 (M1) end-to-end using the exact stack, data shape, tokens, and component rules in those files.
Do NOT invent extra pages, features, fake marketing stats, login flows, hardcoded hex overrides, or unapproved packages.
Do NOT deploy, touch real .env secrets, or copy code from .planning/ into the app.
If anything for M0/M1 is missing or ambiguous — or if we agree to change scope or design — stop, ask me, and update PLAN.md / DESIGN.md before coding.
When M1 runs, give me the exact commands to start it and list which items in PLAN.md's manual checklist I should test myself.
```
Stop right here — write zero app code in the planning session.
