---
version: 2.0.0
---

# Design system: from canvas to code

Every app starts with its design system: four boards on a Claude Design canvas, approved by the user, then built as `packages/ds`. Product screens come after. This guide covers the design half and the handoff; [`guide-ds.md`](./guide-ds.md) covers the package.

**The rule:** one source of truth at a time. Until the package ships, the approved boards decide. Once it ships, the code decides, and a design change updates the board and the code together.

| Output | Where | Made by |
| --- | --- | --- |
| `PRODUCT.md`: users, jobs, constraints, voice | repo root | `/impeccable init` |
| The four boards | one Claude Design canvas per product | Claude Design |
| Colour tokens | `packages/ds/src/styles/colors.css` | handoff |
| Fonts, type, radius, spacing, shadow | `packages/ds/src/styles/theme.css` | handoff |
| Components | `packages/ds` | `guide-ds.md` |
| `DESIGN.md`: the look, for agents | repo root | `/impeccable document` |

Impeccable reads `PRODUCT.md` and `DESIGN.md` before any design work. Without them it works from guesses.

## 1. Capture the product

Run `/impeccable init`. It interviews the user and writes `PRODUCT.md`, which holds product facts only: colours, fonts and style belong to the boards.

Done when `PRODUCT.md` names the main user, their job, and anything the design must respect.

## 2. Pick a direction

Offer the user two or three directions and let them choose. Each one is five lines:

- **Name and idea**, one sentence that can settle later arguments. Example: *"The quiet frame": a dark, monochrome interface with one bright accent, so the client's work is always the loudest thing on screen.*
- **Ground**: dark or light first, and its neutral.
- **Accent**: one colour, what it means, and two or three alternatives.
- **Type**: a display, a UI and a data (mono) face, each with its job. Confirm the licence allows web use and note how each will load.
- **Shape**: how controls and containers are cut (pill buttons, 20px cards).

Done when the user has picked one.

## 3. Draw the four boards

Use a **Design** canvas in Claude, titled with the product name. The boards sit in a row at the left, and product screens are added to the right on the same canvas, so every screen is drawn beside the system it uses.

| Board | Size | Holds |
| --- | --- | --- |
| Design system — Foundations | 1440 wide | colour, type, radius, spacing, elevation, icons |
| Design system — Components | 1440 wide | every shared component, in every state |
| Design system — Spec | 1000 wide | the written rules |
| Logo — the mark | 1440 × 900 | the mark, its sizes and its backgrounds |

### Every board

- **Use the code names.** A colour is labelled `surface-1`, `muted`, `line`, exactly as in [the role table](./guide-ds.md#colour-roles). One word then works on the board, in CSS and in a class, and nobody translates.
- **Make the accent a tweak** (a colour property on the board, with the alternatives as options), so the user can try each accent on the real boards.
- **Use real product words** in samples: a real button label, a real empty state.

### Foundations

- **Colour**: a swatch per role, grouped as grounds, surfaces, lines, text, accent. Each shows name, value and use. Include the roles that are easy to forget and otherwise get invented in code: `accent-hover`, `accent-fill`, `on-accent`, `placeholder`, `disabled`.
- **Type**: a row per style with name, face, size / line height, weight and a sample.
- **Radius, spacing, elevation**: each step named by what it is for (`card`, `inner`, `thumb`; `float`, `modal`), with its value.
- **Icons**: the set, the sizes in use, and the weight. The library is the one in [`guide-icons.md`](./guide-icons.md).

### Components

One card per component, with a one-line rule beside it. Draw only what the first screens need:

| Component | Draw |
| --- | --- |
| Button, icon button | each variant and height, plus hover, focus, disabled, pending |
| Input, textarea, select | empty, filled, focus, invalid, disabled |
| Badge, status | each status |
| Tabs, toolbar | selected, unselected, hover |
| List row, card | default, hover, selected |
| Dialog, sheet | with title, text and actions, on its scrim |
| Toast | success and failure |
| Avatar | one, stacked, overflow |

A state that is missing here gets invented later by whoever writes the component.

### Spec

Numbered sections, in this order:

1. **Principles**: three to five, each a bold rule and its reason.
2. **Colour**: the full token table (name, value, use), what the accent means, and what is never used. Every token on Foundations appears here with the same value.
3. **Typography**: the job of each face, the scale, and where the display face is allowed.
4. **Shape, space, depth.**
5. **Telling things apart**: how each status, person and selection is shown without relying on colour alone.
6. **Components**: one rule each, with sizes.
7. **Icons, motion, access**: durations and easing, focus ring, 44px touch targets, reduced motion.
8. **Do and don't**: four of each.

Leave code off the Spec. A CSS block or a Tailwind snippet on a board goes stale on the first change; `colors.css` and `theme.css` hold it.

### Logo

The mark large, with its padding guides; at 64, 48, 32 and 16px; beside the wordmark as in the app header; on the dark and the light ground. Check that the 16px one is still readable.

Done when all four boards exist and every item above is drawn, or is listed for the user as left out with the reason.

## 4. Check, then get approval

1. **Compute contrast** for every pair below with the WCAG formula. Judging by eye misses failures.

   | Pair | Minimum |
   | --- | --- |
   | `fg`, `body`, `muted`, `faint`, `placeholder` on each ground and surface they sit on | 4.5:1 |
   | `on-accent` on `accent` and on `accent-hover` | 4.5:1 |
   | focus ring, and the border of a control that has no other edge, against what surrounds it | 3:1 |
   | `disabled` | exempt, so use it only on disabled controls |

2. **Pick `on-accent` by ratio.** Compute near-black and white on the accent and take the higher. A brightness cut-off picks wrong on mid-tones: on coral `#FF5C35`, white is 3.1:1 and fails, while `#0A0A0A` is 6.4:1.
3. **Compare the boards with each other.** Foundations, Components and Spec must use the same names and values.
4. **Run `/impeccable critique`** on Foundations and Components, and fix what it finds that fits the chosen direction.
5. **Show the user** the canvas link, the contrast results and anything left out.

Done when the user approves in words. `packages/ds` and the product screens wait for that.

## 5. Hand off to code

Take values from the approved boards, read from the canvas rather than from a screenshot.

| On the boards | In code |
| --- | --- |
| Colour swatches | `colors.css`: raw value → role → Tailwind name |
| Type rows | `theme.css`: `--font-*`, `--text-*` with line height and weight |
| Radius, spacing, elevation | `theme.css`: `--radius-*`, `--spacing`, `--shadow-*` |
| Focus, selection, reduced motion | `base.css` |
| Icons | `packages/icons` |
| Components and their states | `packages/ds/src/components/`, every state shown on `/components` |
| The mark | one colour: `LogoMarkIcon` in `packages/icons` ([`guide-icons.md`](./guide-icons.md)). Two colours: a `LogoMark` component in `packages/ds`, drawn with `accent` and `on-accent` |
| Mark sizes | favicon, touch icon and manifest icons in `apps/main/public/` |

Then:

1. Build the package with [`guide-ds.md`](./guide-ds.md): tokens first, then components, each added to the `/components` page.
2. Compare the `/components` page with the boards side by side, light and dark if both exist, and fix differences in the code.
3. Run `/impeccable document` to write `DESIGN.md` from the built package. Carry the direction's name and idea over from the Spec.
4. Run `/impeccable audit` on the first real screen.
5. Point agents at both files from the root `AGENTS.md`:

   ```md
   # Design

   Before any UI work read `DESIGN.md` (the look) and `packages/ds/context/design-system.context.md` (how the package works). Colours come only from `packages/ds/src/styles/colors.css`.
   ```

Done when every role on Foundations is in `colors.css` with the same name and value, every component on the board has a story, and `DESIGN.md` exists.

## Changing the design later

| Change | Do |
| --- | --- |
| A colour's value | `colors.css` section 1, then the Foundations swatch and the Spec row. Recheck contrast |
| A new role, size or radius | board first, then code. First check that no existing one fits |
| A new shared component | Components board, then the package and its story |
| A one-off piece of one screen | the screen's board and the app; it stays out of `packages/ds` |
| A new accent or rebrand | the board's accent tweak, approval, then `colors.css` |
| A light or dark theme | a second Foundations board with the same role names, then a role override in `colors.css` |

After a change to tokens or components, refresh `DESIGN.md` with `/impeccable document`. When a board and the code disagree, the code is what users see: correct the board, or raise it as a design change.

## Checklist

- [ ] `PRODUCT.md` exists and holds no colours or fonts.
- [ ] The user picked the direction, and the Spec opens with its name and idea.
- [ ] All four boards are on the product's canvas, and Foundations, Components and Spec agree on every name and value.
- [ ] Board colour names are the role names in `colors.css`.
- [ ] Every component shows its hover, focus, disabled and invalid states where they apply.
- [ ] Contrast was computed and every pair passes; `on-accent` was picked by ratio.
- [ ] The user approved the boards before `packages/ds` was built.
- [ ] `DESIGN.md` was written from the built package, and `AGENTS.md` points at it.
