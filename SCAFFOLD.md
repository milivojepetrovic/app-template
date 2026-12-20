# Scaffold: bootstrap checklist and skeleton files

Replace `<app>`, `<APP>`, `<App>`, and `<core>` throughout (see [README.md](README.md)).

## Bootstrap checklist

Run these in order. Each step after the repo setup is one branch and one PR.

**0. Repo and tooling** (`chore/bootstrap`)
- [ ] `git init`, create `main`, then create `dev` **from `main`**. Set up branch protection on both.
- [ ] Install `uv`, Node 24 (`fnm`), `pnpm`, `just`, and Docker.
- [ ] `npm i -g @fission-ai/openspec` → `openspec init` (for Claude Code). This generates `openspec/`, `.claude/commands/opsx/*`, and `.claude/skills/openspec-*`.
- [ ] Install the Superpowers plugin. Commit `.claude/settings.json` with the `skillOverrides` from [WORKFLOW.md](WORKFLOW.md#1-who-owns-what).
- [ ] Copy `.claude/commands/spec-review.md` from the source repo.
- [ ] Add `.gitignore`, `.dockerignore`, `.python-version` (`3.13`), `CLAUDE.md`, `openspec/config.yaml` (below).
- [ ] Add `planning/{decisions,discussions,ux-design}/` and `planning/README.md`.

**1. Decisions** (`docs/foundation`)
- [ ] `MISSION.md`: product, core loop, phased roadmap with explicit deferrals.
- [ ] ADRs 0001 (tooling) · 0002 (spec layout) · 0003 (git workflow) · 0004 (phase-1 stack and scope) · 0005 (hexagonal) · 0006 (UX as architecture), adapted from this template.
- [ ] `ARCHITECTURE.md` and `DESIGN.md` skeletons.

**2. Backend skeleton** (`chore/api-skeleton`)
- [ ] Root `pyproject.toml` (uv workspace), plus `shared/domain`, `shared/db`, and `api` members.
- [ ] `shared/db`: `base.py`, `settings.py`, `session.py`, async Alembic `env.py`.
- [ ] First migrations: `users` (`id`, `username` unique, `display_name`, `timezone`), then seed the `test` (sandbox) and `main` users with an IANA timezone.
- [ ] `api`: `main.py` (CORS for `:5173`), `Clock` port + `SystemClock` (aware), `get_db_session`, `get_caller_id` (`X-User`), `GET /users`.
- [ ] `docker-compose.yml`, `api/Dockerfile`, `justfile`. Check that `just up && just migrate && just test` passes.

**3. Web skeleton** (`chore/web-skeleton`)
- [ ] `pnpm create vite web --template react-ts`, then `pnpm-workspace.yaml`.
- [ ] Tailwind v4 (`@tailwindcss/vite`), `pnpm dlx shadcn init` (style `base-nova`), `@/` alias in tsconfig, vite, and vitest.
- [ ] TanStack Query provider, `openapi-typescript` + `openapi-fetch` client + `X-User` middleware, `pnpm generate:api`.
- [ ] Lingui (macro + vite plugin + English catalog, with tests rendering the catalog).
- [ ] Vitest + jsdom + Testing Library, oxlint.
- [ ] User picker + app shell.

**4. Design** (`design/phase-1`, then `chore/design-foundation`)
- [ ] Design phase 1 in Claude Design → zip handoff → `planning/ux-design/phase-1/` + `IMPLEMENTATION-NOTES.md`.
- [ ] Port the tokens into `web/src/index.css`, the self-hosted font, and the base components. Fill in the design-system section of `DESIGN.md`.

**5. Features**
- [ ] `/opsx:explore` → `/opsx:propose <capability>` → plan PR → `/opsx:apply` → `/opsx:archive` → code PR.

---

## Root `pyproject.toml`

```toml
[project]
name = "<app>"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = []

[tool.uv]
package = false

[tool.uv.workspace]
members = ["shared/domain", "shared/db", "api"]

[dependency-groups]
dev = ["<app>-domain", "<app>-db", "<app>-api"]

[tool.uv.sources]
<app>-domain = { workspace = true }
<app>-db = { workspace = true }
<app>-api = { workspace = true }

[tool.pytest.ini_options]
asyncio_mode = "auto"
```

## `shared/domain/pyproject.toml`

```toml
[project]
name = "<app>-domain"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = ["tzdata>=2025.2"]   # zoneinfo fallback; slim images have no OS tz database

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/<app>"]

[dependency-groups]
dev = ["pytest>=8.3"]
```

## `shared/db/pyproject.toml`

```toml
[project]
name = "<app>-db"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
  "sqlalchemy[asyncio]>=2.0",
  "asyncpg>=0.29",
  "alembic>=1.13",
  "pydantic-settings>=2.4",
  "<app>-domain",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/<app>"]

[dependency-groups]
dev = ["pytest>=8.3", "pytest-asyncio>=0.24"]

[tool.uv.sources]
<app>-domain = { workspace = true }
```

## `api/pyproject.toml`

```toml
[project]
name = "<app>-api"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
  "fastapi>=0.115",
  "uvicorn[standard]>=0.30",
  "pydantic>=2.9",
  "<app>-domain",
  "<app>-db",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/<app>"]

[dependency-groups]
dev = ["pytest>=8.3", "pytest-asyncio>=0.24", "httpx>=0.27"]

[tool.pytest.ini_options]
asyncio_mode = "auto"

[tool.uv.sources]
<app>-domain = { workspace = true }
<app>-db = { workspace = true }
```

## `shared/db/src/<app>/db/`

```python
# settings.py
class DatabaseSettings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="<APP>_DB_")
    url: str = "postgresql+asyncpg://<app>:<app>@localhost:5432/<app>"

# session.py
@lru_cache
def get_engine() -> AsyncEngine:
    return create_async_engine(DatabaseSettings().url)

@lru_cache
def get_session_factory() -> async_sessionmaker[AsyncSession]:
    return async_sessionmaker(get_engine(), expire_on_commit=False)

# base.py
class Base(DeclarativeBase):
    pass

# tables/__init__.py: import EVERY table module here (Alembic autogenerate depends on it)
```

`alembic/env.py` runs async: `connectable = get_engine()`, then
`async with connectable.connect() as c: await c.run_sync(do_run_migrations)`, with
`target_metadata = Base.metadata` and the tables package imported. `alembic.ini` sets
`script_location = alembic` and `prepend_sys_path = .`.

## `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: <app>
      POSTGRES_PASSWORD: <app>
      POSTGRES_DB: <app>
    ports: ["5432:5432"]
    volumes: [<app>-postgres:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U <app>"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build: { context: ., dockerfile: api/Dockerfile }
    environment:
      <APP>_DB_URL: postgresql+asyncpg://<app>:<app>@postgres:5432/<app>
    ports: ["8000:8000"]
    depends_on:
      postgres: { condition: service_healthy }

volumes:
  <app>-postgres:
```

## `api/Dockerfile`

```dockerfile
# Build context is the repo root (uv workspace members are siblings).
FROM python:3.13-slim
COPY --from=ghcr.io/astral-sh/uv:0.9 /uv /uvx /usr/local/bin/
WORKDIR /app
COPY pyproject.toml uv.lock .python-version ./
COPY shared/domain shared/domain
COPY shared/db shared/db
COPY api api
RUN uv sync --locked --package <app>-api
EXPOSE 8000
CMD ["uv", "run", "--package", "<app>-api", "uvicorn", "<app>.<core>.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`.dockerignore`: `.git .venv node_modules web dist **/__pycache__ *.pyc .claude openspec planning`

## `justfile`

```make
set dotenv-load := true

# start local Postgres + api
up:
    docker compose up -d

down:
    docker compose down

migrate:
    cd shared/db && uv run alembic upgrade head

# api + shared tests, then web tests
test:
    uv run pytest
    cd web && pnpm test

dev-api:
    cd api && uv run uvicorn <app>.<core>.main:app --reload

dev-web:
    cd web && pnpm dev
```

## `pnpm-workspace.yaml`

```yaml
packages:
  - "web"
```

## `web/package.json` (scripts and dependencies)

```json
{
  "name": "web",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "oxlint",
    "preview": "vite preview",
    "test": "vitest run",
    "generate:api": "openapi-typescript http://localhost:8000/openapi.json -o src/lib/api/schema.d.ts"
  },
  "dependencies": {
    "@base-ui/react": "^1.6.0",
    "@fontsource-variable/source-serif-4": "^5.2.9",
    "@hookform/resolvers": "^5.4.0",
    "@tailwindcss/vite": "^4.3.3",
    "@tanstack/react-query": "^5.101.2",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "lucide-react": "^1.25.0",
    "openapi-fetch": "^0.17.0",
    "react": "^19.2.7",
    "react-dom": "^19.2.7",
    "react-hook-form": "^7.81.0",
    "react-router-dom": "^7.18.1",
    "shadcn": "^4.13.1",
    "tailwind-merge": "^3.6.0",
    "tailwindcss": "^4.3.3",
    "tw-animate-css": "^1.4.0",
    "zod": "^4.4.3"
  },
  "devDependencies": {
    "@testing-library/jest-dom": "^6.9.1",
    "@testing-library/react": "^16.3.2",
    "@testing-library/user-event": "^14.6.1",
    "@types/node": "^24.13.2",
    "@types/react": "^19.2.17",
    "@types/react-dom": "^19.2.3",
    "@vitejs/plugin-react": "^6.0.3",
    "jsdom": "^29.1.1",
    "openapi-typescript": "^7.13.0",
    "oxlint": "^1.71.0",
    "typescript": "~6.0.2",
    "vite": "^8.1.1",
    "vitest": "^4.1.10"
  }
}
```

Add Lingui when you set it up: `@lingui/react`, `@lingui/core`, and dev dependencies
`@lingui/cli`, `@lingui/vite-plugin`, `@lingui/babel-plugin-lingui-macro`, plus
`lingui.config.ts` and `extract`/`compile` scripts that run before `build` and `test`.

## `web/vite.config.ts` and `web/vitest.config.ts`

```ts
// vite.config.ts
export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: { alias: { '@': path.resolve(__dirname, './src') } },
})

// vitest.config.ts
export default defineConfig({
  plugins: [react()],
  resolve: { alias: { '@': path.resolve(__dirname, './src') } },
  test: { globals: true, environment: 'jsdom', setupFiles: ['./src/test/setup.ts'] },
})
// src/test/setup.ts →  import '@testing-library/jest-dom/vitest'
```

`tsconfig.app.json`: `target es2023`, `moduleResolution bundler`,
`verbatimModuleSyntax`, `noEmit`, `jsx react-jsx`, `noUnusedLocals/Parameters`,
`erasableSyntaxOnly`, `paths: { "@/*": ["./src/*"] }`.

`.oxlintrc.json`: plugins `react`, `typescript`, `oxc`. Rules:
`react/rules-of-hooks: error`, and
`react/only-export-components: [warn, { allowConstantExport: true }]`.

`components.json` (shadcn): `style: base-nova`, `rsc: false`, `tsx: true`,
`tailwind.css: src/index.css`, `baseColor: neutral`, `cssVariables: true`,
`iconLibrary: lucide`, aliases `@/components`, `@/components/ui`, `@/lib`,
`@/lib/utils`, `@/hooks`.

## `CLAUDE.md` (process only)

```markdown
# <App>

<one-line product description>. **Read MISSION.md (what), ARCHITECTURE.md (how it's
built), DESIGN.md (how it looks).** This file covers process.

**Only phase <n> is in scope now:** <scope>. Deferred: <list> (ADR 0004). Don't design
phase-<n> work for them.

## Tool boundary: OpenSpec plans, Superpowers executes
| Owns | Tool |
|---|---|
| What we build: specs, proposals, tasks | OpenSpec (`/opsx:*`) |
| How we build: TDD, worktrees, debugging, review | Superpowers |
All feature planning goes through `/opsx:explore` and `/opsx:propose`. Enforced by
`.claude/settings.json` skillOverrides (ADR 0001).

## Spec model: domain in the name, layer in the tasks
Specs are named for a domain capability, never a layer. Layer lives in tasks.md tags.
One change may emit deltas for several capabilities (ADR 0002).

## Git workflow
`change/<name>` → PR → `dev` → PR → `main`. One change = one branch = one PR, two
review gates (plan as a draft PR, then code). `/opsx:archive` is the last commit on the
branch (ADR 0003).

## Reviewer and author are distinct roles
Reviewer touches nothing on the branch; output is `gh pr review` comments, shown before
posting. Plan gate: `/spec-review <PR#>`. Code gate: `/code-review high`, no `--fix`,
plus design conformance against the cited `planning/ux-design/<phase>/` screen.

## Dev database: `main` is real data, `test` is the sandbox
Never write to `main`'s rows or send `X-User: main`. Tests may mutate `test` rows and
must delete what they create.

## Conventions
- Conventional commits; scope = the workspace touched.
- Decisions live in `planning/decisions/` as numbered ADRs, not only in chat.
```

## `openspec/config.yaml`

```yaml
schema: spec-driven

context: |
  <App> — <what it is, two or three lines>.

  CANONICAL SOURCES (read these — this block points, it does not restate):
    - MISSION.md          — product vision, core loop, roadmap.
    - ARCHITECTURE.md     — stack, layout, hexagonal structure, domain model.
    - DESIGN.md           — UX and design system; Claude Design is canonical.
    - planning/decisions/ — ADRs (the rationale).

  STATUS: PHASE <n> is in scope: <scope>. The stack is DECIDED (ARCHITECTURE.md) —
  do not re-surface it as undecided. DEFERRED — do NOT design for: <list>.
  Task tags: [api] [web] [docs].

rules:
  proposal:
    - Always include a "Non-goals" section.
    - >-
      If a proposal depends on a choice that is still DEFERRED, say so explicitly
      instead of assuming one.
    - >-
      DESIGN CITATION: if a change adds or alters a [web] UI surface, name the
      specific screen in planning/ux-design/<phase>/ it implements. If the surface
      has no design yet, say so — that BLOCKS on the per-phase design gate; it does
      not license inventing a look. Where prototype and spec disagree, the spec wins.
  specs:   # plural — a `spec:` key is silently ignored
    - >-
      NAMING: specs are named for a DOMAIN CAPABILITY in product language. Never
      prefix with a layer or package. openspec/specs/ is FLAT. Hyphens only.
    - >-
      A requirement is a statement about SYSTEM BEHAVIOR, independent of which
      package implements it.
    - Each capability has exactly ONE home; never split a product truth across specs.
  tasks:
    - Break tasks into chunks of max 2 hours.
    - >-
      Prefix every task with the workspace it touches ([api] [web] [docs]); add a
      new tag only when a change introduces a new workspace.
    - Order tasks so dependencies land first (shared/foundational → dependents).
    - >-
      DOCS SYNC: if a change alters the stack, the domain model, or the roadmap,
      include a [docs] task to update ARCHITECTURE.md (and MISSION.md if scope shifts).
    - >-
      DESIGN SYNC: if a change alters a surface's shape, a design token, or an
      interaction pattern, include a [docs] task to update DESIGN.md at system-level
      altitude only.
    - >-
      DESIGN TRANSLATION: if a change adds or alters a [web] UI surface, include a
      [web] task to TRANSLATE the cited screen into shadcn components against the
      ported tokens in web/src/index.css. Acceptance criteria name the design's
      typeface, tokens, layout, and interaction states. Target: "reads as the same
      product", not a pixel copy.
    - >-
      HEXAGONAL ([api] tasks): pure entities in shared/domain; tables + session +
      the single Alembic history in shared/db; ports + use cases + adapters per
      service under src/<app>/<pkg>/; <app>.domain and services/ never import
      fastapi, sqlalchemy, asyncpg, or <app>.db; Clock is a port; use cases scope
      every query by user_id.
```

## `.gitignore`

```gitignore
.DS_Store
.venv/
__pycache__/
*.py[cod]
*.egg-info/
node_modules/
dist/
dist-ssr/
*.local
.idea/
*.swp
.vscode/*
!.vscode/settings.json
!.vscode/extensions.json
.env
.env.*
!.env.example
*.pem
*.key
.claude/settings.local.json
*.log
tmp/
```
