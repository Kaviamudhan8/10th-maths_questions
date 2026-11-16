# Agent Project Instructions: 10th Maths Question Bank

This repository (`10th-maths_questions`) is a dedicated question bank for **Tamil Nadu State Board Class 10 Mathematics**.
It follows the **Gurukulams Design System** (`choose-the-best` format) and stores interactive practice MCQs.

---

## 1. Skill Available

Use the **`exam-pdf-parser`** skill whenever parsing exam papers, PTA model sets, or PDF question banks into this repository:
- Antigravity / Gemini / Agent Skill: `.agents/skills/exam-pdf-parser/SKILL.md`
- Claude Code Skill: `.claude/skills/exam-pdf-parser/SKILL.md`

---

## 2. Directory Layout & Chapters

All questions are located under `questions/maths/<chapter>/`:

1. `relations-and-functions` - உறவுகளும் சார்புகளும்
2. `numbers-and-sequences` - எண்களும் தொடர்வரிசைகளும்
3. `algebra` - இயற்கணிதம்
4. `geometry` - வடிவியல்
5. `coordinate-geometry` - ஆயத்தொலை வடிவியல்
6. `trigonometry` - முக்கோணவியல்
7. `mensuration` - அளவியல்
8. `statistics-and-probability` - புள்ளியியலும் நிகழ்தகவும்

For each question number `<n>`, two files MUST be created:
- English: `questions/maths/<chapter>/<n>.md`
- Tamil: `questions/maths/<chapter>/<n>_ta.md`

---

## 3. Standard Output Schema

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

## <Clean question text without leading numbers>

---

#### <Factual, truth-based step-by-step mathematical derivation>
```

---

## 4. Key Rules

1. **MCQ Only**: Only 1-mark multiple choice questions with 4 options belong here.
2. **Options Separation**: Exactly 3 distractors under `choices:`, 1 correct answer under `answers:`.
3. **Strip Option Letters**: Remove `(a)`, `(b)`, `(A)`, `(B)`, `(அ)`, `(ஆ)` prefixes completely.
4. **KaTeX Syntax**: Use `\\\\` for matrix row breaks in markdown bodies; use `\left\lbrace` / `\right\rbrace` instead of `\left\{` / `\right\}` in markdown text to prevent markdown unescaping.
5. **Next Question Number**: Run `python3 scripts/next_question_number.py questions/maths/<chapter>` to find the next sequential integer. Never overwrite or renumber existing questions.
6. **Bilingual Parity**: English and Tamil files must share the exact same integer `<n>`, identical `tags:`, and 1:1 answer correspondence.
