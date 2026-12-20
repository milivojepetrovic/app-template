# Stack

The stack is a **Python API** (FastAPI, async SQLAlchemy, Postgres) and a **TypeScript
SPA** (Vite, React, shadcn/ui), joined by a **generated OpenAPI client**. It is a
polyglot monorepo that uses each language's native tooling and no monorepo orchestrator.

## Technology choices

### Backend: `api/` and `shared/`

| Concern | Choice | Version used | Notes |
|---|---|---|---|
| Language | Python | 3.13 (`.python-version`) | |
| Packaging / venv | **uv** workspaces | uv 0.9 | `hatchling` build backend in every member |
| Web framework | **FastAPI** + `uvicorn[standard]` | fastapi ≥0.115, uvicorn ≥0.30 | |
| Schemas | **Pydantic v2** | ≥2.9 | used only at the HTTP edge |
| Config | **pydantic-settings** | ≥2.4 | env prefix `<APP>_DB_` and similar |
| ORM | **SQLAlchemy 2.0, async** (`sqlalchemy[asyncio]`) | ≥2.0 | typed `Mapped[...]` / `mapped_column` |
| Driver | **asyncpg** | ≥0.29 | URL `postgresql+asyncpg://…` |
| Migrations | **Alembic** (async `env.py`) | ≥1.13 | one migration history, in `shared/db` |
| Timezones | `zoneinfo` + **tzdata** | ≥2025.2 | required on slim images (see LESSONS) |
| Tests | **pytest**, `pytest-asyncio` (`asyncio_mode = "auto"`), **httpx** `ASGITransport` | pytest ≥8.3 | |

### Database

| Concern | Choice |
|---|---|
| Engine | **Postgres 17** (`postgres:17-alpine`) in Docker, the same engine as production. **No SQLite**, not even for tests. |
| IDs | `UUID(as_uuid=True)`, `default=uuid.uuid4`. IDs are server-side surrogates. |
| Time | `DATE` for civil dates, `TIMESTAMPTZ` for instants (see ARCHITECTURE-PATTERNS) |
| Enums | stored as a plain `String`, with no Postgres native `ENUM`; the enum type lives in the domain |

### Web: `web/`

| Concern | Choice | Version used |
|---|---|---|
| Build / dev server | **Vite** (SPA, no SSR) | 8 |
| UI library | **React** | 19 |
| Language | **TypeScript** (strict, bundler resolution, `@/*` → `src/*`) | 6 |
| Package manager | **pnpm** workspaces | |
| Server state | **TanStack Query** | 5 |
| Routing | React Router (installed; a simple app can switch views with state instead) | 7 |
| Forms | **React Hook Form** + **zod** via `@hookform/resolvers` | RHF 7, zod 4 |
| Styling | **Tailwind CSS v4** (`@tailwindcss/vite`, CSS-first `@theme`, no `tailwind.config`) | 4 |
| Components | **shadcn/ui**, style `base-nova`, on **@base-ui/react** primitives, components owned in `src/components/ui/` | shadcn 4 |
| Variants / classes | `class-variance-authority`, `clsx`, `tailwind-merge` (`cn()` helper) | |
| Icons | `lucide-react` | |
| Animation | `tw-animate-css` | |
| Fonts | `@fontsource-variable/*`, **self-hosted**, never from a CDN | |
| API client | **openapi-typescript** (types) + **openapi-fetch** (typed client) | 7 / 0.17 |
| i18n | **Lingui** (`@lingui/react`, `@lingui/macro`, `@lingui/vite-plugin`, ICU) **(decided, not wired)** | |
| Lint | **oxlint** (plugins: react, typescript, oxc) | 1.x |
| Tests | **Vitest** + jsdom + Testing Library (`react`, `user-event`, `jest-dom`) | Vitest 4 |

### Tooling and runtime

| Concern | Choice |
|---|---|
| Task runner | **just** (root `justfile`, `set dotenv-load := true`) |
| Local runtime | **Docker Compose** runs Postgres and the API. `web` runs on the host for fast HMR. |
| Node | Node 24 LTS through `fnm` |
| AI workflow | **OpenSpec** (planning) + **Superpowers** (execution), see WORKFLOW.md |

## Monorepo layout

Deployables sit at the top level. Shared code lives under `shared/`, split by who
consumes it. There is no `backend/` grouping folder.

```
api/                  FastAPI service          → Python package <app>.<core>
  src/<app>/<core>/   (hexagon, see ARCHITECTURE-PATTERNS.md)
  tests/{unit,integration}/
  Dockerfile
  pyproject.toml
web/                  Vite + React + TS SPA
  src/
    components/       feature screens and dialogs (+ *.test.tsx beside them)
    components/ui/    shadcn components, owned and edited in-repo
    lib/api/          client.ts, middleware.ts, schema.d.ts (generated), <entity>.ts query hooks
    lib/              utils.ts (cn), small pure helpers
    test/setup.ts     jest-dom
    index.css         design tokens (Tailwind @theme + shadcn variables)
shared/
  domain/             pure entities + value objects → <app>.domain
  db/                 SQLAlchemy tables, session, settings, Alembic → <app>.db
    alembic/  alembic.ini
  api-client/         (later) the generated TS client, once a second TS consumer exists
openspec/             specs + change proposals (behavioural source of truth)
planning/
  decisions/          ADRs, numbered NNNN-kebab-title.md
  discussions/        dated notes from planning sessions
  ux-design/<phase>/  Claude Design exports + IMPLEMENTATION-NOTES.md
.claude/              settings.json, commands/, skills/ (OpenSpec-generated)
MISSION.md  ARCHITECTURE.md  DESIGN.md  CLAUDE.md  README.md
pyproject.toml        uv workspace root (package = false)
pnpm-workspace.yaml
docker-compose.yml
justfile
```

Further services, such as an `agent/` service, are siblings of `api/`. Each has its own
ports and use cases but shares `shared/domain` and `shared/db`.

### Python workspace wiring

- **Namespace package `<app>.*`** (PEP 420): `<app>.domain`, `<app>.db`, `<app>.<core>`.
  **Do not add an `__init__.py` to the `<app>/` namespace folder.** Add one only in the
  subpackages.
- **`src/` layout** in every member, so tests import the *installed* package. Tests live
  in `<member>/tests/`, never inside `src/`.
- The root `pyproject.toml` declares `[tool.uv.workspace] members` and sets
  `package = false`. Members refer to each other with `{ workspace = true }` sources.
- Each member sets `[tool.hatch.build.targets.wheel] packages = ["src/<app>"]`.
- Keep `__init__.py` files thin: re-exports only.

### TypeScript workspace wiring

- `pnpm-workspace.yaml` lists `web` (and later `mobile`, `shared/api-client`).
- `@/` alias in `tsconfig.app.json` (`paths`), `vite.config.ts`, and `vitest.config.ts`.
  All three must agree.

## Commands

| Command | Does |
|---|---|
| `just up` / `just down` | start or stop Postgres and the API containers |
| `just migrate` | `cd shared/db && uv run alembic upgrade head` |
| `just test` | `uv run pytest` (all Python members), then `cd web && pnpm test` |
| `just dev-api` | `uvicorn <app>.<core>.main:app --reload` |
| `just dev-web` | `pnpm dev` (port 5173) |
| `pnpm generate:api` | regenerate `src/lib/api/schema.d.ts` from `http://localhost:8000/openapi.json` |
| `docker compose up -d --build api` | rebuild after a dependency change |
| `uv run alembic revision --autogenerate -m "…"` (in `shared/db`) | new migration |

Ports: API on **8000** (`/docs` for Swagger), web on **5173**, Postgres on **5432**.
CORS allows `http://localhost:5173`.
