# Tiger workflow

## Decisions

Inspect project instructions, docs, code and workspace changes before asking. Preserve unrelated work. If scope, behavior or acceptance remains unclear in any mode, ask one decision at a time, recommend an answer and wait.

## Tasks and Implement

- Default to step-by-step. Use automatic mode only when explicitly passed by the calling Tiger skill for this work item.
- Select the work item from the request or explicit session context. Ask for ambiguous or missing sources. Never infer the latest directory or invent missing inputs.
- Read root and applicable local instructions, the full spec, existing tasks, authoritative references and relevant code. Search the documentation index and project for other applicable rules. Honor replacements approved in the spec within scope. Clarify unexplained conflicts and wait for necessary source corrections outside this stage, then reread.
- Resolve proposal decisions before writing. Display the complete stage proposal and any complete revision in chat. In step-by-step mode, request approval once for the whole proposal and wait. Earlier stages' approvals do not carry over. In automatic mode proceed immediately after display. Keep content, verification and reports identical.
- Recheck sources and workspace before editing. Reconcile intervening changes and repeat the proposal process if invalidated. For unavailable execution checks, record evidence and remaining gaps, leave affected tasks open and continue independent work.

## Handoff

After reporting, continue automatically in automatic mode. In step-by-step mode ask whether to continue and wait for confirmation. On decline, stop.

Pass the exact verified artifact path and mode. Read the destination SKILL.md fully into this conversation, fetching truncated sections in chunks. If unreadable, report its path and stop. Follow it from the beginning.
