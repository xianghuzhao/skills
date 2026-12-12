---
name: tiger-tasks
description: Turn a selected change specification into approved code and documentation tasks, preserving task IDs and progress when updating tasks.md.
disable-model-invocation: true
---

# Tiger Tasks

Follow the [Tiger workflow](../_shared/tiger-workflow.md) and [documentation layout](../_shared/tiger-docs-layout.md). Select `spec.md` and write only its sibling `tasks.md`. Leave execution and progress updates to Tiger Implement.

## Decompose

- Compare documented targets with actual code and docs. Resolve technical choices affecting task boundaries, dependencies or acceptance. Leave routine coding choices to implementation.
- Group work into independently verifiable capabilities, spanning layers as needed. Cover every requirement and acceptance criterion, including required migrations, compatibility, integration checks and remaining documentation or index gaps.
- Order tasks by prerequisite ID without missing or circular dependencies. Documentation of new behavior depends on verified implementation. Documentation-only work may stand alone. Check content, superseded rules, links and section references.
- For requirements already met, cite evidence in coverage notes. Add verification work if evidence is insufficient. Retain applicable unchecked tasks even if implementation appears complete. If every criterion is proven and no applicable unchecked tasks remain, report the evidence and stop without creating an empty list.

## Task document

Use the project's documentation language and style. Begin with a relative spec link and brief goal. Include confirmed technical decisions and rationale only where needed.

Use this block per task, translating labels. Name affected code areas or documents and give enough detail to execute. Use inspected paths and commands when available and identify proposed additions. Pair each check with its observable passing result. Give separate implementation and device verification tasks independent completion criteria.

```markdown
- [ ] T001 Export filtered invoices
  - Source: [Export criteria](./spec.md#export-criteria)
  - Scope and approach: Reuse the invoice query filters for CSV export.
  - Dependencies: None
  - Verify: Filter by customer and confirm exported rows match the query results.
  - Execution record:
```

End with concise coverage notes mapping requirements and acceptance criteria to task IDs or existing evidence.

## Maintain existing tasks

- Update in place, preserving applicable IDs, checkboxes, useful notes and unrelated content. Allocate new unchecked IDs above the previous maximum using the existing convention. Never reuse retired IDs within an update.
- Clarify inconsistent completion claims with the user. Preserve completed history and link any rework as a new unchecked follow-up.
- Repair dependencies and coverage when retiring or replacing tasks. Exclude unrelated cleanup.

## Propose, save and hand off

1. Show the exact target path and full proposed Markdown including coverage. For updates, distinguish retained, changed, added, removed and replaced tasks, explaining each removal or replacement. Apply shared proposal rules to the entire change.
2. Write that same body. Reopen and compare against the proposal and spec. Restore omitted details and verify coverage, IDs, dependencies, completion states and relative links.
3. Report path, changes, dependency order and document checks separately from implementation verification. Follow the shared handoff to [Tiger Implement](../tiger-implement/SKILL.md) with the verified `tasks.md`.
