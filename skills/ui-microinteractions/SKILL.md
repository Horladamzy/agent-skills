---
name: ui-microinteractions
description: >-
  Applies 20 high-craft UI transitions and micro-interactions (3D tilt, number
  pop-in, text state swaps, confetti burst, gooey plus reveal, icon swap,
  success check, avatar group hover, card stack hover, error state shake, input
  clear with dissolve, skeleton loader and reveal, text reveal, shimmer text,
  organic shimmer, dropdown menu morph, toast open/close, like button, learn
  more hover, and checkbox check). Use this skill when building, polishing, or
  upgrading web UIs, interactive components, landing pages, dashboards, or when
  the user asks for polished animations or micro-interactions.
---

# High-Craft UI Micro-Interactions

Use these 20 named transitions to move web UIs beyond flat, instant state jumps. Pick only the transitions that fit real interactions on the screen—restraint keeps motion purposeful.

## Core Motion Craft Principles

1. **Tactile Easing Curves**:
   - Spring overshoot (`cubic-bezier(0.34, 1.56, 0.64, 1)`) for pops, icon swaps, badges, satellites, and card fans.
   - Expo-out (`cubic-bezier(0.16, 1, 0.3, 1)`) for slides, text reveals, width/height morphs, and stack settling.
2. **Soft Blur Crossfades**: Pair opacity/translate swaps with subtle `filter: blur(3px–6px) → blur(0px)` so state changes feel liquid rather than harsh.
3. **60fps Compositing**: Animate `transform`, `opacity`, `filter`, and SVG `stroke-dashoffset` rather than layout thrashing properties (`top`/`left`/`margin`). Only animate `width`/`height` for intentional contained morphs (pill buttons, dropdowns).
4. **Restraint & Intent**: Apply 3–6 purposeful micro-interactions per view—never stack decorative motion on every element.
5. **Accessibility**: Wrap non-essential motion in `@media (prefers-reduced-motion: reduce)` fallbacks (instant opacity/state updates without large displacement or continuous loops).

## The 20 High-Craft Transitions

| # | Transition | Trigger | Ideal UI Context | Key Craft Cue |
|---|---|---|---|---|
| 01 | **3D Tilt** | Hover | Hero/feature cards, pricing passes, media tiles | Pointer-tracked `perspective(900px) rotateX/rotateY`, `translateZ` inner pop, radial specular glare, spring reset on leave |
| 02 | **Number Pop-In** | Update / Click | KPIs, balances, counters, live stats | Clipped vertical digit reels sliding with spring overshoot, mid-flight blur, brief scale pop |
| 03 | **Text State Swaps** | Click / Async | Submit, Deploy, Save action pills | Animated container width + vertical slide & `blur(4px) → 0` crossfade with inline icon swap |
| 04 | **Confetti Burst** | Click / Milestone | Completion actions, purchases, streaks | Scoped `<canvas>` burst with velocity, gravity, air drag, tumbling spin, theme colors, button press squish |
| 05 | **Gooey Plus Reveal** | Click | Floating action buttons (FABs), quick-create menus | SVG `feGaussianBlur` + `feColorMatrix` metaball layer behind an unblurred crisp icon overlay; `+` rotates to `×` |
| 06 | **Icon Swap** | Click / Toggle | Copy↔Check, Sun↔Moon, Play↔Pause | Outgoing icon shrinks/rotates/blurs out while incoming springs in from opposite rotation |
| 07 | **Success Check** | Click / Async | Form success, payment done, verification | Spring-bounced circle, expanding concentric ripple ring, SVG `stroke-dashoffset` check draw |
| 08 | **Avatar Group Hover** | Hover | Collaborators, reviewers, team stacks | Overlapping stack fans spacing apart on group hover; hovered avatar lifts/scales with spring name tooltip |
| 09 | **Card Stack Hover** | Hover / Click | Deck previews, testimonials, stacked docs | Layered rotated cards fan into an arc on hover; clicking cycles the front card smoothly to the back |
| 10 | **Error State Shake** | Submit / Click | Invalid forms, wrong passcodes, failed actions | Damped horizontal shake keyframes, error border/ring flash, blurred-in helper message below field |
| 11 | **Input Clear with Dissolve** | Click | Search bars, filter inputs, command palettes | Replace cleared text with staggered character spans that drift upward, blur (`6px`), and fade out |
| 12 | **Skeleton Loader & Reveal** | Load | Feed items, profile cards, async panels | Diagonal shimmer bars crossfade into real content with staggered upward rise and blur-to-sharp reveal |
| 13 | **Text Reveal** | Mount / Replay | Hero headlines, section titles, modals | Clip each word in an `overflow: hidden` mask; slide sequentially from `translateY(115%)` + blur dissipation |
| 14 | **Shimmer Text** | Auto | AI thinking states, active processing labels | Smooth animated `linear-gradient` clipped with `background-clip: text` sweeping muted→bright→muted |
| 15 | **Organic Shimmer** | Auto / Click | Ambient AI/loading surfaces, glass cards | Multi-orb radial gradients drifting at non-repeating phases behind blurred foreground content |
| 16 | **Dropdown Menu Morph** | Click | Compact action menus, popovers, selectors | Trigger pill smoothly morphs width, height, and border-radius into menu card with staggered blurred items |
| 17 | **Toast Open / Close** | Trigger / Timeout | Notifications, undo prompts, confirmations | Depth-scaled stack (Sonner-style); spring up + blur fade in, shrink/slide out and restack on dismiss |
| 18 | **Like Button** | Click | Social actions, favorites, bookmark hearts | Press squish, spring overshoot fill, expanding ring, 8 radiating micro-dots, rolling counter |
| 19 | **Learn More Hover** | Hover | Secondary CTAs, doc links, feature buttons | Fluid fill/border transition paired with conveyor arrow swap (one exits right as another enters left) |
| 20 | **Checkbox Check** | Click | Task lists, checklists, settings toggles | Spring bounce/fill, SVG `stroke-dashoffset` draw, tiny corner sparks, left-to-right label strikethrough |

## Implementation Recipes

For ready-to-adapt CSS, SVG filter, and JavaScript snippets for the trickier mechanics (3D tilt math, digit reels, SVG gooey metaball filter, blur-swap icons, stroke-draw checks, dissolve clear, shimmer/organic mesh, morph dropdown, and toast stacking), read [references/patterns.md](./references/patterns.md).

## Verification Checklist

When applying transitions from this skill, verify:
1. **Interruptibility**: Rapid repeated clicks or hover-in/out never lock state or leave stale timers/classes.
2. **Theme Compatibility**: Highlights, glares, shimmers, confetti, and orbs derive colors from existing theme variables rather than hardcoded dark/light colors.
3. **Reduced Motion**: Transitions degrade cleanly under `prefers-reduced-motion: reduce`.
4. **Visual Fit**: Every chosen transition communicates real state (loading, success, error, hierarchy, delight) without cluttering the layout.
