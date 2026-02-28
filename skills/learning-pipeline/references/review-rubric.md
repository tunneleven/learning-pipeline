# Skill Review Rubric (Primary + Meta-Review)

Use this rubric when reviewing `learning-pipeline` itself.

## Pass 1: Primary Review

Score and record findings by severity.

Severity levels:
- `P0` critical: broken workflow, contradictory contracts, dead-end dependency
- `P1` high: missing safety/eval contract, non-deterministic handoff
- `P2` medium: maintainability/usability issue, weak defaults
- `P3` low: wording, style, optional refinement

Required checks:
1. Trigger correctness
2. Cross-skill contract consistency
3. Phase input/output contract clarity
4. Safety and source-handling guidance
5. Quality verification and eval criteria
6. Path and naming determinism
7. Context efficiency (unnecessary bloat)

Each finding must include:
- File path + line reference
- Why it matters
- Suggested fix

## Pass 2: Meta-Review (Review the Review)

Challenge the primary review using this checklist:
1. Any unsupported claim without file evidence?
2. Any severity inflation?
3. Any major missed defect?
4. Any recommendation that is preference-only but framed as defect?
5. Any invalid or unreachable external citations?

Outcome labels:
- `validated`
- `downgraded`
- `removed`
- `new finding`

## Evidence Hygiene

- Verify every cited URL returns a valid page.
- Prefer primary sources for best-practice claims.
- If a source is inaccessible, mark as "unverified" and avoid strong claims.

## Output Template

1. Findings (ordered P0 -> P3)
2. Open assumptions/questions
3. Change plan
4. Validation status of previous findings (if meta-review)
