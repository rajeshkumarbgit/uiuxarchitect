# Brand Guidelines & Design Strategy

The single source of truth for how the portfolio looks and reads. Every page — Home, About, Portfolio, Case Studies, detail pages and Contact — follows these rules. The tokens live in [tailwind.config.js](../tailwind.config.js) and the type classes in [src/index.css](../src/index.css); this document explains them.

## 1. Design strategy

**Positioning.** The site is the work of a product design lead who builds data-dense enterprise tools. It should feel like a well-made product dashboard: calm, precise, information-first. The reference is a modern SaaS analytics UI — light grey canvas, white cards, one confident blue, restrained colour everywhere else.

**Principles**

1. **Clarity over decoration.** Hierarchy comes from size, weight and spacing, not from colour or effects. One accent colour does the work.
2. **One system, every page.** The same type scale, radius, card and chip are reused everywhere. A new section should be assembled from existing pieces, not styled from scratch.
3. **Content is the hero.** Mockups and case-study text carry the story; the chrome around them stays quiet.
4. **Accessible by default.** WCAG AA contrast for all text, visible focus rings, reduced-motion support, light and dark themes with equal care.

**Personality:** confident, systematic, approachable. Not playful, not corporate-stiff.

## 2. Colour

| Role | Token | Light | Use |
|---|---|---|---|
| Primary | `brand-500` | `#3B66F5` | Primary buttons, active nav, links, key data |
| Primary hover / text | `brand-600` / `brand-700` | `#2552E0` / `#1D40C4` | Hover states, blue text on light tints |
| Primary tint | `brand-50` | `#EFF4FF` | Selected chips, badges, icon tiles |
| Secondary data | `accent-600` | `#7C3AED` | Second chart series, end of brand gradient |
| Text — primary | `ink-900` | `#101828` | Headlines, key values |
| Text — body | `ink-600` | `#475467` | Paragraphs |
| Text — muted | `ink-500` | `#667085` | Captions, meta, labels |
| Border | `ink-200` | `#E4E7EC` | Card and input borders, dividers |
| Canvas | `ink-50` | `#F5F6F8` | Page and panel backgrounds |
| Surface | `white` | `#FFFFFF` | Cards |
| Success / Warning / Danger | `success-600` / `warning-600` / `danger-600` | — | Status only, never decoration |

**Rules**

- Blue is the only brand colour in UI chrome. Violet appears only in data and the brand gradient.
- Status colours always pair a soft tint background with the 700 shade text (e.g. `bg-success-50 text-success-700`), like the "Active / Scheduled / Paused" chips in the reference.
- Brand gradient (`.gradient-text`, icon tiles): `#2552E0 → #3B66F5 → #7C3AED`. Use it sparingly — one headline accent per page.
- Dark mode: canvas `ink-950`, cards `ink-900`, borders `ink-800`, primary shifts to `brand-300/400` for text.

## 3. Typography

**One family: Inter** (Google Fonts), weights **400 / 500 / 600 only**. No bold (700), no light (300). Headings use 600; labels and buttons use 500; body uses 400.

Use the `type-*` classes for every heading and paragraph. They set size, weight, line height and letter spacing; colour is added separately (`text-ink-900 dark:text-white`, etc.).

| Class | Size (mobile → desktop) | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| `type-display` | 40 → 48 → 60px | 600 | 1.1 | -0.03em | Home hero headline only |
| `type-h1` | 32 → 40px | 600 | 1.15 | -0.025em | Page titles (one per page) |
| `type-h2` | 24 → 28px | 600 | 1.25 | -0.02em | Section titles |
| `type-h3` | 18px | 600 | 1.4 | -0.01em | Card and panel titles |
| `type-h4` | 16px | 600 | 1.5 | 0 | Small card titles, list item titles |
| `type-subhead` | 16 → 18px | 400 | 1.6 | 0 | Lead paragraph under a page title |
| `type-body` | 16px | 400 | 1.7 | 0 | Long-form paragraphs |
| `type-body-sm` | 14px | 400 | 1.6 | 0 | Card descriptions, form help text |
| `type-caption` | 12px | 500 | 1.5 | 0 | Meta, timestamps, chips |
| `type-overline` | 12px uppercase | 600 | 1.5 | 0.08em | Section eyebrows ("WHERE I'VE WORKED") |
| `type-stat` | 28 → 32px | 600 | 1.1 | -0.02em | KPI numbers (tabular figures) |

**Rules**

- One `type-h1` per page. Never skip levels for visual effect — pick the class for the look and the tag for the structure.
- Body text measure: max ~75 characters (`max-w-3xl` or narrower).
- Numbers in stats and tables use `tabular-nums`.
- Don't add one-off sizes like `text-[13px]` or `text-3xl` to headings; extend the scale here first if something is genuinely missing.

## 4. Shape — corner radius

Radius is capped at **12px**. Rounder shapes read as consumer/playful; the brand is precise.

| Token | Value | Use |
|---|---|---|
| `rounded-xl` | 12px | Cards, panels, images, modals, carousels |
| `rounded-lg` | 8px | Buttons, inputs, filter tabs, segmented controls |
| `rounded-md` | 6px | Chips, badges, tags, status pills |
| `rounded-sm` | 4px | Tiny marks (legend swatches) |
| `rounded-full` | circle | Only for true circles: avatars, dots, round icon buttons |

`rounded-2xl/3xl/4xl` all resolve to 12px for safety, but write `rounded-xl` in new code.

## 5. Spacing, layout and elevation

- **Grid:** 4px base. Common steps: 8, 12, 16, 20, 24, 32, 48, 80px.
- **Container:** `.section-container` — max 1280px, 24/32/48px side padding.
- **Section rhythm:** 80px between major sections (`mb-20`), 32px between a section title and its content (`mb-8`).
- **Card padding:** 20–24px (`p-5` / `p-6`), 32px for feature panels.
- **Card style:** white surface, 1px `ink-200` border, `rounded-xl`, no shadow at rest; `shadow-card-hover` + 2px lift on hover for clickable cards only.
- **Shadows:** cool, low-opacity (`rgba(16,24,40,…)`). Use `shadow-soft` for floating controls, `shadow-elevated` for overlays. Never stack heavy shadows on static content.

## 6. Components

| Component | Spec |
|---|---|
| Primary button | `.btn-primary` — brand-500 fill, white 14px/500 text, 8px radius, 40px tall |
| Secondary button | `.btn-secondary` — white fill, ink-300 border, brand-600 text |
| Ghost button | `.btn-ghost` — text only, ink-50 hover |
| Input | `.input-field` — 8px radius, ink-200 border, brand-500 border + 4px tint ring on focus |
| Badge / chip | `.badge` — 6px radius, 12px/500 text, tint background + 700 text |
| Card | `.card-base` (+ `.card-hover` if clickable) |
| Icon tile | 40×40, 12px radius, brand-50 background with brand-600 icon, or the brand gradient for emphasis |
| Eyebrow label | 6px-radius brand-50 chip with a 14px icon above page titles |

Icons: Lucide, 16–20px, 1.75–2px stroke, coloured `ink-500` by default or brand-600 when active.

## 7. Imagery

- Product mockups are rendered from [scripts/mockups/](../scripts/mockups/) on a soft blue-grey gradient canvas, with browser or phone frames.
- Use generic names only: no employer, product, customer or real site names (see the naming in the mockup scripts — "Network Automation", "Procedure Monitor", "Metro North").
- Mockups depict the *products* (their own Material-style UI), so they keep their own fonts and colours; the frame, canvas and captions around them follow this guide.

## 8. Voice

- Plain, specific, first person ("I set the UX direction…"). Lead with outcomes and numbers.
- Short sentences. British spelling as used across the site (specialise, standardisation).
- Every project has an "In simple terms" note for non-specialist readers.

## 9. Checklist for new pages

- [ ] Headings use `type-*` classes; one `type-h1`.
- [ ] Only weights 400/500/600.
- [ ] Containers `rounded-xl`, controls `rounded-lg`, chips `rounded-md`; `rounded-full` only for circles.
- [ ] Colours from tokens only — no raw hex in components.
- [ ] Checked in light and dark mode and at 390px width.
- [ ] Text contrast meets WCAG AA; focus ring visible.
