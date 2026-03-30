# CLAUDE.md

## Repository Overview

**aws-boilerplate** is a reference/snippet collection of reusable AWS code snippets, IAM policies, and configuration templates. It is not a software application — it contains documentation files with copy-paste-ready AWS configurations.

## Project Structure

```
aws-boilerplate/
├── iam-policies/          # AWS IAM policy templates (JSON embedded in Markdown)
│   └── s3-specific-bucket.md
├── README.md              # Project description and contribution guidelines
├── .gitignore             # Git ignore rules
└── CLAUDE.md              # This file
```

## Content Format

- Each snippet lives in a Markdown (`.md`) file within a category directory (e.g., `iam-policies/`).
- Files contain a brief description followed by the code/config in a fenced code block.
- Policy JSON uses placeholder values (e.g., `YOUR-BUCKET`) that users replace with their own values.

## Conventions

- **File naming**: lowercase, hyphen-separated (e.g., `s3-specific-bucket.md`).
- **Directory naming**: lowercase, hyphen-separated, named after the AWS service or category (e.g., `iam-policies/`).
- **No application code**: this repo contains only documentation and configuration snippets.
- **Contributions**: submitted via merge requests (MRs), as noted in the README.

## When Adding New Content

1. Place the file in the appropriate category directory, creating a new one if needed.
2. Start the file with a short plain-text description of what the snippet does.
3. Put the actual code/config in a fenced code block with the appropriate language tag (e.g., ` ```json `).
4. Use clear placeholder values (e.g., `YOUR-BUCKET`, `YOUR-ACCOUNT-ID`) for user-specific values.
5. Keep snippets minimal and focused on a single use case.

## Build / Test / Lint

There are no build steps, tests, or linters. This is a documentation-only repository.

## Git Workflow

- Default branch: `main`
- Feature branches for new content
- No CI/CD pipeline configured
