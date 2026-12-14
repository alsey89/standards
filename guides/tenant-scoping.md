# Tenant Scoping Wiring

How to implement the tenant-isolation rules in
[architecture §4 and §10](../standards/architecture.md): one shared D1 database, a
tenant column on every tenant-owned table (`tenant_id`, or the product's own
noun — `org_id`, `temple_id`, `company_id`), and a per-request scoped
accessor that makes an unscoped — or wrongly-scoped — query unrepresentable in
route and service code.

## The model

One shared database. Tenancy is a **filter, not a database boundary**: every
tenant-owned table carries a tenant column, and every query includes
`WHERE <tenant column> = ?`. The column is the product's noun (`tenant_id`,
`org_id`, `temple_id`, `company_id`) — the three accessor names below never
change with it. The accessor exists so that filter is baked in rather than
remembered. Name the accessor `repo` in code, never `db` — it wraps the
shared database; it is not a database handle, and nothing in this pattern is
database-per-tenant.

## The accessor factories (`src/worker/db/scope.ts`)

```ts
// src/worker/db/scope.ts — constructed once per request from a verified credential
import { and, eq, isNull } from "drizzle-orm";
import type { Db } from "./client";        // the drizzle client, built once from env.DB
import { invoices } from "./schema/invoices";

const notDeleted = (t: { deletedAt: unknown }) => isNull(t.deletedAt);

export function forTenant(db: Db, tenantId: string) {
  return {
    // every method closes over tenantId — it is never a parameter
    listInvoices: () =>
      db.select().from(invoices)
        .where(and(eq(invoices.tenantId, tenantId), notDeleted(invoices))),
  };
}
export type TenantRepo = ReturnType<typeof forTenant>;
```

Because the tenant id is closed over at construction and never appears as a
parameter, the classic multi-tenant bug — filtering by a client-supplied
workspace id — has no place to happen south of the middleware. Soft delete is
enforced the same way: every scoped method filters through the shared
`notDeleted` helper, applied inside the accessor — not left for each call
site to remember.

Two companion factories:

- **`src/worker/db/global.ts`** — the unscoped query modules `global(db)`
  returns, for tenant-free tables: user lookup by email, session
  create/validate, password-reset tokens, global config, and resolving a
  public identifier to its tenant (below). `scope.ts` exports
  the `global` factory; `global.ts` implements what it hands back. The
  separate, loudly-named home is what keeps "unscoped" a visible decision
  instead of a quiet default.
- **`forTenantAsStaff(db, staff, tenantId)`** — the one sanctioned
  "id from user input" case: a **verified staff principal** picks a workspace
  to operate on. The authorization is the staff credential, not the id. The
  distinct name means `grep forTenantAsStaff` lists every cross-tenant access
  path in the product — exactly the list you want auditable.

### The public member (`forTenant(db, tenantId).public`)

A guest-facing product has routes with no principal that still read and write
one tenant's rows: a booking page at `/r/:tenantSlug`, a waitlist, a queue, an
embedded booking widget, a published tour that takes leads at
`/tours/:tourSlug`. They get a narrowed method set that `forTenant` itself
returns, not a fourth factory and not `global()`:

```ts
// src/worker/db/scope.ts
export function forTenant(db: Db, tenantId: string) {
  return {
    listReservations: (day: string) => …,   // staff: every guest's name and phone
    cancelReservation: (id: string) => …,
    // What an anonymous visitor may do to this one tenant, and nothing more.
    // This object is the audit list for anonymous tenant writes.
    public: {
      availability: (day: string) =>
        db.select({ startsAt: slots.startsAt, open: slots.open }).from(slots)
          .where(and(eq(slots.tenantId, tenantId), eq(slots.day, day), notDeleted(slots))),
      createBooking: (input: GuestBooking) =>
        db.insert(reservations).values({
          id: crypto.randomUUID(), tenantId, status: "requested",
          startsAt: input.startsAt, partySize: input.partySize,
          guestName: input.guestName, guestPhone: input.guestPhone,
        }),
      joinWaitlist: (input: GuestWaitlistEntry) =>
        db.insert(waitlist).values({
          id: crypto.randomUUID(), tenantId,
          partySize: input.partySize, guestName: input.guestName,
        }),
      // Acts on one record: takes that record's token, never its id.
      cancelBookingByToken: (token: string) =>
        db.update(reservations).set({ status: "cancelled" })
          .where(and(eq(reservations.tenantId, tenantId),
            eq(reservations.manageToken, token), notDeleted(reservations))),
    },
  };
}
export type TenantRepo = ReturnType<typeof forTenant>;
export type PublicTenantRepo = TenantRepo["public"];
```

The tenant id is closed over exactly as in the full set. Each insert names the
columns a visitor may set and sets the rest itself, so no input can choose
`tenantId`, `status` or `deletedAt` — spreading the input would leave that to
the validator's unknown-key setting, on the one write anyone can send.
`public` is its own object with no reference back to the full repo, so a route
holding it cannot reach `cancelReservation` even with a cast — which a
`Pick<TenantRepo, …>` type, hiding methods that are still there at runtime,
would not promise. Reads return only what a visitor may see: open slots, not
other guests' names.

The slug is a **public address, not a credential**. It is printed on flyers and
pasted into other sites, so it grants what any visitor on the internet may do
and nothing more; every write in `public` is an unauthenticated write, behind a
rate limit and, where it sends email, Turnstile ([ops §7](../standards/ops.md)).
A link meant for one recipient, or one that must be revocable, carries a
record token instead: the `public` method that acts on that record takes the
token and checks it, and the token never becomes a `Principal`
([ops §5](../standards/ops.md)). The page itself
lives outside `/app`, so its prefix (`/r`, `/tours`) is declared in
`PUBLIC_PREFIXES` ([conventions §2.1](../standards/conventions.md)).

## Construction site: scope middleware (`src/worker/middleware/scope.ts`)

Accessors are constructed **once per request, in
`src/worker/middleware/scope.ts`**, and handed down via Hono's typed context.
Construction reads a resolved `Principal` — the one shape a session cookie, an
API key, and an integration token all resolve into upstream, before any route
runs ([ops §2](../standards/ops.md)) — never a raw credential.

Resolution and the guards themselves live in a sibling file,
`src/worker/middleware/principal.ts` ([ops §2](../standards/ops.md)); `scope.ts`
does nothing but turn an already-verified principal — or, for a public
family addressed by a public identifier, the tenant it resolves to — into the scope its
route family is entitled to. It is one of exactly three places allowed to touch the
D1 binding at all — the others being `src/worker/index.ts`, which needs it for
`scheduled()`, and `src/worker/db/` itself.

```ts
// src/worker/middleware/scope.ts — the sole scoped-accessor construction site
import { client } from "../db/client";   // wraps env.DB in the drizzle client
type Authed = { Bindings: Env; Variables: { principal: Principal; repo: TenantRepo } };
type PubTenant = { Bindings: Env; Variables: { repo: PublicTenantRepo } };

// mounted after resolvePrincipal + requireAuth from middleware/principal.ts
export const tenantScope = createMiddleware<Authed>(async (c, next) => {
  const { tenantId } = c.var.principal;        // verified upstream, never client input
  c.set("repo", forTenant(client(c.env.DB), tenantId));   // sole construction site
  await next();
});

export const publicScope = createMiddleware<Pub>(async (c, next) => {
  c.set("repo", global(client(c.env.DB)));     // unscoped, deliberately
  await next();
});

// public, identifier-addressed families only: the slug is an address, not a credential
export const publicTenantScope = createMiddleware<PubTenant>(async (c, next) => {
  const db = client(c.env.DB);
  // null unless the tenant exists, is not deleted and has its public page on
  const tenant = await global(db).findPublicTenant(c.req.param("tenantSlug"));
  if (!tenant) throw new ApiError("NOT_FOUND");
  c.set("repo", forTenant(db, tenant.id).public);   // PublicTenantRepo, never TenantRepo
  await next();
});

// staff planes only: the workspace is picked, the staff principal is the authority
export const staffScope = createMiddleware<Staff>(async (c, next) => {
  const target = c.req.param("tenantId");
  c.set("repo", forTenantAsStaff(client(c.env.DB), c.var.principal, target));
  await next();
});
```

Routes read `c.var.repo` and pass it to services; services take `(repo, args)`
and never see the raw binding:

```ts
// src/worker/routes/admin.ts
admin.get("/invoices", async (c) => {
  const { items, nextCursor } = await listOverdue(c.var.repo, c.req.query());
  return c.json({ items, nextCursor });   // the list envelope — conventions §4
});
```

Because the accessor lives in the context *type*, a route family without a
scope middleware has no `repo` at all — a public route reaching for
tenant-scoped methods is a compile error, not a code-review catch, and so is an
identifier-addressed route reaching past `public`.

## The scope taxonomy

Each route family declares its scope once, at the mount point in `index.ts`.
Not every family resolves a tenant — that's the taxonomy, not a workaround:

| Route family | Middleware | Scope injected |
|---|---|---|
| sign-in / reset / sign-up where it exists | `publicScope` | `global` — pre-tenant by nature; sign-in *mints* the credential and resolves the tenant into the session |
| public, addressed by a public identifier (booking page, waitlist, queue, embed, published tour) | declared public (`allowPublic`, or `"public"` in the authorization map) + `publicTenantScope` | `forTenant(…).public` — owning tenant resolved from the slug through `global()`, only if published; only what an anonymous visitor may do |
| authenticated app | `requireAuth` + `tenantScope` | `forTenant` — tenant id from the session |
| webhooks / integrations | per-integration verify + `tenantScope` | `forTenant` — tenant id resolved from the verified signature/token |
| system admin | `requireRank(...)` + `staffScope` | `forTenantAsStaff` — verified staff principal picks the workspace |
| cron / `scheduled()` | none (no request) | `src/worker/index.ts` constructs `forTenant(env.DB, tenantId)` per tenant in its loop |

Notes per family:

- **Sign-in** queries by email through the `global` accessor, verifies the password,
  looks up the user's workspace membership — that lookup is where the tenant
  is *resolved* — and writes the session with `tenantId` in it. Every later
  request gets its scope from that session via `requireAuth` + `tenantScope`.
- **Multi-workspace users**: the session carries the active workspace;
  switching workspaces rewrites the session. "Tenant comes from the session"
  stays true.
- **Webhooks** have no cookie; they verify the signature, map the verified
  token to a tenant, then construct `forTenant` — same invariant, different
  credential.
- **Public, identifier-addressed** families have no principal; the slug in the
  path *addresses* a tenant, or a published resource one tenant owns, without
  authorizing anything, and the `public` member is the whole of what it
  reaches. A resource-addressed family resolves the same way with its own
  lookup (`findPublishedTour(tourSlug)` returning the owning tenant id). A
  route there that needs more than `public` offers is a route that needs a
  principal.
- **Cron** has no request context; `forTenant` is a plain function, so the
  scheduled handler constructs one per tenant as it iterates.

## What conformance checks

From [architecture §13](../standards/architecture.md) and
[ops §5](../standards/ops.md):

- **Enforced by `scripts/check-boundaries.mjs` in `npm run check` — the first
  row of the boundary table ([architecture §13](../standards/architecture.md)):**
  the D1 binding — `env.DB`, `.prepare(`, `drizzle(` — appears only in
  `src/worker/index.ts`, `src/worker/middleware/scope.ts`, and under
  `src/worker/db/`. Every route, service and `lib/` module receives the
  accessor (or a `D1Database`) as a parameter instead.
- **Grep:** `forTenantAsStaff` call sites are the complete cross-tenant
  access list — audit it in review.
- **Review fact (not mechanizable):** the scope middleware constructs its
  accessor from the resolved `Principal` verified upstream
  ([ops §2](../standards/ops.md)). A route that passes any client-supplied id
  into `forTenant()` defeats the chokepoint. The one id that comes from the
  request is a public family's identifier (a slug, or a record token),
  resolved through `global()` inside `publicTenantScope` only when its target
  is published or live, and it yields only `.public`.
- **Review fact (not mechanizable):** the `public` member of `forTenant` is the
  complete list of what an anonymous visitor can do to a tenant, writes
  included — audit it as you audit `forTenantAsStaff`. Each method is safe to
  call with any input from anyone: it does only what any visitor may do, or it
  acts on one record and checks that record's token itself. Each read returns
  only what a visitor may see, and each write sits behind a rate limit
  ([ops §7](../standards/ops.md)).
