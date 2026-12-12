---
name: tiger-implement
description: Execute code and documentation tasks after approval of a complete file-change proposal, recording verified completion and blockers in tasks.md.
disable-model-invocation: true
---

# Tiger Implement

Follow the [Tiger workflow](../_shared/tiger-workflow.md) and [documentation layout](../_shared/tiger-docs-layout.md). Scope comes from the selected `tasks.md` and sibling `spec.md`. Update only progress and verification records in the task document. Do not invoke earlier stages automatically. Implementation approval grants no permission to commit, push or deploy.

## Prepare

- Identify all unfinished tasks, prerequisites, checks and observable completion criteria. Report discrepancies in earlier completion claims without changing them. If no tasks remain, report and stop.
- Check for missing or circular dependencies, including documentation of new behavior that must wait for verified implementation. Resolve task-definition issues outside this skill before proposing changes.
- Map all unfinished work to changes and checks. For verification-only work, state that no product files need changes, propose the checks and later record results under the original IDs.

## Implementation proposal

Present the full proposal in the user's language under the shared approval rules. Include all affected files except `tasks.md`. Its progress updates are covered. Do not reproduce the task list.

Repeat the category block for each affected area only. Group tests, configuration, manifests and lockfiles with their area. Separate migrations and cross-module shared files into their own categories. Include generated files, documentation index and convention changes where applicable.

List each file once by repository-relative path without wildcards. Explain changes and cross-area effects in one or two sentences. For deletions account for removed responsibilities. For moves show both paths and reference repairs. Show only additions and necessary parents in the tree. State None for absent actions, keeping subsection headings and omitting empty tables or trees.

````markdown
## Implementation proposal: <change name>

Goal: <observable behavior>

### <Category>

#### Modified and deleted files

| Action | File path | Change description |
|---|---|---|
| Modify | <path> | <what and why> |
| Delete | <path> | <why and where responsibilities go> |

#### New files

```text
<directory>/
`-- <new file>
```

| File path | Responsibility and new contents |
|---|---|
| <full repository-relative path> | <description> |

#### Verification

<planned checks, passing criteria and environment constraints>

### Overall verification

<integration checks and passing criteria, or None>

### Approval

Necessary file adjustments within the original tasks will be explained in the final report. New requirements and task redefinition are excluded.

Do you approve this complete implementation proposal?
````

Omit Approval in automatic mode.

## Execute and verify

1. Follow dependency order and project conventions, using documented target behavior as the acceptance baseline. Necessary file additions, edits and deletions within the original tasks need no further approval. Track deviations and reasons. Block affected work if it requires new scope or changes to task definitions, dependencies or acceptance.
2. Verify each task against its own criteria. For documentation, check required content, removal of superseded rules, links, sections and planned index or convention updates against final paths.
3. Immediately record checks and observed outcomes under the task ID in the document language, updating notes in place and preserving useful history. Check off only after recording evidence for every criterion. Reference separately assigned device checks by task ID.
4. Try to resolve failures within scope. Leave failed or unverified tasks unchecked and record blockers, partial work and remaining checks. Skip blocked dependents and continue independent tasks. Stop retrying when all remaining work is blocked.
5. Run applicable integration checks once dependencies are assembled. Correct completion claims made this run if invalidated, recording the failure. Report conflicts with earlier history without changing it.

## Report

Link `tasks.md` and summarize completed and pending IDs, partial work, blockers and required inputs or environment changes. Distinguish passed, failed and unavailable checks. Report actual file changes and explain deviations from the proposal. Return results to the caller and stop.
