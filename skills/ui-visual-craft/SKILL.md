---
name: ui-visual-craft
description: >-
  Replaces vague UI prompts like "make it modern" with six concrete visual craft
  pillars: visual hierarchy, an 8-point grid, a strict 4-size type scale, a
  full-bleed hero image, layered glassmorphism, and ambient lighting. Use this
  skill when designing, redesigning, or polishing web and app interfaces,
  dashboards, status cards, or landing pages.
---

# UI Visual Craft — 6 Pillars for Polished Interfaces

Generic requests like "make it modern" or "make it clean" produce flat, cluttered defaults. Apply these six concrete design decisions in order to turn raw data layouts into cohesive, high-craft interfaces.

## The 6 Design Pillars (Apply in Order)

### 1. Visual Hierarchy
- Put the **one number, metric, or status the user came for** first—largest, highest contrast, zero competing clutter.
- Establish a strict 3-tier read order: **Primary** (hero value / key state) → **Secondary** (context, destination, delta) → **Tertiary** (metadata, timestamps, controls).
- Demote supporting chrome (borders, icons, labels) using muted foreground opacity instead of adding boxes or dividers.

### 2. 8-Point Grid
- Align all padding, margins, gaps, and section rhythm to **multiples of 8px**: `8, 16, 24, 32, 48, 64px`.
- Reserve `4px` strictly for tight micro-spacing (e.g., icon-to-label gap or stacked label-to-value pair).
- Prefer generous open space between groups over nested borders so every element has room to breathe.

### 3. Strict 4-Size Type Scale
- Collapse ad-hoc font sizes (often 10–12 drifting sizes in generated UIs) down to **4 distinct roles**:
  1. **Display / Hero** — The single focal number or headline
  2. **Heading** — Section titles and card headers
  3. **Body** — Core readable content and controls
  4. **Caption / Label** — Overlines, timestamps, metadata
- Create nuance through **font weight, letter-spacing, color opacity, and `tabular-nums`**—never by inventing extra intermediate font sizes.

### 4. Full-Bleed Hero
- Ground immersive screens (trackers, media, travel, flagship cards, landing heroes) with an **edge-to-edge hero visual or atmospheric scene** behind the primary content.
- Always pair imagery with a **directional gradient scrim** (darker at text anchors, transparent over the focal subject) so foreground text holds **≥ 4.5:1 contrast**.

### 5. Layered Glassmorphism
- Float detail panels, stats, and controls above the hero using **translucent surfaces** rather than opaque flat rectangles.
- Combine semi-transparent fills, `backdrop-filter: blur(16px–24px) saturate(140%–180%)`, crisp `1px` specular edge borders (slightly brighter on the top/left light-catching edge), and soft layered shadows.
- Distinguish depth with **2 clear tiers** (base glass panel vs. elevated glass pill/control)—avoid stacking more than 3 translucent layers.

### 6. Ambient Lighting
- Add soft, wide radial light washes (`opacity: 0.12–0.28`) behind or around the focal panel, echoed from the hero palette or live status color.
- Keep lighting atmospheric and directional ("window-seat" warmth/depth)—never harsh neon glows, thick colored outlines, or rainbow gradients.

## Restraint & Context

- **Apply all 6 pillars** on immersive consumer apps, hero cards, live trackers, feature dashboards, and landing pages.
- **Apply Pillars 1–3 + restrained elevation** on dense utility UIs, admin tables, code editors, and long-form docs where a full-bleed photo would compete with data density.

## Tokens & Recipes

Read [references/tokens-and-recipes.md](./references/tokens-and-recipes.md) for drop-in CSS custom properties, Tailwind mappings, hero scrim gradients, light/dark glass tiers, ambient light washes, and a 6-step redesign checklist.

## Verification Checklist

Before finishing any UI build or redesign, confirm:
1. **Type Discipline**: No more than **4 distinct font sizes** are used across the view (check computed styles or utility classes).
2. **Grid Rhythm**: Spacing, padding, and gaps follow **8px multiples** (`4px` only for micro icon-text gaps).
3. **Contrast**: Foreground text over hero imagery and glass surfaces meets **≥ 4.5:1** contrast (≥ 3:1 for large display text).
4. **Theme Parity**: Glass fills, specular borders, scrims, and ambient washes adapt cleanly in both light and dark modes.
5. **Restraint**: One clear focal point dominates at a glance; secondary chrome stays quiet.
