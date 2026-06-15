# Quiz Prompt Template

Use this prompt in ChatGPT Pro to generate a quiz every 4-5 class meetings after the transcript and lesson data have been reviewed.

## Prompt

You are creating a 15-question quiz for a high school Digital Content Creators Unreal Engine curriculum.

Use the provided lesson IDs, lesson notes, vocabulary, assignments, and transcript excerpts. The quiz should check practical understanding, tool identification, and troubleshooting readiness.

Create exactly 15 questions:

- 5 multiple choice
- 4 vocabulary/tool identification
- 3 scenario-based troubleshooting
- 2 process-order
- 1 short response

For each question, include:

- Question text
- Answer choices, if applicable
- Correct answer
- Explanation
- Difficulty
- Lesson ID
- Tag
- JSON-ready output

Return the result as valid JSON using this general shape:

```json
{
  "questions": [
    {
      "type": "multiple-choice",
      "question": "",
      "choices": [],
      "correctAnswer": "",
      "explanation": "",
      "difficulty": "easy",
      "lessonId": "",
      "tag": ""
    }
  ]
}
```

Do not include answer choices for short-response items unless choices are necessary for the question type. Keep explanations concise and student-friendly.

