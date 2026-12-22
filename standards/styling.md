# Styling Standard

How every product declares its design tokens, wires dark mode, and grows its
component primitives. One file is the seam: `styles/tokens.css` is read by
the SPA and by `site/` ([architecture §5](architecture.md)), so this document fixes its
shape once instead of letting each product invent its own token vocabulary. It also
fixes how the SPA answers a press and how things move (§7).

## 1. Scope

- **In scope**: the token contract (the fixed set of CSS custom property
  names), dark mode wiring, `components.json` and how primitives are added,
  self-hosted type, the icon library, and motion and feedback in the SPA.
- **Not standardised**: the actual palette values (every hex/oklch literal is
  per-brand), spacing beyond the single `--spacing` scale Tailwind reads, and
  motion beyond §7: what a particular entrance looks like, and how `site/` moves.

## 2. The token contract

**Every product declares exactly this set of custom properties — no more
required, and none renamed:**

```
--background              --foreground
--card                     --card-foreground
--popover                  --popover-foreground
--primary                  --primary-foreground
--secondary                --secondary-foreground
--muted                    --muted-foreground
--accent                   --accent-foreground
--destructive               --destructive-foreground
--border   --input   --ring
--chart-1   --chart-2   --chart-3   --chart-4   --chart-5
--sidebar                        --sidebar-foreground
--sidebar-primary                --sidebar-primary-foreground
--sidebar-accent                 --sidebar-accent-foreground
--sidebar-border                 --sidebar-ring
--radius
--font-sans   --font-serif   --font-mono
--shadow-2xs  --shadow-xs  --shadow-sm  --shadow
--shadow-md   --shadow-lg  --shadow-xl  --shadow-2xl
```

— *Why:* this is the shadcn/tweakcn vocabulary, and it is a contract, not a
palette: a component ported between products references
`--primary`, never a brand color, so the same primitive renders correctly
under any brand without touching component code.

**Names are fixed; values are per brand.** A product may feed an
optional `--brand-*` palette into the roles above via `var()`, but
`--brand-*` itself is never part of the contract. — *Why:* the palette is
the one thing this document deliberately leaves open (§1); the roles are
what components and cross-product review actually depend on.

**`styles/tokens.css` is the only place any of these properties is
declared** — not duplicated in a second stylesheet, not re-declared inside
`site/`. `site/` imports the same file directly (`../../styles/tokens.css`);
it never forks a parallel token file. — *Why:* two files defining
`--primary` differently is the one failure mode this whole contract exists
to prevent, and it is invisible until the SPA and the site are compared
side by side.

A complete minimal skeleton (Tailwind v4; palette values below are
placeholders — see §1):

```css
/* styles/tokens.css — the only declaration site */
@import "tailwindcss";

@custom-variant dark (&:is(.dark *));

:root {
  --radius: 0.625rem;
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --border: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
  --sidebar: oklch(0.985 0 0);
  --sidebar-foreground: oklch(0.145 0 0);
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --shadow-sm: 0 1px 3px 0 hsl(0 0% 0% / 0.1);
  /* … every remaining role from the fixed list (§2), each given a value */
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --border: oklch(1 0 0 / 10%);
  --ring: oklch(0.556 0 0);
  /* … every role :root sets, overridden — never a partial block */
}

@theme inline {
  --color-background: var(--background);
  --color-primary: var(--primary);
  --color-border: var(--border);
  --color-sidebar: var(--sidebar);
  --radius-lg: var(--radius);
  --font-sans: var(--font-sans);
}
```

## 3. Dark mode

**`:root` and `.dark` are both always present in `tokens.css`,** even
on a product that ships light-only or dark-only today. — *Why:* adding dark
mode later becomes a token-value change instead of a restructuring; a
missing block is what makes "add dark mode" a project instead of a PR.

**The `dark` variant is declared once, `@custom-variant dark
(&:is(.dark *))`; no `prefers-color-scheme` media query drives component
styles directly.** — *Why:* the shell, not the OS, decides the active theme,
so the toggle and the persisted preference below can override the system.

**The `.dark` class is toggled on `<html>` by the shell and the choice is
persisted in the cookie `${slug}_theme`** — the `${slug}_${purpose}` cookie
rule, and `BRAND.slug` as its only source, are in
[conventions §8](conventions.md). — *Why:* a cookie, not `localStorage`, is what
lets the Worker read the preference and render the correct class
server-side on first paint, avoiding a flash of the wrong theme.

**A dark-only product still ships both blocks:** `:root` carries the
dark values plus `color-scheme: dark`, and `.dark` stays present but empty.
— *Why:* an absent `.dark` block is indistinguishable from a product that
forgot dark mode entirely; an empty-but-present block records the decision
as deliberate.

## 4. Components

**`components.json` is committed at the repo root with `style: "new-york"`,
`tailwind.baseColor: "neutral"`, `tailwind.cssVariables: true`, and
`iconLibrary: "lucide"`:**

```json
{
  "style": "new-york",
  "tailwind": {
    "css": "styles/tokens.css",
    "baseColor": "neutral",
    "cssVariables": true
  },
  "aliases": {
    "components": "@/components",
    "ui": "@/components/ui",
    "utils": "@/lib/utils"
  },
  "iconLibrary": "lucide"
}
```

— *Why:* one style and base color across every product lets a component
generated in one repo drop into another unchanged; `cssVariables: true` is
what makes the generator emit `var(--primary)`, not a hard-coded color.

**New primitives are added only through the shadcn CLI for the product's
framework, never hand-written into `components/ui/`.** — *Why:*
the CLI keeps a primitive's markup and classes in sync with §2's token
contract; a hand-written primitive drifts the moment upstream changes.

**`--radius` is declared in `:root` on every product, no exceptions.**
— *Why:* every generated primitive computes its corners from `--radius`; a
missing token does not error, it silently flattens every card, button, and
input to square corners at once.

`components/ui/` itself — that it is never restructured or merged with
feature components — is already fixed by [architecture §3](architecture.md); this document
does not repeat that rule, only the token and generator config that feed it.

## 5. Type and fonts

**Fonts are self-hosted via `@fontsource`** (or the framework's
equivalent, e.g. `@fontsource-variable/<family>`), **never a runtime Google
Fonts `<link>`.** — *Why:* self-hosting removes a third-party network
round-trip from first paint and keeps the product working when that
third party is unreachable.

**Any product serving zh-TW includes `Noto Sans TC` as (or within)
`--font-sans`.** — *Why:* the Latin-only default stack has no CJK glyphs;
without this the zh-TW locale silently falls back to the OS font and
breaks the visual contract the rest of the tokens establish.

**Base body size is 16px; a product may raise it** (e.g. for an
older or a formal-register audience) **but never lower it.** — *Why:* 16px is
the floor mobile browsers treat as "no auto-zoom on input focus"; going
below it reintroduces that bug on every form.

## 6. Icons

**Lucide is the icon set, via the binding for the product's
framework** (`lucide-react`, `lucide-vue-next`). — *Why:* it is what the
shadcn generator wires into every primitive by default (§4); a second icon
set means two visual weights and two bundle-size line items for the same
job.

## 7. Motion and feedback

**Every press is answered, and nothing on screen changes without a small
transition.** This section covers the SPA. `site/` paces its own motion, but the
reduced-motion rule below applies to both.

### 7.1 What a control says

**A control that starts work a person waits for — a write, an upload, an export —
goes through these states:**

| State | What the person sees | Rule |
|---|---|---|
| Pressed | the control gives | at once, from CSS, before any request |
| Working | a spinner, and words for what is happening ("Saving…") | a second press does nothing; the control keeps its width |
| Done | a tick or a success toast, beside data that is already new | what the write changed is refreshed *before* the control says done |
| Failed | the reason, in their language | what they typed is still there, and pressing again retries |

— *Why:* a button that shows nothing while the server thinks gets pressed again,
and a "Saved" beside the old number reads as a failure. A control whose effect is
on screen immediately, such as one that opens a dialog or switches a tab, has already
answered; it needs only the pressed state.

- **A failure's words come from `errorMessage`**
  ([conventions §7](conventions.md)). The `traceId` is shown only when the fault is
  the server's (a `5xx` code, grouped inside `api.ts`). — *Why:* a reference number
  under "that name is taken" sends people to support for something they can fix.
- **A working control is `aria-busy="true"` and `aria-disabled="true"`, not
  `disabled`.** — *Why:* disabling the focused button drops keyboard focus to the
  top of the page in the middle of the action.
- **A switch moves at once, and moves back if the write is refused.**
- **A form stays open until its write has succeeded.** A missing field is marked
  where it is, and nothing is sent.
- **An action that cannot be undone asks first and says what will happen;** the
  dialog stays open while it works.
- **A first load shows the shape of what is coming. A reload dims what is already
  there and never blanks it.**

### 7.2 One runner

**Every such action runs through `src/client/lib/actions.ts`, which owns the
states.** It exports `useAction`, a hook or composable in the framework's own
idiom, and controls take its `phase`:

```ts
// src/client/lib/actions.ts — the contract; the body is the framework's
export type Phase = "idle" | "working" | "done" | "failed";

export interface Action<A extends unknown[]> {
  phase: Phase;                        // a Ref in Vue; "done" and "failed" fall back to "idle" after ~1.5 s
  error: unknown;                      // the last failure, for a form to mark its fields
  run(...args: A): Promise<boolean>;   // true once it worked; ignored while already working
}
```

— *Why:* the outcome is usually shared already and the wait is not: each caller
declares its own `saving` flag, and the one that forgets is the silent button.
Owned here, a new button gets all four states by construction.

**`actions.ts` is the only file that imports the toast library.** A notice nobody
pressed for, such as a screen dropping offline, is a function it exports. — *Why:* a
toast raised by hand in a component is an outcome that skipped the runner. As an
import it is also a row in the boundary table
([architecture §13](architecture.md)).

### 7.3 How things move

**Two speeds and one curve, declared once in `src/client/styles.css`.** *Fast*
answers a hand: a press, a hover, a color. *Base* brings something in or takes it
away: a dialog, a page, a row changing place. The values are a default a product may
tune; there is no third speed. A looping spinner, a chart drawing itself and the mark
an outcome leaves may pace themselves, as named animations in the same file.
— *Why:* a screen feels like one object when its parts move alike, and a duration
typed into a component is a value nobody finds again.

```css
/* src/client/styles.css — after the tokens import */
@theme {
  --default-transition-duration: 140ms;   /* fast: what every transition-* class uses */
  --transition-duration-base: 240ms;      /* base: `duration-base` */
  --ease-standard: cubic-bezier(0.2, 0.7, 0.3, 1);
  --default-transition-timing-function: var(--ease-standard);
  --animate-enter: enter 240ms var(--ease-standard) both;

  @keyframes enter { from { opacity: 0; translate: 0 6px; } }
}

@layer base {
  :where(button, [role="button"], [role="tab"], [role="menuitem"]) { transition: scale 140ms var(--ease-standard); }
  :where(button, [role="button"], [role="tab"], [role="menuitem"]):active:not(:disabled) { scale: 0.97; }
}

@media (prefers-reduced-motion: reduce) {
  *, ::before, ::after {
    animation-duration: 1ms !important;
    animation-iteration-count: 1 !important;
    transition-property: color, background-color, border-color, opacity !important;
  }
  .animate-spin { animation-duration: 1.4s !important; animation-iteration-count: infinite !important; }
}
```

- **Subtle is the ceiling as well as the floor.** Things fade, or travel a few
  pixels; nothing bounces, and nobody waits for an animation before they can act.
- **Under `prefers-reduced-motion`, nothing travels or loops except the spinner,
  while color and opacity still change.** — *Why:* switching every transition off
  takes the feedback away from the people who asked only for less movement.

These are in the app's stylesheet, not `tokens.css`: they are not part of §2's
contract, and `site/` does not inherit them. It carries its own reduced-motion block.

## 8. Deviations

**A deviation is legitimate when it is recorded.** A repo records each
deviation from this document in its README (what, why, and whether it is
permanent), and never copies a deviation silently into a new product. —
*Why:* the standard is a target, not a gate; an unrecorded deviation is the
only kind that costs anything.
