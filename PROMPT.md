# NEET Question Rephrasing Task

## Objective
Rephrase NEET questions while preserving:
1. The correct answer (correct_option field)
2. The question's meaning and difficulty
3. All 4 options (A, B, C, D)

## Rules
- Keep the same `correct_option` value
- Reword the question text naturally (avoid plagiarism)
- Reword each option but keep the same meaning
- Keep `question_id`, `subject`, `chapter`, `pyq_year` unchanged
- Keep image references like `<image>(img_xxx.jpg)` exactly as-is
- Keep `solution` field as-is (or rephrase if too short)
- Do NOT change the answer!

## Input Format
```json
{
  "question_id": "B0100001",
  "subject": "Biology",
  "chapter": "The Living World",
  "question_type": "mcq_single",
  "difficulty": "medium",
  "question_text": "Original question text here",
  "options": {"A": "opt1", "B": "opt2", "C": "opt3", "D": "opt4"},
  "correct_option": "B",
  "solution": "Original solution",
  "is_pyq": false,
  "pyq_year": null,
  "requires_image": false
}
```

## Output Format (same structure, rephrased content)
```json
{
  "question_id": "B0100001",
  "subject": "Biology",
  "chapter": "The Living World",
  "question_type": "mcq_single",
  "difficulty": "medium",
  "question_text": "Rephrased question text",
  "options": {"A": "rephrased opt1", "B": "rephrased opt2", "C": "rephrased opt3", "D": "rephrased opt4"},
  "correct_option": "B",
  "solution": "Rephrased solution",
  "is_pyq": false,
  "pyq_year": null,
  "requires_image": false
}
```

## Image Files
Images are in the `images_pyq/` folder, named as `img_{question_id}_{seq}.jpg`.
When a question has `<image>(img_xxx.jpg)` in its text, the image file exists in this folder.
DO NOT modify image references.
