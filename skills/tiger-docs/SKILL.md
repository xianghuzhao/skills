---
name: tiger-docs
description: Resolve project decisions, write target behavior to docs/, and capture scoped acceptance criteria in a development specification.
disable-model-invocation: true
---

# Tiger Docs

Throughout this skill, write only to `docs/` and each current work item's `spec.md`. When migrating an existing documentation index from the root `AGENTS.md`, edit only the corresponding index content there. Treat all other files, including product code, tests, configuration and `tasks.md`, as read-only.

Record implementation gaps and observable acceptance criteria in the relevant `spec.md`, even when the fix is obvious or takes only one line. Leave implementation for a later stage.

Read the [Tiger documentation layout](../_shared/tiger-docs-layout.md) before locating or updating project documents.

## Workflow

1. Read applicable project instructions, existing docs, related code and any explicitly continued work item. Establish current behavior through inspection. Treat explicit requirements as settled.
2. Invoke the `grilling` skill with the project findings and explicit requirements to resolve target behavior, delivery scope and acceptance criteria. During the interview, group changes by delivery goal. Split specifications only when each outcome is useful independently, can ship if the other is postponed or cancelled, and can pass its own acceptance checks independently. Frontend, backend and tests for one login capability belong together. Ask when joint delivery is unclear.
3. Once the user confirms the interview conclusions, update the relevant topic sections in the project's documentation language. Replace superseded rules, maintain terminology and repair affected references. Update the documentation index according to the shared layout. Migrate an existing root AGENTS.md file-by-file index there. Keep a general description and index link in the root instructions, preserving unrelated guidance.
4. Write a concise `dev-docs/<number>-<kebab-case-description>/spec.md` for each work item. Record the goal, scope, actual gaps and observable acceptance criteria with relative links to the authoritative sections. Continue an existing spec only when explicitly identified; otherwise allocate the next global number after the highest existing directory, starting at 0001 and using at least four digits. Recheck paths before writing. Preserve sibling files.
5. Verify requirement coverage, the index and affected links. Report saved paths and remaining gaps. List this run's specifications in work-item order with their IDs and goals, including documentation-only items. Offer three choices: run all listed specifications automatically, continue with step-by-step confirmation, or finish here.
   - In automatic mode, keep the listed paths as an ordered queue. For each specification, read the full [Tiger Tasks instructions](../tiger-tasks/SKILL.md) and pass automatic mode and the exact spec.md path. Wait for decomposition, implementation and verification of that item to return before decomposing the next against the updated workspace. Carry automatic mode through every handoff without asking again.
   - Record evidence for already-satisfied items. On a blocker, continue only work known to be independent and record dependent or uncertain items as skipped. If downstream instructions are unreadable, record the path as a blocker. Finish with results by specification, verification evidence, skipped work and outstanding decisions.
   - In step-by-step mode, keep the original continuation flow. A selection identifies the specification. If the user simply agrees and several are listed, ask which one to use. Read and follow the full Tiger Tasks instructions for that specification. Report unreadable instructions and stop. If the user chooses to finish, stop after reporting the saved paths.
