# Architecture patterns

The structural patterns the code follows. They do not depend on the product. Code
examples are shortened from the source repo, with names generalized.

## 1. Hexagonal backend (Ports & Adapters)

Every Python service has the same internal shape:

```
shared/domain/src/<app>/domain/      pure entities + value objects (the shared nouns)
shared/db/src/<app>/db/              base.py, session.py, settings.py, tables/  + alembic/
api/src/<app>/<core>/
  ports/                    driven ports: typing.Protocol repositories, Clock, domain errors
  services/                 use cases (the verbs): @dataclass, async __call__, framework-free
  adapters/inbound/http/    FastAPI routers + schemas/ (Pydantic In/Out models)
  adapters/outbound/db/     Sql*Repository + *_row_mapper.py over <app>.db
  adapters/outbound/        system_clock.py and other gateways
  dependencies/             composition root: one get_<x>() provider per file
  main.py                   app, CORS, include_router, domain-error → HTTP handlers
```

### The dependency rule (non-negotiable)

```
adapters/inbound → services → ports → domain
adapters/outbound ──implements──↗
```

`<app>.domain` and `services/` **never import** `fastapi`, `sqlalchemy`, `asyncpg`, or
`<app>.db`. Only outbound adapters import `<app>.db`. Wiring happens only in
`dependencies/`. An import-lint rule can check this automatically.

### Shared versus per-service

- **Shared:** entities and value objects (`shared/domain`), tables, session, and the
  **single** Alembic history (`shared/db`). The schema cannot drift between services.
- **Per service:** ports, use cases, adapters, and the composition root. The use cases
  are what make a second service worth having. If two services shared their use cases,
  one would just be the other with a different `main.py`.

### Keep the hexagon thin

Ports pay off at swap points and at edges you cannot test directly: persistence, the
clock, and LLM or notification gateways. **Do not create driving "service port"
interfaces.** Routers call the concrete use case, and tests override it at the
composition root. Don't add a port that will only ever have one implementation and that
you will never fake.

### Building blocks

**Entity** (`shared/domain`): a frozen, slotted dataclass with no framework imports.
Invariants that belong to the noun itself are methods on the entity.

```python
@dataclass(frozen=True, slots=True)
class Thing:
    id: UUID
    user_id: UUID
    name: str
    created_at: datetime
    archived_at: datetime | None
```

**Port** (`ports/`): a `Protocol`, plus the domain errors the use cases raise.

```python
class ThingNameTakenError(Exception): ...

class ThingRepository(Protocol):
    async def create(self, user_id: UUID, name: str, created_at: datetime) -> Thing: ...
    async def get_by_id(self, user_id: UUID, thing_id: UUID) -> Thing | None: ...
```

**Use case** (`services/`): a dataclass whose fields are its dependencies, with an
async `__call__`.

```python
@dataclass
class CreateThing:
    things: ThingRepository
    clock: Clock

    async def __call__(self, user_id: UUID, name: str) -> Thing:
        trimmed = name.strip()
        if not trimmed:
            raise ThingNameBlankError()
        return await self.things.create(user_id=user_id, name=trimmed, created_at=self.clock.now())
```

**Outbound adapter**: `Sql<Thing>Repository(session)`. Every query is scoped by
`user_id`. Each method commits itself. If a write must be atomic across tables, it is
**one repository method** with one commit, never two repository calls orchestrated from
the use case. A `*_row_mapper.py` converts rows to entities.

**Composition root** (`dependencies/`): one provider per file.

```python
def get_create_thing_service(
    things: Annotated[ThingRepository, Depends(get_thing_repository)],
    clock: Annotated[Clock, Depends(get_clock)],
) -> CreateThing:
    return CreateThing(things=things, clock=clock)
```

**Inbound adapter**: the router injects `user_id` and the use case, and maps
`None` → 404. Pydantic `XOut.from_entity(entity)` builds the response.

**Error mapping**: domain errors are plain exceptions declared in `ports/`.
`main.py` registers an `@app.exception_handler` for each, returning **409** for
conflicts (name taken, already finalized) and **422** for invalid input. A bad
*reference in the body* is a 422, not a 404, because 404 is reserved for the resource
in the path. Use a single error for "doesn't exist / not yours / archived", so the API
doesn't reveal what exists under another user.

### Playbooks

**Add a use case to an existing aggregate:** port method → `Sql*Repository` impl →
`services/` use case → route → Pydantic schema → `dependencies/` provider.

**Add an aggregate:** domain entity → table + Alembic revision → port →
`Sql*Repository` + mapper → use cases → schemas + router → providers → `include_router`
in `main.py` → `pnpm generate:api` → web query hooks.

## 2. Time is a port

```python
class Clock(Protocol):
    def now(self) -> datetime: ...

class SystemClock:
    def now(self) -> datetime:
        return datetime.now(UTC)      # ALWAYS aware. Never .replace(tzinfo=None).
```

Inject the clock into every use case that needs "now". Unit tests pass in a
`FakeClock(fixed)`. The server decides what "today" is
(`clock.now() → user.timezone → date`). **The client never decides what day it is.**

## 3. Data conventions

| Rule | Why |
|---|---|
| **`_date` = civil `DATE`, `_at` = instant `TIMESTAMPTZ`.** A `_date` column that holds an instant is a bug. | The types enforce the difference, and the suffixes make it visible when reading code. Avoid names like `entry_`, `logged_`, or `recorded_`, which are ambiguous. |
| **Freeze a civil date when it records the user's claim about which day something happened. Derive it from an instant when it is only presentation.** | Changing a user's timezone must not rewrite history. |
| **`archived_at` (nullable), not an `active` boolean.** Pair it with `created_at`. | Together they mark the window when a row was active, which is needed to reconstruct the past. |
| **Soft lifecycle**: archive and restore endpoints (`POST /things/{id}/archive`, `/restore`), both idempotent. Never hard-delete user history. | |
| **`timezone` on the user from day one.** | Adding it later requires a data migration. |
| **Derive on read; don't pre-generate.** Write rows only when the user actually does something. | Absence stays meaningful ("did they show up?"). Avoids scheduled jobs and fix-up side effects. |
| **Case-insensitive uniqueness** with a functional index `Index(..., "user_id", text("lower(name)"), unique=True)`. Do not use `citext`. | |
| **Nullable FK, not a join table,** when the cardinality is "at most one". | Easier to migrate, and "unassigned" can be expressed. |
| **Uniqueness constraints double as idempotency keys** (for example `UNIQUE(user_id, day_date)`). | They make a future offline-sync upsert free. |
| Enum value sets live in `shared/domain`. The DB column is a `String`. Human-readable labels live in the web client. | One home for each concern. |

## 4. Identity seam (no auth yet)

Auth is deferred, but the code is already shaped for it:

- Seed **two users** from the first migration: a **sandbox** user (`test`) and a **real
  data** user (`main`). Every query is user-scoped from the first line of code.
- The client sends `X-User: <username>`. An inbound dependency
  `get_caller_id()` resolves it to a `UUID` (401 if the header is missing or unknown).
  Every use case takes `user_id`.
- `username` is a stable login handle and `display_name` is for presentation only.
  The surrogate `id` is never sent to the client.
- A real auth adapter later replaces `get_caller_id()`. Nothing else changes.

## 5. API contract pipeline

```
FastAPI routers + Pydantic ──▶ /openapi.json ──openapi-typescript──▶ schema.d.ts ──▶ openapi-fetch client ──▶ TanStack Query hooks
```

- The client is **never hand-written**, so it cannot drift from the API. Regenerate
  with `pnpm generate:api` after any API schema change, and commit the result.
- The API is **locale-agnostic**. It returns data and stable error details. The web
  client owns all wording.

```ts
// lib/api/client.ts
export const apiClient = createClient<paths>({ baseUrl: 'http://localhost:8000' })
apiClient.use(activeUserMiddleware)            // sets X-User from localStorage

// lib/api/things.ts: one file of hooks per entity
export type Thing = components['schemas']['ThingOut']
export const thingsQueryKey = (username: string) => ['things', username]

export function useThings(username: string) {
  return useQuery({
    queryKey: thingsQueryKey(username),
    queryFn: async () => {
      const { data, error } = await apiClient.GET('/things')
      if (error) throw error
      return data
    },
  })
}

export function useCreateThing() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: async (name: string) => {
      const { data, error } = await apiClient.POST('/things', { body: { name } })
      if (error) throw error
      return data
    },
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['things'] }),
  })
}
```

Rules:

- Put the active user in every query key, so switching users never shows cached data
  from the previous user.
- When a mutation has side effects on other entities, also invalidate those entities'
  keys, and write a comment saying why.
- Gate the first render on `isPending`, not `isLoading` (see LESSONS).

## 6. Web structure

- `main.tsx`: `StrictMode` → `QueryClientProvider` → `<App/>`, imports `index.css`.
- `App.tsx`: bootstraps the user list. If no user is active, show the user picker.
  Otherwise render the app shell: a centered `max-w-[…]` column with fluid horizontal
  padding (`px-[clamp(18px,5vw,40px)]`), a header with nav and user switch, and the
  current view.
- Feature screens live in `components/<Screen>.tsx` with a `<Screen>.test.tsx` beside
  them. Dialogs are their own components.
- `components/ui/` holds shadcn primitives, **owned and edited** to match the design
  tokens.
- Each enum has its human-readable label in `lib/<enum>.ts`. The wire value comes from
  the API.
- **Civil dates:** parse `"YYYY-MM-DD"` as year/month/day (or `Temporal.PlainDate`) and
  format with `Intl.DateTimeFormat`. **Never use `new Date("YYYY-MM-DD")`.**

## 7. Testing

| Layer | Where | How |
|---|---|---|
| Domain | `shared/domain/tests/` | plain pytest, no IO |
| Tables | `shared/db/tests/` | against real Postgres |
| Use cases | `api/tests/unit/` | **in-memory fakes** in `conftest.py` (`FakeClock`, `Fake<Thing>Repository`) that behave like the real adapter, including joins and cascades. No DB. |
| Adapters + routes | `api/tests/integration/` | real Postgres. `httpx.AsyncClient(transport=ASGITransport(app=app))`, with `app.dependency_overrides[get_db_session]` |
| Web | `*.test.tsx` beside each component | Vitest + Testing Library. Assert on the visible English text. |

**Rules for the dev database** (there is no separate test database):

- Integration tests act only as the **sandbox user**. An `autouse` fixture deletes every
  row the sandbox user owns after each test, children first.
- To test isolation between users, create a throwaway user (`test-other-<uuid>`) in a
  fixture and delete it afterwards. **Never borrow the real-data user.**
- Tests, scripts, and agents never write to the real-data user (`main`).

Development is TDD per task (Superpowers' `test-driven-development`): write a failing
test, make it pass, then refactor.
