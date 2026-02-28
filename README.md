# Learning Pipeline Skillset

This repository packages the `learning-pipeline` skill and its required dependencies.

## Included skills

- `learning-pipeline`
- `research-workflow`
- `research` (optional web-research enhancer used by the pipeline)
- `curriculum-design`
- `curriculum-develop-content`
- `study-notes-creator`

## Structure

Common skills-repository layout:

- `skills/.curated/<skill-name>/SKILL.md`

Included tree:

```text
skills/
└── .curated/
    ├── learning-pipeline/
    ├── research-workflow/
    ├── research/
    ├── curriculum-design/
    ├── curriculum-develop-content/
    └── study-notes-creator/
```

## Quick start

1. Copy desired folders from `skills/.curated/` into your Codex skills directory.
2. Restart Codex to reload installed skills.

## Git setup

The repository is initialized locally. To publish it:

```bash
git remote add origin <your-remote-url>
git add .
git commit -m "Initialize learning pipeline skillset"
git push -u origin main
```
