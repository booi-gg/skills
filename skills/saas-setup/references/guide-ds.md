---
version: 2.0.0
---

# Set up the design-system package

Build the shared UI package, `packages/ds` (`@pkg/ds`). Every reusable component and every colour token lives here. Names, tokens, fonts and components come from the project's approved design boards; make those first with [`guide-design.md`](./guide-design.md). It is a private workspace package consumed directly from TypeScript source. It owns reusable UI, its theme, and its Storybook; applications own product screens and app-shell CSS.

## Outcome

Finish with this boundary:

```text
workspace root
├── package.json
├── pnpm-workspace.yaml
├── packages/
│   ├── ds/
│   │   ├── .storybook/
│   │   │   ├── main.ts
│   │   │   ├── preview.css
│   │   │   └── preview.ts
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── index.ts
│   │   │   │   └── <component>.tsx
│   │   │   ├── shadcn/                 optional: generated files, never hand-edited
│   │   │   ├── labs/
│   │   │   │   └── index.ts
│   │   │   ├── lib/
│   │   │   │   ├── index.ts
│   │   │   │   └── utils.ts
│   │   │   ├── fonts/                  optional self-hosted fonts
│   │   │   ├── styles/
│   │   │   │   ├── ds.css              imports only
│   │   │   │   ├── colors.css          every colour: raw values, roles, Tailwind names
│   │   │   │   ├── theme.css           fonts, type, radius, spacing, shadow
│   │   │   │   ├── base.css            element defaults
│   │   │   │   └── overrides.css       portal pieces with no className hook
│   │   │   ├── index.ts
│   │   │   └── vite-env.d.ts
│   │   ├── stories/
│   │   │   └── <component>.stories.tsx
│   │   ├── scripts/                    optional: shadcn-add.mjs, ds-classes.mjs
│   │   ├── components.json             optional: only with shadcn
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
- Storybook builds and renders styled components;
- a consumer imports JavaScript from the package root;
- a consumer imports CSS from the explicit CSS subpath;
- Tailwind generates utilities used inside both the DS source and consumer source;
- a component can be added through shadcn, adapted, exported, documented, and consumed without a deep import.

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

## Reference architecture studied

The reference package has these defining choices:

| Concern | Choice |
| --- | --- |
| Package | private ESM workspace package named `@pkg/ds` |
| Distribution | exports `src/index.ts` directly; no DS build artifact |
| React | peer dependency and dev dependency |
| Styling | Tailwind CSS v4, CSS-first configuration |
| Colour | one file, `colors.css`: raw values → roles → Tailwind names |
| Rest of the theme | `theme.css`: fonts, type, radius, spacing, shadow |
| shadcn | `base-nova`, Base UI, CSS variables, Lucide icons, no RSC |
| Components | typed wrappers, `data-slot`, `className` override via `cn` |
| Variants | `class-variance-authority` only when a real variant matrix exists |
| Public API | `src/components/index.ts` → `src/index.ts` |
| Experimental UI | `src/labs`, still exported through the package root |
| Docs | colocated package-level Storybook with stories outside `src` |
| Consumer | imports `@pkg/ds` and `@pkg/ds/ds.css` |

These choices are coupled. In particular, direct source exports make `@source ".."` and consumer-side Tailwind/Vite compilation essential.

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
  "imports": {
    "#components/*": "./src/components/*.tsx",
    "#shadcn/*": "./src/shadcn/*.tsx",
    "#lib/*": "./src/lib/*.ts",
    "#hooks/*": "./src/hooks/*.ts"
  },
  "scripts": {
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build",
    "shadcn:add": "node scripts/shadcn-add.mjs",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@base-ui/react": "^1.5.0",
    "class-variance-authority": "^0.7.1",
    "cn": "^0.4.0",
    "lucide-react": "^1.16.0"
  },
  "devDependencies": {
    "@storybook/addon-docs": "^10.6.0",
    "@storybook/react-vite": "^10.6.0",
    "@tailwindcss/vite": "4.3.3",
    "@types/react": "^19.2.14",
    "@types/react-dom": "^19.2.3",
    "react": "^19.2.6",
    "react-dom": "^19.2.6",
    "shadcn": "^4.21.0",
    "storybook": "^10.6.0",
    "tailwindcss": "4.3.3",
    "tw-animate-css": "1.4.0",
    "typescript": "~6.0.2"
  },
  "peerDependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

Add runtime dependencies only when an included component uses them:

| Dependency | Used for |
| --- | --- |
| `@base-ui/react` | accessible input, button, checkbox, dialog, popover, switch, context menu primitives |
| `class-variance-authority` | typed visual variants |
| `cn` | Tailwind-aware class composition |
| `lucide-react` | icons inside shadcn-generated components only; every other icon comes from `@pkg/icons` ([`guide-icons.md`](./guide-icons.md)) |
| `vaul` | drawer primitives |
| `input-otp` | OTP behavior and slot context |
| `sonner` | toast runtime |
| `next-themes` | theme-aware Sonner wrapper; omit if the app has no matching provider |
| `gsap`, `@gsap/react` | the animated side drawer; omit when unused |

Runtime imports belong in `dependencies`. React remains a peer so the app and DS share one React instance; it is also a dev dependency so Storybook and typechecking work inside the package.

Add the consumer dependency:

```json
{
  "dependencies": {
    "@pkg/ds": "workspace:*"
  }
}
```

Expose the package's common tasks from the root when the workspace uses root-level orchestration:

```json
{
  "scripts": {
    "storybook": "pnpm --filter @pkg/ds storybook",
    "typecheck": "vp run -r typecheck"
  }
}
```

The package needs no `build` task in this source-distributed architecture. Its meaningful pipeline task is `typecheck`; Storybook has its own explicit build command.

## 2. Configure TypeScript

Extend the workspace's strict base config. The DS override must use DOM types, React JSX, bundler resolution, and include Storybook files:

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
  "include": ["src", "stories", ".storybook/**/*"]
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
// src/lib/utils.ts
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

```ts
// src/lib/index.ts
export { cn } from "./utils";
```

Use three API layers:

```ts
// src/components/index.ts
export { Button } from "./button";
export { Typography } from "./typography";
```

```ts
// src/labs/index.ts
export * from "./button-with-loader";
```

```ts
// src/index.ts
export * from "./components";
export * from "./labs";
export * from "./lib";
```

Apply these import rules:

- Package consumers import runtime UI and public types from `@pkg/ds`.
- Package consumers import global styles once from `@pkg/ds/ds.css`.
- Component files import siblings and internal utilities relatively; they do not import their own public barrel.
- shadcn may use `#shadcn/*` and `#lib/*` while generating files inside the package. Wrappers in `components/` import from `#shadcn/*`; apps never do.
- Export only supported public components and types. A type needed by consumers is exported explicitly with `type`.
- A new stable component is not complete until `src/components/index.ts` exports it.
- A provisional composed component can start in `src/labs`; promote it when its API is stable.

The public barrel is intentional even if a generic performance lint rule warns about barrels. It defines the package boundary. Configure a narrow lint exception for this file if warning-free CI requires it; do not replace consumer imports with deep paths.

## 4. Set up Tailwind CSS v4 and the theme

There is no `tailwind.config.js`. Tailwind v4 configuration lives in CSS, and Vite loads the Tailwind plugin.

**Every colour lives in one file, `src/styles/colors.css`.** Everything else the theme needs is in `theme.css`. `ds.css` only imports:

```css
/* src/styles/ds.css: the consumer imports "tailwindcss" before this file. */
@import "tw-animate-css";
@import "shadcn/tailwind.css";
@import "./colors.css"; /* every colour token */
@import "./theme.css"; /* fonts, type, radius, spacing, shadow */
@import "./base.css"; /* element defaults, focus ring, reduced motion */
@import "./overrides.css"; /* portal pieces with no className hook */

/* Components ship as source: let the consumer's Tailwind see their classes. */
@source "..";
```

Leave out the first two imports when the package has no shadcn component, and `overrides.css` until something needs it.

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
- **Colours use `@theme static inline`.** `inline` puts `var(--muted)` into the utility itself, so a tone that overrides `--muted` reaches `text-muted`. Under plain `@theme` the colour resolves once on `:root` and the tone never arrives. `static` keeps every `--color-*` variable available to app CSS and stories.
- **Themes and tones override section 2 only**, as another block in `colors.css`: `[data-theme="light"] { --canvas: var(--white); --fg: var(--ink); }`, or `.tone-inverse { … }`. Never override a `--color-*` variable or a raw value.
- **A size never shares a name with a colour role.** `--text-body` and `--color-body` both claim `text-body`; Tailwind keeps the colour and drops the size without a warning. Name sizes `title`, `display`, `label`, and set the body size through Tailwind's own `text-sm` or `text-base`.
- **In `@theme` the prefix decides what a variable does**: `--text-*` is a font size, `--color-*` a colour. Use `:root` for a variable that must not become a utility.
- **Teach `cn` every custom size, radius and shadow name** (`src/lib/utils.ts`, [section 3](#3-create-the-internal-and-public-import-surfaces)). Otherwise `rounded-full` from a caller doesn't replace `rounded-card`, and `text-title` disappears next to `text-muted`.

### Adding a colour

1. Put it on the Foundations board, and check its contrast ([`guide-design.md`](./guide-design.md#4-check-then-get-approval)).
2. In `colors.css`, add the raw value (section 1), the role (section 2) and the Tailwind name (section 3), plus an override in each theme or tone where it changes.
3. Add it to the colour swatches in `stories/foundations.stories.tsx`.

### shadcn output

shadcn writes its own colour names, so generated files go to `src/shadcn/` and a script rewrites the names onto our roles. `scripts/shadcn-add.mjs` runs `shadcn add`, then `scripts/ds-classes.mjs` on the files it wrote:

| shadcn name | Role |
| --- | --- |
| `bg-background` | `bg-canvas` |
| `bg-card`, `bg-popover` | `bg-surface-1` |
| `bg-secondary`, `bg-muted`, `bg-accent` | `bg-surface-2` |
| `text-foreground`, `text-card-foreground`, `text-popover-foreground`, `text-secondary-foreground`, `text-accent-foreground` | `text-fg` |
| `text-muted-foreground` | `text-muted` |
| `border-border`, `border-input` | `border-line` |
| `bg-primary`, `text-primary`, `ring-ring`, `border-ring` | the same utility with `accent` |
| `text-primary-foreground` | `text-on-accent` |
| `*-destructive` | `*-danger`, or the product's own danger treatment |

- **`accent` and `muted` exist in both vocabularies with different meanings.** shadcn's `bg-accent` is a grey hover; ours is the brand colour. A missed rewrite compiles and looks wrong, so check hover and selected states in Storybook after every add.
- **Rewrite each file once.** A second pass would turn `bg-primary` → `bg-accent` → `bg-surface-2`. Have the script mark a file it has rewritten with a first-line comment and skip marked files. `shadcn add --overwrite` writes the file afresh, without the mark.
- When shadcn uses a name the map lacks, extend the map. `colors.css` never registers a shadcn name.

Put a global override in `overrides.css` only when a portal or third-party library cannot be styled from the component.

### Consumer CSS

The consumer's global stylesheet must import Tailwind before the DS stylesheet and before normal CSS rules:

```css
@import "tailwindcss";
@import "@pkg/ds/ds.css";

/* App-shell keyframes and layout rules follow. Colours stay in @pkg/ds. */
```

This order gives the DS access to Tailwind and shadcn layers while keeping app-specific CSS outside the shared package. Import the stylesheet once at the application root, not from individual components.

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
- Storybook loads the same families in `preview.css` because it has a separate document.

For remote fonts, add preconnect and stylesheet links through the consumer framework's document/head API. Storybook can use:

```css
@import url("https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,200..800&family=Caveat:wght@400;600&family=Space+Mono:wght@400;700&display=swap");
```

For self-hosted fonts, add `@font-face` declarations and ensure both the consumer build and Storybook can resolve the asset URLs. Choose one strategy. Do not keep unused local font files while runtime CSS loads different remote families.

## 6. Configure shadcn for the package

Skip this section when the package wraps Base UI by hand and generates nothing.

Place `components.json` at `packages/ds/components.json`:

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "base-nova",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "src/styles/ds.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "#components",
    "utils": "#lib/utils",
    "ui": "#shadcn",
    "lib": "#lib",
    "hooks": "#hooks"
  },
  "iconLibrary": "lucide"
}
```

Why each choice matters:

- `base-nova` generates against Base UI, matching the package's primitive layer.
- `rsc: false` matches the Vite/TanStack consumer. Reconsider it for a Next.js RSC package.
- an empty Tailwind config is correct for Tailwind v4 CSS-first setup;
- `cssVariables: true` makes generated components use named colours, which `ds-classes.mjs` can map onto our roles;
- aliases match `package.json#imports`, so generated internal imports resolve;
- `ui` points at `src/shadcn/`, so generated files stay apart from hand-written ones and lint can ignore them;
- `#hooks/*` is reserved for generated hooks and does not require an empty folder in advance.

From the workspace root, the package-local command shape is:

```sh
pnpm --filter @pkg/ds shadcn:add <component>
```

Never hand-edit a generated file; only `ds-classes.mjs` changes it. Restyle and extend it in a wrapper in `src/components/`. After every add:

1. inspect the generated runtime dependencies and keep them in the DS package;
2. confirm imports resolve through the configured aliases;
3. confirm `ds-classes.mjs` rewrote every colour onto a registered role (see §4, shadcn output);
4. write the wrapper, keeping the primitive's accessibility and state attributes;
5. give the wrapper's public pieces stable `data-slot` names;
6. keep `className` as the final style override;
7. export the supported API from `src/components/index.ts`;
8. add a Storybook story covering interaction and states;
9. typecheck the package and build Storybook.

## 7. Follow the component contract

Use the smallest of these shapes that fits.

### Native or primitive wrapper

```tsx
import { Input as InputPrimitive } from "@base-ui/react/input";
import type { ComponentProps } from "react";

import { cn } from "../lib/utils";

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

import { cn } from "../lib/utils";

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

Expose separately named pieces when callers need composition, as with `Card`, `Dialog`, `Drawer`, or `InputOTP`. Keep behavior in the accessible third-party root and style each public piece. Export the set together from the component file and public barrel.

### Typography composition

Labels and captions should reuse `Typography` rather than reimplement its font rules:

```tsx
type TFieldLabelProps = Omit<
  ComponentProps<typeof Typography>,
  "as" | "variant"
> & {
  htmlFor?: string;
};

function FieldLabel({ className, ...props }: TFieldLabelProps) {
  return (
    <Typography
      as="label"
      variant="caption"
      weight="medium"
      data-slot="field-label"
      className={cn("mb-2 block", className)}
      {...props}
    />
  );
}
```

### Component invariants

- Components are reusable UI primitives; product data, routing, network calls, and feature copy stay in the app.
- Files use kebab case; exported React components use PascalCase.
- Every meaningful public element gets a stable `data-slot`.
- Preserve native and primitive accessibility semantics.
- Use only the [colour roles](#colour-roles): no palette names, no hex.
- Include hover, focus-visible, disabled, invalid, open/closed, and reduced-motion behavior when applicable.
- Use `sr-only` text for icon-only controls.
- Hand-written components import icons from `@pkg/icons`. Lucide stays in the files shadcn generated, as the CLI wrote them ([`guide-icons.md`](./guide-icons.md#packagesds-and-shadcn)).
- Compose primitives rather than wrapping away their APIs.
- Import directly inside the package to avoid cycles through its own barrel.
- Add an abstraction only after a real repeated contract exists.

## 8. Configure Storybook

Use React-Vite Storybook inside the package. `packages/ds/.storybook/main.ts`:

```ts
import { defineMain } from "@storybook/react-vite/node";
import tailwindcss from "@tailwindcss/vite";

export default defineMain({
  stories: ["../stories/**/*.stories.@(ts|tsx)"],
  addons: ["@storybook/addon-docs"],
  framework: {
    name: "@storybook/react-vite",
    options: {},
  },
  viteFinal(config) {
    config.plugins = [...(config.plugins ?? []), tailwindcss()];
    return config;
  },
});
```

`packages/ds/.storybook/preview.css`:

```css
/* Load the same fonts as the consumer above these imports. */
@import "tailwindcss";
@import "../src/styles/ds.css";

/* Stories live outside src, so add their source explicitly. */
@source "../stories";

html,
body,
#storybook-root {
  min-height: 100%;
}

body {
  margin: 0;
  background: var(--canvas);
  color: var(--fg);
  font-family: var(--font-sans);
}
```

`packages/ds/.storybook/preview.ts`:

```ts
import type { Preview } from "@storybook/react-vite";

import "./preview.css";

const preview: Preview = {
  tags: ["autodocs"],
  parameters: {
    layout: "centered",
    controls: {
      matchers: {
        color: /(background|color|tint)$/i,
        date: /Date$/i,
      },
    },
    options: {
      storySort: {
        order: ["Foundations", "Components", "Feedback", "Overlays"],
      },
    },
  },
};

export default preview;
```

Write one story file per public component:

```tsx
import type { Meta, StoryObj } from "@storybook/react-vite";

import { Button } from "../src";

const meta = {
  title: "Components/Button",
  component: Button,
  args: { children: "Create a roll" },
} satisfies Meta<typeof Button>;

export default meta;
type TStory = StoryObj<typeof meta>;

export const Playground: TStory = {};

export const Disabled: TStory = {
  args: { disabled: true },
};
```

Story requirements:

- import stable public APIs from `../src` so stories exercise the package boundary;
- use direct component imports only when Storybook's generic inference cannot represent a third-party discriminated union, and keep that exception local;
- include a playground plus meaningful states and compositions;
- show interactive states for overlays and controlled primitives;
- add decorators only for required context such as theme providers;
- keep product screens out of DS stories;
- use the title groups `Foundations`, `Components`, `Feedback`, and `Overlays` consistently.

The studied package relies on typechecking and stories rather than a package-local unit-test suite. Add focused tests when a component contains state transitions or non-trivial logic that interaction stories do not verify; pure style wrappers do not need ceremonial tests.

## 9. Integrate a consumer

The consumer needs four connections:

1. workspace dependency: `"@pkg/ds": "workspace:*"`;
2. Tailwind Vite plugin;
3. global CSS imports in the required order;
4. application-level providers needed by selected components.

Use components only through the public API:

```tsx
import { Button, Card, Typography } from "@pkg/ds";

export function EmptyState() {
  return (
    <Card>
      <Typography variant="heading">No rolls yet</Typography>
      <Button>Create a roll</Button>
    </Card>
  );
}
```

Mount package-wide infrastructure once. For example, a Sonner wrapper using `next-themes` requires the app to provide the matching theme context and render `<Toaster />` near the root. Portal components must be tested inside the real app because stacking contexts and safe-area rules are consumer concerns.

App-specific layout, route transitions, and product keyframes belong after the DS imports in the consumer's global stylesheet. A colour always goes in `colors.css`, even when only one app uses it. Promote any other style into the package only when a DS component itself requires it.

## 10. Add a component end to end

For each component request, execute this slice completely:

1. Check it is drawn on the Components board with its states, then whether it is a stable primitive (`components`) or provisional composition (`labs`).
2. Choose native HTML, Base UI, or a specialized library for behavior.
3. Add only the runtime dependency that choice requires.
4. Implement typed props, accessibility, colour roles, states, `data-slot`, and `className` override.
5. Export every supported runtime symbol and consumer-facing type.
6. Add a Storybook playground and relevant states.
7. Verify the story exercises public imports where TypeScript permits it.
8. Typecheck the DS package.
9. Run the formatter/linter on changed files.
10. Build Storybook for changes involving CSS, portals, aliases, or Storybook config.
11. Render the component from a consumer when integration or global styling changed.

The component is complete only when the consumer can use it without a deep import or local CSS repair.

## Validation

Use the target repository's package manager and scripts. For a workspace shaped like this, the checks are:

```sh
pnpm --filter @pkg/ds typecheck
vp check packages/ds/src/components/<component>.tsx packages/ds/stories/<component>.stories.tsx
pnpm --filter @pkg/ds build-storybook
```

When package exports, CSS, dependencies, or providers changed, also run the consumer's typecheck/build. Do not claim success from Storybook alone: TypeScript can pass while Tailwind misses a source directory, and Storybook can pass while the consumer forgot the CSS subpath.

Validate these observable states:

- default, hover, focus-visible, disabled, and invalid where applicable;
- keyboard operation and accessible names;
- light/dark or surface variants actually supported by the project;
- portals above application content;
- animations under reduced motion;
- responsive sizing at the smallest supported viewport;
- consumer import and CSS behavior after a clean build.

## Reference-package drift to avoid copying

The reference package works, but a new project should make these decisions explicitly:

- `packages/ds/src/fonts` contains Arimo and Space Grotesk files, while the active app and Storybook load Bricolage Grotesque, Caveat, and Space Mono remotely. Pick one font strategy and remove the inactive one.
- The package is private and exports raw TypeScript. It is not ready to publish to npm unchanged.
- The `#hooks/*` alias exists before a hooks directory does. This is reserved shadcn capacity, not a requirement to create an empty directory.
- The public component barrel triggers the repository's generic `noBarrelFile` warning. The boundary is intentional; scope the lint exception rather than dissolving the API.
- Some older components contain one-off colors or app-flavored behavior. New components use colour roles and remain product-agnostic.
- Specialized dependencies are component-driven. A new package that does not include SideDrawer, Drawer, OTP, or Sonner should not inherit GSAP, Vaul, input-otp, or next-themes automatically.

## Final checklist

- [ ] Package is included by the workspace glob
- [ ] Package is private ESM and exports source plus `./ds.css`
- [ ] React is a peer and a dev dependency
- [ ] Runtime component libraries are package dependencies
- [ ] TypeScript uses bundler resolution and includes stories/config
- [ ] With shadcn: `components.json` points to `src/styles/ds.css`, generated files are in `src/shadcn/`, and their colour names are rewritten once
- [ ] Tailwind v4 is configured through CSS and the Vite plugin
- [ ] `src/styles/ds.css` includes `@source ".."`
- [ ] Consumer imports Tailwind before DS CSS
- [ ] Fonts load in both the app document and Storybook
- [ ] Every colour is in `src/styles/colors.css` (raw values → roles → Tailwind names) and nowhere else; `--color-*: initial` clears every unregistered colour
- [ ] Role names and values match the approved Foundations board
- [ ] No size token shares a name with a colour role, and `cn` knows every custom size, radius and shadow
- [ ] Components use typed primitive props, role colours only, `data-slot`, and caller class overrides
- [ ] Stable components and public types are exported
- [ ] Storybook covers meaningful states and compositions
- [ ] Consumer providers exist for provider-dependent components
- [ ] DS typecheck, changed-file lint, Storybook build, and consumer integration pass
