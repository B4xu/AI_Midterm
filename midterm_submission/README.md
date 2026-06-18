# Program Transfer Planner — Documentation

A single‑file web application (`index.html`) that helps a student plan a transfer
from one academic program to another by showing which **completed courses**
correspond to courses in the **target program**.

- **Current program:** Computer Science (Ilia State University, School of Technology)
- **Target programs offered:** Computer Engineering · Electrical and Electronics Engineering · Mathematics
- **Tech:** one HTML file with embedded CSS and JavaScript — no external files, no frameworks.

---

## Table of Contents

1. [How to run](#how-to-run)
2. [Features mapped to requirements](#features-mapped-to-requirements)
3. [Data model](#data-model)
4. [The equivalency algorithm](#the-equivalency-algorithm)
5. [Why these design choices](#why-these-design-choices)
6. [Limitations](#limitations)
7. [Improvement Plan — Automatic Syllabus Comparison with AI](#improvement-plan--automatic-syllabus-comparison-with-ai)

---

## How to run

Just open `index.html` in any modern browser. No server, build step, or
installation is required.

```text
index.html      ← the whole application (HTML + CSS + JS embedded)
README.md       ← this documentation
```

---

## Features mapped to requirements

| # | Requirement | Where it is implemented |
|---|---|---|
| 1 | Course list table with **Course** + **Passed** columns, auto‑rendered on load, transcript courses + 5 added courses | `My Courses` card, `renderCourses()` |
| 2 | Current program name shown on screen | Purple banner, `MY_PROGRAM` |
| 3 | Dropdown with 3 target programs (all **except** my own) | `populateDropdown()` (skips `MY_PROGRAM`) |
| 4 | **Transfer** button → two‑column equivalency table, `N/A` when nothing matches, only passed courses included | `runTransfer()` + `findEquivalent()` |
| 5 | Documentation | this file |

The 5 added program courses (`added: true`) are rendered with an **“added”** tag
and are always treated as passed (`Yes`).

---

## Data model

Each course is a small object. The student's transcript lives in `myCourses`;
every target program is an array in `programs`.

```js
// A transcript course
{ code: "CS221", title: "Algorithms and Data Structures", passed: true }
//  passed:false  → shown as "No" and EXCLUDED from equivalency
//  added:true    → one of the 5 extra courses (always passed)

// A target-program course
{ code: "M180", title: "Elements of Discrete Mathematics" }
```

To adapt the app to a different transcript, you only edit the `myCourses` array —
nothing else needs to change.

---

## The equivalency algorithm

When **Transfer** is pressed, the app filters the transcript down to **passed
courses only** and runs each one through a 4‑stage pipeline. **The first stage
that produces a match wins**, which keeps results both accurate and explainable.

```text
passed course ─► 1. DIRECT  (same course code in target?)        ─► match
              ─► 2. MAPPED  (curated cross-program rule?)         ─► match
              ─► 3. FUZZY   (title token similarity ≥ 0.34?)      ─► match
              ─► 4. N/A     (nothing reasonable found)            ─► "N/A"
```

### Stage 1 — Direct match (course code identity)

The BTE programs **share a common course catalogue**: e.g. `MATH150 Calculus I`,
`CS50 Introduction to Programming`, `EE300 Computational and Statistical Methods`
appear with the **same code** in several programs. If the exact code exists in the
target program, that is the strongest possible equivalence, so it is checked first.

```js
const direct = target.find(t => t.code === course.code);
if (direct) return { ...direct, kind: "direct" };
```

### Stage 2 — Mapped match (curated rules)

Some courses are equivalent in **meaning** but have different codes/titles across
disciplines. These are encoded in a small, human‑readable rules table
(`MAP_RULES`), keyed by my course code and pointing at a title in the target
program. Examples of the reasoning applied:

| My course | Target program | Mapped to | Reasoning |
|---|---|---|---|
| `MATH150` Calculus I | Mathematics | Mathematical Analysis I | Calculus *is* the math program's analysis sequence |
| `MATH254` Linear Algebra | Mathematics | Higher Algebra I | algebra ↔ algebra |
| `EE300` Computational & Statistical Methods | Mathematics | Probability Theory & Math. Statistics I | both are the statistics course |
| `CS211` Object Oriented Programming | Computer Engineering | Procedural Programming with C | closest core programming course |
| `CS327` Computer Vision | EEE | Digital Signal Processing | vision is applied signal processing |
| `CS324` Artificial Neural Networks | EEE | Feedback Control Systems | adaptive/learning systems analogue |

### Stage 3 — Fuzzy match (title similarity)

If no rule applies, the app compares **course titles** by their meaningful words.
Each title is normalized (lower‑cased, punctuation removed, Roman numerals and
generic “stop‑words” like *introduction, theory, basics* dropped), then compared
with the **Jaccard similarity** of the remaining word sets:

```js
function jaccard(a, b){           // |A ∩ B| / |A ∪ B|
  const A = new Set(a), B = new Set(b);
  let inter = 0; A.forEach(x => { if (B.has(x)) inter++; });
  return inter / (A.size + B.size - inter);
}
```

The target course with the highest score wins **only if** the score is at least
`0.34` (a deliberately conservative threshold). Fuzzy matches are shown with their
similarity percentage (e.g. `~50%`) so the user knows they are approximate.

### Stage 4 — N/A

If nothing clears the threshold, the second column shows **`N/A`** — meaning the
passed course has no reasonable counterpart in the target program (e.g. a
discipline‑specific course like *Cyberlaw and Ethics* when transferring to
*Mathematics*).

### Output

Every row is colour‑coded by match type (direct / mapped / fuzzy / N/A) with a
legend, and a one‑line summary reports how many of the passed courses found an
equivalent.

---

## Why these design choices

- **Code‑first, then rules, then fuzzy** mirrors how a real credit‑transfer
  committee thinks: identical course → known equivalent → “looks similar” →
  reject. Cheap, exact checks run before fuzzy guesses.
- **Stop‑word removal + Jaccard** is intentionally simple and transparent: there
  are no hidden weights, so any result can be explained by pointing at the shared
  words. Roman numerals are stripped so *Calculus II* and *Calculus III* don't
  accidentally look more similar to each other than to the right target.
- **Conservative threshold (0.34)** prefers an honest `N/A` over a misleading
  match — the assignment values *reasonable* decisions over forced ones.

---

## Limitations

- Equivalency is **heuristic**, based only on **course titles and codes**, not on
  actual learning outcomes or ECTS credits.
- Title‑similarity can miss synonyms (“Networks” vs “Telecommunications”) or
  over‑match on a shared generic word — which is exactly the gap the improvement
  plan below is designed to close.

---

## Improvement Plan — Automatic Syllabus Comparison with AI

> This final chapter is dedicated entirely to future improvement. The current
> tool compares **titles**; the next generation should compare the **actual
> content of the syllabi** and decide equivalency automatically. The key idea is
> to let **AI read and understand the syllabi** the way a credit‑transfer
> committee would, and produce the equivalency table as output.

### Goal

Given two programs, automatically ingest the **full syllabus of every course**
(topics, learning outcomes, ECTS, prerequisites, assessment) and output an
equivalency table: for each passed course in the source program, the best‑matching
target course **with a justification and a confidence score**.

### Proposed pipeline

```text
┌─────────────┐   ┌──────────────┐   ┌──────────────┐   ┌───────────────┐   ┌────────────┐
│ 1. INGEST   │ → │ 2. STRUCTURE │ → │ 3. EMBED     │ → │ 4. MATCH      │ → │ 5. VERIFY  │
│ load PDFs / │   │ AI extracts  │   │ vector       │   │ similarity +  │   │ AI explains│
│ DOCX syllabi│   │ outcomes,    │   │ embeddings   │   │ shortlist     │   │ + scores + │
│             │   │ topics, ECTS │   │ per course   │   │ candidates    │   │ table out  │
└─────────────┘   └──────────────┘   └──────────────┘   └───────────────┘   └────────────┘
```

#### Step 1 — Ingest the syllabi
Download each program's syllabus documents (the BTE site publishes course
catalogues and curricula as PDF/DOCX/XLSX). Extract raw text with a PDF/-DOCX
parser; OCR scanned pages if needed.

#### Step 2 — Structure with AI (information extraction)
Send each syllabus to a Large Language Model with a strict schema so the messy
document becomes clean, comparable JSON:

```json
{
  "code": "CS221",
  "title": "Algorithms and Data Structures",
  "ects": 6,
  "prerequisites": ["CS50"],
  "learning_outcomes": ["analyze asymptotic complexity", "implement trees, graphs, hashing"],
  "topics": ["sorting", "dynamic programming", "graph traversal"],
  "assessment": {"exam": 50, "project": 30, "quizzes": 20}
}
```

This is where AI shines: it normalizes wildly different syllabus formats into one
structure, and rephrases outcomes into comparable language.

#### Step 3 — Embed each course
Convert each structured course (mainly its outcomes + topics) into a numeric
**embedding vector** using an embedding model. Two courses that teach the same
material end up close together in vector space, **even if the wording differs**
(“Networks” ≈ “Data Communications”). Store vectors in a vector index.

#### Step 4 — Match (retrieve candidates)
For each passed source course, compute **cosine similarity** against all target
courses and shortlist the top‑k candidates. This replaces the current Jaccard
title test with a semantic, content‑based comparison.

```text
score(a, b) = cosine(embed(a), embed(b))
candidates  = top-k target courses by score, filtered by |ects_a - ects_b| ≤ 2
```

#### Step 5 — Verify and justify with AI
Hand each (source course, top candidate) pair back to the LLM with both
structured syllabi and ask it to **decide and explain**:

```text
Prompt: "Here is course A and candidate B (outcomes, topics, ECTS).
Are they equivalent for credit transfer? Answer with:
 - verdict: EQUIVALENT / PARTIAL / NOT_EQUIVALENT
 - confidence: 0–100
 - one-sentence justification citing overlapping outcomes."
```

The LLM's verdict + confidence becomes the second column of the equivalency
table, with a human‑readable reason — far richer than today's `direct/mapped/fuzzy`
tags.

### How AI helps at each stage

| Stage | What AI contributes |
|---|---|
| Structure | Turns inconsistent PDFs into a uniform outcome/topic schema |
| Embed | Captures **meaning**, so different wording for the same content still matches |
| Verify | Produces a defensible verdict, confidence, and justification a committee can audit |

### Expected benefits

- **Content‑based, not title‑based** → fewer false `N/A`s and fewer over‑matches.
- **Explainable** → every equivalence comes with the outcomes that justify it.
- **Scalable** → adding a new program is just “drop in its syllabi”; no manual
  rules table to maintain.
- **Credit‑aware** → ECTS filtering prevents matching a 6‑ECTS course to a 2‑ECTS one.

### Risks & mitigations

- *LLM hallucination* → require the model to cite specific overlapping outcomes,
  and keep a human in the loop for `PARTIAL`/low‑confidence cases.
- *Cost/latency* → embeddings are cheap and cached; the expensive verify step runs
  only on the shortlisted top‑k pairs, not on every pair.

In short, the current app proves the **workflow and UI**; the AI‑powered syllabus
comparison would replace the title heuristic with genuine semantic understanding,
turning a planning aid into a decision‑grade tool.
