# Design system and design process

Design is treated as architecture. It is decided per phase, recorded, reviewed, and
enforced, not invented feature by feature. This file describes the **process**, which
carries over to any app, and the **Broadsheet theme**, which you can reuse as-is or
replace.

## 1. Where design lives

```
Claude Design (claude.ai/design)    planning/ux-design/<phase>/          web/
  HTML preview cards        ──zip──▶  extracted export + review  ──translate──▶  shadcn / React / TS
  canonical for DESIGN                (versioned, reviewable)                    canonical for CODE
```

- **Claude Design is the source of truth for design.** `web/` is the source of truth for
  code. They are kept in sync on purpose, never automatically.
- `planning/ux-design/<phase>/` holds the export, which is **reference only** and never
  shipped. Its `.dc.html` files and `support.js` load React from a CDN.
- `DESIGN.md` (repo root) is the **system-level** summary: tokens, surfaces, and the
  interactions everything depends on. Fine detail stays in Claude Design and the export.

## 2. Per-phase gate and handoff

1. **Gate:** before a phase's implementation starts, the phase has a Claude Design
   artifact.
2. **Handoff** (one zip per phase): put the zip in the gitignored `tmp/` folder → extract
   it to `planning/ux-design/<phase>/` (the export's paths say `planning/ux/`; remap them
   every time) → **review it for implementation readiness** → write
   **`IMPLEMENTATION-NOTES.md`** → open a PR on a `design/` branch. The zip itself is
   never committed.
3. `IMPLEMENTATION-NOTES.md` is required. It contains the readiness verdict, which parts
   of the export are authoritative, caveats the export doesn't mention (CDN fonts, unused
   tokens, no persistence, no phone layout), and from phase 2 on a **screen → change**
   table that says which OpenSpec change will build each element.
4. The gate refreshes `DESIGN.md` as a whole. After that, a change that alters a
   surface's shape, a token, or an interaction pattern carries a `[docs]` task to update
   `DESIGN.md`. Purely visual tweaks don't touch it.

## 3. Foundation first, then each feature translates its own screen

Learned the hard way. The first UI feature shipped as stock shadcn (Geist font, gray
palette) because two links were missing:

- **Foundation, once, on a `chore/` branch, before any feature UI:** port the design
  tokens (fonts, color ramps, radii, shadows) into `web/src/index.css`, mapped onto
  **shadcn's semantic variables**, so every component inherits them. Also port the app
  shell and shared base components (button, input, segmented control, tag, dialog,
  select, tooltip).
- **Per feature:** each OpenSpec change translates **only its own screen** against those
  tokens.
- **Enforced** with `openspec/config.yaml` rules. A proposal that touches UI must **cite
  the specific screen** it implements, or say there is no design yet, which blocks it.
  Its tasks must include a **DESIGN TRANSLATION** task whose acceptance criteria name
  the typeface, tokens, layout, and interaction states.
- **The code review checks design conformance.** For every changed UI surface, the
  reviewer compares it with the cited screen. A material difference (wrong font, palette,
  layout, or missing states) counts as much as a correctness bug.
- **The goal is translation, not pixel-perfect copying.** The bar is "reads as the same
  product", built from real shadcn components.
- When the prototype and a spec disagree (for example, the prototype has no confirm
  dialog for a destructive action), **the spec wins.**
- Later phases **extend** the foundation. They don't re-port it. Each phase re-ports only
  what it changes.

## 4. Token architecture (Tailwind v4 + shadcn)

`web/src/index.css` has four parts:

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";
@import "@fontsource-variable/<font>";            /* self-hosted, never from a CDN */

@theme inline {                                   /* 1. expose variables as utilities */
  --font-sans: '<Font> Variable', '<Font>', Georgia, serif;
  --font-heading: var(--font-sans);
  --color-primary: var(--primary);  /* …all shadcn semantic colors… */
  --color-gold: var(--gold);        /* …brand ramps added beside them… */
  --radius-lg: var(--radius);       /* …radius scale derived from one --radius… */
}

:root { /* 2. values: shadcn semantic variables + brand ramps + semantic scales */ }
.dark { /* 3. shadcn default fallback, unless the design has a dark theme */ }
@layer base { /* 4. border/outline defaults, body bg/fg, html font, heading weight */ }
```

Principles:

- Give brand colors **meaning**, not just names. Add brand ramps (`--gold-100…800`,
  `--interactive-100…700`) next to the shadcn variables and expose them as `--color-*`.
- Domain states get **their own scale**, separate from the accent colors (for example
  the completion scale none / partial / done).
- If the design defines a token it never uses, leave it out, and say so in
  `IMPLEMENTATION-NOTES.md`.

## 5. Form factor

- **Fluid down to tablet width.** Use relative sizing (flex/grid, `max-w-*`, `clamp()`
  padding) and no hardcoded pixel widths, so layouts hold up in narrow or split-screen
  windows.
- **No phone layouts** if a native mobile app is planned, because the phone belongs to
  that app. Tailwind is mobile-first and shadcn is responsive by default, so being fluid
  costs almost nothing.

## 6. Copy and i18n (decided, not wired)

- Use **Lingui** macros (`<Trans>Daily check-in</Trans>`), where the English text *is*
  the message id. The reviewer can check copy against the design right in the JSX, with
  no key lookup. ICU plurals work out of the box, and the runtime is small (~3 kB).
- Ship one locale until a second is needed. Tests render the **compiled English
  catalog**, so copy assertions still test what the user sees.
- Dates and numbers go through `Intl`. Civil dates are never parsed with
  `new Date(string)`.
- Set this up in the first `web/` commit. Retrofitting means touching every component.

## 7. The Broadsheet theme (starting point)

An editorial, newspaper-like light theme. Reuse it as-is for a fast start, or replace
the values and keep the structure.

**Identity:** one serif typeface used for everything. The serif *is* the identity.

| Token | Value | Use |
|---|---|---|
| Typeface | **Source Serif 4** (variable, plus the italic axis) via `@fontsource-variable/source-serif-4` | headings at 600, body at 400, italics for notes |
| `--background` | `#f3f2f2` | warm paper gray |
| `--foreground` | `#201e1d` | near-black ink |
| `--card` / `--secondary` / `--muted` | `#eae9e9` | |
| `--popover` | `#f8f4f4` | |
| `--muted-foreground` | `#605d5d` | |
| `--border` | `color-mix(in srgb, #201e1d 16%, transparent)` | |
| `--input` | `color-mix(in srgb, #201e1d 24%, transparent)` | |
| `--destructive` | `#b3261e` | |
| `--radius` | `0.25rem` (4px) | crisp, editorial; nothing pill-shaped |

**Two accents, one rule: blue means interactive, gold means editorial.**

| Ramp | 100 | base | 300 / 600 | 700 | 800 |
|---|---|---|---|---|---|
| **Interactive blue** (`--primary`, `--ring`, `--interactive-*`) | `#e9f8ff` | `#0088b0` | 600 `#1186ac` | `#006786` | |
| **Editorial gold** (`--gold-*`) | `#fff3e4` | `#b68235` | 300 `#facb8d` | `#7d5411` | `#5a3b0a` |

`--accent` = `#e9f8ff`, `--accent-foreground` = `#006786`. Gold is used for eyebrows,
profile initials, status tags (for example *Final*), and banners: things you read, not
click.

**Semantic state scale** (example: completion): none `#8a8785`, partial `#cf9a34`,
done `#5f9e6b`.

**Charts:** `#0088b0`, `#b68235`, `#5f9e6b`, `#cf9a34`, `#605d5d`.

**Patterns that carry over:**

- **Tags** annotate a name and never change it. Status tags are gold; neutral
  categories use a neutral tag.
- **Numbers** use `font-variant-numeric: tabular-nums`. A headline metric is a large
  serif numeral.
- **Bars** are blue when healthy or complete, and gold when below target or still in
  progress (semi-transparent).
- **Archived but still counting** items are shown in italic at reduced opacity.
- **App shell**: a centered column (`max-w-[940px]`, up to ~980px for a wider nav),
  header with view nav and a user indicator with a "Switch" control.
- **Destructive actions** that change other entities always get a confirm dialog.
- Light theme only. The `.dark` block is the shadcn fallback, not a designed dark theme.

The canonical source files are in `planning/ux-design/phase-1/design/ds/broadsheet.css`
(the full ramps) and `web/src/index.css` (the shadcn mapping). Copy both when you reuse
the theme.
