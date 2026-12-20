# App stack template

A reusable blueprint for starting a new application on the same stack, architecture,
design process, and AI-assisted workflow as Milibyts. It is **extracted from a working
codebase**, so everything here has been built and run, not just planned.

Product-specific content (habits, check-ins, pillars, scoring) has been removed. Where
an example is still useful, it is kept and marked as an example.

## Files

| File | What it covers |
|---|---|
| [STACK.md](STACK.md) | Every technology and version, the monorepo layout, workspace wiring, commands, and local runtime |
| [ARCHITECTURE-PATTERNS.md](ARCHITECTURE-PATTERNS.md) | Hexagonal backend, the OpenAPI → TypeScript contract, web data-layer patterns, domain and data conventions, testing |
| [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md) | How design moves from Claude Design to shadcn code, the token architecture, and the Broadsheet theme as a starting point |
| [WORKFLOW.md](WORKFLOW.md) | OpenSpec + Superpowers, the git and PR flow, the two review gates, ADRs, and the living docs |
| [SCAFFOLD.md](SCAFFOLD.md) | A bootstrap checklist plus copy-ready skeleton files: configs, `justfile`, Compose, Dockerfile, `CLAUDE.md`, `openspec/config.yaml` |
| [LESSONS.md](LESSONS.md) | Problems that actually occurred and their fixes. Read this before starting. |

## Placeholders

| Placeholder | Meaning | Milibyts value |
|---|---|---|
| `<app>` | lowercase app slug: Python namespace, DB name, env prefix | `milibyts` |
| `<APP>` | uppercase env-var prefix | `MILIBYTS` |
| `<App>` | display name | `Milibyts` |
| `<core>` | package leaf for the main API service | `core` |

## How to use it

1. Read [LESSONS.md](LESSONS.md) and [WORKFLOW.md](WORKFLOW.md) first. The process
   matters as much as the stack.
2. Follow the bootstrap checklist in [SCAFFOLD.md](SCAFFOLD.md).
3. Write the three living docs for the new product: `MISSION.md` (what), `ARCHITECTURE.md`
   (how it is built), and `DESIGN.md` (how it looks). Write ADR 0001–0005 by adapting the
   decisions summarized here, so the new repo records its own reasons.
4. Design phase 1 in Claude Design, then port the design foundation into `web/` before
   building any feature UI ([DESIGN-SYSTEM.md](DESIGN-SYSTEM.md)).
5. Build features through `/opsx:propose` → plan PR → `/opsx:apply` → code PR.

## Status of each part

Some parts here are decided but not yet built in the source repo. They are marked
**(decided, not wired)** where they appear:

- **i18n with Lingui.** ADR 0010 adopts it, but the source repo's `web/` does not yet
  depend on Lingui. Set it up from day one in a new app; it is cheapest then.
- **`shared/api-client` as a pnpm package.** In the source repo the generated client
  still lives in `web/src/lib/api/`. Extract it once a second TypeScript client exists.
- **Auth.** There is none. A `caller_id` seam stands in for it (see
  [ARCHITECTURE-PATTERNS.md](ARCHITECTURE-PATTERNS.md#identity-seam-no-auth-yet)).
- **Cloud deployment.** Everything runs locally in Docker Compose.
