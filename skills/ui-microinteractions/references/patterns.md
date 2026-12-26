# UI Micro-Interactions — Reference Patterns

Compact CSS, SVG, and JavaScript recipes for the core mechanics behind the 20 high-craft transitions. Adapt colors to the host project's design tokens/CSS variables.

## Shared Easing Tokens & Reduced Motion

```css
:root {
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-expo: cubic-bezier(0.16, 1, 0.3, 1);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

## 01 · 3D Tilt with Specular Glare

```css
.tilt-scene { perspective: 900px; }
.tilt-card {
  transform-style: preserve-3d;
  transition: transform 420ms var(--ease-expo);
}
.tilt-card.is-tilting { transition: transform 70ms linear; }
.tilt-pop { transform: translateZ(24px); }
.tilt-glare {
  pointer-events: none;
  opacity: 0;
  transition: opacity 240ms ease;
  background: radial-gradient(
    circle 120px at var(--gx, 50%) var(--gy, 50%),
    color-mix(in srgb, currentColor 18%, transparent),
    transparent 70%
  );
}
.tilt-card.is-tilting .tilt-glare { opacity: 1; }
```

```js
el.addEventListener("pointermove", (e) => {
  const r = el.getBoundingClientRect();
  const px = (e.clientX - r.left) / r.width;
  const py = (e.clientY - r.top) / r.height;
  el.classList.add("is-tilting");
  el.style.setProperty("--gx", `${px * 100}%`);
  el.style.setProperty("--gy", `${py * 100}%`);
  el.style.transform = `rotateX(${(0.5 - py) * 24}deg) rotateY(${(px - 0.5) * 26}deg) scale(1.03)`;
});
el.addEventListener("pointerleave", () => {
  el.classList.remove("is-tilting");
  el.style.transform = "rotateX(0deg) rotateY(0deg) scale(1)";
});
```

## 02 · Number Pop-In (Clipped Digit Reels)

Build one `.digit-window` per numeric character containing a vertical stack of `0`–`9` spans. Slide `.digit-reel` by `translateY(-digit * 1.25em)`.

```css
.digit-window {
  display: inline-block;
  height: 1.25em;
  line-height: 1.25em;
  overflow: hidden;
  vertical-align: top;
}
.digit-reel {
  display: flex;
  flex-direction: column;
  transition: transform 520ms var(--ease-spring), filter 320ms ease;
}
.digit-reel.is-moving { filter: blur(1.4px); }
.digit-reel span { height: 1.25em; line-height: 1.25em; }
```

## 03 · Text State Swaps (Animated Pill Width + Blur)

Measure previous width before swapping content, set `width: auto` to measure next width, force reflow, then transition from previous width to next width.

```css
.swap-pill {
  transition: width 360ms var(--ease-expo), background-color 260ms ease, transform 180ms var(--ease-spring);
}
@keyframes swapIn {
  from { opacity: 0; transform: translateY(10px); filter: blur(4px); }
  to   { opacity: 1; transform: translateY(0); filter: blur(0); }
}
.swap-text-enter { animation: swapIn 320ms var(--ease-expo) forwards; }
```

## 05 · Gooey Plus Reveal (SVG Metaball Filter)

Keep the filter strictly on the colored background circle layer so icons remain razor sharp on an aligned overlay layer above it.

```html
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <filter id="gooey-filter">
      <feGaussianBlur in="SourceGraphic" stdDeviation="8" result="blur" />
      <feColorMatrix in="blur" mode="matrix"
        values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 22 -9" result="goo" />
      <feComposite in="SourceGraphic" in2="goo" operator="atop" />
    </filter>
  </defs>
</svg>
```

```css
.gooey-blobs { filter: url(#gooey-filter); }
.goo-sat, .goo-icon-btn {
  transition: transform 480ms var(--ease-spring), opacity 240ms ease;
}
```

## 06 · Icon Swap (Rotate + Scale + Blur)

```css
.icon-swap-slot { position: relative; width: 20px; height: 20px; }
.icon-swap-slot svg {
  position: absolute;
  inset: 0;
  transition: transform 360ms var(--ease-spring), opacity 220ms ease, filter 240ms ease;
}
.icon-swap-slot .icon-b { opacity: 0; transform: scale(0.45) rotate(-55deg); filter: blur(4px); }
.is-swapped .icon-swap-slot .icon-a { opacity: 0; transform: scale(0.45) rotate(55deg); filter: blur(4px); }
.is-swapped .icon-swap-slot .icon-b { opacity: 1; transform: scale(1) rotate(0); filter: blur(0); }
```

## 07 & 20 · SVG Checkmark Draw + Strikethrough

```css
.check-path {
  stroke-dasharray: 28;
  stroke-dashoffset: 28;
  transition: stroke-dashoffset 380ms var(--ease-expo) 100ms;
}
.is-checked .check-path { stroke-dashoffset: 0; }

.strike-label { position: relative; display: inline-block; }
.strike-label::after {
  content: "";
  position: absolute;
  left: 0; top: 52%; height: 1.5px; width: 100%;
  background: currentColor;
  transform-origin: left center;
  transform: scaleX(0);
  transition: transform 320ms var(--ease-expo);
}
.is-checked .strike-label::after { transform: scaleX(1); }
```

## 10 · Error State Shake

```css
@keyframes errorShake {
  0%, 100% { transform: translateX(0); }
  15% { transform: translateX(-8px); }
  30% { transform: translateX(7px); }
  45% { transform: translateX(-6px); }
  60% { transform: translateX(4px); }
  75% { transform: translateX(-2px); }
}
.shake-now { animation: errorShake 460ms cubic-bezier(0.36, 0.07, 0.19, 0.97); }
```

## 11 · Input Clear with Dissolve

When clearing, split `input.value` into `<span>` elements placed inside an aligned `pointer-events: none` overlay, stagger each span's `animation-delay` by `~16ms`, clear `input.value = ""`, and empty the overlay once the last character finishes animating.

```css
@keyframes dissolveChar {
  0%   { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
  100% { opacity: 0; transform: translateY(-14px) scale(0.86) rotate(var(--rot, 6deg)); filter: blur(6px); }
}
.dissolve-char {
  display: inline-block;
  white-space: pre;
  animation: dissolveChar 420ms cubic-bezier(0.4, 0, 0.2, 1) forwards;
}
```

## 13 · Masked Word Text Reveal

Wrap each word in `<span class="reveal-mask"><span class="reveal-word">word</span></span>` and stagger `transition-delay` by `50–65ms` per word.

```css
.reveal-mask { display: inline-block; overflow: hidden; vertical-align: bottom; }
.reveal-word {
  display: inline-block;
  transform: translateY(115%);
  opacity: 0;
  filter: blur(6px);
  transition: transform 620ms var(--ease-expo), opacity 460ms ease, filter 520ms ease;
}
.reveal-active .reveal-word { transform: translateY(0); opacity: 1; filter: blur(0); }
```

## 14 & 15 · Shimmer Text & Organic Shimmer

```css
@keyframes shimmerSweep {
  0%   { background-position: 200% center; }
  100% { background-position: -200% center; }
}
.shimmer-text {
  background-image: linear-gradient(110deg, var(--muted) 38%, var(--fg) 50%, var(--muted) 62%);
  background-size: 240% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: shimmerSweep 3.2s linear infinite;
}
```

For **Organic Shimmer**, draw 3–4 translucent radial gradients on a `<canvas>` (or blurred CSS orbs) whose centers orbit using mismatched sinusoidal frequencies (`0.6`, `0.75`, `0.9`, `1.2`) so the pattern never visibly repeats. Listen for theme changes to refresh sampled CSS variable colors.

## 16 · Dropdown Menu Morph

Keep the trigger and menu items inside one `overflow: hidden` container whose `width`, `height`, and `border-radius` transition between pill dimensions (`108×36`, `9999px`) and card dimensions (`172×142`, `14px`). Reveal menu items with staggered `transition-delay` (`40ms`, `85ms`, `130ms`), `opacity`, `translateY(6px → 0)`, and `blur(3px → 0)`.

## 17 · Depth-Scaled Toast Stack

Position each toast absolutely from the bottom edge and compute its transform from `depth = stack.length - 1 - indexFromOldest`:

```js
activeToasts.forEach((entry, idx) => {
  const depth = activeToasts.length - 1 - idx;
  entry.el.style.zIndex = String(10 + idx);
  entry.el.style.opacity = depth > 2 ? "0" : "1";
  entry.el.style.transform = `translateY(${-depth * 10}px) scale(${1 - depth * 0.06})`;
});
```

## 19 · Learn More Hover (Conveyor Arrow Swap)

```css
.learn-arrow-a, .learn-arrow-b {
  transition: transform 320ms var(--ease-expo), opacity 240ms ease;
}
.learn-arrow-b { transform: translateX(-18px); opacity: 0; }
.learn-btn:hover .learn-arrow-a { transform: translateX(18px); opacity: 0; }
.learn-btn:hover .learn-arrow-b { transform: translateX(0); opacity: 1; }
```
