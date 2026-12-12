# Skills

Custom skills collection. Mainly for my personal use.

## Setup

Link the `skills` directory to your AI tool's skill location:

**Claude Code:**
```bash
ln -s "$(pwd)/skills" ~/.claude/skills
```

**Shared skills directory (Codex and [OpenCode](https://opencode.ai/docs/skills))**

`mine` groups this collection under `~/.agents/skills`.

```bash
mkdir -p ~/.agents/skills
ln -s "$(pwd)/skills" ~/.agents/skills/mine
```

## Skills

| Skill | Description |
|-------|-------------|
| [cargo-toml-file](skills/cargo-toml-file/) | Safely add, remove, or edit Cargo.toml dependencies |
| [code-simplification](skills/code-simplification/) | Simplify working code without changing behavior |
| [frontend-design](skills/frontend-design/) | Build and style distinctive, production-grade web interfaces |
| [frontend-project](skills/frontend-project/) | Choose frontend tooling and build, refactor, test, and review web applications using personal stack defaults |
| [python-command](skills/python-command/) | Run Python scripts and manage packages with uv |
| [python-dependency](skills/python-dependency/) | Manage Python dependencies in `pyproject.toml` with uv |
| [python-project](skills/python-project/) | Build, refactor, test, and review Python application projects |
| [rust-best-practices](skills/rust-best-practices/) | Develop Rust applications with async I/O, personal stack defaults, workspace conventions, and focused validation |
| [text-readability](skills/text-readability/) | Use line breaks and blank lines in code, configuration, and prose kept for future readers |
| [tiger-align-docs](skills/tiger-align-docs/) | Compare documented and implemented behavior in both directions and collect resolution decisions; explicit invocation only |
| [tiger-docs](skills/tiger-docs/) | Choose automatic development, step-by-step confirmation, or documentation only before updating docs/ and writing one spec per run; explicit invocation only |
| [tiger-implement](skills/tiger-implement/) | Execute code and documentation tasks after approval of a complete file-change proposal, recording verified results and blockers; explicit invocation only |
| [tiger-tasks](skills/tiger-tasks/) | Turn a specification into approved code and documentation tasks with verification dependencies, preserving task IDs and progress, then offer implementation; explicit invocation only |

## External Skill Collections

| Repository | When to use it |
|------------|----------------|
| [mattpocock/skills](https://github.com/mattpocock/skills) | Clarify requirements, diagnose bugs, practice test-driven development, and review code changes. |
| [openai/skills](https://github.com/openai/skills) | Browse the Codex skills catalog or find tools for creating and installing skills. |
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Look up modern web platform guidance and build Chrome extensions. |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Review React and Next.js performance and check interfaces against web design guidelines. |
| [anthropics/skills](https://github.com/anthropics/skills) | Find examples for building MCP servers, testing web apps, and writing skills. |

## Contributor Notes

See [AGENTS.md](AGENTS.md) for repository guidelines, validation commands, and agent-specific instructions.
