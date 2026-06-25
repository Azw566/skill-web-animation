# anime.js v4 — Website motion recipes

Adapt these rather than inventing structure. Every recipe assumes resting state
is in CSS and uses transform/opacity only. Reach for the reduced-motion guard
(recipe 0) around anything that moves.

## 0. Reduced-motion guard (use everywhere)

Motion must end in the element's final, visible state — reduced motion means *no
motion*, never *no content*.

```js
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

function reveal(targets, params) {
  if (reduceMotion) {
    // Jump straight to the resting/visible state, no animation.
    utils.set(targets, { opacity: 1, x: 0, y: 0 });
    return;
  }
  return animate(targets, params);
}
```

`utils.set` (import from `'animejs'`) applies values instantly. For scroll
recipes, simply skip wiring `onScroll` when `reduceMotion` is true and call
`utils.set(targets, {opacity:1, y:0})` instead.

---

## 1. Hero entrance (single element)

```js
reveal('.hero h1', { y: [28, 0], opacity: [0, 1], duration: 700, ease: 'out(4)' });
```

CSS resting state:
```css
.hero h1 { opacity: 1; } /* final look; JS animates [0→1] into it */
```

---

## 2. Staggered list / cards on load

```js
reveal('.card', {
  y: [24, 0], opacity: [0, 1],
  duration: 600, ease: 'out(3)',
  delay: stagger(70),               // 70ms cascade
});
```

Grid origin variant (ripple from center):
```js
delay: stagger(60, { grid: [4, 3], from: 'center' })
```

---

## 3. Scroll-triggered reveal (the workhorse)

```js
import { animate, stagger, onScroll, utils } from 'animejs';

document.querySelectorAll('.section').forEach(section => {
  const items = section.querySelectorAll('.reveal');
  if (reduceMotion) { utils.set(items, { opacity: 1, y: 0 }); return; }
  animate(items, {
    y: [40, 0], opacity: [0, 1],
    duration: 700, ease: 'out(3)', delay: stagger(80),
    autoplay: onScroll({ target: section, enter: 'bottom-=15% top', once: true }),
  });
});
```

CSS: `.reveal { opacity: 0; }` is acceptable here *only* because the scroll
handler (or the reduced-motion branch) guarantees it becomes visible. If JS might
not run, prefer `opacity: 1` in CSS and animate `[0,1]` so content never hides.

---

## 4. Parallax / scrubbed-to-scroll

```js
if (!reduceMotion) {
  animate('.bg-layer', {
    y: [0, -150],
    ease: 'linear',
    autoplay: onScroll({ target: '.bg-layer', sync: true }), // progress = scroll
  });
}
```

`sync: true` ties playback position to scroll. Keep parallax subtle (≤ ~20% of
viewport travel) — large parallax is a common motion-sickness trigger.

---

## 5. Hover / focus micro-interaction

Keep a handle and reverse it; don't fire a fresh animation each event.

```js
document.querySelectorAll('.btn').forEach(btn => {
  const hover = animate(btn, {
    scale: 1.04, duration: 200, ease: 'out(2)', autoplay: false,
  });
  btn.addEventListener('pointerenter', () => hover.play());
  btn.addEventListener('pointerleave', () => hover.reverse());
  btn.addEventListener('focus', () => hover.play());
  btn.addEventListener('blur', () => hover.reverse());
});
```

---

## 6. Page-load choreography (timeline)

```js
if (reduceMotion) {
  utils.set(['.nav', '.hero h1', '.hero p', '.cta'], { opacity: 1, y: 0 });
} else {
  const tl = createTimeline({ defaults: { ease: 'out(3)', duration: 600 } });
  tl.add('.nav',     { y: [-16, 0], opacity: [0, 1] })
    .add('.hero h1', { y: [30, 0], opacity: [0, 1] }, '-=300')
    .add('.hero p',  { y: [20, 0], opacity: [0, 1] }, '-=400')
    .add('.cta',     { scale: [0.92, 1], opacity: [0, 1] }, '<');
}
```

---

## 7. Text reveal (per-character)

```js
import { animate, stagger, splitText, utils } from 'animejs';

const split = splitText('.headline', { chars: true, accessible: true });
if (reduceMotion) {
  utils.set(split.chars, { opacity: 1, y: 0 });
} else {
  animate(split.chars, {
    y: [18, 0], opacity: [0, 1],
    duration: 500, ease: 'out(3)', delay: stagger(18),
  });
}
```

`accessible: true` keeps the original text readable by screen readers — leave it
on. For a "by word, then by line" feel, split on `words`/`lines` instead.

---

## 8. SVG line-drawing (logo / icon)

```js
import { animate, svg } from 'animejs';

if (!reduceMotion) {
  animate(svg.createDrawable('#logo path'), {
    draw: ['0 0', '0 1'],     // from invisible to fully drawn
    duration: 1500, ease: 'inOut(3)', delay: stagger(120),
  });
}
```

---

## 9. Modal / dialog in & out

```js
function openModal(el) {
  el.hidden = false;
  if (reduceMotion) { utils.set(el, { opacity: 1, scale: 1 }); return; }
  animate(el, { opacity: [0, 1], scale: [0.96, 1], duration: 250, ease: 'out(3)' });
}
function closeModal(el) {
  if (reduceMotion) { el.hidden = true; return; }
  animate(el, {
    opacity: [1, 0], scale: [1, 0.96], duration: 200, ease: 'in(2)',
    onComplete: () => { el.hidden = true; },
  });
}
```

---

## 10. Cursor-follow accent (animatable)

```js
import { createAnimatable } from 'animejs';

if (!reduceMotion) {
  const glow = createAnimatable('.cursor-glow', { x: 0, y: 0, ease: 'out(5)', duration: 500 });
  window.addEventListener('pointermove', e => glow.x(e.clientX).y(e.clientY));
}
```

---

## Tuning cheatsheet

- Entrance duration: 300–700ms. UI feedback: 150–250ms. Ambient loops: longer is fine.
- Stagger step: 40–100ms reads as flow; >150ms feels laggy.
- Ease: entrances `out(3..4)`; repositions `inOut(2)`; playful `spring(...)`.
- Travel distance: small (16–40px) reads as refined; big leaps read as busy.
- If it feels "cheap", it's usually too slow, too far, or linear easing — shorten,
  shrink, and switch to an `out` ease first.
