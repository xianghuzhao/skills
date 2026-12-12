---
name: frontend-project
description: Use for frontend tooling and framework choices or when setting up, developing, debugging, testing, refactoring, or reviewing web applications and sites. Leave purely visual design to frontend-design.
---

# Frontend Project Development

## Start with the Project

- Follow explicit user requirements first, then repository conventions.
  Check manifests, lockfiles, scripts, and CI before applying defaults.
- For selection questions, give a first choice and explain when it changes.
  Add dependencies only as needed, using the project's package manager.
  Preserve established tools and frameworks unless migration is requested.

## Default Stack

| Need | First choice | When to use it |
|------|--------------|----------------|
| Language | TypeScript with `strict` | New application code |
| Runtime and packages | Node.js LTS and pnpm | New projects requiring a toolchain |
| Interactive web app | React and Vite | Dashboards, tools, and client-rendered products |
| Server rendering or full-stack React | Next.js | Pages need request-time rendering or integrated server logic |
| Content site | Astro | Blogs, documentation, and marketing sites |
| Simple static page | HTML and CSS | Add native JavaScript only for interactions that need it |
| Formatting and linting | Oxfmt and Oxlint | Keep format checks, lint, and type checks separate |
| Styling | Tailwind CSS | Use CSS Modules for complex local styles |
| UI components | shadcn/ui | A customizable React component set is useful |
| Client routing | React Router | A React SPA needs multiple routes |
| HTTP | `fetch` | Simple requests without shared cache management |
| Server state | TanStack Query | Shared caching, invalidation, or retries |
| Client state | React state and reducers | Use Zustand for complex state shared across distant components |
| Forms | Native form controls and FormData | Use React Hook Form for complex forms |
| Runtime validation | Zod | Validate external payloads and structured form input |
| Unit and component tests | Vitest and React Testing Library | Logic and observable component behavior |
| End-to-end tests | Playwright | Critical user journeys across pages or services |

Prefer a framework's existing routing and data-loading mechanisms when they
cover the use case. Avoid adding a second router or cache for the same data.

## Development Practices

- Validate external data at boundaries. Avoid `any` and unsafe type assertions.
- As applications grow, group components, hooks, requests, and tests by feature.
- Keep UI state local and derive values during render. Reserve effects for
  external synchronization. Measure before adding memoization.
- Put shareable filters, sorting, and pagination in the URL. Include all
  result-changing inputs in query keys and invalidate affected queries after
  mutations. Avoid mirroring server data in client stores.
- Prevent stale responses from overwriting newer results. Distinguish loading,
  empty, and error states. Preserve form input on failure.
- Reuse existing components and tokens. Check keyboard navigation, visible
  focus, accessible labels, and responsive layouts.

## Linting and Validation

- Prefer existing scripts. In new projects, use `oxlint --deny-warnings` for
  local and CI lint checks. For React, enable `react` and `jsx-a11y` in Oxlint.
- In existing projects, compare diagnostics with the pre-change baseline.
  Introduce no new errors or warnings and leave unrelated issues alone.
- In CI and review-only tasks, use check-only commands such as `oxfmt --check`
  and lint without fixes.
- When editing an Oxlint project, run `oxlint --fix` (`lint:fix`) only on
  in-scope files. Review the diff. Avoid `--fix-suggestions` and
  `--fix-dangerously` by default.
- Resolve remaining new errors and warnings manually. Never weaken rules to
  pass checks. Keep justified suppressions local and explain them in a comment.
- Format edited files, then rerun lint without fixes, independent type checks
  (`tsc -b` for project references or `tsc --noEmit` for a single project),
  and relevant tests. Build when changes affect bundling or deployment.
  Report unresolved diagnostics and verification gaps.
