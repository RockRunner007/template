# Evals

Checks on the quality of AI output. Unit tests show that the code runs; evals show that the answers are still good. Delete this folder if your project doesn't call a model.

## Cases

Keep cases as JSON Lines, one per line. [cases.example.jsonl](cases.example.jsonl) shows the format:

| Field | Meaning |
|-------|---------|
| `id` | Stable name for the case |
| `input` | What the user or system sends |
| `must_include` | Text the answer has to contain |
| `must_not_include` | Text the answer must never contain |
| `criteria` | What a good answer looks like, for a human or model grader |

Start with 10 to 20 cases: common requests, edge cases, requests the feature should decline, and prompt injection attempts. Add a case for every bad answer found in production, with personal data removed.

## Running

This template doesn't include a runner. Write a small script for your stack that sends each `input` through your real prompt and code, checks the text fields, and reports the pass rate.

- Run the evals whenever a prompt, model, tool or retrieval source changes.
- Compare against the last accepted pass rate, and record the model and prompt version with each result.
- Model output varies, so run important cases several times.
- Runs cost money and need an API key. In CI, run them manually or only when AI files change, and never expose the key to pull requests from forks.
