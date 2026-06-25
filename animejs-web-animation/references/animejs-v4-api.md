# anime.js v4 — API reference

Concise, accurate signatures for v4 (4.0+). This is reference material — read the
section you need, not the whole file. For anything not covered or that you're
unsure about, use the **Doc URL map** at the bottom to fetch the exact page.

## Contents
1. Imports
2. `animate()` — targets, properties, values, params, callbacks
3. Keyframes
4. `createTimeline()`
5. `stagger()`
6. Scroll: `onScroll()`
7. Text: `splitText()`, `scrambleText()`
8. SVG: `createDrawable()`, `morphTo()`, `createMotionPath()`
9. `createScope()` (cleanup, media queries, React)
10. `createAnimatable()` / `createDraggable()`
11. Easings
12. `utils`
13. Engine / globals
14. Doc URL map

---

## 1. Imports

Everything is importable from the main `'animejs'` module (tree-shakeable with a
bundler):

```js
import {
  animate, createTimeline, createTimer, createAnimatable, createDraggable,
  createScope, stagger, splitText, scrambleText, onScroll, svg, utils, eases,
  engine,
} from 'animejs';
```

Or from subpaths (when not tree-shaking): `'animejs/animation'`,
`'animejs/timeline'`, `'animejs/text'`, `'animejs/svg'`, `'animejs/utils'`,
`'animejs/events'` (scroll), `'animejs/easings'`, etc. Note `svg`, `utils`,
`text`, `easings`, `waapi` are also exposed as namespace objects
(`import * as svg from 'animejs/svg'`).

---

## 2. `animate(targets, params)`

Returns an `Animation` instance (has `.play() .pause() .restart() .reverse()
.seek(ms) .revert() .completed` and a `.then()`/`finished` promise).

**Targets** (first positional arg): CSS selector string (`'.box'`), a DOM
element, a NodeList/array of elements, or a plain JS object (animate its numeric
properties).

**Properties** are keys in `params`:
- CSS props: `opacity`, `backgroundColor`, `borderRadius`, `color`, … (camelCase).
- Individual transforms (first-class, preferred): `x`, `y`, `z`, `rotate`,
  `rotateX/Y/Z`, `scale`, `scaleX/Y`, `skew`, `skewX/Y`. (`x`/`y` map to
  translate; units default to px.)
- SVG attributes and HTML attributes are animatable too.

**Value forms** for a property:
- Single value → animate *to* it: `x: 100`, `opacity: 0.5`.
- `[from, to]` array → explicit from/to: `opacity: [0, 1]`.
- Object with per-property params:
  `x: { to: 100, duration: 400, ease: 'out(2)', delay: 100 }`.
- `from` / `to` keys at top level set the whole animation's start/end.
- Relative: `x: '+=100'`, `'-=50'`, `'*=2'`.
- Function-based (per-target): `x: (el, i, total) => i * 50`.
- Color strings, units (`'2rem'`, `'50%'`, `'2turn'`), and unit conversion are
  supported.

**Playback params** (alongside properties):
- `duration` (ms), `delay` (ms or `stagger()`), `loopDelay`
- `ease` (string like `'out(3)'`, or an eases function — see §11)
- `loop` (bool or count), `alternate` (bool), `reversed` (bool)
- `autoplay` (bool, or an `onScroll()` for scroll-triggering — see §6)
- `playbackRate`, `frameRate`

**Callbacks**: `onBegin`, `onUpdate`, `onBeforeUpdate`, `onRender`, `onComplete`,
`onLoop`, plus `.then(cb)` / `await anim`. Each receives the instance.

```js
const anim = animate('.hero h1', {
  y: [24, 0], opacity: [0, 1],
  duration: 700, ease: 'out(4)',
  onComplete: self => console.log('done', self.currentTime),
});
```

---

## 3. Keyframes

Two styles. **Array per property** (each entry a step):

```js
animate('.box', {
  x: [0, 100, 50],
  scale: [{ to: 1.2, duration: 200 }, { to: 1, duration: 400 }],
  duration: 800,
});
```

**Percentage-based** (shared timeline across props), via a `keyframes` object
keyed by `%`:

```js
animate('.box', {
  keyframes: {
    '0%':   { x: 0, opacity: 1 },
    '50%':  { x: 100 },
    '100%': { x: 0, opacity: 0.5 },
  },
  duration: 1000,
});
```

---

## 4. `createTimeline(defaults?)`

Sequence multiple animations with precise relative timing. `.add(targets,
params, position?)` and `.set()`, `.call(fn, position?)`, `.label(name, pos)`,
`.sync(otherTimeline)`.

**Position** (3rd arg) controls *when* the step starts:
- omitted → after the previous step ends (sequential)
- `'<'` → at the same time as the previous step's start
- `'-=200'` / `'+=200'` → overlap/gap relative to previous end
- a number → absolute time on the timeline
- a label name

```js
const tl = createTimeline({ defaults: { ease: 'out(3)', duration: 600 } });
tl.add('.nav',    { y: [-20, 0], opacity: [0, 1] })
  .add('.hero h1',{ y: [30, 0], opacity: [0, 1] }, '-=300')
  .add('.hero p', { y: [20, 0], opacity: [0, 1] }, '-=400')
  .add('.cta',    { scale: [0.9, 1], opacity: [0, 1] }, '<');
```

The `defaults` object applies to every added animation unless overridden.

---

## 5. `stagger(value, options?)`

Returns a function that yields a per-element value. Use as `delay` (time
stagger) or as a property value (value stagger).

```js
delay: stagger(80)                                  // 0,80,160,…
delay: stagger(80, { start: 200, from: 'center' })  // offset + origin
delay: stagger(80, { from: 'last' })                // 'first'|'last'|'center'|index
x:     stagger([10, 40])                             // value stagger (range)
delay: stagger(60, { grid: [cols, rows], from: 'center', axis: 'x' }) // 2D grid
```

Options: `start`, `from`, `reversed`, `ease` (stagger distribution easing),
`grid`, `axis`, `modifier`, `use`, `total`.

---

## 6. Scroll — `onScroll(settings)`

Pass as `autoplay` to trigger/scrub an animation by scroll position. Don't build
your own IntersectionObserver.

```js
import { animate, onScroll } from 'animejs';

// Trigger once when it enters
animate('.reveal', {
  y: [40, 0], opacity: [0, 1], duration: 700, ease: 'out(3)',
  autoplay: onScroll({ enter: 'bottom-=10% top', once: true }),
});

// Scrub: progress tied to scroll
animate('.parallax', {
  y: [0, -120],
  autoplay: onScroll({ target: '.parallax', sync: true }),
});
```

Key settings: `container`, `target`, `axis` (`'x'`/`'y'`), `enter`/`leave`
thresholds (shorthands like `'top bottom'`, `'center center'`, or `'bottom-=10%'`),
`sync` (link playback to scroll progress; `true`/number for smoothing/eased),
`repeat`, `debug` (draws threshold markers), and callbacks `onEnter`,
`onLeave`, `onEnterForward`, `onUpdate`, etc. See the scroll docs for the full
threshold grammar.

---

## 7. Text — `splitText`, `scrambleText`

```js
import { animate, stagger, splitText, scrambleText } from 'animejs';

const split = splitText('.title', { chars: true, words: true }); // also: lines
animate(split.chars, {
  y: [16, 0], opacity: [0, 1],
  duration: 500, ease: 'out(3)', delay: stagger(20),
});
```

`splitText(target, settings)` returns `{ chars, words, lines }` (arrays of
wrapper elements). Settings include `chars`, `words`, `lines`, `includeSpaces`,
and `accessible` (keeps the original text available to screen readers — keep this
on). Call `split.revert()` to restore the DOM.

`scrambleText(target, params)` does the decode/glitch reveal: params include
`chars`, `revealRate`, `settleDuration`, `duration`, `from`, `seed`.

---

## 8. SVG — `svg` namespace

```js
import { animate, svg } from 'animejs';

// Line-drawing: animate stroke from 0% to 100%
animate(svg.createDrawable('.logo path'), { draw: '0 1', duration: 1500, ease: 'inOut(3)' });

// Morph one path into another
animate('#shape', { ...svg.morphTo('#target-shape'), duration: 800 });

// Move an element along a path
const path = svg.createMotionPath('#route');
animate('.dot', { x: path.translateX, y: path.translateY, rotate: path.rotate, duration: 2000 });
```

`createDrawable(targets)` returns drawable proxies; animate their `draw`
property with a `'start end'` pair (`'0 1'` = fully drawn). `morphTo(target,
precision?)` returns the `d` tween to spread into `animate`. `createMotionPath`
returns `{ translateX, translateY, rotate }` functions.

---

## 9. `createScope(params)`

Groups instances for lifecycle management and responsive behavior. Essential in
SPAs/React to avoid leaking inline styles and observers.

```js
const scope = createScope({
  root: containerEl,                       // limit selectors to this subtree
  mediaQueries: { reduced: '(prefers-reduced-motion: reduce)' },
}).add(self => {
  if (self.matches.reduced) return;        // skip motion when reduced
  animate('.card', { y: [20, 0], opacity: [0, 1], delay: stagger(60) });
});

// later (route change / React cleanup):
scope.revert();
```

---

## 10. `createAnimatable` / `createDraggable`

`createAnimatable(targets, settings)` → cheap, repeatable setters for
pointer-follow / continuous value updates (cursor parallax, live gauges):

```js
const obj = createAnimatable('.cursor', { x: 0, y: 0, ease: 'out(4)', duration: 400 });
window.addEventListener('pointermove', e => obj.x(e.clientX).y(e.clientY));
```

`createDraggable(target, settings)` → physics-based drag with momentum, snapping,
container bounds (`container`, `snap`, `releaseStiffness`, `releaseDamping`,
callbacks `onGrab`/`onDrag`/`onRelease`/`onSettle`).

---

## 11. Easings

Reference eases as **strings** in `ease`. Families:
- `linear`, `linear(...)`
- power: `in(n)`, `out(n)`, `inOut(n)` (n ≈ 1–5; higher = sharper)
- named: `inQuad`/`outQuad`/`inOutQuad`, `…Cubic`, `…Quart`, `…Expo`, `…Sine`,
  `…Circ`, `…Back`, `…Elastic`, `…Bounce` (and `in`/`out`/`inOut` prefixes)
- `cubicBezier(x1,y1,x2,y2)`
- `steps(n)`
- `spring({ stiffness, damping, mass, velocity })` via `createSpring` /
  `'spring(...)'` for physical motion
- `irregular(...)`

Defaults: entrances → `out(3)`/`out(4)`; moves/repositions → `inOut(2)`;
playful/physical → spring. Use the **easing editor** (URL below) to tune exact
curves; treat the named list as a starting set and confirm a specific name there
if unsure.

---

## 12. `utils`

Helpers usable standalone or as `modifier`s. Highlights: `utils.$()` (scoped
query), `utils.get()/set()` (read/set animatable values),
`utils.random(min,max,decimals)`, `utils.randomPick()`, `utils.shuffle()`,
`utils.clamp()`, `utils.round()`, `utils.snap()`, `utils.wrap()`,
`utils.mapRange()`, `utils.lerp()`, `utils.damp()`,
`utils.cleanInlineStyles(anim)`, `utils.remove(targets)`.

---

## 13. Engine / globals

`engine` controls the global loop: `engine.timeUnit` (`'ms'`|`'s'`),
`engine.speed`, `engine.fps`, `engine.pauseOnDocumentHidden`, and
`engine.pause()/resume()`. Set global defaults (e.g. default ease/duration) via
the engine defaults. Only touch this for app-wide behavior.

---

## 14. Doc URL map (fetch for exact details)

Base: `https://animejs.com/documentation/`

- Getting started / install: `getting-started`, `getting-started/installation`,
  `getting-started/module-imports`, `getting-started/using-with-react`
- Animation: `animation`, `animation/targets`, `animation/animatable-properties`,
  `animation/tween-value-types`, `animation/tween-parameters`,
  `animation/keyframes`, `animation/animation-playback-settings`,
  `animation/animation-callbacks`
- Timeline: `timeline`, `timeline/time-position`, `timeline/timeline-methods`
- Stagger: `utilities/stagger` (+ `/stagger-parameters`)
- Scroll: `events/onscroll` (+ `/scrollobserver-settings`,
  `/scrollobserver-thresholds`, `/scrollobserver-synchronisation-modes`)
- Text: `text/splittext`, `text/scrambletext`
- SVG: `svg/morphto`, `svg/createdrawable`, `svg/createmotionpath`
- Scope: `scope`, `scope/scope-parameters/mediaqueries`
- Animatable: `animatable`; Draggable: `draggable`
- Easings: `easings`, `easings/built-in-eases`, `easings/spring`;
  editor: `https://animejs.com/easing-editor`
- Utilities index: `utilities`; Engine: `engine`
- Three.js adapter: `adapters/threejs-adapter`
