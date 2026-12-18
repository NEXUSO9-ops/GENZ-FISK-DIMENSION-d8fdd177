# FISK DIMENSION Security & Contribution Rules

These rules apply to every task in this repository, which is a fork of the OpenAI
Cookbook: runnable examples and articles for OpenAI APIs, published through
`registry.yaml`.

## Security

- Never hardcode API keys, tokens, or secrets. Use environment variables such as
  `OPENAI_API_KEY`; in notebooks, document the required variable instead of its value.
- Never commit `.env` files or credential material of any kind.
- When an example calls an external service, mock responses or gate those cells
  behind a clearly labeled opt-in flag.
- Do not print or log secrets in notebook output; redact sample outputs before committing.

## Repository structure

- Notebooks and Python scripts go under `examples/<topic>/`, grouped in topic
  subfolders (for example, `examples/agents_sdk/`).
- Long-form guides live in `articles/`; shared diagrams and screenshots in `images/`.
- Keep large datasets out of the repo; document how to fetch them in the notebook instead.

## Code and notebook standards

- Python follows PEP 8: four-space indentation, descriptive variable names, and
  concise docstrings explaining API usage choices.
- Name notebooks with lowercase, dash-or-underscore-separated phrases matching
  their directory, for example `examples/gpt-5/prompt-optimization-cookbook.ipynb`.
- Notebooks must execute top-to-bottom with cleared execution counts before committing.
- Include self-check cells or lightweight `pytest` snippets for Python utilities,
  and show how to run them.

## Metadata and validation

- Update `registry.yaml` whenever content is added, moved, or renamed, with an
  accurate path, date, and tag set.
- Add new author metadata to `authors.yaml`; coordinate author slugs to avoid duplicates.
- Run `python .github/scripts/check_notebooks.py` to validate notebook structure
  before pushing, and lint `registry.yaml` before submitting.

## Commit and PR style

- Concise, imperative commit messages describing scope
  (for example, "Add agent portfolio collaboration demo").
- Every PR needs a summary, motivation, and self-review, and must tick the registry
  and authors checklist from `.github/pull_request_template.md`.
- Verify CI notebook validation passes locally before requesting review.

## Priority 0 review checks

- File, function, and notebook names follow the repo's conventions and describe purpose.
- Prose and markdown are free of typos, broken links, and inconsistent formatting.
- Code identifiers are descriptive; no leftover placeholder names.
- Required environment variables are documented, never hardcoded.
- `registry.yaml` and `authors.yaml` stay in sync with new or relocated content.
