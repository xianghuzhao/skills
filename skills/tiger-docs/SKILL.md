---
name: tiger-docs
description: Resolve project decisions, write target behavior to docs/, and capture scoped acceptance criteria in a development specification.
disable-model-invocation: true
---

# Tiger Docs

Throughout this skill, write only to `docs/` and this run's `spec.md`. When migrating an existing documentation index from the root `AGENTS.md`, edit only the corresponding index content there. Treat all other files, including product code, tests, configuration and `tasks.md`, as read-only.

Record implementation gaps and observable acceptance criteria in the relevant `spec.md`, even when the fix is obvious or takes only one line. Leave implementation for a later stage.

Read the [Tiger documentation layout](../_shared/tiger-docs-layout.md) before locating or updating project documents.

## Workflow

1. Read applicable project instructions, existing docs, related code and any explicitly continued work item. Establish current behavior through inspection. Treat explicit requirements as settled.
2. Invoke the `grilling` skill with the project findings and explicit requirements to resolve target behavior, delivery scope and acceptance criteria.
3. After the user confirms the interview conclusions and before writing any files, ask them to choose automatic execution, step-by-step confirmation, or documentation only. Wait for their choice.
4. In all three modes, update the relevant topic sections in the project's documentation language. Replace superseded rules, maintain terminology and repair affected references. Update the documentation index according to the shared layout. Migrate an existing root AGENTS.md file-by-file index there. Keep a general description and index link in the root instructions, preserving unrelated guidance.
5. Write one concise `dev-docs/<number>-<kebab-case-description>/spec.md` covering every requirement in this run. Give unrelated or independently deliverable goals separate sections within that file. Record the goal, scope, actual gaps and observable acceptance criteria with relative links to the authoritative sections. Continue an existing spec only when explicitly identified; otherwise allocate the next global number after the highest existing directory, starting at 0001 and using at least four digits. Recheck paths before writing. Preserve sibling files.
6. Verify requirement coverage, the index and affected links. Report saved paths and remaining gaps. Continue according to the selected mode.
   - **Automatic execution**. Immediately read the full [Tiger Tasks instructions](../tiger-tasks/SKILL.md) and pass the exact spec path and automatic mode. Carry that mode through task decomposition, implementation and verification without pausing for review. Record evidence for already-satisfied requirements. On a blocker, continue known independent work and report verification evidence, skipped work and outstanding decisions. Report any unreadable downstream instructions with their path.
   - **Step-by-step confirmation**. Ask whether to proceed with task decomposition. On confirmation, follow the full Tiger Tasks instructions with the exact spec path and retain the downstream approval steps. If the instructions are unreadable, report their path and stop.
   - **Documentation only**. Finish after reporting the documentation results.
