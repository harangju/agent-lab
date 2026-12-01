# 2D Animated Walkthrough Engine Patterns

Reference architecture for self-contained, zero-dependency, 60–120fps 2D SVG walkthroughs (`notes/walkthrough.html`).

## 1. Automatic System Dark Mode, Theme Tokens & Manual Toggle

Drive both HTML chrome and inline SVG styling from CSS custom properties so the walkthrough automatically matches the OS/browser theme (`prefers-color-scheme: dark`), supports a one-click light/dark toggle in the top bar, and accepts `?theme=light|dark` for deterministic QA captures—all without rebuilding SVG DOM when the theme changes:

```css
:root {
  --bg: #F8FAFC;
  --surface: #FFFFFF;
  --stage-bg: #FFFFFF;
  --ink: #0F172A;
  --muted: #475569;
  --border: #E2E8F0;
  --accent-blue: #0284C7;
  --accent-amber: #D97706;
  --accent-green: #16A34A;
  --accent-red: #DC2626;
  --tone-slate-fill: #F1F5F9;  --tone-slate-stroke: #94A3B8;  --tone-slate-ink: #1E293B;
  --tone-blue-fill: #E0F2FE;   --tone-blue-stroke: #0284C7;   --tone-blue-ink: #0C4A6E;
  --tone-amber-fill: #FEF3C7;  --tone-amber-stroke: #D97706;  --tone-amber-ink: #78350F;
  --tone-green-fill: #DCFCE7;  --tone-green-stroke: #16A34A;  --tone-green-ink: #14532D;
  --tone-red-fill: #FEE2E2;    --tone-red-stroke: #DC2626;    --tone-red-ink: #7F1D1D;
  --halo-opacity: 0.18;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0B1120;
    --surface: #111827;
    --stage-bg: #0F172A;
    --ink: #F1F5F9;
    --muted: #94A3B8;
    --border: #273449;
    --accent-blue: #38BDF8;
    --accent-amber: #FBBF24;
    --accent-green: #4ADE80;
    --accent-red: #F87171;
    --tone-slate-fill: #1E293B;  --tone-slate-stroke: #64748B;  --tone-slate-ink: #E2E8F0;
    --tone-blue-fill: #0C2D48;   --tone-blue-stroke: #38BDF8;   --tone-blue-ink: #E0F2FE;
    --tone-amber-fill: #3B270C;  --tone-amber-stroke: #FBBF24;  --tone-amber-ink: #FEF3C7;
    --tone-green-fill: #0F2E1D;  --tone-green-stroke: #4ADE80;  --tone-green-ink: #DCFCE7;
    --tone-red-fill: #3B1518;    --tone-red-stroke: #F87171;    --tone-red-ink: #FEE2E2;
    --halo-opacity: 0.24;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  /* Mirror the exact same dark custom properties and color-scheme: dark */
}
```

- **Precedence & no-flash init:** Run a tiny inline `<script>` in `<head>` (or before first paint) with this precedence: (1) `?theme=dark|light` query param (never written to `localStorage` so shared links and QA runs do not clobber user preference), (2) saved `localStorage` user override (wrapped in `try/catch` for restricted `file://` contexts), (3) unset `data-theme` so `@media (prefers-color-scheme: dark)` follows the OS automatically.
- **Live OS sync + manual toggle:** Listen to `window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', syncThemeToggle)` so the top-bar toggle button's icon and `aria-label` stay synchronized when the OS theme changes live. Clicking the toggle switches `document.documentElement.dataset.theme` between `'light'` and `'dark'` and persists the user's explicit choice.
- **SVG markers & text:** Reference `var(--accent-...)`, `var(--ink)`, `var(--muted)`, and `var(--tone-...)` in `<marker>` arrowheads, wires, cards, and SVG `<text>` elements—never hardcode light-only hex values like `#ffffff` or `#0f172a`. Use `style="fill-opacity:var(--halo-opacity)"` for CSS-variable opacities inside SVG.

## 2. Port-Returning Node Helper (`makeToken`)

Always compute exact edge port coordinates from the same `(x, y, w, h)` box that renders the tile so wires never drift or float:

```js
const TONES = {
  slate: { fill: 'var(--tone-slate-fill)', stroke: 'var(--tone-slate-stroke)', ink: 'var(--tone-slate-ink)' },
  blue:  { fill: 'var(--tone-blue-fill)',  stroke: 'var(--tone-blue-stroke)',  ink: 'var(--tone-blue-ink)'  },
  amber: { fill: 'var(--tone-amber-fill)', stroke: 'var(--tone-amber-stroke)', ink: 'var(--tone-amber-ink)' },
  green: { fill: 'var(--tone-green-fill)', stroke: 'var(--tone-green-stroke)', ink: 'var(--tone-green-ink)' },
  red:   { fill: 'var(--tone-red-fill)',   stroke: 'var(--tone-red-stroke)',   ink: 'var(--tone-red-ink)'   },
};

const GLOW_COLORS = {
  glowBlue: 'var(--accent-blue)',
  glowGreen: 'var(--accent-green)',
  glowRed: 'var(--accent-red)',
};

function makeToken(x, y, w, h, label, toneKey = 'slate', opts = {}) {
  const t = TONES[toneKey] || TONES.slate;
  const r = opts.rx ?? 8;
  const cls = opts.action ? ` class="clickable" data-action="${esc(opts.action)}"` : '';
  const rectId = opts.rectId ? ` id="${opts.rectId}"` : '';

  let svg = `<g${cls}>`;
  // Zero-cost vector halo (replaces expensive SVG <feGaussianBlur>)
  if (opts.glow && GLOW_COLORS[opts.glow]) {
    svg += `<rect x="${(x - 4).toFixed(1)}" y="${(y - 4).toFixed(1)}" width="${(w + 8).toFixed(1)}" height="${(h + 8).toFixed(1)}" rx="${r + 3.5}" fill="${GLOW_COLORS[opts.glow]}" style="fill-opacity:var(--halo-opacity)"/>`;
  }
  svg += `<rect${rectId} x="${x.toFixed(1)}" y="${y.toFixed(1)}" width="${w.toFixed(1)}" height="${h.toFixed(1)}" rx="${r}" fill="${t.fill}" stroke="${t.stroke}" stroke-width="${opts.strokeWidth ?? 1.5}"/>`;
  // ... centered label (fill="${t.ink}") & optional sub-label ...
  svg += `</g>`;

  return {
    svg, x, y, w, h,
    cx: x + w / 2, cy: y + h / 2,
    top: [x + w / 2, y], bottom: [x + w / 2, y + h],
    left: [x, y + h / 2], right: [x + w, y + h / 2],
  };
}
```

## 3. Port-to-Port Cubic Bézier Wires & Cached Pulse Refs

Populate `livePackets` and `liveDashes` once inside `buildScene()`, then mutate ONLY `transform` and `stroke-dashoffset` inside `animateFrame()`:

```js
let livePackets = [];
let liveDashes = [];

function bezierWire(p0, p1, c1, c2, opts = {}) {
  const color = opts.color ?? 'var(--accent-blue)';
  const w = opts.width ?? 2.6;
  const d = `M ${p0[0].toFixed(1)} ${p0[1].toFixed(1)} C ${c1[0].toFixed(1)} ${c1[1].toFixed(1)}, ${c2[0].toFixed(1)} ${c2[1].toFixed(1)}, ${p1[0].toFixed(1)} ${p1[1].toFixed(1)}`;
  // 1. Soft translucent under-stroke (only for solid lines)
  // 2. Crisp main stroke with 8x8 marker-end arrowhead (marker path uses matching var(--accent-...))
  // 3. Solid port anchor dot at p0 (and p1 if arrow === false)
  // 4. Persistent <g id="pkt-N"> pulse elements ONLY when approxLen >= 28px
  const approxLen = Math.hypot(p1[0] - p0[0], p1[1] - p0[1]);
  if ((opts.packets ?? 2) > 0 && approxLen >= 28) {
    // push { id, p0, c1, c2, p1, speed, offset, el: null } to livePackets
  }
}
```

### Convenience Routing Helpers
- `hWire(p0, p1, opts)`: horizontal S-curve (`dx = (p1[0] - p0[0]) * 0.45`).
- `vWire(p0, p1, opts)`: vertical S-curve (`dy = (p1[1] - p0[1]) * 0.45`).
- `archWire(p0, p1, archY, opts)`: clean arch above (`archY > 0`) or below (`archY < 0`) a token row.

## 4. Zero-Rebuild Animation Loop

```js
function buildScene() {
  livePackets = [];
  liveDashes = [];
  svgScene.innerHTML = renderCurrentScene();
  for (const pk of livePackets) pk.el = document.getElementById(pk.id);
  for (const ld of liveDashes) ld.el = document.getElementById(ld.id);
  animateFrame();
}

function animateFrame() {
  const t = state.time;
  for (let i = 0; i < livePackets.length; i++) {
    const pk = livePackets[i];
    if (!pk.el) continue;
    const u = ((t * pk.speed + pk.offset) % 1 + 1) % 1;
    const mt = 1 - u, mt2 = mt * mt, u2 = u * u;
    const x = mt2*mt*pk.p0[0] + 3*mt2*u*pk.c1[0] + 3*mt*u2*pk.c2[0] + u2*u*pk.p1[0];
    const y = mt2*mt*pk.p0[1] + 3*mt2*u*pk.c1[1] + 3*mt*u2*pk.c2[1] + u2*u*pk.p1[1];
    const s = 0.74 + 0.36 * Math.sin(u * Math.PI);
    pk.el.setAttribute('transform', `translate(${x.toFixed(1)},${y.toFixed(1)}) scale(${s.toFixed(2)})`);
  }
  for (let i = 0; i < liveDashes.length; i++) {
    if (liveDashes[i].el) liveDashes[i].el.setAttribute('stroke-dashoffset', (t * liveDashes[i].speed).toFixed(1));
  }
}
```

- Only call `buildScene()` on user interactions (scene switch, toggle button, diagram click, scrubber `input`) or during a short (<300ms) layout-morph transition—snap cleanly to the target once `Math.abs(target - current) <= 0.004`.
- Parse `window.location.search` at startup so any state and theme (`?scene=2&theme=dark&mode=buried&pass=3`) loads deterministically for direct links and headless-Chrome QA.

## 5. Pixel-Budget Layout Discipline

- Standard stage `viewBox="0 0 1160 560"`.
- Keep `>= 32–40px` horizontal/vertical clearance for connected arrows so arrowheads (`markerWidth="8" markerHeight="8"`) and gliding pulses never collide.
- For dense inline modes (e.g., collapsing multiple rows onto one horizontal strip), calculate exact cumulative widths (`sum(tokenW + gap)`) so every inline connector pill sits with `>= 4–6px` clean gutter on both sides and fits well inside its container.
- Route wires *around* intermediate chips (`A → rel → B` as two short edge-to-edge segments) rather than drawing one wire straight through `rel`'s text.

## 6. Plain-English On-Hover Component Tooltips

Give every visual piece in every scene and sub-view (boxes, summation nodes, matrix/lattice cells, table/token rows, chart bars, timeline segments, gate cards) a concise, plain-English on-hover tooltip that explains *what the component does simply* (1–2 jargon-light sentences, plus an optional click hint for interactive elements).

### Styling & Visual Discipline
- **Uniform `1px` rounded border — no thick colored left stripe:** Use a crisp `1px solid var(--border-strong)` border all around (`border-radius: 11px`) with soft elevation (`--tip-shadow`) and automatic light/dark tokens (`--tip-bg`, `--tip-shadow`, `--tip-row-hover`). Never add a thick `border-left: 4px solid ...` accent bar on a rounded tooltip (it creates curved color wedges at the corners).
- **Zero SVG filters & tactile hover feedback:** Style `.has-tip { cursor: help; }`, `.has-tip.clickable { cursor: pointer; }`, `.has-tip:hover > .box-main, .has-tip:hover > .tip-hit { stroke-width: 2.5; }`, and `.has-tip:hover > .tip-row-bg { fill: var(--tip-row-hover); }`. Put `pointer-events="none"` on decorative overlays drawn on top of a hoverable box/card so hovering anywhere inside triggers the tooltip cleanly.
- **Keep `requestAnimationFrame` untouched:** Tooltips live in a single fixed HTML `<div id="hoverTip" class="hover-tip" role="tooltip" aria-hidden="true">` outside the SVG and update only on `mousemove` / `mouseleave` / `buildScene()`.

```css
.hover-tip {
  position: fixed;
  left: 0; top: 0;
  z-index: 60;
  max-width: 328px; min-width: 210px;
  padding: 10px 13px 11px;
  border-radius: 11px;
  background: var(--tip-bg);
  border: 1px solid var(--border-strong);
  box-shadow: var(--tip-shadow);
  color: var(--ink);
  pointer-events: none;
  opacity: 0;
  transform: translate3d(0, 4px, 0);
  transition: opacity 0.12s ease, transform 0.12s ease;
  backdrop-filter: blur(10px);
}
.hover-tip.visible { opacity: 1; transform: translate3d(0, 0, 0); }
```

### Registry Pattern & Non-Overlapping Placement
Store tooltip payloads in a `liveTips = []` array reset inside `buildScene()` and attach only an integer `data-tip="${id}"` attribute onto each SVG `<g class="has-tip">` via `makeToken`/`makeBox` (`opts.tip`, `opts.tipHint`) or a `wrapTip(innerSvg, title, body, hint)` helper:

```js
let liveTips = [];
function registerTip(title, body, hint = '') {
  const id = liveTips.length;
  liveTips.push({ title, body, hint });
  return id;
}
function wrapTip(innerSvg, title, body, hint = '') {
  return `<g class="has-tip" data-tip="${registerTip(title, body, hint)}">${innerSvg}</g>`;
}

function positionTipForElement(el, clientX, clientY) {
  const pad = 12, gap = 10;
  const vw = window.innerWidth, vh = window.innerHeight;
  const { width: tw = 280, height: th = 84 } = hoverTip.getBoundingClientRect();
  const rect = el.getBoundingClientRect();
  let x, y;
  if (rect.height < 300) {
    // Anchor centered above/below normal boxes, or at cursor X above/below wide rows
    x = rect.width < 560 ? (rect.left + rect.width / 2 - tw / 2) : (clientX - tw / 2);
    if (rect.top - gap - th >= pad) y = rect.top - gap - th;
    else if (rect.bottom + gap + th <= vh - pad) y = rect.bottom + gap;
    else y = clamp(clientY + 16, pad, vh - th - pad);
  } else {
    x = clientX + 14; y = clientY + 16;
    if (x + tw > vw - pad) x = clientX - tw - 14;
    if (y + th > vh - pad) y = clientY - th - 14;
  }
  hoverTip.style.left = `${Math.round(clamp(x, pad, Math.max(pad, vw - tw - pad)))}px`;
  hoverTip.style.top = `${Math.round(clamp(y, pad, Math.max(pad, vh - th - pad)))}px`;
}
```

- Delegate hover with `svgScene.addEventListener('mousemove', ...)` using `e.target.closest('[data-tip]')`, and call `hideTip()` on `mouseleave`, `buildScene()`, `scroll`, and `resize`.
- Include `Hover any piece to inspect` in the bottom dock hint so readers discover the tooltips immediately.
