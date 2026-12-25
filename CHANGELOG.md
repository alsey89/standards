# Changelog

One version number spans the document set (`standards/`, `guides/`).

## 2.10 — 2026-12-25

A deploy now refuses to run when the environment it targets lacks a secret or a migration.
Until now both were left to memory: a missing secret surfaced as a boot error in
production, and a forgotten migration as failing requests. The version also pins the Vite
plugin, whose new major version does not work with this stack. **Nothing is retroactive.**
A repo conforming to 2.9 records what applies as a gap: no `secrets.required` lists, no
`db:verify:<env>`, or a Vite plugin already on version 2.

- **Required secrets are named in `wrangler.jsonc`** (ops §6; architecture §4, §12, §13),
  under `secrets.required`, at the top level and in every named environment. Wrangler
  refuses the deploy when one is missing. An optional secret is listed at the top level
  only, which types it as optional and blocks nothing. The list moves out of
  `src/worker/env.ts`; `assertSecrets` stays, because wrangler checks that a secret exists
  and not that it is well-formed.
- **`db:verify:<env>` is the first step of `deploy:<env>`** (ops §9; architecture §8, §13),
  a thirteenth canonical script. It fails when a file in `migrations/` is not applied to
  that environment, or when it cannot tell. Deploys still never migrate. Two rules follow:
  the deploy credential can read D1, and a destructive migration is committed only after
  the code that stopped needing the old shape is deployed.
- **`@cloudflare/vite-plugin` is pinned to `^1`, and `wrangler` is 4.77 or later**
  (architecture §9). Version 2 of the plugin reads `cloudflare.config.ts` instead of
  `wrangler.jsonc`, deploys through a different CLI, and builds for production by default.
  Moving to it will be a version of its own.
- **The bootstrap guide gains the first deploy** ([guide](guides/bootstrap.md)), which
  supplies its secrets with `--secrets-file` because the Worker does not exist yet.

## 2.9 — 2026-12-22

Four rules for how a control answers a press and how things move, with their values as
defaults in a new guide. Until now styling §1 listed animation as not standardised and
nothing said what a button does while the server works. Checked against the five adopter
repos: two keep a `saving` or `busy` flag by hand on each button, so a button that forgets
it says nothing while it waits; and two had already chosen their own speeds, curves and
reduced-motion behavior, for reasons they wrote down. So the rules fix what every product
needs and leave the values to each product, as §2 fixes the token names and leaves the
palette. **Nothing is retroactive.** A repo conforming to 2.8 records what applies as a
gap: actions whose wait is kept by hand, toasts raised outside the one place that owns
them, and durations written into components.

- **Four rules and no values** (styling §1, §7). A control that starts work a person waits
  for answers the press: it gives, shows it is working, then says done or why not. A
  second press does nothing, done waits until the change is on screen, and a failure
  keeps what was typed. One place owns those states and raises every toast. Speeds and
  curves are named once, in one stylesheet. Reduced motion is honored there, once, and a
  spinner keeps turning.
- **Defaults in a new guide**
  ([feedback and motion](guides/feedback-and-motion.md), added to `MANIFEST`): the runner
  `useAction`, which returns the action's result and awaits a refresh before it says done;
  two speeds and one curve (140 ms and 240 ms); reduced motion that keeps color and
  opacity changes; `aria-disabled` rather than `disabled` on a working control; and a
  reference number only for the server's own faults, through a new `isServerFault` in
  `api.ts`. A product takes, tunes or replaces them without recording a deviation.
- **Two boundary rows and one test** (architecture §3, §13) hold the toast import, the
  timing classes and the runner's behavior. The product names its runner and toast module
  in its row.
- Styling's *Deviations* section moves from §7 to §8. Nothing in this repo or the adopter
  repos linked to it by number.

## 2.8 — 2026-12-13

Four corrections, raised by one product repo and checked against the others that pin the
standard. In three places the standard asked a conforming product to build something it
has no use for, or left it no conforming shape for something several products do; the
fourth is wording that had gone stale. **Nothing is retroactive.** Four things change
for a repo conforming to 2.7, and each is recorded as a gap rather than fixed on bump:
public routes that read or write one tenant's rows through `global()` now belong in the
narrowed `public` set; a product with passwords and no self-serve reset now records that;
an invite-only product whose OAuth callback creates accounts outside a pending invite now
records that; and so does a guest link whose token misses the record-token practices.
Everything else here only widens what conforms.

- **The auth path tables fix where a flow goes, not which flows a product has**
  (conventions §3; ops §1, §4, §4.1, §7). Sign-in, sign-out and the session read always
  exist. Password reset exists in every product with passwords, behind `RL_RESET` and
  Turnstile, and is now a rule of its own rather than a row in a table. Sign-up,
  verify-email, accept-invite and OAuth exist where the product has the flow behind them,
  and a product without sign-up declares no `RL_SIGNUP`. OAuth is optional rather than
  Google by default, and is a way to sign in as well as to sign up: in a product without
  sign-up, the callback signs in an existing account or accepts a pending invite sent to
  the provider's verified email, and creates an account no other way. Read as a list of
  flows to build, 2.7 asked an invite-only product for onboarding with no consumer,
  against the rule `config/` and environments already follow.
- **A public route family can be scoped to one tenant by a public identifier** (ops §5;
  architecture §4, §10; tenant scoping guide). Guest-facing products have routes with no
  principal that read and write one tenant's rows: a booking page, a waitlist, a queue, a
  published tour that takes leads. In 2.7 their only conforming home was `global()`, which
  takes tenant isolation off exactly the routes most exposed to the internet. A family
  declared public — by `allowPublic` or by `"public"` in the authorization map — now
  resolves the owning tenant from a public identifier in its path, a tenant's slug or a
  published resource's, through `global()`, only when the target exists, is not deleted
  and is published. `middleware/scope.ts` hands it `forTenant(db, tenantId).public`: a
  narrowed method set that is a member of what `forTenant` returns, not a fourth factory,
  and holds no reference back to the full repo. The slug is a public address, not a
  credential. A link meant for one recipient, or one that must be revocable, carries a
  record token: random, stored on its record, checked inside the `public` method that
  acts on that record, and never resolved into a `Principal`, which would pass
  `requireAuth` and open the staff app to anyone holding a booking link. Record tokens
  follow ordinary practice: 128 random bits, reads only on `GET`, kept out of logs and
  away from third parties, one `NOT_FOUND` for a wrong token or a missing record, and
  expiry with the record. A token for a party with standing access, such as an embed
  issued to one site, stays an `integration` credential. The `public` member is the audit
  list for anonymous tenant writes, as `forTenantAsStaff` is for cross-tenant access.
  "Never from a client-supplied id" stays true for every other family.
- **A disposable tenant's rows may be wiped** (ops §5). A tenant holding only data the
  product generated to throw away — a sales demo, a test fixture, never a customer's test
  workspace — is marked `disposable` when it is created. A migration's trigger keeps the
  mark from changing. A wipe hard-deletes whole tables for the tenant, all of them when
  it is retired or a named set when it is restaged, and each wipe method checks the mark
  through one helper and throws on a real tenant, with a worker test holding that. The
  product's own delete actions stay soft even there. Demos that restage their timeline
  daily write hundreds of rows a day; soft-deleted, that grows D1 without bound and leaves
  tombstones in every read, for data nobody will ever ask support to recover. Real tenants
  keep soft delete without exception.
- **The reference-implementations paragraph names no version** (architecture §14). It
  still said the reference repos carry deviations "from 2.0" and that "2.0 is the target
  for new work". It now says the same of whichever version is current, so it does not go
  stale at the next bump: the reference repos record their gaps, and nothing is
  retroactive unless a changelog entry says so.

## 2.7 — 2026-11-07

Password hashing is raised to OWASP's minimum. This came out of a product repo's
re-kickoff review, which asked which hash is actually better and found that the
standard's own parameters fell short of it. **Retroactive in the weak sense:** a repo
hashing at `p=1` keeps working, and raising `p` is a one-constant change. The existing
rehash-on-sign-in rule then migrates every active account with no reset. Worth doing
rather than recording.

- **scrypt is `N=2¹⁴, r=8, p=5`, not `p=1`** (ops §4). OWASP's scrypt minimums trade
  memory against parallelism, from `N=2¹⁷, p=1` (128 MiB) down to `N=2¹³, p=10`. A Worker
  isolate cannot spend 128 MiB on one hash, so `N=2¹⁴` (16 MiB) is the practical
  ceiling, and OWASP pairs it with `p=5`. 2.0–2.6's `p=1` did a fifth of that work. `p`
  costs CPU, not memory: about 90 ms per hash instead of 19 ms, measured with Node on a
  2024 laptop, paid once per sign-in under the Workers Paid ceiling ops §4 already
  assumes.
- **Argon2id is named, and deliberately not the default** (ops §4). It is OWASP's first
  choice, but Workers' `node:crypto` does not implement it, and the Wasm alternative
  means a third-party dependency on the auth path. It becomes the default when
  `node:crypto` gains it, and the rehash rule migrates accounts to it.
- **The PBKDF2 deviation is capped at 100,000 iterations, and a test holds the cap**
  (ops §4). Cloudflare's edge rejects higher counts. Local workerd does not, so a
  higher count passes every test and fails every production sign-in, which is how one
  product repo found the cap. The section now also gives the deviation's actual reason
  to exist: at 100,000 iterations (7.5 ms on the same laptop) it is the one conforming
  hash that can fit a Free-plan request. Its stated "trade" is now quantified as one
  sixth of OWASP's PBKDF2 work factor, with no memory-hardness.

## 2.6 — 2026-09-08

Corrections from a product repo's review of 2.5, and from its re-review of this entry's
first draft, all in one direction: where the standard left a default that could reach
production, or a hole only a test would catch, it now fails closed. **Retroactive in the weak sense** for the wrangler layout and the
exact-match catch-all — a repo keeps working, and each is a small edit worth making —
and **additive** everywhere else.

- **The unnamed top level of `wrangler.jsonc` is local development; production lives
  under `env.production`, named the slug** (ops §9; architecture §8, §9; bootstrap guide).
  2.5 put production at the top level and argued that starting under `env.production`
  forces a rename when staging appears. That was wrong — a product deployed as `widgets`
  from `env.production` adds `widgets-staging` and renames nothing — and it left
  wrangler's own default pointing at production, which is exactly the unpredictable blast
  radius 2.5's script rule exists to remove. Cloudflare's guidance is the same: a root you
  do not use is one you never deploy without `--env`. Every environment block sets `name`
  explicitly, so a repo already deployed as `widgets` moves its bindings under
  `env.production` and keeps its Worker, routes and database. Where the build is
  environment-aware, as it is on this stack, both halves of a deploy name the
  environment, `CLOUDFLARE_ENV` for the build and `--env` for the deploy.
- **A route that declares no authorization fails closed at runtime** (ops §2, §8;
  architecture §4, §11, §13). Per-route guards plus the table-walk test remain conforming;
  a single authorization map read by one middleware, `403` for anything it does not name,
  is the stronger mechanism and the default for a product with more than a rank. The
  guard names in the standard illustrate a rank model and were never a mandate for one;
  the map declares capabilities and bitflags the same way. The map's middleware matches
  the map's own keys against the request; Hono's matched-route list ends in the shell
  catch-all and is for the walk test only.
- **`isAppPath()` matches declared paths exactly** (conventions §2; architecture §7;
  bootstrap guide). A prefix match served a `200` shell for every undeclared path under
  `/app` and left the client router to 404 — the stale deep link, the one URL that most
  needs an honest status, logged as a success. An open-ended app path declares itself
  with a trailing `/*`.
- **Dictionaries are TypeScript, and `satisfies` holds the keys** (conventions §4, §7;
  architecture §11, §13). 2.1 wrote the dictionaries as JSON and added a parity test
  because the typechecker "cannot hold JSON against a TypeScript map" — while
  architecture §3 already asked for a typed object. A `satisfies` clause rejects a
  missing code and an orphan key in every locale at compile time; the test keeps the one
  thing a type cannot see, an empty sentence. A JSON dictionary fed to a translation
  platform is a recorded deviation.
- **`X-Request-Id` is validated before it is adopted** (conventions §4; ops §9). Accepted
  only when it matches `^[A-Za-z0-9_-]{8,64}$`, replaced otherwise. An id the Worker
  writes into every log line and reflects in a header is one it has to own the shape of.
- **One lint rule earns its place: `no-floating-promises`, type-aware, over `src/worker/`**
  (ops §9; architecture §8, §13). A promise nobody awaits typechecks cleanly and, on
  Workers, is cancelled when the response returns unless it went to `ctx.waitUntil`. That
  is a correctness rule of this runtime, not a style, and the one thing typecheck cannot
  hold. `void promise` is the deliberate opt-out.
- **A named failure is not a `500`** (conventions §4). `500` still carries `INTERNAL`
  alone. What the product can name and did not cause — an upstream timeout, a database
  that would not answer — is `502`–`504` with a code of its own, open like every other
  status. 2.4's rationale, that anything nameable belongs at a `4xx`, was too narrow. A
  failure the product detects in its own state stays `INTERNAL` on the wire and is named
  in the log as the error's `cause`; a wire code the client cannot act on exists only for
  the log, and that is what `cause` is for.
- **`config/routes.ts` exports at least six names, not exactly six** (conventions §2;
  bootstrap guide). A further pure function over `APP_PATHS` keeps the one-file-to-grep
  property; a further constant would not, and is still forbidden.
- **The bootstrap serving table no longer contradicts ops §2.** `/api/v1/nope` was listed
  as a `404`; anonymous under a family mount it is `401`, signed in it is `403` on the map
  and `404` under guards, and a `verify:serving` written from the old row failed on a
  conforming repo.
- **Two boundary seed rows sharpened** (architecture §13). The `fetch(` row matched
  `store.fetch(`, about thirty false hits in one repo; it now excludes a preceding dot or
  word character while still catching `window.fetch(`. The DOM-global row's message says
  a local named `window` is renamed, not allowlisted.

## 2.5 — 2026-09-08

Environments and script names. **Retroactive in the weak sense**: a repo keeps working as
it is, and renaming scripts is a package.json edit, but the bare names this replaces are
actively unsafe across repos, so it is worth doing rather than recording.

- **Every script that could target more than one environment names the one it targets**,
  the local one included (architecture §8). No bare `deploy`, `db:migrate` or `seed`.
  Across this portfolio the bare name had already drifted to opposite meanings —
  `db:migrate` applying to a laptop in one repo and to production in another — which makes
  the most-typed command the one whose blast radius nobody can predict. `:remote` is
  retired as a name: it describes the mechanism and says nothing once there are two remotes.
- **Deploy never migrates** (ops §9). The two must be separable to express a migration that
  lands while the previous code still serves, which is what makes a schema change safe.
- **Top level is production; staging arrives later as `env.staging`** (ops §9). Wrangler
  deploys a named environment as `{name}-{env}`, so config that starts under
  `env.production` forces a Worker, route and database rename on the day staging appears.
  A product with one environment declares no `env` block at all.
- **The one-file rule keeps its conclusion and loses its reasoning.** It claimed two files
  drift where one cannot, "on the bindings both share". Environments share no bindings:
  every binding key is non-inheritable and wrangler makes overriding one mean overriding
  all. One file is still the default, now for the reason that actually holds — one diff,
  and `--env` is a flag rather than a path.

## 2.4 — 2026-09-08

`401` and `429` open up. `500` stays the one status that carries a single code.
**Additive**: `UNAUTHORIZED` and `RATE_LIMITED` remain valid at their statuses, so a repo
that sends only those conforms unchanged and gains somewhere to grow.

- 2.1 justified closing three statuses on the grounds that the client's *reaction* is
  fixed. That is weaker than the claim that matters: the *sentence* is fixed. A caller who
  was never signed in and one whose session a password change revoked (ops §3) both get a
  `401` and deserve different sentences — so closing the status recreated, one status over,
  the flattening the open registry exists to end. Same argument for `429`, where ops §7
  already mandates separate limiter bindings.
- Seeded at `401`: `SESSION_EXPIRED`, `SESSION_REVOKED`. `429` opens without new seed
  codes; ops §7's bindings are the natural axis for a product to split on.
- The client still never reads a response's status. `statusOf(code)` reads the shared
  registry, which is build-time knowledge, and is confined to `api.ts` by a boundary row so
  it cannot become the back door to rendering by status.
- `500` stays closed on principle: an unhandled error has nothing to say, and anything the
  product can name is a handled refusal belonging at a `4xx`.

## 2.3 — 2026-09-08

Two fixes to what 2.1 shipped, both found by a product repo adopting it. **Neither is a
rule change**: the rules stand, the examples that implement them were wrong.

- **The boundary script tests code, not prose** (architecture §13). It scans raw file text,
  so every comment mentioning a pattern tripped its row. Measured against a real repo, the
  app-path row flagged 22 files of which 20 were docblocks, and the rational response to
  twenty false failures is to delete the row. The script now blanks block, template and
  line comments before matching, and reports `file:line` instead of `file`.
- **The dictionary parity test moves to `test/client/errors.test.ts`** (conventions §4,
  architecture §11, §13). It reads the dictionaries through the `@/*` alias, which
  architecture §9 gives to the app alone, so it never resolved in the shared tier. A test
  spanning two tiers belongs to the narrower one.

## 2.2 — 2026-09-08

One rule: an authenticated route family mounts `requireAuth` at its prefix, before it
mounts any route, in addition to the per-route guard 2.1 added (ops §2). An anonymous
request to a path under that prefix is then `401` whether or not the path exists.
**Retroactive in the weak sense**: a repo whose families authenticate per route only is
conforming today and records the gap; a repo that already mounts at the prefix — the
reason this rule exists — stops recording it as a deviation.

- The mount authenticates, the route authorizes. Neither replaces the other: the mount is
  the guard no route author can forget, the per-route guard is the one a test can prove.
- A `401` for a path that does not exist is the intended behaviour, not a bug to route
  around. A route table is not a secret; a hole that opens when someone forgets a guard is.

## 2.1 — 2026-09-07

The error registry grows, and one script holds every boundary. **2.1 is additive**: a repo
at 2.0 conforms as it stands — the eight codes remain valid, `params` is optional, and a
boundary script keeps its name until the next rule is added. New work follows 2.1.

- `src/shared/errors.ts` is a map of code → HTTP status, seeded with the eight, grown one
  code per distinct refusal. A code names the refusal, never the route; a fixed-vocabulary
  value becomes its own code, never a param. `401`, `429`, `500` keep one code each.
- The envelope gains `params` (flat; `count` selects the plural). The client renders by
  `code` alone, never by status: an unknown code renders `STALE_CLIENT`, no envelope
  renders `UNREACHABLE`; `httpStatus` is read only in `api.ts`.
  `test/shared/errors.test.ts` proves every locale mirrors the registry.
- `scripts/check-boundaries.mjs` — one table-driven script — replaces
  `scripts/check-db-boundary.mjs`; the standard ships the seed rows (architecture §13),
  the product grows the table, a dropped seed row is a recorded deviation.
- Guards register in `GUARDS`; `allowPublic` is the explicit opt-out;
  `test/worker/routes.test.ts` fails on any `/api/v1` route that declares neither.

## 2.0 — 2026-09-06

The four-document set is complete: `architecture` (revised), `conventions` (new), `ops`
(new), `styling` (filled). Written against a survey of eight product repos; every rule
carries a why. **Nothing in 2.0 is retroactive** — a repo built to 1.7 conforms to 2.0 by
recording its deviations in its README.

- `marketing/` is `site/` (landing, docs, blog, legal, pricing). `src/` stays `src/`.
- The authenticated app lives under `/app/*`; public product surfaces are declared in
  `PUBLIC_PREFIXES`; `run_worker_first` is derived from `config/routes.ts`.
- Auth vocabulary is `sign-in` / `sign-up` / `sign-out`; pages under `/app/auth/*`; API
  under `/api/v1/auth/*`; session read at `GET /api/v1/auth/session`; `GET /api/health`.
- Response contract: `{ item }` and `{ items, nextCursor, total? }`; errors
  `{ error: { code, message, details?, traceId } }`; `204` for actions; `X-Request-Id`.
- Every list endpoint is paginated: strict query validation, keyset by default, opaque
  cursor, `total` opt-in.
- Sessions are D1 rows resolved with API keys and integration tokens into one
  `Principal`; JWTs only for short-lived single-purpose tokens; scrypt for passwords.
- Tenancy accessors are always `forTenant` / `forTenantAsStaff` / `global`; the `db/`
  boundary is enforced by `scripts/check-db-boundary.mjs` in `check`.
- Every cookie is `${slug}_${purpose}`. `test/{worker,client,shared,e2e}` at the root.
  Migrations always named. Canonical script names. Prettier. The shadcn token contract
  with `.dark` always present.

## 1.7 — 2026-09-06

Relocated from `docs.michaelchen.me` (a built Astro site) to this plain-markdown repo.
Source is now the published artifact: the v1.3-committed / v1.6-published split that
went unnoticed for six weeks cannot recur, because no build step sits between them.

- Standards split into a set under one version: `architecture`, `styling`, and —
  from v2.0 — `conventions` and `ops`.
- Framework-neutral: §3 no longer says "React SPA". Vue is the default, React is
  equally conforming; the contract is everything around the framework.
- Reference implementations named: `anysign` (Vue), `tabler` (React).
- Template repo + `create-<stack>` script recorded as decided-against, with evidence.
- Site-absolute links rewritten as relative file paths.

No rule changes. A product conforming to 1.6 conforms to 1.7 unchanged.

## 1.0 – 1.6

- **1.6** — Restructured to normative-only: implementation how-tos moved to
  the guides; rationale essays and roadmap material removed. No rule changes.
- **1.5** — `db/` required by default as the tenant-isolation chokepoint:
  per-request scoped accessors constructed in scope middleware
  (global/tenant/staff taxonomy, `forTenantAsStaff()` for sanctioned
  cross-tenant access). Single-tenant products may relax to a growth path.
- **1.4** — Realigned onto ecosystem defaults: `components/ui/`, worker
  `services/`, generated `Env` via `wrangler types`, `#config/*` as a real
  subpath import, `~/*` for marketing, vitest workers pool, app `public/`
  prefix rule, Astro built-in i18n.
- **1.3** — Extracted to a canonical single-source standard; examples
  genericized; base-token contract added to §5.
- **1.2** — Scope narrowed to repository structure; worker internals became
  later-phase stubs (§10–§12).
- **1.1** — Split cross-surface sharing into `config/` + `styles/`; route
  paths moved to `config/routes.ts`.
- **1.0** — Initial: one-Worker three-surface layout, serving model, build
  pipeline.
