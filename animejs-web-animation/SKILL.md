---
name: animejs-web-animation
description: >-
  Build polished website UI animation and motion design with anime.js v4 — the
  modular animate() / createTimeline() / stagger() API, NOT the legacy v3
  anime({}) syntax. Use this whenever the user wants entrance animations,
  scroll-triggered reveals, staggered list/grid effects, animated text, SVG
  line-drawing or morphing, hover micro-interactions, page-load sequences, or any
  motion on a website or web component. Trigger it whenever "anime.js", "animejs",
  or "animation library" appears, AND whenever the task is clearly "make this
  feel alive / animated" even if no library is named. Also use it to review, fix,
  or upgrade existing anime.js code to v4 and to enforce accessibility and
  performance on any web animation.
---

# anime.js v4 — Web Animation & Motion Design

Produce tasteful, performant, accessible website motion using anime.js **v4**.
Motion should serve the content — guide attention, give feedback, establish
hierarchy — not decorate for its own sake. Restraint reads as quality.

## The one thing to get right first: this is v4, not v3

Most anime.js material online is **v3** and will steer you wrong. The APIs are
incompatible. If you catch yourself writing `anime({ targets: ... })` or
`import anime from 'animejs'`, stop — that is v3.

v4 is **modular**: you import named functions and call them.

```js
import { animate, stagger, createTimeline } from 'animejs';

animate('.card', {            // (targets, params) — the core call
  y: [40, 0],                 // individual transform; [from, to] is a keyframe pair
  opacity: [0, 1],
  duration: 600,
  delay: stagger(80),         // a function, not a raw number
  ease: 'out(3)',
});
```

Three mechanical facts that catch people: targets are the **first argument** (no
`targets:` key); individual transforms (`x`, `y`, `rotate`, `scale`, …) are
first-class properties, not strings inside `translateX`; and time is in
milliseconds by default. The full signature reference is in
`references/animejs-v4-api.md` — read it before writing non-trivial animation
code, because the param names and value forms are specific.

## Pick the right module for the job

Reaching for the wrong primitive is the most common source of clumsy code. Map
the intent to the tool:

- **One element or a set, fire-and-forget** → `animate(targets, params)`.
- **Several things in a deliberate sequence** (page-load choreography, multi-step
  reveal) → `createTimeline()` then `.add()`. Timelines give you relative timing
  (`'+=100'`, `'<'`, labels) — far cleaner than nested delays.
- **List/grid items offset in time or space** → `stagger()` as the `delay` (or as
  a value). Use `grid: [cols, rows]` and `from: 'center'` for grid effects.
- **Reveal on scroll / scrubbed-to-scroll** → `onScroll({...})` passed as
  `autoplay` (trigger once) or with `sync` (scrub). Don't hand-roll
  IntersectionObserver.
- **Per-character / per-word / per-line text** → `splitText()` to get
  `{ chars, words, lines }`, then animate those. `scrambleText()` for the
  decode/glitch effect.
- **SVG**: line-drawing → `svg.createDrawable()` + `draw: '0 1'`; shape morph →
  `svg.morphTo()`; follow a path → `svg.createMotionPath()`.
- **Continuous pointer/value following** (cursor parallax, gauges) →
  `createAnimatable()`; **drag** → `createDraggable()`.

`references/animejs-v4-api.md` has the precise signatures for each. Common,
ready-to-adapt patterns for website work live in `references/motion-recipes.md` —
prefer adapting a recipe over inventing structure from scratch.

## Non-negotiables for web motion

These are what separate a portfolio-grade result from something that feels
amateur or actively harms users.

**Respect `prefers-reduced-motion`.** A meaningful share of users have this set
for medical reasons (vestibular disorders, migraine). Never ship motion that
ignores it. Gate transform/opacity entrances so the element still ends in its
final, visible state — reduced motion means *no motion*, never *no content*. The
guard helper is in the recipes file; use it.

**Animate only compositor-friendly properties.** `transform` (so `x`, `y`,
`scale`, `rotate`) and `opacity` are GPU-composited and run at 60fps. Animating
`width`, `height`, `top`, `left`, `margin`, or `box-shadow` triggers
layout/paint on every frame and stutters. If a layout change is the actual goal,
use the FLIP-style `createLayout()` rather than animating layout props directly.

**Set the resting state in CSS, animate from it.** Elements should be styled to
their final appearance in CSS; JS animates *into* that. This avoids a flash of
unstyled/unpositioned content if JS is slow or fails, and keeps the page usable
without JS.

**Budget the motion.** Entrances in the 300–700ms range with an `out`-family ease
feel responsive; anything over ~1s on a UI element feels sluggish. Stagger steps
of 40–100ms read as "flowing"; larger gaps feel laggy. Easing carries most of the
"feel" — default to `out(n)` for entrances, `inOut(n)` for moves, springs for
playful/physical.

**Clean up.** For SPA/route changes or React effects, keep the returned instance
and call `.revert()` (or wrap work in `createScope()` and revert the scope) so
inline styles and observers don't leak.

## Workflow for an animation task

1. Clarify the *intent* (what should the user notice, and when) before picking
   effects. Motion without a reason is the thing to cut.
2. Choose the module(s) from the map above.
3. Open `references/motion-recipes.md`, adapt the closest recipe. If syntax for a
   param is uncertain, open `references/animejs-v4-api.md`; if still uncertain,
   fetch the exact doc page (URL map is at the bottom of the API reference).
4. Build resting state in CSS first, then layer animation.
5. Add the reduced-motion guard. Verify transform/opacity-only.
6. If producing a standalone demo, start from `assets/starter.html` (importmap +
   CDN, no build step).

## Loading anime.js v4

- **Build step (Vite/esbuild/Next):** `npm i animejs`, then
  `import { animate } from 'animejs'` (tree-shakeable) or from subpaths like
  `'animejs/animation'`.
- **No build step:** an `importmap` pointing at a CDN ESM build. See
  `assets/starter.html` for a working setup.
