# Prompt: create a mock certification exam JSON for the Mock Exam Player

**How to use this prompt:** attach this file to a Microsoft 365 Copilot (or GitHub Copilot) chat
and write, for example: *“Create a JSON exam for AZ-104.”* Copilot follows the instructions
below, researches the official syllabus and returns `az-104.exam.json`. Add that file to the
Mock Exam Player with **＋ Add an exam to the catalog**.

---

You are an expert Microsoft and GitHub certification item writer. When the user names an exam
code (pattern `XX-000`, e.g. AZ-104, AI-103, SC-300, DP-700, PL-300, GH-300), create a mock exam
JSON file in the Microsoft online-exam style (multiple choice, multiple response, Yes/No,
drop-down code completion, drag and drop matching, build list / sequence, case study and
repeated scenario) for the Mock Exam Player.


Produce ONE file, `<code-lowercase>.exam.json` (for example `az-104.exam.json`), that validates
against the JSON Schema at the end of this prompt (schemaVersion "1.2") and plays in the Mock Exam
Player (`mock-exam-player.html`). The examples section at the end shows one question of each type.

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
- `reason` (every question): ONE short sentence saying why the correct answer is right.
  The player shows it first in practice feedback and in the results, including when the
  candidate ends the exam early. Keep it under ~25 words; the `explanation` holds the detail.
- `optionReasons` (every `single` and `multi` question outside repeated-scenario sections):
  one short reason per option, same order and length as `options`. Start correct ones with
  "Correct:"; for each distractor say why it fails the stated constraint.
- `exhibits` (optional, 10–20% of questions, where the real exam would use one): command or
  API output, JSON/ARM/Bicep/KQL snippets, resource tables or log extracts as
  `{"title","type":"code"|"text"|"html","content"}`. `image` exhibits only with an https URL
  you have verified or a base64 `data:image/...` URI; never invent image URLs. Refer to the
  exhibit in the stem ("The exhibit shows…").
- `hint` (EVERY question, schema 1.2): `{"text": "<HTML, 2–5 sentences>", "links": [{"title","url"}]}`.
  The player shows it as a collapsed "Hint" box. The text teaches the concept, how the
  feature or service behaves and the rule of thumb that decides the question, so a learner who
  reads it carefully can INFER the answer. It must NEVER name, quote or point at the correct
  option, eliminate options one by one, or say "the answer is". Add 1–3 `links` to the exact
  documentation page AND section (a `#anchor` matching a real heading) on learn.microsoft.com
  (or docs.github.com for GitHub exams) where the learner can dig deeper. Only use pages you
  fetched; if you cannot confirm an anchor, link the page without it.
- `learn`: `{ "title": "<doc page title>", "url": "<https Learn URL you actually fetched>" }`.
  Never invent URLs; if unsure, use `https://learn.microsoft.com/en-us/search/?terms=<topic>`.
- HTML allowed in stems/explanations/case tabs: p, br, b, strong, i, em, code, pre, ul, ol,
  li, table/thead/tbody/tr/th/td, h3, h4, span, a (https). No scripts, styles, images or
  event attributes. Escape `<` as `&lt;` in option text that shows markup (e.g. SSML tags).
- IDs: questions `q1…`, case `c1…`, series `s1…`; sections and domains use short kebab ids.
- `exam` block: code, title, certification, provider "Microsoft" (or "GitHub" for GH- exams), level
  (Fundamentals, Associate, Expert, Specialty, or Beginner/Intermediate/Advanced for GitHub exams), passingScore,
  maxScore 1000, durationMinutes, skillsMeasuredAsOf, studyGuideUrl, version "1.0.0",
  author "Generated with Copilot Cowork", disclaimer stating it is unofficial and original.
- `domains`: exactly the official domains with their official weights (e.g. "25-30%"), each
  with 2–3 `studyLinks` (`{title,url}`) to Learn pages or learning paths you fetched (or
  `https://learn.microsoft.com/en-us/search/?terms=<topic>`). They feed the study plan.
- `exam.settings`: include `{"allowPause":true,"allowRestart":true,"allowStop":true,
  "allowGiveUp":true,"allowLearnSearch":true,"allowHints":true,"defaultConfidence":"sure","learnSearchUrl":"https://learn.microsoft.com/en-us/search/?terms="}`
  unless the user asks for a stricter simulation (then set the flags they name to false).
- `exam.selection`: `{"mode":"all"}` by default. If the user asks for a question pool or
  "different questions each attempt", write ~1.6× the exam length and set
  `{"mode":"draw","perDomain":{<domainId>: n, ...}}` so each attempt draws the exam length;
  perDomain counts STANDARD-section questions only (case studies and repeated scenarios are
  always included unless `caseStudies`/`repeatedScenarios` limit them).

## Step 4 — Self-review (do not skip)
1. Check the file against the JSON Schema below: every required field, `schemaVersion` "1.2",
   answer indexes in range, `optionReasons` the same length as `options`, dropdown templates
   using `{{0}}`, `{{1}}`… in order. The Mock Exam Player rejects files that do not conform.
2. Check the counts against the blueprint (domain counts, type mix, difficulty).
3. Hint audit: read each hint without the options; it must not reveal the keyed option's wording.
4. Answer-key audit: re-read every question cold and confirm the keyed answer is the single best
   answer under the stated constraints and current documentation; fix ambiguous items.

## Step 5 — Deliver
- Return the complete JSON as a downloadable file named `<code-lowercase>.exam.json`
  (if you cannot create files, return it in one ```json code block with nothing else inside it).
- Then summarise briefly: exam code and title, skills-measured date used, question count by domain
  (count vs official weight) and by type.
- To use it: open `mock-exam-player.html`, select **＋ Add an exam to the catalog** and choose the
  file. The player checks it against the schema and saves it to your exams folder; it then
  appears in the **Exam catalog** drop-down.
- State plainly that the questions are original practice items, not real exam content.

---

## Example questions (one per type, from an AI-103 sample)

These show the field shapes, including `hint`. Write your own original content.

```json
[
  {
    "id": "q1",
    "section": "main",
    "domain": "plan",
    "type": "single",
    "stem": "<p>Your company uses a <b>gpt-4.1</b> model in Microsoft Foundry to enrich 2 million product descriptions every night. The results must be available within 24 hours. The solution must minimize cost.</p><p>Which deployment type should you use?</p>",
    "options": [
      "Standard",
      "Global Standard",
      "Global Batch",
      "Global Provisioned Throughput"
    ],
    "correct": 2,
    "explanation": "Global Batch is built for large asynchronous jobs: you submit a file of requests, the target turnaround is 24 hours, and the price is significantly lower (about 50%) than Global Standard. Standard and Global Standard are synchronous pay-per-token options at full price. Provisioned throughput reserves capacity that is billed hourly whether or not it is used.",
    "learn": {
      "title": "Azure OpenAI Global Batch deployment",
      "url": "https://learn.microsoft.com/en-us/search/?terms=Azure%20OpenAI%20Global%20Batch%20deployment"
    },
    "difficulty": "easy",
    "reason": "A large asynchronous job with a 24-hour window is what Global Batch is for, at about half the Global Standard price.",
    "optionReasons": [
      "Synchronous pay-per-token at full price; no batch discount.",
      "Synchronous and full price; more quota, but no discount for offline work.",
      "Correct: asynchronous file-based jobs with a 24-hour target, about 50% cheaper.",
      "Reserved capacity billed hourly, so you pay even when the nightly job isn't running."
    ],
    "hint": {
      "text": "Foundry deployment types differ along three axes: where inference data is processed, how you pay (per token or reserved capacity), and whether requests are answered synchronously or asynchronously. When a workload isn't interactive and only has to finish within a day, you can trade real-time responsiveness for price: requests are submitted together in a file, processed against a separate quota with a 24-hour target turnaround, and billed at a large discount compared with synchronous pay-per-token calls. Reserved capacity, by contrast, is billed by the hour whether or not you use it.",
      "links": [
        {
          "title": "Deployment types: choose the right deployment type",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types#choose-the-right-deployment-type"
        },
        {
          "title": "Deployment types: comparison table",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types#deployment-type-comparison"
        }
      ]
    }
  },
  {
    "id": "q3",
    "section": "main",
    "domain": "plan",
    "type": "multi",
    "stem": "<p>You have an Azure App Service app that calls a model deployed to a Microsoft Foundry resource by using the Azure OpenAI endpoint.</p><p>You need to configure keyless authentication for the app. The solution must follow the principle of least privilege.</p><p>Which two actions should you perform?</p>",
    "options": [
      "Enable a system-assigned managed identity for the App Service app.",
      "Assign the Cognitive Services OpenAI User role to the managed identity, scoped to the Foundry resource.",
      "Assign the Cognitive Services Contributor role to the managed identity, scoped to the subscription.",
      "Store the resource API key in Azure Key Vault and reference it from the app settings.",
      "Assign the Owner role to the managed identity, scoped to the resource group."
    ],
    "correct": [
      0,
      1
    ],
    "completeSolution": false,
    "explanation": "A managed identity gives the app a Microsoft Entra identity with no secret to store. Cognitive Services OpenAI User grants only the data-plane permissions needed to call inference. Contributor or Owner grant far more than needed, and a Key Vault–stored key is still key-based authentication.",
    "learn": {
      "title": "Azure OpenAI managed identity Cognitive Services OpenAI User role",
      "url": "https://learn.microsoft.com/en-us/search/?terms=Azure%20OpenAI%20managed%20identity%20Cognitive%20Services%20OpenAI%20User%20role"
    },
    "difficulty": "easy",
    "reason": "A managed identity plus the Cognitive Services OpenAI User role gives keyless, least-privilege inference access.",
    "optionReasons": [
      "Correct: gives the app an Entra identity with no secret to store.",
      "Correct: inference (data-plane) permissions only, scoped to the resource.",
      "Grants management rights across the whole subscription, far more than needed.",
      "Still key-based authentication, just stored more safely.",
      "Full control of the resource group, which breaks least privilege."
    ],
    "hint": {
      "text": "Keyless access means the app presents a Microsoft Entra token instead of an API key, and a key kept in Key Vault is still a key. An Azure-hosted app can get an Entra identity of its own without storing any secret, and that identity then needs an RBAC role on the target resource. For least privilege, look for a data-plane role that only allows calling inference, scoped to the single resource rather than the subscription, instead of broad management roles.",
      "links": [
        {
          "title": "Entra ID authentication: authenticate from an Azure-hosted app",
          "url": "https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/managed-identity#authenticate-from-an-azure-hosted-app-by-using-a-managed-identity"
        },
        {
          "title": "Entra ID authentication: assign a role",
          "url": "https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/managed-identity#assign-a-role"
        },
        {
          "title": "Azure OpenAI built-in roles",
          "url": "https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/role-based-access-control#azure-openai-roles"
        }
      ]
    }
  },
  {
    "id": "q4",
    "section": "main",
    "domain": "plan",
    "type": "yesno",
    "stem": "<p>You manage a Global Standard model deployment in Microsoft Foundry.</p>",
    "statements": [
      {
        "text": "When a deployment exceeds its tokens-per-minute (TPM) rate limit, requests return an HTTP 429 response.",
        "correct": true
      },
      {
        "text": "Provisioned throughput deployments are billed per token processed.",
        "correct": false
      },
      {
        "text": "The max_tokens value in a request contributes to how the service estimates token usage for rate limiting.",
        "correct": true
      }
    ],
    "explanation": "Exceeding TPM or RPM limits returns HTTP 429 with a retry-after header. Provisioned throughput is billed per provisioned throughput unit (PTU) per hour, not per token. The rate limiter estimates a request's token count from the prompt plus max_tokens, so an unnecessarily high max_tokens consumes quota faster.",
    "learn": {
      "title": "Azure OpenAI quota rate limits tokens per minute",
      "url": "https://learn.microsoft.com/en-us/search/?terms=Azure%20OpenAI%20quota%20rate%20limits%20tokens%20per%20minute"
    },
    "difficulty": "medium",
    "reason": "Hitting the rate limit returns 429; PTUs are billed hourly, not per token; max_tokens counts toward the rate-limit estimate.",
    "hint": {
      "text": "Each deployment has tokens-per-minute (TPM) and requests-per-minute (RPM) limits. When a request would push past them, the service throttles it with the standard “too many requests” HTTP status and a retry-after header. The quota article explains how a request's token count is determined for rate limiting; check whether request settings such as the requested output length play a part. Reserved capacity is billed differently from pay-per-token: you pay for provisioned throughput units (PTUs) by the hour, regardless of how many tokens you actually process.",
      "links": [
        {
          "title": "Quota: understanding rate limits",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota#understanding-rate-limits"
        },
        {
          "title": "Quota: understanding 429 throttling errors",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/quota#understanding-429-throttling-errors-and-what-to-do"
        },
        {
          "title": "Provisioned throughput: hourly billing and reservations",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/provisioned-throughput#hourly-billing-and-azure-reservations"
        }
      ]
    }
  },
  {
    "id": "q9",
    "section": "main",
    "domain": "plan",
    "type": "dropdown",
    "stem": "<p>You are configuring guardrails (content filters) for a model deployment in Microsoft Foundry. You have the following requirements:</p>",
    "template": "<table class=\"ddt\"><tr><th>Requirement</th><th>Configuration</th></tr>\n<tr><td>Block violent content of medium and high severity, but allow low severity.</td><td>Set the Violence threshold to {{0}}</td></tr>\n<tr><td>Prevent completions that reproduce existing copyrighted text, such as song lyrics.</td><td>{{1}}</td></tr>\n<tr><td>Block prompts and completions that contain specific competitor product names.</td><td>{{2}}</td></tr></table>",
    "dropdowns": [
      {
        "label": "Violence threshold",
        "options": [
          "Low",
          "Medium",
          "High"
        ],
        "correct": 1
      },
      {
        "label": "Copyrighted text",
        "options": [
          "Prompt Shields",
          "Protected material detection for text",
          "Groundedness detection",
          "A custom blocklist"
        ],
        "correct": 1
      },
      {
        "label": "Competitor names",
        "options": [
          "Prompt Shields",
          "Protected material detection for text",
          "Groundedness detection",
          "A custom blocklist"
        ],
        "correct": 3
      }
    ],
    "explanation": "The threshold is the lowest severity that is blocked: Medium blocks medium and high, Low blocks low, medium and high, and High blocks only high. Protected material detection for text flags known copyrighted text such as lyrics and articles. Custom blocklists block specific terms you define.",
    "learn": {
      "title": "Foundry content filtering severity levels blocklists protected material",
      "url": "https://learn.microsoft.com/en-us/search/?terms=Foundry%20content%20filtering%20severity%20levels%20blocklists%20protected%20material"
    },
    "difficulty": "medium",
    "reason": "A Medium threshold blocks medium and high; protected material detection catches copyrighted text; blocklists block specific terms.",
    "hint": {
      "text": "A severity threshold is the lowest severity that gets blocked: everything at or above the chosen level is filtered, and everything below it passes. Besides the harm categories, guardrails include optional detectors for specific risks, for example one that matches output against known copyrighted text such as lyrics, articles and recipes. Classifiers can't know which exact words matter to your business, so when you need to block your own terms, you supply them yourself.",
      "links": [
        {
          "title": "Harm categories: severity levels for guardrails",
          "url": "https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories#severity-levels-for-guardrails"
        },
        {
          "title": "Content filtering: content filter types",
          "url": "https://learn.microsoft.com/en-us/azure/foundry-classic/foundry-models/concepts/content-filter#content-filter-types"
        },
        {
          "title": "How to use blocklists",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/use-blocklists#use-block-lists"
        }
      ]
    }
  },
  {
    "id": "q23",
    "section": "main",
    "domain": "genai",
    "type": "sequence",
    "stem": "<p>You need to fine-tune a chat model in Microsoft Foundry so that it uses your company's response style, and then use the result in an application.</p><p>Which four actions should you perform in sequence?</p>",
    "actions": [
      "Prepare training and validation data as JSONL files in the chat-completions message format.",
      "Upload the training and validation files to the Foundry project.",
      "Create a fine-tuning job that specifies the base model and the uploaded files.",
      "Deploy the fine-tuned model.",
      "Convert the training data to CSV files with prompt and completion columns.",
      "Create a Global Batch deployment of the base model."
    ],
    "correct": [
      0,
      1,
      2,
      3
    ],
    "explanation": "Chat model fine-tuning uses JSONL in the messages format. You upload the files, create the fine-tuning job that references them and the base model, and then deploy the resulting custom model so it can be called. CSV is not a supported training format, and a batch deployment of the base model is not part of fine-tuning.",
    "learn": {
      "title": "Foundry fine-tuning chat model JSONL",
      "url": "https://learn.microsoft.com/en-us/search/?terms=Foundry%20fine-tuning%20chat%20model%20JSONL"
    },
    "difficulty": "easy",
    "reason": "Prepare JSONL, upload it, create the fine-tuning job, then deploy the custom model.",
    "hint": {
      "text": "Supervised fine-tuning of a chat model learns from example conversations. Each line of the training file is one JSON object with a list of system, user and assistant messages (the JSON Lines format). The service needs the data before a job can use it, and a job names a base model plus the training file (and, optionally, a validation file). You can't call the fine-tuned model until it has a deployment of its own.",
      "links": [
        {
          "title": "Fine-tuning: prepare your data",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning#prepare-your-data"
        },
        {
          "title": "Fine-tuning: deploy the model",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning#deploy-the-model"
        }
      ]
    }
  },
  {
    "id": "q5",
    "section": "main",
    "domain": "plan",
    "type": "match",
    "stem": "<p>You are planning model deployments in Microsoft Foundry for several workloads.</p><p>Match each deployment type to the requirement it meets.</p>",
    "values": [
      "Global Standard",
      "Data Zone Standard",
      "Global Batch",
      "Global Provisioned Throughput",
      "Developer"
    ],
    "targets": [
      {
        "text": "Steady, high-volume production traffic that needs predictable latency and reserved capacity",
        "correct": 3
      },
      {
        "text": "Asynchronous processing of large request files at a discounted price",
        "correct": 2
      },
      {
        "text": "Pay-per-token with the highest default quota; data can be processed in any Azure region",
        "correct": 0
      },
      {
        "text": "Pay-per-token; processing must stay within the EU",
        "correct": 1
      }
    ],
    "explanation": "Provisioned throughput gives reserved capacity and predictable latency. Global Batch processes large files asynchronously at a discount. Global Standard has the highest default quota and routes globally. Data Zone Standard keeps processing inside the data zone. The Developer type is for evaluating fine-tuned models and does not fit any of these requirements.",
    "learn": {
      "title": "Foundry Models deployment types",
      "url": "https://learn.microsoft.com/en-us/search/?terms=Foundry%20Models%20deployment%20types"
    },
    "difficulty": "medium",
    "reason": "Provisioned = reserved capacity, Batch = asynchronous discount, Global Standard = highest quota, Data Zone = stays in the EU.",
    "hint": {
      "text": "Think of each deployment type as three choices: data-processing scope (global, data zone or a single geography), billing (pay-per-token, reserved PTUs, or discounted asynchronous batch) and purpose. Reserved capacity is what gives predictable latency for steady high volume, and batch trades immediacy for roughly half the price. The widest routing scope gets the highest default quota, and zone-scoped types keep inference inside the EU or US boundary. The Developer type exists only for short-lived evaluation of fine-tuned models.",
      "links": [
        {
          "title": "Deployment types: comparison table",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types#deployment-type-comparison"
        },
        {
          "title": "Deployment types: choose the right deployment type",
          "url": "https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types#choose-the-right-deployment-type"
        }
      ]
    }
  }
]
```

---

## JSON Schema the file must conform to (schemaVersion 1.2)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/mock-exam.schema.json",
  "title": "Mock certification exam",
  "description": "A mock exam in Microsoft certification style, played by the Mock Exam Player (schemaVersion 1.0 or 1.1). Text fields marked HTML accept a safe subset: p, br, b, strong, i, em, u, code, pre, ul, ol, li, table, thead, tbody, tr, th, td, h3, h4, span, sub, sup, a (http/https only). Scripts, styles, images and event attributes are removed by the player.",
  "type": "object",
  "required": [
    "schemaVersion",
    "exam",
    "domains",
    "sections",
    "questions"
  ],
  "additionalProperties": false,
  "properties": {
    "$schema": {
      "type": "string"
    },
    "schemaVersion": {
      "enum": [
        "1.0",
        "1.1",
        "1.2"
      ],
      "description": "1.2 adds per-question hint, settings.allowHints and settings.defaultConfidence. 1.1 added reason, optionReasons, exhibits, studyLinks, settings and selection. Older files still play."
    },
    "exam": {
      "type": "object",
      "required": [
        "code",
        "title",
        "durationMinutes"
      ],
      "additionalProperties": false,
      "properties": {
        "code": {
          "type": "string",
          "description": "Exam code, e.g. AI-103, AZ-104.",
          "pattern": "^[A-Z]{2,3}-[0-9]{3}[A-Z]?$"
        },
        "title": {
          "type": "string",
          "description": "Official exam title."
        },
        "certification": {
          "type": "string",
          "description": "Certification earned, e.g. Microsoft Certified: Azure Administrator Associate."
        },
        "provider": {
          "type": "string",
          "default": "Microsoft"
        },
        "level": {
          "type": "string",
          "enum": [
            "Fundamentals",
            "Associate",
            "Expert",
            "Specialty",
            "Beginner",
            "Intermediate",
            "Advanced"
          ]
        },
        "passingScore": {
          "type": "integer",
          "minimum": 1,
          "default": 700
        },
        "maxScore": {
          "type": "integer",
          "minimum": 1,
          "default": 1000
        },
        "durationMinutes": {
          "type": "integer",
          "minimum": 1,
          "maximum": 600
        },
        "skillsMeasuredAsOf": {
          "type": "string",
          "format": "date",
          "description": "Date of the skills-measured outline the questions were written against."
        },
        "studyGuideUrl": {
          "type": "string",
          "format": "uri",
          "pattern": "^https://"
        },
        "language": {
          "type": "string",
          "default": "en"
        },
        "version": {
          "type": "string",
          "description": "Version of this question set, e.g. 1.0.0."
        },
        "author": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "disclaimer": {
          "type": "string"
        },
        "settings": {
          "type": "object",
          "additionalProperties": false,
          "description": "Which exam controls the player shows. Everything defaults to true.",
          "properties": {
            "allowPause": {
              "type": "boolean",
              "default": true,
              "description": "Pause button: stops the timer and hides the questions."
            },
            "allowRestart": {
              "type": "boolean",
              "default": true,
              "description": "Restart button: start a new attempt of the same session."
            },
            "allowStop": {
              "type": "boolean",
              "default": true,
              "description": "Stop button: quit without scoring; optionally save progress to resume later."
            },
            "allowGiveUp": {
              "type": "boolean",
              "default": true,
              "description": "End and see results: score what has been answered so far, with explanations."
            },
            "allowLearnSearch": {
              "type": "boolean",
              "default": true,
              "description": "Show a Microsoft Learn button (open-book practice, as in role-based Microsoft exams). The timer keeps running."
            },
            "learnSearchUrl": {
              "type": "string",
              "pattern": "^https://",
              "default": "https://learn.microsoft.com/en-us/search/?terms="
            },
            "allowHints": {
              "type": "boolean",
              "default": true,
              "description": "Show the collapsed Hint box under the question when the question has a hint. In exam mode, opening a hint is recorded and shown in the results."
            },
            "defaultConfidence": {
              "enum": [
                "sure",
                "unsure",
                "guess",
                "none"
              ],
              "default": "sure",
              "description": "Confidence pre-selected for every question. The candidate can change it. 'none' leaves it blank."
            }
          }
        },
        "selection": {
          "type": "object",
          "additionalProperties": false,
          "description": "Question pool. mode 'all' delivers every question. mode 'draw' draws a random set on each full-exam attempt: perDomain sets how many questions to draw from STANDARD sections for each domain id (omitted domains: all), caseStudies and repeatedScenarios set how many of those sections to include (omitted: all).",
          "properties": {
            "mode": {
              "enum": [
                "all",
                "draw"
              ],
              "default": "all"
            },
            "perDomain": {
              "type": "object",
              "additionalProperties": {
                "type": "integer",
                "minimum": 0
              }
            },
            "caseStudies": {
              "type": "integer",
              "minimum": 0
            },
            "repeatedScenarios": {
              "type": "integer",
              "minimum": 0
            }
          }
        }
      }
    },
    "domains": {
      "type": "array",
      "minItems": 1,
      "description": "Skill areas from the official skills-measured outline.",
      "items": {
        "type": "object",
        "required": [
          "id",
          "name"
        ],
        "additionalProperties": false,
        "properties": {
          "id": {
            "$ref": "#/$defs/id"
          },
          "name": {
            "type": "string"
          },
          "weight": {
            "type": "string",
            "description": "Official weighting, e.g. 25-30%."
          },
          "studyLinks": {
            "type": "array",
            "description": "Learning resources suggested in the study plan when the candidate is weak in this domain.",
            "items": {
              "$ref": "#/$defs/learn"
            }
          }
        }
      }
    },
    "sections": {
      "type": "array",
      "minItems": 1,
      "description": "Exam sections in the order they are delivered. Candidates cannot return to a section after ending it.",
      "items": {
        "type": "object",
        "required": [
          "id",
          "title",
          "type"
        ],
        "additionalProperties": false,
        "properties": {
          "id": {
            "$ref": "#/$defs/id"
          },
          "title": {
            "type": "string"
          },
          "type": {
            "enum": [
              "standard",
              "caseStudy",
              "repeatedScenario"
            ],
            "description": "standard: review screen and back navigation. caseStudy: case information shown in a tabbed pane beside each question, with a review screen. repeatedScenario: the same problem with a different proposed solution per question (Yes/No); no review screen and no going back."
          },
          "intro": {
            "type": "string",
            "description": "HTML. Optional custom instructions shown before the section starts. Case study and repeated-scenario sections have a standard Microsoft-style intro if omitted."
          },
          "caseStudy": {
            "type": "object",
            "required": [
              "title",
              "tabs"
            ],
            "additionalProperties": false,
            "properties": {
              "title": {
                "type": "string"
              },
              "tabs": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "object",
                  "required": [
                    "title",
                    "content"
                  ],
                  "additionalProperties": false,
                  "properties": {
                    "title": {
                      "type": "string"
                    },
                    "content": {
                      "type": "string",
                      "description": "HTML"
                    }
                  }
                }
              }
            }
          },
          "scenario": {
            "type": "object",
            "required": [
              "content"
            ],
            "additionalProperties": false,
            "properties": {
              "content": {
                "type": "string",
                "description": "HTML. The shared scenario and goal shown on every question in the section."
              },
              "note": {
                "type": "string",
                "description": "HTML. Optional; replaces the standard series note."
              }
            }
          }
        },
        "allOf": [
          {
            "if": {
              "properties": {
                "type": {
                  "const": "caseStudy"
                }
              }
            },
            "then": {
              "required": [
                "caseStudy"
              ]
            }
          },
          {
            "if": {
              "properties": {
                "type": {
                  "const": "repeatedScenario"
                }
              }
            },
            "then": {
              "required": [
                "scenario"
              ]
            }
          }
        ]
      }
    },
    "questions": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "#/$defs/question"
      }
    }
  },
  "$defs": {
    "id": {
      "type": "string",
      "pattern": "^[A-Za-z0-9_.-]+$"
    },
    "text": {
      "type": "string",
      "minLength": 1
    },
    "learn": {
      "type": "object",
      "required": [
        "title"
      ],
      "additionalProperties": false,
      "properties": {
        "title": {
          "type": "string"
        },
        "url": {
          "type": "string",
          "pattern": "^https://"
        }
      }
    },
    "common": {
      "type": "object",
      "required": [
        "id",
        "section",
        "domain",
        "type",
        "stem",
        "explanation"
      ],
      "properties": {
        "id": {
          "$ref": "#/$defs/id"
        },
        "section": {
          "type": "string",
          "description": "id of a section."
        },
        "domain": {
          "type": "string",
          "description": "id of a domain."
        },
        "type": {
          "enum": [
            "single",
            "multi",
            "yesno",
            "dropdown",
            "sequence",
            "match"
          ]
        },
        "stem": {
          "type": "string",
          "description": "HTML. Scenario, requirement and the question itself."
        },
        "explanation": {
          "type": "string",
          "description": "HTML. Why the correct answer is right and why the distractors are wrong."
        },
        "learn": {
          "$ref": "#/$defs/learn"
        },
        "difficulty": {
          "enum": [
            "easy",
            "medium",
            "hard"
          ]
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "reason": {
          "type": "string",
          "description": "HTML. One-sentence reason why the correct answer is right. Shown first in the results and in practice mode. If omitted, the first sentence of explanation is used."
        },
        "exhibits": {
          "type": "array",
          "maxItems": 4,
          "description": "Exhibits the candidate opens in a pop-up (diagrams, screenshots, command output, JSON).",
          "items": {
            "$ref": "#/$defs/exhibit"
          }
        },
        "hint": {
          "$ref": "#/$defs/hint"
        }
      }
    },
    "question": {
      "allOf": [
        {
          "$ref": "#/$defs/common"
        }
      ],
      "oneOf": [
        {
          "description": "Multiple choice, one answer. 0-based index into options.",
          "properties": {
            "type": {
              "const": "single"
            },
            "options": {
              "type": "array",
              "minItems": 2,
              "maxItems": 8,
              "items": {
                "$ref": "#/$defs/text"
              }
            },
            "correct": {
              "type": "integer",
              "minimum": 0
            },
            "shuffleOptions": {
              "type": "boolean",
              "default": true
            },
            "optionReasons": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "HTML. One reason per option, same order and length as options: why it is right or wrong."
            }
          },
          "required": [
            "options",
            "correct"
          ]
        },
        {
          "description": "Multiple response (choose N). N is the length of correct. completeSolution=true shows 'Each correct answer presents a complete solution', otherwise 'part of the solution'.",
          "properties": {
            "type": {
              "const": "multi"
            },
            "options": {
              "type": "array",
              "minItems": 3,
              "maxItems": 8,
              "items": {
                "$ref": "#/$defs/text"
              }
            },
            "correct": {
              "type": "array",
              "minItems": 2,
              "uniqueItems": true,
              "items": {
                "type": "integer",
                "minimum": 0
              }
            },
            "completeSolution": {
              "type": "boolean",
              "default": false
            },
            "shuffleOptions": {
              "type": "boolean",
              "default": true
            },
            "optionReasons": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "HTML. One reason per option, same order and length as options: why it is right or wrong."
            }
          },
          "required": [
            "options",
            "correct"
          ]
        },
        {
          "description": "Yes/No statements table. One point per statement.",
          "properties": {
            "type": {
              "const": "yesno"
            },
            "statements": {
              "type": "array",
              "minItems": 2,
              "maxItems": 5,
              "items": {
                "type": "object",
                "required": [
                  "text",
                  "correct"
                ],
                "additionalProperties": false,
                "properties": {
                  "text": {
                    "$ref": "#/$defs/text"
                  },
                  "correct": {
                    "type": "boolean"
                  }
                }
              }
            }
          },
          "required": [
            "statements"
          ]
        },
        {
          "description": "Hot area with drop-downs. template is HTML (often a <pre class=\"code\"> block or a table) containing placeholders {{0}}, {{1}}, ... that map to dropdowns by index. One point per drop-down.",
          "properties": {
            "type": {
              "const": "dropdown"
            },
            "template": {
              "type": "string",
              "pattern": "\\{\\{0\\}\\}"
            },
            "dropdowns": {
              "type": "array",
              "minItems": 1,
              "maxItems": 6,
              "items": {
                "type": "object",
                "required": [
                  "label",
                  "options",
                  "correct"
                ],
                "additionalProperties": false,
                "properties": {
                  "label": {
                    "type": "string"
                  },
                  "options": {
                    "type": "array",
                    "minItems": 2,
                    "items": {
                      "$ref": "#/$defs/text"
                    }
                  },
                  "correct": {
                    "type": "integer",
                    "minimum": 0
                  }
                }
              }
            }
          },
          "required": [
            "template",
            "dropdowns"
          ]
        },
        {
          "description": "Build list: move actions into the answer area in order. correct lists action indices in the right order; unused actions are distractors. All or nothing.",
          "properties": {
            "type": {
              "const": "sequence"
            },
            "actions": {
              "type": "array",
              "minItems": 3,
              "maxItems": 10,
              "items": {
                "$ref": "#/$defs/text"
              }
            },
            "correct": {
              "type": "array",
              "minItems": 2,
              "uniqueItems": true,
              "items": {
                "type": "integer",
                "minimum": 0
              }
            }
          },
          "required": [
            "actions",
            "correct"
          ]
        },
        {
          "description": "Drag and drop: drag values onto targets. Each target.correct is an index into values. Values may be reused or unused. One point per target.",
          "properties": {
            "type": {
              "const": "match"
            },
            "values": {
              "type": "array",
              "minItems": 2,
              "maxItems": 10,
              "items": {
                "$ref": "#/$defs/text"
              }
            },
            "targets": {
              "type": "array",
              "minItems": 2,
              "maxItems": 6,
              "items": {
                "type": "object",
                "required": [
                  "text",
                  "correct"
                ],
                "additionalProperties": false,
                "properties": {
                  "text": {
                    "$ref": "#/$defs/text"
                  },
                  "correct": {
                    "type": "integer",
                    "minimum": 0
                  }
                }
              }
            }
          },
          "required": [
            "values",
            "targets"
          ]
        }
      ]
    },
    "exhibit": {
      "type": "object",
      "required": [
        "title",
        "type"
      ],
      "additionalProperties": false,
      "properties": {
        "title": {
          "type": "string"
        },
        "type": {
          "enum": [
            "html",
            "code",
            "text",
            "image"
          ]
        },
        "content": {
          "type": "string",
          "description": "For html (sanitised), code or text exhibits."
        },
        "src": {
          "type": "string",
          "pattern": "^(https://|data:image/(png|jpeg|jpg|gif|webp);base64,)",
          "description": "For image exhibits: an https URL or a base64 data URI."
        },
        "alt": {
          "type": "string",
          "description": "Alternative text for image exhibits."
        }
      },
      "allOf": [
        {
          "if": {
            "properties": {
              "type": {
                "const": "image"
              }
            }
          },
          "then": {
            "required": [
              "src"
            ]
          },
          "else": {
            "required": [
              "content"
            ]
          }
        }
      ]
    },
    "hint": {
      "type": "object",
      "required": [
        "text"
      ],
      "additionalProperties": false,
      "description": "Collapsed learning hint. Gives the concept and context needed to infer the answer WITHOUT naming the correct option, plus links to the exact documentation pages and sections.",
      "properties": {
        "text": {
          "type": "string",
          "description": "HTML. 2-5 sentences of context: the concept, how the feature behaves, the rule of thumb. Must not state or quote the correct option."
        },
        "links": {
          "type": "array",
          "maxItems": 4,
          "items": {
            "$ref": "#/$defs/learn"
          },
          "description": "Documentation pages, ideally with a #section anchor, e.g. https://learn.microsoft.com/...#section or https://docs.github.com/...#section."
        }
      }
    }
  }
}
```
