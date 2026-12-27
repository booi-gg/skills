# Changelog

`SKILL.md` and every file in `references/` carry their own version (`metadata.version` in `SKILL.md`, `version` in each guide's frontmatter). This file is the history for all of them. Agents using the skill never need to read it.

## Versioning

Semver, per file:

| Bump | When | Example |
| --- | --- | --- |
| Major | A rule changed, so a project built to the old version must migrate | a module renamed or removed, a different provider or pattern |
| Minor | Something added or reworded with a new instruction, and old projects stay correct | a new section, a new checklist item, a new example |
| Patch | Wording or example names only, no new instruction | a typo, a renamed placeholder |

Bump `SKILL.md`'s major whenever any guide's major moves, or when a guide is added or removed. Every change adds an entry here under a new skill version, naming each file and its new version.

## 7.1.0 (2026-12-27)

Copy in JSON becomes a stated rule that lint enforces.

- **`guide-copy.md` 1.1.0.** New: the rule with right and wrong examples, where app screens keep their copy, how to shape the JSON, shared layouts that take a `copy` prop, the `react/jsx-no-literals` setup and what it misses, moving an existing app, checklist.
- **`SKILL.md` 7.1.0.** Copy in JSON is an invariant.

## 7.0.0 (2026-12-26)

**Cloudflare moves from Wrangler to `cf`.** Workers are configured in `cloudflare.config.ts` and deployed with the `cf` CLI. Major because Worker config and the deploy and database commands all changed. The design system also moves to Base UI alone.

**Migrating to `cf`:** a project on `wrangler.jsonc` can stay with `guide-split-workers.md` 2.1.0. To move: install `@cloudflare/vite-plugin` 2 and `cf`, remove `wrangler`, write `cloudflare.config.ts` (`cf migrate --dry-run` shows a starting point), give the api its own `vite.config.ts` and `vitest.config.ts`, and change the database scripts to `cf d1 migrations apply <id> --dir …`.

The move to `cf`:

- **`guide-split-workers.md` 3.0.0.** `cloudflare.config.ts`, modes, `vite dev` for the api, `cf deploy`.
- **`guide-db.md` 3.0.0.** `cf d1` commands, by database id; `--local` or the real database.
- **`guide-route.md` 3.0.0.** Domains and the prerender entry in the new config.
- **`guide-payments.md` 3.0.0.** Payment settings are set per mode in `cloudflare.config.ts`.
- **`guide-structure.txt` 4.0.0.** New config files; no `stories/`.
- **`guide-auth.md` 2.0.1, `guide-backend.md` 1.0.1.** New names for secrets and log tailing.

Also:

- **`guide-ds.md` 3.0.0.** Base UI only. No shadcn, no Storybook; a development-only `/components` page. A project that has them keeps working; to move, rewrite the generated components on Base UI and replace the stories with that page.
- **`guide-icons.md` 2.0.0.** No shadcn exception.
- **`guide-design.md` 2.0.0.** Boards are compared with `/components`.
- **`guide-stacks.md` 3.0.0.** Names Base UI and `cf`.
- **`guide-lint.md` 1.3.0.** The `staged` block and hook file written out.
- **`SKILL.md` 7.0.0.**

## 6.1.0 (2026-12-26)

Email goes out through AWS SES or Resend, one per project. Projects on SES stay correct.

- **`guide-mail.md` 2.1.0.** New: choosing the provider, what differs between them, and removing an address from the provider's own suppression list. The rest of the guide no longer assumes SES.
- **`guide-split-workers.md` 2.1.0.** The go-live DNS step covers both providers.
- **`SKILL.md` 6.1.0.** The email task row names the choice.

## 6.0.0 (2026-12-25)

The database is Cloudflare D1. Neon, Hyperdrive and `pg` are gone. Major because the provider, the schema dialect and the way to write atomically all changed.

**Migrating:** a project on Neon and Hyperdrive can stay there with `guide-db.md` 1.0.0. To move, redefine the tables with `drizzle-orm/sqlite-core`, start a new migration history, replace every `db.transaction()` and `.for("update")` with a conditional update, a constraint or `db.batch()`, copy the data across (dates become UTC milliseconds), set the Better Auth adapter to `provider: "sqlite"`, then swap the `hyperdrive` binding for `d1_databases`.

- **`guide-db.md` 2.0.0.** D1 through `drizzle-orm/d1`. `drizzle-kit` generates migrations and `wrangler` applies them. New: D1 limits, SQLite column types, atomic writes without transactions, table rebuilds that delete child rows, a local database for `pnpm dev`, what Drizzle v1 changes. Removed: the per-invocation connection rule, `DATABASE_URL`, `db:studio`.
- **`guide-auth.md` 2.0.0.** SQLite adapter with transactions off, integer dates.
- **`guide-split-workers.md` 2.0.0.** `d1_databases` replaces `hyperdrive`; local and go-live migration steps.
- **`guide-structure.txt` 3.0.0, `guide-stacks.md` 2.0.0.** D1 replaces Hyperdrive and Postgres.
- **`guide-payments.md` 2.1.0.** Billing tests run against a local D1 database.
- **`SKILL.md` 6.0.0.** D1 in the description.

## 5.0.0 (2026-12-19)

Design gets its own guide, and every colour token moves into one file in `packages/ds`. Major because a guide was added and colour names changed.

**Migrating:** a project on the old three-file theme keeps working. To move, merge the colours of `tokens.css`, `semantic.css` and `theme.css` into `colors.css`, put the other values in `theme.css`, then rename the roles (`text-text-1` → `text-fg`, `text-text-2` → `text-muted`, `border-edge-2` → `border-line`, `bg-accent-1` → `bg-accent`; `surface-1` was the page ground and is now `canvas`, so cards move from `surface-2` to `surface-1`). Replace `border-xs` / `border-sm` with Tailwind's `border` / `border-2`.

- **`guide-design.md` 1.0.0.** New. `PRODUCT.md` with Impeccable, picking a direction, the four Claude Design boards (Foundations, Components, Spec, Logo) and what each must hold, computed contrast, user approval, the handoff to code, `DESIGN.md`, changing the design later, checklist.
- **`guide-ds.md` 2.0.0.** One `colors.css` (raw values → roles → Tailwind names) replaces `tokens.css` and `semantic.css`; `theme.css` holds the rest. Roles have names instead of numbers, the same on the board, in CSS and in the class. New: the role table, the size and colour name clash, teaching `cn` custom names, the shadcn name map and its run-once rule, generated files in `src/shadcn/`. Fixed: paths that pointed at `src/ds.css`, and examples that used unregistered colours. The package is `@pkg/ds`.
- **`guide-structure.txt` 2.0.0.** `packages/ui` is now `packages/ds`, with its styles shown; no `tokens.css` in the app; `PRODUCT.md` and `DESIGN.md` at the root.
- **`SKILL.md` 5.0.0.** Design task row, the colour token invariant, the design step when starting a project.
- **`guide-blog.md` 1.1.1, `guide-copy.md` 1.0.2, `guide-gis.md` 1.0.2, `guide-icons.md` 1.0.1, `guide-lint.md` 1.2.1, `guide-module.md` 1.0.2, `guide-pages.md` 1.2.1.** `packages/ui` is now `packages/ds`.

## 4.0.0 (2026-12-19)

Context docs get their own guide. Major because a guide was added; no existing rule forces a migration.

- **`guide-context.md` 1.0.0.** New. `context/<topic>.context.md` beside the code: when a topic earns one, anatomy and template, what to write and leave out, length, versioning, the `AGENTS.md` pointer, steps and checklist.
- **`SKILL.md` 4.0.0.** Context docs task row; a step to update context docs before verifying; "context docs" in the description and the any-host line.
- **`guide-structure.txt` 1.1.0.** `context/` in the app trees; structure rule 12.

## 3.0.0 (2026-11-20)

Icons get their own guide. Major because a guide was added; no existing rule forces a migration.

- **`guide-icons.md` 1.0.0.** New. `packages/icons` (`@pkg/icons`): Phosphor re-exported per icon from its own subpath, only icons in use, custom icons on `IconBase`, the lint boundary, usage (accessibility, size, colour, weight), Lucide kept to vendored shadcn output, changing library, checklist.
- **`SKILL.md` 3.0.0.** Icons task row; "icons" in the description and the any-host line.
- **`guide-pages.md` 1.2.0.** Icons come from `@pkg/icons`, not `packages/ui` or the page folder. This corrects a clash with `guide-structure.txt`, which already put every icon in `packages/icons`.
- **`guide-lint.md` 1.2.0.** Icon library boundary (`@phosphor-icons/*` banned outside `packages/icons`); `oxc/no-barrel-file` off for the icons index.
- **`guide-ds.md` 1.1.0.** Lucide only in shadcn-generated files; hand-written components import from `@pkg/icons`.
- **`guide-structure.txt` 1.0.2.** Links `guide-icons.md` from the tree and from structure rule 10.

## 2.0.0 (2026-11-20)

The skill now targets a SaaS that sells software (subscriptions and one-time purchases) to its own users. Tenants, tenant subdomains, Stripe Connect stores and physical goods are gone.

- **`SKILL.md` 2.0.0.** Scope line, task table, the cookie invariant (now any user-supplied code on any subdomain) and Names (`user`, `account`; no `tenant`, `handle`, `owner`, `customer`). Versioning added.
- **`guide-payments.md` 2.0.0.** Rewritten. A billing module in `features/billing` (`startCheckout`, `openPortal`, `getAccess`, `hasFeature`) over a `PaymentProvider` interface, with one adapter per provider in `integrations/payment/`. A catalog in `packages/shared`, access read from our own tables, the webhook used as a hint followed by a fresh read, `provider` stored on every row, and a Stripe adapter over `fetch` (form encoding, pinned version, signature check). Includes changing provider (Polar, Paddle) and a checklist. Stripe Connect, orders, stock, shipping and early-access grants are removed.
- **`guide-subdomain.md` removed.** Its non-tenant go-live items moved to `guide-split-workers.md`.
- **`guide-route.md` 2.0.0.** Hosts are now the apex plus `admin.{ROOT_DOMAIN}` only: no wildcard, `p/$handle` routes, `handleFromHost` or `tenantUrl`. The prerender options are reframed around the admin host (`isAdminHost`). Examples renamed (`useMyProfile`, `emailSearchSchema`).
- **`guide-mail.md` 2.0.0.** One module (`features/mail`). The tenant outbox (`features/email`, per-tenant consent, broadcasts, auto-pause, sending limits) is removed.
- **`guide-split-workers.md` 1.1.0.** Go-live checklist added. Dev note no longer mentions tenant subdomains.
- **`guide-blog.md` 1.1.0.** `blog.{ROOT_DOMAIN}` is a plain custom domain; there is no wildcard to claim it from.
- **`guide-pages.md` 1.1.0.** Prerender warning is about the admin host. Example island is `ui/waitlist-form.tsx`.
- **`guide-api-client.md` 1.1.0.** The `no_tenant` branch is removed from the app-wide error handler. Examples now say "public pages".
- **`guide-lint.md` 1.1.0.** Payment SDK boundary in `apps/api`.
- **`guide-copy.md` 1.0.1, `guide-module.md` 1.0.1.** Placeholder examples (`{email}`, `{name}`) and the email-voice line.
- **`guide-auth.md` 1.0.1, `guide-gis.md` 1.0.1.** Tenant wording removed.
- **`guide-structure.txt` 1.0.1.** `integrations/payment/` annotated. Prerender note mentions the admin host.
- **`guide-analytics.md`, `guide-backend.md`, `guide-db.md`, `guide-ds.md`, `guide-functions.md`, `guide-stacks.md` 1.0.0.** Unchanged; versioned from here.

## 1.0.0

Baseline: every file as it was before versioning started (commit `3f7ee8c`, "add analytics guide with vendor migration"), including tenants, tenant subdomains and the Stripe Connect payments guide.
