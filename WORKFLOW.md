# Workflow: planning, building, reviewing

Most of what makes this stack fast with an AI agent is the process, not the libraries.
This process carries over unchanged to any app.

## 1. Who owns what

| Owns | Tool |
|---|---|
| **What** we build: specs, proposals, tasks, spec deltas | **OpenSpec** (`/opsx:explore`, `/opsx:propose`, `/opsx:apply`, `/opsx:update`, `/opsx:sync`, `/opsx:archive`) |
| **How it looks**: UX, design system | **Claude Design** → `planning/ux-design/` → `web/` |
| **How** we build: TDD, worktrees, debugging, self-review, verification | **Superpowers** |

**Enforce the boundary in config, not only in prose.** Superpowers' planning skills say
they MUST run before creative work and would take over planning. Commit this to
`.claude/settings.json`:

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "enabledPlugins": { "superpowers@claude-plugins-official": true },
  "skillOverrides": {
    "superpowers:brainstorming":   "user-invocable-only",
    "superpowers:writing-plans":   "user-invocable-only",
    "superpowers:executing-plans": "user-invocable-only"
  }
}
```

`user-invocable-only` stops the model from invoking a skill on its own but keeps `/name`
available to you. `CLAUDE.md` and OpenSpec's `context:` block **cannot** affect which
skill gets picked: they enter context after that decision is made.
`.claude/settings.local.json` is gitignored.

## 2. Spec model

- `openspec/specs/` is **flat**. Name specs after a **domain capability** in product
  language (`user`, `billing`, `notifications`), **never after a layer** (`api-auth`,
  `web-auth`). One capability has one home.
- A requirement describes **system behavior**. If it can only be stated by naming a
  package, it belongs in design or tasks, not the spec.
- **Layer goes in `tasks.md` tags**: `[api] [web] [docs]`, plus a new tag only when a
  workspace is added. Order tasks so dependencies land first. Keep each task under 2
  hours.
- A single change may emit spec deltas for **several capabilities**. That is normal.
- No OpenSpec "stores" in a single repo. Spec names use hyphens only (the CLI rejects
  underscores).
- The rules live in `openspec/config.yaml` `rules:`, which OpenSpec injects when it
  creates each artifact. See SCAFFOLD.md for a template. **The artifact key is `specs:`
  (plural). A `spec:` key is silently ignored.**

## 3. Git flow

```
change/<name> ──PR──▶ dev ──PR──▶ main
```

**One OpenSpec change = one branch = one PR**, with **two review gates** on the same PR:

```
/opsx:explore   (optional; think it through, record the decision as an ADR if it's durable)
/opsx:propose <name>
  git checkout -b change/<name>
  git commit -m "spec(<name>): plan"          ← plan only, no code
  git push && gh pr create --draft --base dev
      ══ GATE 1: plan review (/spec-review <PR#> in a separate session) ══
      revisions → /opsx:update → recommit
/opsx:apply                                    ← reads tasks.md; TDD per task
  feat(<workspace>): …                         ← one commit per workspace
  superpowers: requesting-code-review (author self-check), verification-before-completion
  /opsx:archive                                ← LAST commit on the branch, before merge
  gh pr ready
      ══ GATE 2: code review (/code-review high in a separate session) ══
  merge → dev
```

- `/opsx:archive` rewrites `openspec/specs/`, so it must happen **inside** the PR. Never
  archive after the merge.
- Work that changes no behavior goes on `docs/`, `chore/`, or `design/` branches through
  a PR, not as an OpenSpec change. That includes foundation scaffolding, design handoffs,
  and ADR-only work.
- **Conventional commits, with the scope set to the workspace touched**:
  `spec(<change>)`, `feat(api)`, `feat(web)`, `feat(shared)`, `docs(<capability>)`,
  `chore(openspec)`.

## 4. Author and reviewer are separate roles

| Role | Owns | May touch | Produces |
|---|---|---|---|
| **Author** | the branch | commits | artifacts and code |
| **Reviewer** | the PR conversation | **nothing on the branch** | `gh pr review` comments only |

**Reviewer tripwire:** if the reviewer is about to edit a file, commit, push, run
`/opsx:update`, or run `/code-review --fix`, it has slipped out of its role. Turn the
change into a comment instead. Reviewers **draft their comments and show them to you
before posting.**

| Gate | Engine | Looks at |
|---|---|---|
| 1. Plan | project command **`/spec-review <PR#>`** | faithfulness to ADRs and the living docs, consistency across proposal/design/specs/tasks, scope against Non-goals, whether specs are testable and deltas valid |
| 2. Code | built-in **`/code-review high`**, no `--fix` | correctness, the hexagonal dependency rule, drift between plan and code, **design conformance** for each `[web]` surface |

The rule of thumb: use a built-in tool when it already reviews the right things, and
write a project command when the review needs project-specific knowledge. Superpowers'
`requesting-code-review` is the author's self-check during a task, **not** a gate.

`.claude/commands/spec-review.md` (copy it from the source repo) sets the role, the
tripwire, what to read, and a deliver-only-after-approval step.

## 5. Living docs and decisions

| Doc | Holds | Kept current by |
|---|---|---|
| `MISSION.md` | product vision, core loop, phased roadmap | `[docs]` task when the scope changes |
| `ARCHITECTURE.md` | stack table, layout, hexagon summary, **domain model** with the reasons behind it, deferred target architecture | **DOCS SYNC** rule: a `[docs]` task when the stack or domain model changes |
| `DESIGN.md` | design source-of-truth split, gate status, design system summary, surfaces per phase, form factor | **DESIGN SYNC** rule: a `[docs]` task when a surface's shape, a token, or an interaction changes |
| `planning/decisions/NNNN-*.md` | ADRs: Status, Date, Builds on / Supersedes, Context, Decision, Consequences, Open questions | written whenever something is decided; never left only in chat |
| `CLAUDE.md` | **process only**: points to the three docs, tool boundary, git flow, roles, DB rules | rarely changes |

The living docs describe **what is true now** and link to the ADRs for **why**, without
repeating them. Each phase defers things **explicitly and on the record** (a "Target
architecture (deferred)" section), so a reader knows a gap was considered, not missed.

## 6. Phasing

Commit only where reversing later would be expensive, and defer the rest in writing.
The source repo's roadmap: phase 1, local-first CRUD with seeded users, no auth, no
cloud → phase 2, the core differentiating feature → phase 3, AI agent → phase 4, auth
and cloud dev environment → phase 5, native mobile → phase 6, production. Even phase 1
pulled forward the pieces that are cheap now and expensive later: user-scoped queries,
`timezone` on the user, the `Clock` port, and the `caller_id` seam.
