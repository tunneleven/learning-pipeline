# Scale Variants and Worked Example

## Adapting the Pipeline by Scale

Not every learning request needs the full pipeline. Scale appropriately.

### Quick Learn (< 1 hour topic)

```
Phase 0 (2 min) -> Phase 1 (5 min) -> Phase 4 (10 min) -> Done
Skip: Phase 2, Phase 3
Output: Single study note with diagram + examples
```

### Standard Guide (1 day topic)

```
Phase 0 -> Phase 1 -> Phase 2 (light) -> Phase 3 -> Phase 4 -> Phase 5
Output: 3-5 study notes with exercises
```

### Comprehensive Course (1 week+ topic)

```
Phase 0 -> Phase 1 -> Phase 2 (full) -> Phase 3 (full) -> Phase 4 -> Phase 5
Output: Complete folder structure with 10+ notes, projects, assessments
```

### Reference Guide (ongoing)

```
Phase 0 -> Phase 1 -> Phase 4 (reference format) -> Phase 5
Skip: Phase 2, Phase 3
Output: Cheatsheets, quick-reference cards, lookup tables
```

## Example: Quick Invocation

User request:

`Help me learn about event-driven architecture`

Pipeline sketch:

1. Scope: Software engineers, intermediate, 1-day guide, self-study
2. Research: Core patterns, benefits, trade-offs, tooling landscape
3. Design: 4 modules - Concepts -> Patterns -> Implementation -> Trade-offs
4. Develop: Explanations, code examples, comparison tables
5. Format: Mermaid diagrams for event flows, folder with 4 concept notes
6. Review: Check all objectives covered, examples present, diagrams render

Example output tree:

```
learning-artifacts/event-driven-architecture/
├── README.md
├── concepts/
│   ├── 01-what-is-eda.md
│   ├── 02-core-patterns.md
│   ├── 03-implementation.md
│   └── 04-trade-offs.md
├── examples/
│   └── 01-worked-examples.md
├── practice/
│   └── 01-exercises.md
└── reference/
    └── cheatsheet.md
```
