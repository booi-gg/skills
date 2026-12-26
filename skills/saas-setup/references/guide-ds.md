---
version: 3.0.0
---

# Set up the design-system package

Build the shared UI package, `packages/ds` (`@pkg/ds`). Every reusable component and every colour token lives here. Names, tokens, fonts and components come from the project's approved design boards; make those first with [`guide-design.md`](./guide-design.md). It is a private workspace package consumed directly from TypeScript source. It owns reusable UI and its theme; applications own product screens and app-shell CSS.

**Components are written by hand on [Base UI](https://base-ui.com).** No shadcn, no Storybook. One development-only page in the app shows every component.

## Outcome

Finish with this boundary:

```text
workspace root
├── package.json
├── pnpm-workspace.yaml
├── packages/
│   ├── ds/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   └── <component>.tsx
│   │   │   ├── lib/
│   │   │   │   └── cn.ts
│   │   │   ├── fonts/                  optional self-hosted fonts
│   │   │   ├── styles/
│   │   │   │   ├── ds.css              imports only
│   │   │   │   ├── colors.css          every colour: raw values, roles, Tailwind names
│   │   │   │   ├── theme.css           fonts, type, radius, spacing, shadow
│   │   │   │   ├── base.css            element defaults
│   │   │   │   └── overrides.css       portal pieces with no className hook
│   │   │   ├── index.ts                the public list of exports
│   │   │   └── vite-env.d.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── typescript-config/
│       └── base.json
└── apps/
    └── <consumer>/
        ├── src/styles/globals.css
        ├── package.json
        └── vite.config.ts
```

The setup is complete when:

- the DS package typechecks;
- the `/components` page renders every component and state, styled;
- a consumer imports JavaScript from the package root;
- a consumer imports CSS from the explicit CSS subpath;
- Tailwind generates utilities used inside both the DS source and consumer source;
- a component can be added, exported, shown on `/components`, and consumed without a deep import.

## Establish the boundary first

Inspect the target workspace before changing files. Resolve these facts from existing config; ask only when the repository cannot answer them:

- package scope (the guides use `@pkg`, so `@pkg/ds`);
- workspace glob and package manager;
- React, TypeScript, Vite, and Tailwind major versions;
- shared TypeScript config location;
- first consumer application;
- whether the package is private source code or a published compiled library;
- the approved Foundations board and the font source;
- which components are actually needed now.

Use this guide unchanged for a private monorepo package compiled by its consumer. A publishable package is a different boundary: it needs a build output, declaration emission, published CSS handling, an externalization policy, and `exports` pointing to `dist`. Confirm that architecture before adapting this guide.

## The choices

| Concern | Choice |
| --- | --- |
| Package | private ESM workspace package named `@pkg/ds` |
| Distribution | exports `src/index.ts` directly; no DS build artifact |
| React | peer dependency and dev dependency |
| Behaviour | Base UI primitives, wrapped by hand |
| Styling | Tailwind CSS v4, CSS-first configuration |
| Colour | one file, `colors.css`: raw values → roles → Tailwind names |
| Rest of the theme | `theme.css`: fonts, type, radius, spacing, shadow |
| Components | typed wrappers, `data-slot`, `className` override via `cn` |
| Variants | `class-variance-authority` only when a real variant matrix exists |
| Public API | `src/index.ts` names each export |
| Docs | the app's `/components` page, development only |
| Consumer | imports `@pkg/ds` and `@pkg/ds/ds.css` |

Direct source exports make `@source ".."` and consumer-side Tailwind/Vite compilation essential.

## 1. Register the workspace package

The root workspace must include `packages/*`:

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

Create `packages/ds/package.json`. Match versions already used by the target repository. The versions below are the known-good snapshot from September 2026; they are a fallback, not an instruction to downgrade or duplicate another workspace version.

```json
{
  "name": "@pkg/ds",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "exports": {
    ".": "./src/index.ts",
    "./ds.css": "./src/styles/ds.css"
  },
  "scripts": {
    "typecheck": "tsc"
  },
  "dependencies": {
    "@base-ui/react": "^1.10.0",
    "@pkg/icons": "workspace:*",
    "class-variance-authority": "^0.7.1",
    "cn": "^0.5.2"
  },
  "devDependencies": {
    "@pkg/typescript-config": "workspace:*",
    "@types/react": "catalog:",
    "@types/react-dom": "catalog:",
    "react": "catalog:",
    "react-dom": "catalog:",
    "typescript": "catalog:"
  },
  "peerDependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

Add a runtime dependency only when a component uses it. Base UI already covers buttons, inputs, select, checkbox, switch, tabs, dialog, popover, menu and toast, so check it before adding another library. Self-hosted fonts (`@fontsource/*`) are dependencies too.

Runtime imports belong in `dependencies`. React remains a peer so the app and DS share one React instance; it is also a dev dependency so typechecking works inside the package.

Add the consumer dependency:

```json
{
  "dependencies": {
    "@pkg/ds": "workspace:*"
  }
}
```

The package needs no `build` task in this source-distributed architecture. Its meaningful pipeline task is `typecheck`.

## 2. Configure TypeScript

Extend the workspace's strict base config. The DS override must use DOM types, React JSX, and bundler resolution:

```json
{
  "extends": "../typescript-config/base.json",
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["ES2023", "DOM"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "verbatimModuleSyntax": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "erasableSyntaxOnly": true,
    "noFallthroughCasesInSwitch": true,
    "resolvePackageJsonImports": true
  },
  "include": ["src"]
}
```

Keep `vite-env.d.ts` when Vite types are needed:

```ts
/// <reference types="vite/client" />
```

`moduleResolution: "Bundler"` is deliberate: package `imports`, source exports, CSS imports, and Vite resolution are bundler concerns. Do not inherit a Node-only resolver here.

## 3. Create the internal and public import surfaces

The internal class utility is a single source of truth. It knows Tailwind's default names only, so teach it the custom ones from `theme.css`:

```ts
// src/lib/cn.ts
import { createCn } from "cn/config";

export const cn = createCn({
  extend: {
    theme: {
      radius: ["card", "inner"],
      shadow: ["float", "modal"],
      text: ["title"],
    },
  },
});
```

One public list:

```ts
// src/index.ts
export { Button } from "./components/button";
export { Input, Textarea } from "./components/field";
export { cn } from "./lib/cn";
```

Apply these import rules:

- Package consumers import runtime UI and public types from `@pkg/ds`.
- Package consumers import global styles once from `@pkg/ds/ds.css`.
- Component files import siblings and internal utilities relatively; they do not import their own public barrel.
- Export only supported public components and types. A type needed by consumers is exported explicitly with `type`.
- A new component is not complete until `src/index.ts` exports it.

The public barrel is intentional even if a generic performance lint rule warns about barrels. It defines the package boundary. Turn `oxc/no-barrel-file` off for this file if warning-free CI requires it; do not replace consumer imports with deep paths.

## 4. Set up Tailwind CSS v4 and the theme

There is no `tailwind.config.js`. Tailwind v4 configuration lives in CSS, and Vite loads the Tailwind plugin.

**Every colour lives in one file, `src/styles/colors.css`.** Everything else the theme needs is in `theme.css`. `ds.css` only imports:

```css
/* src/styles/ds.css: the consumer imports "tailwindcss" before this file. */
@import "./colors.css"; /* every colour token */
@import "./theme.css"; /* fonts, type, radius, spacing, shadow */
@import "./base.css"; /* element defaults, focus ring, reduced motion */
@import "./overrides.css"; /* portal pieces with no className hook */

/* Components ship as source: let the consumer's Tailwind see their classes. */
@source "..";
```

Leave out `overrides.css` until something needs it.

### `colors.css`

Three sections, in this order. The values come from the approved Foundations board ([`guide-design.md`](./guide-design.md)); those below are an example.

```css
/* 1. Raw values, named for what they are. Only section 2 reads them. */
:root {
  --black: #000000;
  --ink: #0a0a0a;
  --grey-950: #111111;
  --grey-925: #171717;
  --grey-900: #1f1f1f;
  --grey-850: #262626;
  --grey-800: #2e2e2e;
  --grey-750: #3d3d3d;
  --grey-600: #5c5c5c;
  --grey-450: #8f8f8f;
  --grey-400: #a1a1a1;
  --grey-200: #d4d4d4;
  --grey-100: #ededed;
  --white: #ffffff;
  --lime: #c6f432;
  --lime-bright: #daff6b;
  --lime-16: rgb(198 244 50 / 0.16);
}

/* 2. Roles, named as on the Foundations board. A theme or tone overrides these and nothing else. */
:root {
  --canvas: var(--black);
  --surface-1: var(--grey-950);
  --surface-2: var(--grey-925);
  --surface-3: var(--grey-850);

  --line-subtle: var(--grey-900);
  --line: var(--grey-800);
  --line-strong: var(--grey-750);

  --fg: var(--grey-100);
  --body: var(--grey-200);
  --muted: var(--grey-400);
  --faint: var(--grey-450);
  --placeholder: var(--grey-450);
  --disabled: var(--grey-600);

  --accent: var(--lime);
  --accent-hover: var(--lime-bright);
  --accent-fill: var(--lime-16);
  --on-accent: var(--ink);
}

/* 3. Tailwind names. Mapping only, no values. */
@theme static inline {
  --color-*: initial; /* removes Tailwind's own palette */

  --color-black: var(--black);
  --color-white: var(--white);

  --color-canvas: var(--canvas);
  --color-surface-1: var(--surface-1);
  --color-surface-2: var(--surface-2);
  --color-surface-3: var(--surface-3);
  --color-line-subtle: var(--line-subtle);
  --color-line: var(--line);
  --color-line-strong: var(--line-strong);
  --color-fg: var(--fg);
  --color-body: var(--body);
  --color-muted: var(--muted);
  --color-faint: var(--faint);
  --color-placeholder: var(--placeholder);
  --color-disabled: var(--disabled);
  --color-accent: var(--accent);
  --color-accent-hover: var(--accent-hover);
  --color-accent-fill: var(--accent-fill);
  --color-on-accent: var(--on-accent);
}
```

### Colour roles

The same word is used on the board, in CSS and in the class.

| Role | For | Class |
| --- | --- | --- |
| `canvas` | page ground | `bg-canvas` |
| `surface-1` | panels, cards, dialogs, inputs | `bg-surface-1` |
| `surface-2` | hover, selected row, muted fill | `bg-surface-2` |
| `surface-3` | avatars, selected segment | `bg-surface-3` |
| `line-subtle` | dividers, flat cards | `border-line-subtle` |
| `line` | buttons, inputs, floating UI | `border-line` |
| `line-strong` | badges, status pills | `border-line-strong` |
| `fg` | headings, labels | `text-fg` |
| `body` | paragraphs | `text-body` |
| `muted` | supporting text | `text-muted` |
| `faint` | metadata, timestamps | `text-faint` |
| `placeholder` | empty fields | `text-placeholder` |
| `disabled` | disabled controls only | `text-disabled` |
| `accent` | the primary action, the active thing | `bg-accent` |
| `accent-hover` | its hover and pressed state | `bg-accent-hover` |
| `accent-fill` | faint accent wash, focus halo | `bg-accent-fill` |
| `on-accent` | text and icons on `accent` | `text-on-accent` |

Add a role only when the board has it. Common additions: `bar` (a ground between `canvas` and `surface-1`), `danger` with `on-danger` (errors and destructive actions, if the product uses a colour for them), `chart-1` to `chart-5`. A product whose Spec bans status colours shows an invalid field with `line-strong`, an icon and a message instead.

### `theme.css`

Values sit directly in a plain `@theme`:

```css
@theme {
  --font-display: "Instrument Serif", Georgia, serif;
  --font-sans: Satoshi, system-ui, sans-serif;
  --font-mono: "Geist Mono Variable", ui-monospace, monospace;

  --text-title: 15px;
  --text-title--line-height: 1.3;
  --text-title--font-weight: 600;

  --spacing: 0.25rem; /* one unit: p-1 is 4px, gap-4 is 16px */

  --radius-card: 20px;
  --radius-inner: 16px;

  --shadow-float: 0 12px 32px rgb(0 0 0 / 0.5);
  --shadow-modal: 0 24px 64px rgb(0 0 0 / 0.7);
}
```

Border widths use Tailwind's own `border` and `border-2`.

### Rules

- **Components use only the colours `colors.css` registers.** `--color-*: initial` means Tailwind's palette (`bg-red-500`) and the raw values (`bg-grey-950`) produce no CSS. In an arbitrary value, use the role: `var(--line)`.
- **Colours use `@theme static inline`.** `inline` puts `var(--muted)` into the utility itself, so a tone that overrides `--muted` reaches `text-muted`. Under plain `@theme` the colour resolves once on `:root` and the tone never arrives. `static` keeps every `--color-*` variable available to app CSS.
- **Themes and tones override section 2 only**, as another block in `colors.css`: `[data-theme="light"] { --canvas: var(--white); --fg: var(--ink); }`, or `.tone-inverse { … }`. Never override a `--color-*` variable or a raw value.
- **A size never shares a name with a colour role.** `--text-body` and `--color-body` both claim `text-body`; Tailwind keeps the colour and drops the size without a warning. Name sizes `title`, `display`, `label`, and set the body size through Tailwind's own `text-sm` or `text-base`.
- **In `@theme` the prefix decides what a variable does**: `--text-*` is a font size, `--color-*` a colour. Use `:root` for a variable that must not become a utility.
- **Teach `cn` every custom size, radius and shadow name** (`src/lib/cn.ts`, [section 3](#3-create-the-internal-and-public-import-surfaces)). Otherwise `rounded-full` from a caller doesn't replace `rounded-card`, and `text-title` disappears next to `text-muted`.

### Adding a colour

1. Put it on the Foundations board, and check its contrast ([`guide-design.md`](./guide-design.md#4-check-then-get-approval)).
2. In `colors.css`, add the raw value (section 1), the role (section 2) and the Tailwind name (section 3), plus an override in each theme or tone where it changes.
3. Add it to the colour swatches on the `/components` page.

Put a global override in `overrides.css` only when a portal or third-party library cannot be styled from the component.

### Consumer CSS

The consumer's global stylesheet must import Tailwind before the DS stylesheet and before normal CSS rules:

```css
@import "tailwindcss";
@import "@pkg/ds/ds.css";

/* App-shell keyframes and layout rules follow. Colours stay in @pkg/ds. */
```

This order gives the DS access to Tailwind's layers while keeping app-specific CSS outside the shared package. Import the stylesheet once at the application root, not from individual components.

The consumer Vite config must include Tailwind:

```ts
import tailwindcss from "@tailwindcss/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

Do not add a PostCSS or Tailwind config file unless another target tool actually requires it.

## 5. Choose and load fonts once

Font files and font tokens are separate responsibilities:

- `--font-*` tokens name the families used by components.
- The application document loads those families for production.

For remote fonts, add preconnect and stylesheet links through the consumer framework's document/head API, or import them:

```css
@import url("https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,200..800&family=Caveat:wght@400;600&family=Space+Mono:wght@400;700&display=swap");
```

For self-hosted fonts, add `@font-face` declarations and ensure the consumer build can resolve the asset URLs (a `@fontsource` package imported from `ds.css` does this). Choose one strategy. Do not keep unused local font files while runtime CSS loads different remote families.

## 6. Follow the component contract

Use the smallest of these shapes that fits.

### Native or primitive wrapper

```tsx
import { Input as InputPrimitive } from "@base-ui/react/input";
import type { ComponentProps } from "react";

import { cn } from "../lib/cn";

function Input({ className, ...props }: ComponentProps<"input">) {
  return (
    <InputPrimitive
      data-slot="input"
      className={cn(
        "border-line bg-surface-1 text-fg placeholder:text-placeholder h-10 rounded-full border px-4",
        "focus-visible:border-accent focus-visible:ring-accent-fill focus-visible:ring-3",
        "aria-invalid:border-line-strong",
        "disabled:cursor-not-allowed disabled:opacity-50",
        className
      )}
      {...props}
    />
  );
}

export { Input };
```

Extend the underlying element or primitive props instead of manually recreating them. Keep default classes first, state classes next, caller `className` last, and spread remaining props onto the rendered primitive.

### Variant component

Use CVA when variants form a real, reusable matrix:

```tsx
import { cva, type VariantProps } from "class-variance-authority";
import type { ComponentProps } from "react";

import { cn } from "../lib/cn";

const badgeVariants = cva("inline-flex items-center", {
  variants: {
    tone: {
      neutral: "bg-surface-2 text-fg",
      accent: "bg-accent text-on-accent",
    },
  },
  defaultVariants: { tone: "neutral" },
});

type TBadgeProps = ComponentProps<"span"> & VariantProps<typeof badgeVariants>;

function Badge({ className, tone, ...props }: TBadgeProps) {
  return (
    <span
      data-slot="badge"
      className={cn(badgeVariants({ tone }), className)}
      {...props}
    />
  );
}

export { Badge };
export type { TBadgeProps };
```

Use a plain union and conditional classes for one small component-specific branch. Do not introduce CVA for a single boolean.

### Compound component

Expose separately named pieces when callers need composition, as with `Card`; give one component with props when every caller wants the same shape, as with a confirm `Dialog` or a `Select`. Keep behavior in the Base UI root and style each part.

### Component invariants

- Components are reusable UI primitives; product data, routing, network calls, and feature copy stay in the app.
- Files use kebab case; exported React components use PascalCase.
- Every meaningful public element gets a stable `data-slot`.
- Preserve native and primitive accessibility semantics.
- Use only the [colour roles](#colour-roles): no palette names, no hex.
- Include hover, focus-visible, disabled, invalid, open/closed, and reduced-motion behavior when applicable.
- Use `sr-only` text for icon-only controls.
- Components import icons from `@pkg/icons` ([`guide-icons.md`](./guide-icons.md#packagesds)).
- Compose primitives rather than wrapping away their APIs.
- Import directly inside the package to avoid cycles through its own barrel.
- Add an abstraction only after a real repeated contract exists.

## 7. Show every component on one page

The consumer app has a `/components` route that renders each component in each of its states, to compare with the Components board. It exists in development only:

```tsx
// apps/main/src/routes/components.tsx
import { createFileRoute, notFound } from "@tanstack/react-router";

import { ComponentGallery } from "#/screens/component-gallery";

export const Route = createFileRoute("/components")({
  beforeLoad: () => {
    if (!import.meta.env.DEV) {
      throw notFound();
    }
  },
  component: ComponentGallery,
});
```

- Import from `@pkg/ds`, so the page exercises the public API.
- Show disabled, pending, invalid and empty states, and give overlays a button that opens them.
- Keep product screens off it.

## 8. Integrate a consumer

The consumer needs four connections:

1. workspace dependency: `"@pkg/ds": "workspace:*"`;
2. Tailwind Vite plugin;
3. global CSS imports in the required order;
4. application-level providers needed by selected components.

Use components only through the public API:

```tsx
import { Button, Card } from "@pkg/ds";
```

Mount package-wide providers once, near the root (a toast provider, for example). Portal components must be tested inside the real app because stacking contexts and safe-area rules are consumer concerns.

App-specific layout, route transitions, and product keyframes belong after the DS imports in the consumer's global stylesheet. A colour always goes in `colors.css`, even when only one app uses it. Promote any other style into the package only when a DS component itself requires it.

## 9. Add a component end to end

1. Check it is drawn on the Components board with its states.
2. Choose native HTML, a Base UI primitive, or a specialized library for behavior.
3. Add only the runtime dependency that choice requires.
4. Implement typed props, accessibility, colour roles, states, `data-slot`, and `className` override.
5. Export it, and its consumer-facing types, from `src/index.ts`.
6. Add it to the `/components` page with every state.
7. Typecheck the package and run `pnpm check`.
8. Look at `/components` next to the board.

The component is complete only when the consumer can use it without a deep import or local CSS repair.

## Validation

```sh
pnpm check
```

```sh
pnpm build
```

```sh
pnpm typecheck
```

TypeScript can pass while Tailwind misses a source directory, so also look at the rendered page. Check:

- default, hover, focus-visible, disabled, and invalid where applicable;
- keyboard operation and accessible names;
- light/dark or surface variants actually supported by the project;
- portals above application content;
- animations under reduced motion;
- responsive sizing at the smallest supported viewport;
- consumer import and CSS behavior after a clean build.

## Final checklist

- [ ] Package is included by the workspace glob
- [ ] Package is private ESM and exports source plus `./ds.css`
- [ ] React is a peer and a dev dependency
- [ ] Runtime component libraries are package dependencies
- [ ] TypeScript uses bundler resolution
- [ ] No shadcn and no Storybook files or dependencies
- [ ] Tailwind v4 is configured through CSS and the Vite plugin
- [ ] `src/styles/ds.css` includes `@source ".."`
- [ ] Consumer imports Tailwind before DS CSS
- [ ] Fonts load in the app document
- [ ] Every colour is in `src/styles/colors.css` (raw values → roles → Tailwind names) and nowhere else; `--color-*: initial` clears every unregistered colour
- [ ] Role names and values match the approved Foundations board
- [ ] No size token shares a name with a colour role, and `cn` knows every custom size, radius and shadow
- [ ] Components use typed primitive props, role colours only, `data-slot`, and caller class overrides
- [ ] Stable components and public types are exported
- [ ] `/components` shows every component and state, and 404s in production
- [ ] Typecheck, lint and consumer build pass
