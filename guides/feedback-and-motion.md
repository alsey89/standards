# Feedback and Motion

Defaults for the four rules in [styling §7](../standards/styling.md): how a control
answers a press, the one place that owns that answer, named speeds and curves, and
reduced motion. **Nothing here is a rule.** A product takes these defaults, tunes them or
replaces them with its own, and records a deviation only when it breaks one of the four
rules. They were first built in one React product; the shapes other products already use
are noted where they differ.

## What a control shows

A control that starts work a person waits for — a write, an upload, an export — goes
through four states:

| State | What the person sees | Default |
|---|---|---|
| Pressed | the control gives | at once, from CSS, before any request |
| Working | a spinner, and words for what is happening ("Saving…") | the control keeps its width |
| Done | a tick, or a success toast | beside data that is already new |
| Failed | the reason, in their language | beside what they typed, which is still there |

- **A working control is `aria-busy="true"` and `aria-disabled="true"`, not `disabled`.**
  — *Why:* disabling the focused button drops keyboard focus to the top of the page in
  the middle of the action. A product that keeps `disabled` as its double-submit guard
  still meets the rule; the runner below ignores a second press either way.
- **The reference number is shown only when the fault is the server's.** — *Why:* a
  reference under "that name is taken" sends people to support for something they can
  fix. `.httpStatus` and `statusOf(` are both confined to `api.ts`
  ([conventions §4](../standards/conventions.md)), so `api.ts` exports the answer. It
  reads the registry, never the response:

  ```ts
  // src/client/api.ts — beside request()
  /** The server's own fault: the one case where a reference number helps support. */
  export const isServerFault = (e: unknown): boolean =>
    e instanceof ApiError && (statusOf(e.code) ?? 0) >= 500;
  ```

  A code this bundle predates and `UNREACHABLE` have no registry status, so neither shows
  a reference.
- **A switch moves at once, and moves back if the write is refused.**
- **A form stays open until its write has succeeded.** A missing field is marked where it
  is, and nothing is sent.
- **An action that cannot be undone asks first and says what will happen,** and the
  dialog stays open while it works. shadcn's `AlertDialogAction` closes the dialog on
  click, so the confirming control is a plain `Button` that runs the action.
- **A first load shows the shape of what is coming. A reload dims what is already there
  and never blanks it.**

## The action runner

The default home is `src/client/lib/actions.ts`. It exports `useAction`, a hook or
composable in the framework's own idiom, and a control reads its `phase`:

```ts
// src/client/lib/actions.ts — the shape; the body is the framework's
export type Phase = "idle" | "working" | "done" | "failed";

export interface ActionOptions {
  success?: string;                  // the toast once it worked; leave it out when the change is in plain view
  refresh?: () => Promise<unknown>;  // awaited before the action says done
}

// As written this is React's shape; in Vue, `phase` and `error` are Refs.
export interface Action<A extends unknown[], T> {
  phase: Phase;                      // "done" and "failed" fall back to "idle" after ~1.5 s
  error: unknown;                    // the last failure, for a form to mark its fields
  run(...args: A): Promise<T | undefined>; // the result once it worked; undefined if it failed or was already working
}

export declare function useAction<A extends unknown[], T>(
  fn: (...args: A) => Promise<T>,
  opts?: ActionOptions,
): Action<A, T>;
```

`run` does these in order:

1. If `phase` is already `working`, return `undefined` and do nothing else.
2. Set `working`, then await `fn`.
3. Await `refresh`, if given. Only now is what the write changed on screen.
4. Raise the `success` toast, if given, set `done`, and return the result.

On a rejection it keeps the error, raises `toast.error(errorMessage(e))` with the
reference as the toast's description when `isServerFault(e)`, sets `failed`, and returns
`undefined`. **A refresh that fails after the write worked is not a failed write.** Report
the refresh's own error and still return the result; a `failed` there invites a retry
that repeats the write.

The result is returned, not a boolean, because a caller often needs it: the id of what
it just created, to navigate or emit. A product that already shares the outcome — a
`runAction(fn)` that raises the toasts — keeps that as the body of `run` and adds the
wait around it.

**`actions.ts` is the only file that imports the toast library.** A notice nobody pressed
for, such as a screen going offline, is a function it exports. The `<Toaster>` itself is
mounted from shadcn's `components/ui/sonner` wrapper, which the boundary row already
allows; importing `Toaster` straight from the library in `App` trips the row.

**Its test** (`test/client/actions.test.ts`) holds three things: a second `run` while
working is ignored and `fn` runs once; `done` waits for `refresh` to resolve; and after a
failure, `phase` is `failed`, `error` is set, and a later `run` can still succeed.

## Speeds and curves

Two speeds and one curve. *Fast* (140 ms) answers a hand: a press, a hover, a color.
*Base* (240 ms) brings something in or takes it away: a dialog, a page, a row changing
place. A looping spinner, a chart drawing itself and the mark an outcome leaves pace
themselves, as named animations in the same file. Things fade, or travel a few pixels;
nothing bounces, and nobody waits for an animation before they can act.

Other shapes meet the rule just as well: a third, slow speed for a grid that staggers in,
or separate curves for entering (ease-out) and leaving (ease-in). What the rule needs is
that each is named once and components use the names.

```css
/* src/client/styles.css — after the tokens import */
@theme {
  --default-transition-duration: 140ms;   /* fast: what every transition-* class uses */
  --transition-duration-base: 240ms;      /* base: `duration-base` */
  --ease-standard: cubic-bezier(0.2, 0.7, 0.3, 1);
  --default-transition-timing-function: var(--ease-standard);
  --animate-enter: enter var(--transition-duration-base) var(--ease-standard) both;

  @keyframes enter { from { opacity: 0; translate: 0 6px; } }
}

@layer base {
  :where(button, [role="button"], [role="tab"], [role="menuitem"]) {
    transition: scale var(--default-transition-duration) var(--ease-standard);
  }
  :where(button, [role="button"], [role="tab"], [role="menuitem"]):active:not(:disabled, [aria-disabled="true"]) {
    scale: 0.97;
  }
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

The press rule and the entrance read the speeds by name, so a product that tunes a value
tunes it everywhere. A working control is `aria-disabled`, so the press rule skips it as
well as a `disabled` one: a press that does nothing should not look like it did
something.

**Under reduced motion, color and opacity still change.** Nothing travels and nothing
loops except `.animate-spin`; a spinner drawn by another class needs the same
exemption. — *Why:* switching every transition off takes the feedback away from the
people who asked only for less movement. Turning everything off at once, durations
included, also meets the rule.

These live in the SPA's stylesheet rather than `styles/tokens.css`, so `site/` does not
inherit the SPA's motion. It carries its own reduced-motion block.

## The boundary rows

The two seed rows in [architecture §13](../standards/architecture.md) hold these defaults.
A product adapts them as it names a binding's home in the `env.<BINDING>` row:

- **A runner somewhere else**: its path replaces `src/client/lib/actions.ts` in the toast
  row's allowed list.
- **A toast module of its own** rather than sonner: its import replaces the library's in
  the toast row's pattern, or the row never fires.
- **Motion named in script**, such as a stagger class kept in a `.ts` file: either move it
  into the stylesheet as a named animation, or add that file to the timing row's allowed
  list.
