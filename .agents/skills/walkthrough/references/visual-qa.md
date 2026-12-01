# Walkthrough Visual QA Checklist

Inspect **every captured PNG** with `read_file` before reporting back. Never rely on code inspection alone—compact modes, curve labels, and nav bars routinely hide collisions that only show up at rendered pixel scale.

## Required Captures

Capture at `1440×860` desktop viewport via `scripts/capture_walkthrough.sh` (pass `theme=light` / `theme=dark` explicitly so captures are deterministic regardless of host OS appearance):
1. Every scene in light mode (`scene=0&theme=light` through `scene=N-1&theme=light`).
2. Every layout/failure toggle that rearranges tokens—especially **compact/inline modes**, **reset/failure modes**, and **patching/scrubbed states**.
3. Dark mode (`theme=dark`) for at least Scene 1 (`s1_dark:scene=0&theme=dark`) plus one dense/control scene and any custom chart/heatmap scene.

## Audit Checklist

- [ ] **Top navigation bar:** All scene tabs and the compact light/dark toggle fit in one crisp row with zero horizontal scrollbar or clipped tab labels.
- [ ] **Light & dark mode:**
  - Automatically follows OS `prefers-color-scheme: dark`, supports the manual toggle, and honors `?theme=light|dark`.
  - Both light and dark screenshots inspected: high-contrast text on every token, card, and axis; zero white or pastel light-only patches stranded on the dark stage; crisp wires, arrowheads, and halos on both canvases.
  - `capture_walkthrough.sh` reports `prefers-color-scheme: dark count` `>= 1`.
- [ ] **Reading order:** Each scene reads naturally **top-down, left-to-right** (Question/Input at top, stages/passes progressing downward, Output at bottom-right). No inverted list-vs-pass ordering that forces crossing X wires.
- [ ] **Arrow clarity:** Arrowheads are crisp and legible (`8×8`), connectors have generous length (`>= 32px` where possible), and no pulse circle covers an arrowhead or start dot.
- [ ] **Zero overlaps:**
  - No token pill collides with an adjacent connector chip (especially in compact inline modes).
  - No wire passes through text inside a token, card header, or caption line.
  - No row label (`List 1`, `PASS 1`) touches a vertical margin guide line or arrow tip.
  - No floating arc label touches a neighboring node or callout card.
- [ ] **Minimal text & style compliance:** No bulky prose sidebar; concise 1-line captions; no em dashes (`—`), no raw internal script keys; all displayed numbers match locked paper values.
- [ ] **On-hover component tooltips:**
  - Every diagram piece across all scenes and sub-views exposes a concise, plain-English tooltip (`[data-tip]`) explaining what it does simply.
  - Visually verify hovered tooltips in both light and dark mode: clean uniform `1px` rounded border (no thick colored left accent wedge), high contrast, anchored cleanly above/below the hovered piece without covering its text, and hidden cleanly on `mouseleave` / scene switch.
- [ ] **Zero-lag performance hygiene:**
  - `grep -c 'filter="url(#' notes/walkthrough.html` returns `0`.
  - `requestAnimationFrame` loop only calls `animateFrame()` (direct `transform` / attribute updates) during steady playback, never `innerHTML`.
