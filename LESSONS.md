# Lessons learned

Most of these are problems that actually happened in the source repo and were recorded
in its ADRs and code comments. A few are conventions the repo follows to prevent a
problem. Those are marked *(convention)*. Avoid all of them from the start.

## Process

| What happened | Rule |
|---|---|
| A stale memory file supplied a stack (Next.js, Flutter, Terraform, Cognito) from an unrelated archived project. | Get the stack from the repo (`git ls-files`, configs) and the ADRs. Never from memory. Keep archived projects on a clearly named branch and say in `CLAUDE.md` that they are not the basis for the new work. |
| Superpowers' brainstorming and planning skills competed with OpenSpec for planning. | Use `skillOverrides: user-invocable-only` in the committed `.claude/settings.json`. Prose in `CLAUDE.md` cannot affect which skill gets picked. |
| A nested `openspec/AGENTS.md` was loaded lazily, only after OpenSpec was already running, so it was useless. | Put the rules in `openspec/config.yaml` `rules:` and the process in the root `CLAUDE.md`. |
| `spec:` in `config.yaml` rules was silently ignored. | The key is `specs:` (plural). |
| `main` and `dev` had unrelated root commits, so the first `dev → main` PR would not merge. | Create `dev` from `main` at the start. Delete dead branches (after checking they have 0 unique commits). |
| Reviewers were tempted to "just fix" what they found. | Keep reviewer and author in separate sessions. Reviewers produce comments only, drafted and shown to you before posting. |
| Branch protection was never set up, so the gates were only a convention. | Set up branch protection on `main` and `dev` from day one. |

## Design

| What happened | Rule |
|---|---|
| The first UI feature shipped as stock shadcn (Geist, gray), nothing like the design. | Port the design tokens into `index.css` on a `chore/` branch **before** any feature UI. Require a screen citation and a translation task in the `config.yaml` rules. Add design conformance to the code review. |
| The planned `/design-sync` skill wasn't available, which blocked the design loop. | Use the **zip handoff** instead: `tmp/` → extract → review → `IMPLEMENTATION-NOTES.md` → `design/` PR. The review is where the value is, not the transport. |
| Claude Design exports use `planning/ux/` paths. | Remap them to `planning/ux-design/` on every phase. |
| The prototype CSS loads fonts from Google Fonts, and the prototype runtime comes from unpkg. | Self-host fonts with `@fontsource-variable`. Never ship `.dc.html` or `support.js`. |
| The export defined an accent token (magenta) that the design never used. | Leave out unused tokens and record that in `IMPLEMENTATION-NOTES.md`. |
| The prototype left out a confirm dialog that the spec requires. | Where the spec and the prototype disagree, the spec wins. Write that down in an ADR. |

## Backend

| What happened | Rule |
|---|---|
| `SystemClock` returned `datetime.now(UTC).replace(tzinfo=None)`. `astimezone()` on a naive datetime assumes the *host's* local zone, which gives wrong day boundaries anywhere the host isn't UTC. | Always use aware datetimes. Use `TIMESTAMPTZ` / `DateTime(timezone=True)` for every `_at` column from the first migration. |
| Habit timestamps started out as naive `DateTime` and needed a migration to widen them. | Use `TIMESTAMPTZ` from the start. Add `created_at` to every entity that can be archived. |
| `ZoneInfo()` failed in the container: `python:3.13-slim` has no `/usr/share/zoneinfo`. | Add `tzdata` as a dependency of the package that calls `ZoneInfo` (`shared/domain`). |
| A seeded timezone of `CET` worked but is a legacy alias. | Seed IANA region names (`Europe/Belgrade`). |
| A cross-table write done as two repository calls was two commits, so a failure between them left inconsistent data. | Make it one repository method with one commit. |
| Integration tests wrote into the real user's data. | Use the sandbox user plus autouse cleanup. For isolation tests, create a throwaway second user. Never write to the real-data user. |
| *(Convention, not an incident.)* Alembic autogenerate only sees tables whose modules have been imported. | `tables/__init__.py` imports every table module, and `env.py` imports from `<app>.db.tables`. When you add a table, add it to `__init__.py` as well. |
| A pre-generation scheduled job was considered for daily records. | Derive on read. A scheduler adds a second code path, fights changes made during the day, and makes absence meaningless. |

## Web

| What happened | Rule |
|---|---|
| `new Date("2026-07-18")` parses as UTC midnight and shows the previous day in negative-offset zones. | Parse civil dates as year/month/day (or `Temporal.PlainDate`) and format with `Intl`. |
| Gating the first render on `isLoading` let the app run with `undefined` data between retries. | Gate on `isPending`. |
| Copy was hard-coded and i18n was planned for later, so the retrofit cost grew with every screen. | Set up Lingui in the first `web/` commit. Tests render the compiled English catalog. |
| *(Convention.)* A query key without the active user would show cached data from the previous user after a switch. | Put the user in every query key. On "Switch user", remount user-scoped screens (`key={username}`). |
| *(Convention.)* The `api` image bakes in its dependencies at build time. | Run `docker compose up -d --build api` after changing `pyproject.toml` or `uv.lock`. |
