# Website Data

This folder contains website-ready starter seed data and matching JSON schemas for DCC Unreal Studio.

Seed files:

- `lessons.seed.json`: Starter lesson records for the future curriculum player.
- `assignments.seed.json`: Starter assignment records linked to lesson IDs.
- `quizzes.seed.json`: Placeholder quiz records for quiz checkpoints.

Schemas:

- `lesson.schema.json`
- `assignment.schema.json`
- `quiz.schema.json`

No `package.json` exists in this repository yet, so Phase 1 does not add a validation script. In a future app phase, add a `validate:curriculum` script that parses the seed files, validates them against these schemas, checks required lesson fields, and confirms that lesson, assignment, and quiz IDs are unique.

