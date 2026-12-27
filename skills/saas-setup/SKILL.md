---
name: saas-setup
description: Full-stack SaaS setup with TanStack Start, Hono, Better Auth, Drizzle on Cloudflare D1 and Vite+, deployed on Cloudflare Workers (`cloudflare.config.ts`, `cf`). Use when scaffolding a project or changing its repo layout, Workers split, routes, hosts, marketing pages, feature modules, auth, database, payments and subscriptions, email, analytics, design system (boards, colour tokens, shared UI), icons, lint config, blog, product copy or context docs (`context/*.context.md`).
metadata:
  version: 7.1.0
---

# Project setup

A monorepo for a SaaS that sells software (subscriptions and one-time purchases) to its own users, with two Cloudflare Workers: `apps/main` (TanStack Start, web app only) and `apps/api` (Hono: every API call, auth, all bindings and secrets). Shared code lives in `packages/`. The guides for copy, modules, functions, pages, design, design system, icons, lint, payments, email, analytics and context docs apply on any host.

## Steps

1. **Pick the guides.** Find the task in the table below and read every guide its row names, from `references/`. Done when you have read each one, and `guide-structure.txt` too if files move or a package is added.
2. **Map the names.** Guides use neutral examples, listed under [Names](#names). Done when each example has its counterpart in the target project, or the project has no such concept and you have skipped that part.
3. **Build to the guide's rules and checklist.** Done when every item of the guide's checklist holds, and every [invariant](#invariants) still holds.
4. **Update the context docs.** If the project keeps `context/` folders, follow `guide-context.md` for each topic you changed. Done when no context doc describes the old behaviour.
5. **Verify.** Run the project's check script, then its build if runtime code changed. Done when both pass.

| Task | Read |
| --- | --- |
| Start a project, or choose a library | `guide-stacks.md`, `guide-structure.txt`, `guide-split-workers.md`, `guide-lint.md`; then `guide-design.md` before the first product screen |
| Move files, add a package or app | `guide-structure.txt` |
| Web and api Worker boundary, CORS, deploy, local dev | `guide-split-workers.md` |
| Hono routes, middleware, logging, queues, crons | `guide-backend.md`, `guide-functions.md` |
| Calling the api from the web app: `hc` client, handlers, query hooks, API errors | `guide-api-client.md`, `guide-functions.md` |
| A file route: loaders, search params, navigation, hosts, head | `guide-route.md` |
| A marketing page | `guide-pages.md`, `guide-copy.md` |
| A feature module | `guide-module.md`, `guide-functions.md`, `guide-copy.md`, `guide-api-client.md` if it calls the api |
| Any user-facing words, `content/` JSON, `{placeholders}` | `guide-copy.md` |
| Sign-in, sessions, protecting endpoints | `guide-auth.md` |
| Google One Tap or Identity Services | `guide-gis.md`, `guide-auth.md` |
| Schema, migrations, atomic writes | `guide-db.md` |
| Subscriptions, one-time purchases, checkout, billing portal, gating a feature on a plan, payment webhooks, changing payment provider | `guide-payments.md`, `guide-db.md` |
| Sending email, adding a sender, choosing AWS SES or Resend | `guide-mail.md` |
| Product analytics, error tracking, client logs, adding an event, changing vendor | `guide-analytics.md`, `guide-lint.md` |
| Host routing: apex and `admin.{ROOT_DOMAIN}`, prerendering, go-live domains | `guide-route.md`, `guide-split-workers.md` |
| Starting the look of an app: Claude Design boards, `PRODUCT.md`, `DESIGN.md`, rebrand, new theme | `guide-design.md`, `guide-ds.md` |
| `packages/ds`: a colour token, a Base UI component, the `/components` page | `guide-ds.md` |
| Icons: adding a library icon, drawing a custom one, changing icon library | `guide-icons.md`, `guide-lint.md` |
| Lint, format, workspace tasks | `guide-lint.md` |
| Blog | `guide-blog.md` |
| Writing or updating a context doc, pointing `AGENTS.md` at them | `guide-context.md` |

## Invariants

- `apps/main` calls `apps/api` over HTTP and holds no database access, bindings or secrets. `packages/db` is imported only by `apps/api`.
- Every word a user sees or hears in the web app lives in `content/en/*.json`, loaded through `data/copy.ts`. None is written in JSX, HTML or `.ts`.
- Route files stay thin, and generated route IDs survive deliberate file moves. `routeTree.gen.ts` is generated output.
- Each package owns its env: an untracked `.env` (or `apps/api/.dev.vars` for Worker secrets) beside the code that reads it, with names and safe placeholders in the matching `.env.example`.
- Every colour token lives in `packages/ds/src/styles/colors.css`. Apps and components use its role classes.
- Folders and workspace packages exist when they hold real code with a current consumer.
- No host under the root domain renders user-supplied HTML, scripts, embeds or CSS, because the session cookie reaches every subdomain.

## Names

| In the guides | Meaning |
| --- | --- |
| `apps/main`, `apps/api` | The web and api Workers |
| `@pkg/*`, `@app/*` | Workspace package scopes |
| `{ROOT_DOMAIN}`, `example.app` | The public domain |
| user | Someone signed up for the product |
| account, `accountId` | Who pays: the user today, an organisation if teams buy later |
| project, `first-project` | The main thing a user works on |
| `#/` | The web app's `src/` import alias |
