---
version: 3.0.0
---

# Database: Drizzle on Cloudflare D1

How the schema is defined, how migrations are applied, how race-sensitive writes stay atomic without locking transactions, and the D1 limits that shape the code.

Auth's tables and adapter are in [`guide-auth.md`](./guide-auth.md).

## The shape

| Piece | Choice |
| --- | --- |
| Database | Cloudflare D1 (SQLite) |
| Worker database access | the `DB` binding on `apps/api`; no connection string, no pool |
| Query builder | `drizzle-orm`, through `drizzle-orm/d1` |
| Migrations | `drizzle-kit` generates them into `packages/db/migrations/`; `cf d1 migrations apply` applies them |
| Race-sensitive writes | Conditional updates, constraints and `db.batch()` |

```text
packages/db/
  drizzle.config.ts
  migrations/
  src/
    index.ts        createDb(d1): the only way to get a client
    schema/
      index.ts      drizzle-kit's single entry
      app.ts        product tables
      auth.ts       Better Auth tables, hand-reviewed
apps/api/src/lib/db.ts   getDb(env): createDb(env.DB)
```

`packages/db` is imported only by `apps/api`. A `no-restricted-imports` rule in the root `vite.config.ts` makes a stray import a lint failure.

**Choose Postgres instead** when the product needs more than 10 GB in one database, many concurrent writers, or heavy analytics queries. Decide before launch, because moving later means rewriting the schema and migrating the data.

## The client

```ts
import { drizzle, type AnyD1Database } from "drizzle-orm/d1";

export const createDb = (d1: AnyD1Database) =>
  drizzle(d1, { casing: "snake_case", schema });

export type Db = ReturnType<typeof createDb>;
```

`AnyD1Database` keeps Workers types out of `packages/db`. Services take `db: Db` as an argument.

Call `getDb(c.env)` inside the handler. Building a client opens no connection, so it costs almost nothing, and bindings belong to the invocation that received them.

Leave D1 read replication off. Auth and billing read immediately after they write, and a replica can serve stale authorization or product state.

## Limits

| Limit | Value | What to do |
| --- | --- | --- |
| Database size | 10 GB on Workers Paid, can't be raised | Keep files and large blobs in R2; delete expired rows from a cron |
| Concurrency | one query at a time per database | Index every column used in a `WHERE`, join or sort; keep queries short |
| Bound parameters | 100 per query | Join or use a subquery instead of loading ids and passing them to `inArray`. Chunk what's left: `inArray` lists, and bulk inserts, where rows × columns must stay within 100 |
| Row, string or blob | 2 MB | Store the content in R2 and its key in the row |

Local dev may not reproduce production's concurrency or size limits. Current values: <https://developers.cloudflare.com/d1/platform/limits/>.

## Schema

Tables live in `app.ts` and `auth.ts`, re-exported from `schema/index.ts`. The `export *` there is deliberate: it stops a new table from being silently absent from the migration diff. Exempt that file in the lint config's overrides.

**Keys are camelCase, columns are snake_case.** For the auth tables this is load-bearing: the Better Auth adapter resolves fields by object key, so `emailVerified` is Better Auth's name and not ours to rename. Set `casing: "snake_case"` in both `createDb` and `drizzle.config.ts`; if they differ, queries name columns the migrations never created.

SQLite has few column types, so the Drizzle mode carries the meaning:

| Value | Column |
| --- | --- |
| Id | `text()`. User ids too, because Better Auth generates string ids |
| Date and time | `integer({ mode: "timestamp_ms" })`: a `Date` in code, UTC milliseconds in the table |
| Boolean | `integer({ mode: "boolean" })` |
| JSON | `text({ mode: "json" }).$type<T>()` |
| Money | `integer()`, in the smallest currency unit |
| Enum | `text({ enum: STATUSES })`, with the list in `packages/shared`. That checks types only; add a `check()` when the database must refuse other values |

Generated ids and dates come from small helpers in the schema file, so every table does it the same way:

```ts
const id = () => text().primaryKey().$defaultFn(() => crypto.randomUUID());
const timestamp = () => integer({ mode: "timestamp_ms" });
const createdAt = () => timestamp().notNull().$defaultFn(() => new Date());
```

`$defaultFn` runs in the app, so seed SQL must supply those values itself.

In raw SQL, compare dates as milliseconds: `unixepoch()` returns seconds.

D1 enforces foreign keys by default.

## Migrations

```ts
// packages/db/drizzle.config.ts
export default defineConfig({
  casing: "snake_case",
  dialect: "sqlite",
  out: "./migrations",
  schema: "./src/schema/index.ts",
});
```

```ts
// apps/api/cloudflare.config.ts, under worker.env. Each mode names its own database.
DB: bindings.d1({ name: "<name>", id: "<id for this mode>" }),
```

`cf` takes the database **id**, not its name or binding, and does not read the migrations folder from the config, so the scripts in `apps/api/package.json` carry both. Keep the ids there the same as in the config.

| Script | Runs | Does |
| --- | --- | --- |
| `pnpm db:generate` | `drizzle-kit generate` in `packages/db` | Diffs the schema into a new migration; needs no database or credentials |
| `pnpm db:migrate:local` | `cf d1 migrations apply <id> --local --dir ../../packages/db/migrations` | Applies to the local database |
| `pnpm db:migrate:remote` | the same without `--local` | Applies to production, by hand, before deploying the code that needs it |

With a staging deploy, add `db:migrate:staging` (`cf d1 migrations apply <staging id> --mode staging --dir ../../packages/db/migrations`) and run it before production.

**Without `--local`, `cf d1` works on the real database.**

Applied files are recorded in the `d1_migrations` table. `cf d1 migrations apply` is the only tool that applies them: `drizzle-kit migrate` keeps a separate journal, and `drizzle-kit push` skips both the history and the seed rows.

To inspect data, use `cf d1 query <id> --local --sql "..."`, or the Cloudflare dashboard for a remote database.

- **Read every generated migration before applying it.**
- **Applied migrations are permanent.** Fix a bad one with a new forward migration.
- **Backfill before a tightening.** In one migration, fill the rows, then set `NOT NULL`. A row still unfilled fails the copy, and that migration rolls back.
- **Seed and reference rows belong in migrations.**

### Table rebuilds can delete child rows

SQLite can't alter most column properties in place. For a new `NOT NULL`, a type change or a changed foreign key, `drizzle-kit` creates a new table, copies the rows, drops the old table and renames the new one.

**Dropping a table that others reference with `ON DELETE CASCADE` deletes their rows.** Rebuilding `user` this way can wipe sessions, accounts and everything a user owns. The generated `PRAGMA foreign_keys=OFF` doesn't prevent it, because SQLite ignores that pragma inside a transaction. `PRAGMA defer_foreign_keys = on` delays constraint checks but doesn't stop cascades.

- Prefer changes that need no rebuild: add a nullable column, add a column with a constant default, or rename a column.
- For a rebuild with no cascading children, replace the `foreign_keys` pragmas with `PRAGMA defer_foreign_keys = on;` at the top.
- For a rebuild with cascading children, copy the child rows to a holding table first and restore them after, in the same migration. Compare row counts on a copy of real data before production.

D1 Time Travel can restore a database to an earlier minute. Note the time before every production migration.

### Drizzle v1

This guide targets stable Drizzle 0.x, which writes flat files (`migrations/0000_name.sql`). Two things change in v1:

- Each migration gets its own folder, so add `--pattern "../../packages/db/migrations/*/migration.sql"` to each migrate script. Converting the history renames files already recorded, so reconcile `d1_migrations` before applying anything.
- The `casing` option is replaced by `snakeCase.table(...)` from `drizzle-orm/sqlite-core`.

## Atomic writes

D1 has no interactive transactions: it rejects `BEGIN` and `COMMIT`, so `db.transaction()` doesn't work, and there are no row locks. **Never read a value, decide in JavaScript and then write it.** Another request can write in between. Close each race one of these ways:

**One conditional `UPDATE`** that checks and writes together, with the limit inside the `WHERE`. No returned row means the check failed:

```ts
const [claimed] = await db
  .update(workspace)
  .set({ seatsUsed: sql`${workspace.seatsUsed} + 1` })
  .where(and(eq(workspace.id, workspaceId), lt(workspace.seatsUsed, workspace.seatLimit)))
  .returning();
if (!claimed) {
  return c.json({ code: "no_seats", error: "No seats left" }, 409);
}
```

**A unique constraint with an upsert** (`onConflictDoUpdate`, `onConflictDoNothing`) when the race is two requests creating the same row.

**`db.batch([...])`** when several writes must land together. The statements run in order in one transaction, and an error in any of them rolls back all of them.

**An `UPDATE` that matches no rows is not an error,** so the rest of the batch still commits. When a later write depends on an earlier check, make the failed check an error with a constraint:

```ts
// The table has check("credits_not_negative", sql`${table.credits} >= 0`)
await db.batch([
  db.update(account).set({ credits: sql`${account.credits} - 1` }).where(eq(account.id, accountId)),
  db.insert(job).values({ accountId, id: jobId }), // rolled back when credits would go below 0
]);
```

Use no triggers. Side effects they would have done live in the app, for example new-user provisioning in Better Auth's `user.create.after` hook. Signup is not one transaction on D1, so a failure in the hook leaves the user in place: make provisioning safe to run twice.

## Where new code goes

| Need | Put it |
| --- | --- |
| A query | `getDb(c.env)` inside the handler |
| A new table | `schema/app.ts`, then generate and migrate |
| A change to an auth table | a CLI candidate reviewed into `schema/auth.ts`, then migrate |
| Something that must be atomic | a conditional update, a constraint or a batch |
| Seed or reference rows | a migration |
| A backfill or a constraint tightening | a new migration, checked for a table rebuild |

## Databases

| Database | Reached by |
| --- | --- |
| Production | the top-level `DB` binding; `--remote` |
| Staging, once there is a staging deploy | the `DB` binding in `staging` mode; `--mode staging` |
| Local | `pnpm dev`; `--local`. A SQLite file under `apps/api/.cloudflare/state/`, untracked |

`vite dev` uses the local database by default. It needs no account or network and can't touch shared data. Leave `dev: { remote: true }` off the binding. Run `pnpm db:migrate:local` after cloning and after pulling a new migration. To start over, delete the local state and migrate again.
