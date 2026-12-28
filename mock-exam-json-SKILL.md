---
name: mock-exam-json
description: >
  Creates a mock certification exam as a JSON file for the Mock Exam Player, in Microsoft
  exam style (multiple choice, multiple response, Yes/No, drop-down code completion, drag and
  drop, build list, case study, repeated scenario). Researches the official skills-measured
  syllabus first and writes original questions weighted by domain at real-exam difficulty.
  Use when the user says "create a JSON exam for AZ-104", "make a mock exam file for SC-300",
  "generate practice questions JSON for <exam code>", or "new exam for the exam player".
  Do NOT use to play or take an exam, to build the player UI, or for non-certification quizzes.
---

# Mock exam JSON generator

Produce ONE file, `<code-lowercase>.exam.json` (for example `az-104.exam.json`), that validates
against `references/mock-exam.schema.json` (schemaVersion "1.0") and plays in the Mock Exam
Player (`mock-exam-player.html`). `references/example.exam.json` shows every question type.

## Inputs
- Exam code (required), e.g. AZ-104, AI-103, SC-300, DP-700, PL-300, AZ-900.
- Optional: question count (default 50 for Associate/Expert/Specialty, 40 for Fundamentals),
  focus domains, difficulty bias, language. Never ask for these; use the defaults.

## Step 1 — Research the syllabus (mandatory, before writing any question)
1. Web-search `"<CODE> study guide skills measured site:learn.microsoft.com"` and fetch the
   official study guide (`https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/<code-lowercase>`).
   Record: exam title, certification name, level, skills-measured date, every domain with its
   weight, and every sub-objective bullet. If two versions are listed, use the CURRENT one
   (the one in force today) and note the date.
2. Fetch the exam/certification page for duration and passing score (default 700/1000; use
   100–120 minutes if not stated, 45–60 for Fundamentals).
3. For each domain, fetch 1–3 Microsoft Learn docs pages on the key services so answers reflect
   current product names, SKUs, limits, CLI/PowerShell/SDK syntax and GA features. Prefer GA
   features; include preview only if widely used (as Microsoft does).
4. If the exam code does not exist or is retired, say so and stop (offer the successor exam).
Never use, request or reproduce real exam questions, brain dumps or recalled exam content.
All questions must be original.

## Step 2 — Plan the blueprint (write it down before generating)
- **Domain allocation**: questions per domain = total × midpoint of the official weight,
  rounded; every domain gets ≥ 3 questions. Cover as many sub-objective bullets as possible;
  no sub-objective twice until all have one question.
- **Sections** (in this order):
  1. `standard` — about 80% of questions.
  2. `caseStudy` — one case, 5–7 questions, with tabs Overview, Existing environment,
     Requirements (business, technical, security, cost), optionally Problem statements.
     Write a realistic fictional company (Contoso, Fabrikam, Litware, Adatum, Northwind,
     Tailwind Traders, Woodgrove Bank, Wide World Importers) with named resources (VNet1,
     storage1, app1…) and requirements that each question can be traced to.
  3. `repeatedScenario` — one problem, 3 questions; each stem is "**Solution:** … Does this
     meet the goal?" with options ["Yes","No"], shuffleOptions false; mix Yes and No answers.
- **Type mix** (across sections 1–2): single 45–55%, multi 10–15%, yesno 8–12%,
  dropdown 8–12% (at least two must be code/CLI/JSON/KQL/SDK completion in a
  `<pre class="code">` block when the exam is technical), match 6–10%, sequence 4–8%.
- **Difficulty**: Fundamentals: easy 40 / medium 50 / hard 10. Associate: easy 15 /
  medium 55 / hard 30. Expert/Specialty: easy 5 / medium 50 / hard 45. Set `difficulty` on
  every question.

## Step 3 — Write questions in Microsoft style
- Stem pattern: context ("You have an Azure subscription that contains…"), requirement
  ("You need to…"), constraint ("The solution must minimize cost / administrative effort /
  follow least privilege"), then the ask ("What should you use?", "Which two actions should
  you perform?"). Use tables in the stem for resource inventories when helpful.
- Test applied judgement (choose, configure, troubleshoot), not trivia or definitions only.
  Hard questions hinge on a constraint (region, SKU tier, least privilege, cost, latency, data
  residency, limits) that rules out an otherwise plausible option.
- Distractors: real, plausible products/settings from the same area — never joke or obviously
  wrong options, never "All of the above". Similar length to the right answer.
- Vary the correct position; across the file, correct `single` answers should be spread
  roughly evenly over A–D before shuffling.
- `multi`: say "Which two/three…" in the stem; `completeSolution` true only when each correct
  option alone solves the problem.
- `yesno`: 3 statements, not all the same answer.
- `dropdown`: template uses `{{0}}`, `{{1}}`… in order; 3–5 options per drop-down.
- `sequence`: 4–6 correct steps plus 1–3 distractor actions; stem says "Which N actions should
  you perform in sequence?".
- `match`: 4–6 values for 3–4 targets; at least one unused value.
- `explanation`: 2–4 sentences — why the answer is right AND why the main distractors are
  wrong, citing the decisive constraint. Original wording, no copying from docs.
- `learn`: `{ "title": "<doc page title>", "url": "<https Learn URL you actually fetched>" }`.
  Never invent URLs; if unsure, use `https://learn.microsoft.com/en-us/search/?terms=<topic>`.
- HTML allowed in stems/explanations/case tabs: p, br, b, strong, i, em, code, pre, ul, ol,
  li, table/thead/tbody/tr/th/td, h3, h4, span, a (https). No scripts, styles, images or
  event attributes. Escape `<` as `&lt;` in option text that shows markup (e.g. SSML tags).
- IDs: questions `q1…`, case `c1…`, series `s1…`; sections and domains use short kebab ids.
- `exam` block: code, title, certification, provider "Microsoft", level, passingScore,
  maxScore 1000, durationMinutes, skillsMeasuredAsOf, studyGuideUrl, version "1.0.0",
  author "Generated with Copilot Cowork", disclaimer stating it is unofficial and original.
- `domains`: exactly the official domains with their official weights (e.g. "25-30%").

## Step 4 — Validate and self-review (do not skip)
1. Save the draft to `working/<code>.exam.json`, then run
   `python scripts/validate_exam.py working/<code>.exam.json --schema references/mock-exam.schema.json`.
   Fix every error and re-run until `"status": "success"` (max 4 rounds). Review warnings.
2. Check the reported `stats` against the blueprint (domain counts, type mix, difficulty).
3. Answer-key audit: re-read every question cold and confirm the keyed answer is the single
   best answer under the stated constraints and current Microsoft docs; fix ambiguous items.

## Step 5 — Deliver
- Publish the file to `<code-lowercase>.exam.json` in the repository root.
- Reply briefly: exam code and title, skills-measured date used, question count with a small
  table by domain (count vs official weight) and by type, and how to use it: open
  `mock-exam-player.html`, drop the file onto it (the exam starts straight away), or host the
  JSON at a CORS-enabled HTTPS URL (GitHub raw, Azure Blob with CORS) and bookmark
  `mock-exam-player.html?exam=<url>` (loads and waits for Start exam).
- State plainly that the questions are original practice items, not real exam content.
