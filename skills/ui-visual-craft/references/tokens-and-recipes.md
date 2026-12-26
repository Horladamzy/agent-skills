# UI Visual Craft — Tokens & CSS Recipes

Drop-in CSS tokens, Tailwind mappings, and layout recipes implementing the 6 visual craft pillars in both light and dark modes.

## 1. 8-Point Grid Spacing Tokens

| Token | Value | Tailwind | Typical Use |
|---|---|---|---|
| `--space-0_5` | `4px` | `1` | Micro gap only (icon-to-label, label-to-value) |
| `--space-1` | `8px` | `2` | Tight internal padding, chip/pill gaps |
| `--space-2` | `16px` | `4` | Standard element gaps, compact card padding |
| `--space-3` | `24px` | `6` | Primary card padding, group separation |
| `--space-4` | `32px` | `8` | Major section inner spacing |
| `--space-6` | `48px` | `12` | Section-to-section rhythm |
| `--space-8` | `64px` | `16` | Hero breathing room, page margins |

## 2. Strict 4-Size Type Scale

Stick strictly to 4 font sizes across an entire view; vary hierarchy with `font-weight`, `letter-spacing`, `color` opacity, and `font-variant-numeric: tabular-nums`.

```css
:root {
  --text-display: clamp(2.5rem, 6vw, 4rem); /* 40–64px — Hero metric / headline */
  --text-heading: 1.25rem;                  /* 20px — Card & section titles */
  --text-body: 0.9375rem;                   /* 15px — Primary readable copy */
  --text-caption: 0.75rem;                  /* 12px — Overlines, meta, labels */
}

.t-display {
  font-size: var(--text-display);
  line-height: 1.02;
  letter-spacing: -0.03em;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}
.t-heading {
  font-size: var(--text-heading);
  line-height: 1.25;
  letter-spacing: -0.015em;
  font-weight: 600;
}
.t-body {
  font-size: var(--text-body);
  line-height: 1.5;
  font-weight: 400;
}
.t-caption {
  font-size: var(--text-caption);
  line-height: 1.4;
  letter-spacing: 0.04em;
  font-weight: 500;
}
```

Tailwind equivalent: pair `text-5xl` (or `text-4xl`), `text-xl`, `text-[15px]` (or `text-sm`), and `text-xs` — avoid scattering `text-base`, `text-lg`, `text-2xl`, `text-3xl`, `text-[13px]`, `text-[11px]` in the same view.

## 3. Full-Bleed Hero + Directional Scrim

```css
.hero-stage {
  position: relative;
  overflow: hidden;
  isolation: isolate;
}
.hero-stage__media {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: -2;
}
/* Directional scrim: darker behind text, open over focal imagery */
.hero-stage__scrim {
  position: absolute;
  inset: 0;
  z-index: -1;
  background:
    linear-gradient(180deg, rgba(8, 12, 22, 0.55) 0%, rgba(8, 12, 22, 0.15) 45%, rgba(8, 12, 22, 0.78) 100%),
    linear-gradient(90deg, rgba(8, 12, 22, 0.45) 0%, transparent 55%);
}
```

In light-mode hero variants, swap the dark scrim stops for soft surface tones (e.g., `rgba(248, 250, 252, 0.85) → rgba(248, 250, 252, 0.25)`) or keep light text over a rich dark scrim inside the hero container.

## 4. Layered Glassmorphism (Dark & Light Tiers)

```css
/* Dark mode default */
.glass-panel {
  background: rgba(17, 24, 39, 0.48);
  backdrop-filter: blur(20px) saturate(160%);
  -webkit-backdrop-filter: blur(20px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-top-color: rgba(255, 255, 255, 0.24); /* specular edge */
  box-shadow:
    0 24px 48px -12px rgba(0, 0, 0, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
}
.glass-pill {
  background: rgba(255, 255, 255, 0.10);
  backdrop-filter: blur(16px) saturate(150%);
  -webkit-backdrop-filter: blur(16px) saturate(150%);
  border: 1px solid rgba(255, 255, 255, 0.18);
  box-shadow: 0 8px 24px -8px rgba(0, 0, 0, 0.35);
}

/* Light mode override */
@media (prefers-color-scheme: light) {
  .glass-panel--adaptive {
    background: rgba(255, 255, 255, 0.62);
    border: 1px solid rgba(15, 23, 42, 0.08);
    border-top-color: rgba(255, 255, 255, 0.85);
    box-shadow:
      0 20px 40px -16px rgba(15, 23, 42, 0.14),
      inset 0 1px 0 rgba(255, 255, 255, 0.9);
  }
  .glass-pill--adaptive {
    background: rgba(255, 255, 255, 0.72);
    border: 1px solid rgba(15, 23, 42, 0.09);
    box-shadow: 0 8px 20px -10px rgba(15, 23, 42, 0.12);
  }
}
```

## 5. Ambient Lighting Wash

Place behind glass panels (`pointer-events: none; z-index: 0;`) and echo hues from the hero image or active state.

```css
.ambient-wash {
  position: relative;
  overflow: hidden;
}
.ambient-wash::before {
  content: "";
  position: absolute;
  inset: -20%;
  pointer-events: none;
  background:
    radial-gradient(45% 40% at 22% 18%, rgba(56, 189, 248, 0.22), transparent 70%),
    radial-gradient(40% 45% at 82% 72%, rgba(99, 102, 241, 0.20), transparent 72%),
    radial-gradient(35% 30% at 55% 5%, rgba(251, 191, 36, 0.12), transparent 70%);
  filter: blur(24px);
}
```

## 6. Generic → Polished Redesign Checklist

1. **Audit the focal point**: Promote the single primary metric/status to `.t-display` at the top read position; move secondary stats into a quiet row beneath it.
2. **Snap spacing**: Replace arbitrary margins/paddings (`5px`, `10px`, `13px`, `18px`, `22px`) with `8px` multiples (`4px` only for micro icon-label gaps).
3. **Prune typography**: Map every element to one of the **4 roles** (`Display`, `Heading`, `Body`, `Caption`). Delete redundant intermediate sizes.
4. **Add depth**: Insert a full-bleed hero image or rich atmospheric gradient behind the focal header with a directional contrast scrim.
5. **Lift details onto glass**: Convert flat inner cards and status pills into translucent glass tiers with crisp 1px specular borders.
6. **Tune ambient light**: Add a subtle radial wash keyed to the hero's dominant color so the whole screen shares one cohesive light source.
