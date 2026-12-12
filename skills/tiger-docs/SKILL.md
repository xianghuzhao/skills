---
name: tiger-docs
description: Resolve project decisions, write target behavior to docs/, and capture scoped acceptance criteria in a development specification.
disable-model-invocation: true
---

# Tiger Docs

Read the [documentation layout](../_shared/tiger-docs-layout.md) and [Tiger workflow](../_shared/tiger-workflow.md) first. Write only to `docs/` and this run's `spec.md`, except for the root index migration below. Record even trivial implementation gaps in the spec. Leave code and tasks untouched.

## Confirm the change

1. Inspect current behavior and any explicitly continued work item. Invoke `grilling` with findings and settled requirements to resolve target behavior, delivery scope and acceptance criteria.
2. After the user confirms the conclusions, ask them to choose automatic execution, step-by-step confirmation or documentation only. Wait before writing.
3. In Plan mode, prepare the behavior, data rules and acceptance sections as ready-to-save spec text, including known gaps and authoritative references. End the plan with the chosen mode and execution instructions outside that text. On execution, update docs, save and verify the spec, then follow the selected mode below.

## Write and verify

- Update authoritative topics in the project's documentation language. Replace superseded rules, align terminology, repair references and update the index. Migrate any root `AGENTS.md` file-by-file documentation index to `docs/README.md`, leaving a general description and index link in its place. Preserve unrelated guidance.
- Write one `dev-docs/<number>-<kebab-case-description>/spec.md` for all requirements, separating independently deliverable goals into sections. Continue only an explicitly identified spec. Otherwise use the highest global directory number plus one, starting at 0001 with at least four digits. Recheck paths before writing and preserve siblings.
- Include goals, scope, actual gaps, observable acceptance criteria and relative links to authoritative sections. When a confirmed plan exists, copy its spec text verbatim from the plan, adapting only headings, paths and links. Exclude session logistics.
- Reopen the spec and compare with the confirmed plan or conclusions. Restore any missing examples, fields, ordering, boundaries, invariants and verification setup. Keep each scenario's trigger, action and observable outcome independently identifiable, including distinct outcomes for one requirement.
- Verify coverage, index and affected links. Report saved paths and remaining gaps. Stop for documentation only. Otherwise follow the shared handoff to [Tiger Tasks](../tiger-tasks/SKILL.md) with the spec.
