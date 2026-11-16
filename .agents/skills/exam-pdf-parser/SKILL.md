---
name: exam-pdf-parser
description: >-
  Parses 10th Maths exam paper PDFs (Public, Quarterly, Half-Yearly, PTA, Revision, Midterm)
  into standardized bilingual English and Tamil MCQs (choose-the-best), categorizes them into
  the 8 Class 10 Maths chapters, formats choices and answers, verifies mathematical correctness,
  translates between Tamil and English, and writes sequentially numbered question files under
  questions/maths/<chapter>/ following Gurukulams Design System.
---

# 10th Maths Exam PDF Parser Skill

Parses scanned, printed, or digital Class 10 Mathematics exam-paper PDFs (such as Tamil Nadu Board Public, Quarterly, Half-Yearly, PTA 15-Sets, or District Question Papers) into standardized bilingual (English + Tamil) multiple-choice questions (MCQs) for the `10th-maths_questions` repository.

---

## 1. Repository Layout & Chapter Mapping

This repository is a standalone question bank dedicated exclusively to **Tamil Nadu State Board Class 10 Mathematics**. All questions are stored as individual markdown files under `questions/maths/<chapter>/`.

### The 8 Maths Chapters:

| # | Chapter Directory Slug | English Chapter Title | Tamil Chapter Title (தமிழ் பாடம்) |
|---|---|---|---|
| 1 | `relations-and-functions` | Relations and Functions | உறவுகளும் சார்புகளும் |
| 2 | `numbers-and-sequences` | Numbers and Sequences | எண்களும் தொடர்வரிசைகளும் |
| 3 | `algebra` | Algebra | இயற்கணிதம் |
| 4 | `geometry` | Geometry | வடிவியல் |
| 5 | `coordinate-geometry` | Coordinate Geometry | ஆயத்தொலை வடிவியல் |
| 6 | `trigonometry` | Trigonometry | முக்கோணவியல் |
| 7 | `mensuration` | Mensuration | அளவியல் |
| 8 | `statistics-and-probability` | Statistics and Probability | புள்ளியியலும் நிகழ்தகவும் |

---

## 2. Markdown Syntax & Gurukulams Design System Standards

The question files adhere strictly to the **`choose-the-best`** multiple-choice assessment standard from the **Gurukulams Design System**.

### Question File Format:

```markdown
---
tags:
  - public
  - <exam-type>
  - '<year>'
  - 1-marks
choices:
  - <distractor 1>
  - <distractor 2>
  - <distractor 3>
answers:
  - <correct answer>
---

## <Clean question statement without leading question number>

---

#### <Factual, truth-based step-by-step mathematical derivation>
```

### Mandatory Rules for Questions:

1. **Strictly 1-Mark MCQs Only**:
   - Only multiple-choice questions with 4 distinct options belong in this question bank.
   - 2-mark short answers, 5-mark long answers, and 8-mark graph/geometry problems belong in the textbook docs repo (`10th-maths`), NOT here.
2. **`choices:` contains only the 3 incorrect options (distractors)**.
3. **`answers:` contains the single correct option**.
4. **Strip all option identifiers**:
   - Completely remove prefixes like `(a)`, `(b)`, `(c)`, `(d)`, `(A)`, `(B)`, `(C)`, `(D)`, `(1)`, `(2)`, `(3)`, `(4)`, `(i)`, `(ii)`, `(அ)`, `(ஆ)`, `(இ)`, `(ஈ)`.
   - Only retain the pure mathematical expression or statement.
5. **Headings & Structure**:
   - Level 2 heading `## ` for the question statement.
   - Exactly one horizontal rule `---` separating the question and explanation.
   - Level 4 heading `#### ` for the step-by-step derivation.
6. **KaTeX & LaTeX Rendering Rules**:
   - Wrap inline math in `$ ... $` and display math in `$$ ... $$`.
   - **Crucial**: In Markdown text bodies, write matrix row breaks as `\\\\` (e.g. `\begin{pmatrix}1&2\\\\3&4\end{pmatrix}`) so that markdown unescaping does not reduce them to an invalid single `\`.
   - Use `\left\lbrace` / `\right\rbrace` instead of `\left\{` / `\right\}` in markdown text to prevent markdown from stripping the curly braces.
7. **Bilingual Pairing (1:1 Parity)**:
   - For every question number `<n>`, generate both:
     - English: `questions/maths/<chapter>/<n>.md`
     - Tamil: `questions/maths/<chapter>/<n>_ta.md`
   - Both files must share the exact same integer `<n>`, identical `tags:`, and identical answer key correspondence.

---

## 3. Sequential Question Numbering Workflow

To maintain clean sequential IDs without collisions:

1. **Determine the Next Integer**:
   Run the helper script from the repository root:
   ```bash
   python3 scripts/next_question_number.py questions/maths/<chapter-folder>
   # Example:
   python3 scripts/next_question_number.py questions/maths/algebra
   ```
2. **Assign Number**:
   - If the script outputs `28`, create:
     - English: `questions/maths/algebra/28.md`
     - Tamil: `questions/maths/algebra/28_ta.md`
3. **Never Overwrite or Renumber**:
   - Existing question files must NEVER be overwritten or re-ordered. Always append sequentially.

---

## 4. Ambiguity Protocol (Always Ask Before Proceeding)

If any ambiguity occurs, **STOP and ask the user for confirmation**:

1. **Missing or Incomplete Paper Metadata**:
   - If the PDF header does not clearly state the year, exam type (Quarterly, Half-Yearly, Public), or medium.
2. **Ambiguous Chapter Placement**:
   - If a question touches multiple chapters (e.g. linear systems vs matrices, or coordinate geometry vs trigonometry).
3. **Mathematical / Typographical Defects in Paper**:
   - If an exam question has a printing mistake, missing variable, or wrong options, flag it, derive the correct solution, and confirm with the user.

---

## 5. End-to-End Execution Flow

```mermaid
flowchart TD
    A["Receive Exam PDF (e.g. 10th Maths PTA Set 6)"] --> B{"Metadata Clear? (Year, Exam Type)"}
    B -- No --> C["Ask User for Clarification"]
    B -- Yes --> D["Isolate Part I: 1-Mark MCQs"]
    C --> D
    D --> E["Transcribe Question, 4 Options & Correct Answer"]
    E --> F["Assign Chapter (1 of 8 Maths Chapters)"]
    F --> G{"Ambiguous Chapter?"}
    G -- Yes --> H["Ask User for Chapter Assignment"]
    G -- No --> I["Solve Mathematically & Verify"]
    H --> I
    I --> J["Translate to Complementary Language (TM <-> EN)"]
    J --> K["Format Options (3 in choices, 1 in answers, strip letters)"]
    K --> L["Run scripts/next_question_number.py questions/maths/<chapter>"]
    L --> M["Write <n>.md (English) and <n>_ta.md (Tamil)"]
    M --> N["Sanity Check: Frontmatter, Tags, KaTeX Math, 1:1 Parity"]
    N --> O["Report Added Questions Summary to User"]
```
