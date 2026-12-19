---
version: 1.0.0
---

# Context docs

A context doc is a short note beside the code that tells the next agent how one topic works: the model, the rules, the reasons, the traps. Read this before writing one, and whenever a change touches code that one describes.

**The rule:** a context doc changes in the same change as the code it describes. A stale doc is worse than none, because the agent trusts it.

## Where they live

```txt
apps/main/context/<topic>.context.md
apps/api/context/<topic>.context.md
packages/<name>/context/<topic>.context.md
```

- **One topic per file**, named for the topic (`access-model`, `search-indexing`), not for a component or a ticket.
- **One owner per topic.** The app that decides the behaviour holds the full model. Another app gets its own file only for how it uses that model, and links to the owner for the rest.
- Links between docs are relative (`[blog](blog.context.md)`, `[room](../../api/context/room.context.md)`).

## When a topic earns one

Write one when a newcomer would have to open several files to learn it, or could not learn it from code at all:

- a flow across files or apps (checkout, live updates, sign-in landing);
- a model other code must obey (access, plans, offers);
- a vendor kept behind a boundary (analytics, support chat);
- a constraint that looks like a mistake until explained (a loading order, a cache rule, a `noindex` page).

One component, or behaviour a single file makes plain, needs a code comment at most. When a doc for the topic already exists, extend it.

## Anatomy

Front matter, title and opening come first; `Changelog` comes last. Between them, use only the sections the topic needs.

| Section | Holds |
| --- | --- |
| Front matter | `title`, `version`, `updated`, `owner` |
| Opening, 1–3 sentences | What it is and the one decision that shapes it. For a wide topic, add "Read this before touching …" and links to the neighbouring docs |
| How it fits together | Table of part → path, when the topic spans more than about four files |
| Rules | One bullet per rule, **the rule in bold**, then the reason or the symbol that enforces it |
| A section per concept | A state table, numbered flow or price table. Named for the concept (`Founder status`), not `Details` |
| Adding or changing X | Numbered steps for the change people will make most: a new event, a new vendor, a new gated feature |
| Not yet | What is deliberately missing, and anything still untested |
| Changelog | One line per version, newest first |

`owner` is the app or package path. When the topic is split, say who holds what: `apps/main (the model itself: apps/api/context/access-model.context.md)`.

### Template

```md
---
title: Support chat in the web app
version: 1.0.0
updated: YYYY-MM-DD
owner: apps/main
---

# Support chat

The chat loads on every page but stays hidden until someone presses **Support** in the account card.

## Rules

- **`src/lib/support/chat.ts` is the only file that imports the vendor SDK.** It is imported on demand, so the SDK stays out of the root preload graph.
- **Sign-out calls `resetSupportChat`**, so the next person on the device starts a fresh chat.
- **A missing `CLIENT_CHAT_ID` means no chat and no error.** Dev leaves it unset.

## Changing vendor

1. Rewrite `src/lib/support/chat.ts` against the new SDK, keeping its exports.
2. Replace `CLIENT_CHAT_ID` in `.env.example` and each environment.

## Changelog

- **1.0.0** (YYYY-MM-DD): First version.
```

## What to write

Write what the code cannot say for itself.

- **The reason with the rule.** "Never add a `meta` array beside it: TanStack replaces the array rather than merging it, so the social tags would vanish." A rule without its reason gets undone by the next refactor.
- **Exact names.** Paths from the app root, symbols, routes, status and error codes, constants, all in backticks, so every claim can be found with one search. Give a tunable value with its constant: 2 minutes (`HIDDEN_GRACE_MS`).
- **Edge behaviour.** What happens when it is missing, not synced, offline, expired, raced or signed out.
- **Where the real check is.** Say when something only shapes the screen and the api enforces it.
- **Open ends.** Mark drafts, assumptions and untested paths as such.
- **Present tense, plain words, current state only.** History goes in the changelog; plans go in `Not yet`.

Leave out what a lookup answers better: prop lists, full type definitions, a file's line-by-line logic, package versions. Leave out secrets and personal data: name the env key, never its value.

Check every path, symbol and number against the code before writing it. If the code and an existing doc disagree, find out which is right before changing either.

## Length

Most docs fit in 40–120 lines. Past about 150, look for a second topic and split it out, leaving a link. A paragraph holding more than three facts becomes bullets or a table. A changelog past about 20 lines drops its oldest entries; git keeps them.

## Versioning

Every edit bumps `version`, sets `updated` to today, and adds a changelog line.

| Bump | When |
| --- | --- |
| Major | The model changed: what a reader knew before is now wrong |
| Minor | A new section, rule or behaviour |
| Patch | Wording, a moved path, a corrected detail |

A changelog line says what changed for the reader, in one sentence: `- **1.2.0** (YYYY-MM-DD): Hidden tabs keep the socket for 2 minutes.`

## Pointing agents at them

An agent reads a context doc only if something always loaded sends it there. Put this in the root `AGENTS.md`, and in `CLAUDE.md` if the project keeps both, with one line per topic that is costly to miss:

```md
# Context docs

Each app and package keeps notes on how it works in `context/*.context.md`. Before changing an area, list its `context/` folder and read the docs that match. Always read:

- `apps/api/context/access-model.context.md` for accounts, roles, plans or entitlements
- `apps/api/context/payments.context.md` for billing

When you change code a context doc describes, update the doc in the same change: bump `version`, set `updated`, add a changelog line.
```

## Writing or updating one

1. **Find the doc.** Search every `context/` folder for the topic, its symbols and its paths. Done when you know which docs mention the code, or that none does.
2. **Read the code it covers**, through each file in the flow. Done when you can name the source of every claim you will make.
3. **Write or edit**, replacing statements that are no longer true instead of adding beside them. Done when no sentence describes the old behaviour outside the changelog.
4. **Version it**, and fix docs in other apps that link to or repeat what changed. Done when the checklist holds.

## Checklist

- [ ] The file is `context/<topic>.context.md` in the app or package that owns the topic, and covers one topic.
- [ ] Front matter has `title`, `version`, `updated` and `owner`; `version` and `updated` match the top changelog line.
- [ ] The opening says what it is and the decision behind it, in three sentences or fewer.
- [ ] Each rule that could look arbitrary carries its reason.
- [ ] Every path, symbol, route and number exists in the code today.
- [ ] Nothing is repeated from another context doc; it is linked.
- [ ] Unbuilt or untested work sits under `Not yet`.
- [ ] No secrets or personal data.
- [ ] The root `AGENTS.md` has the context section, and names this doc if it is costly to miss.
