# API and Lifecycle

## Purpose

This reference covers the concrete API names, support status, and redraw lifecycle for HTML-in-Canvas.

## Contents

- [Support Status](#support-status)
- [Trustworthy Names](#trustworthy-names)
- [Core Primitives](#core-primitives)
- [Lifecycle](#lifecycle)
- [Rules](#rules)
- [Compact Recipe](#compact-recipe)
- [Framework Recipes](#framework-recipes)
- [Anti-Patterns](#anti-patterns)
- [Sources](#sources)

## Support Status

- Experimental Chromium feature.
- Chrome origin trial: Chrome 148-150.
- Canary flag: `chrome://flags/#canvas-draw-element`.
- Treat non-Chromium browsers as unsupported unless a confirmed live fallback is in place.

## Trustworthy Names

- `layoutsubtree`
- `paint`
- `requestPaint()`
- `drawElementImage()`
- `texElementImage2D()`
- `copyElementImageToTexture()`
- `getElementTransform(...)`

Do not invent new names for these primitives. If a browser/doc page uses a different prose label, prefer the API name in the explainer and code sample.
`layoutsubtree` is the markup attribute; `layoutSubtree` is the reflected JS property.

## Core Primitives

- `layoutsubtree` on `<canvas>`
- `paint` event
- `requestPaint()`
- `drawElementImage()` for 2D
- `texElementImage2D()` for WebGL
- `copyElementImageToTexture()` for WebGPU
- `getElementTransform(...)` for sync

## Lifecycle

1. Mark the canvas with `layoutsubtree`.
2. Keep drawable content as direct canvas children.
3. Size the backing store with `ResizeObserver`.
4. Render inside `paint`.
5. Apply the returned or computed transform to the source element.
6. Call `requestPaint()` only for intentional redraws.

## Rules

- Use the direct-child root only.
- Keep the source element generated and visible.
- Do not expect child CSS transforms to trigger repaint.
- Use `PaintEvent.changedElements` when you only need to update part of the tree.
- After resizing, repaint and resync the DOM transform.

## Compact Recipe

```js
const canvas = document.querySelector('canvas[layoutsubtree]');
const element = canvas?.firstElementChild;
const ctx = canvas?.getContext('2d');

if (
  !canvas ||
  !element ||
  !ctx ||
  !('requestPaint' in canvas) ||
  !('drawElementImage' in ctx) ||
  !('layoutSubtree' in canvas)
) {
  // Fall back to plain DOM or a DOM overlay.
} else {
  const resize = new ResizeObserver((entries) => {
    const entry = entries[0];
    const dpcb = entry.devicePixelContentBoxSize?.[0];
    if (dpcb) {
      canvas.width = dpcb.inlineSize;
      canvas.height = dpcb.blockSize;
    } else {
      const { width, height } = entry.contentRect;
      const dpr = window.devicePixelRatio || 1;
      canvas.width = Math.round(width * dpr);
      canvas.height = Math.round(height * dpr);
    }
    canvas.requestPaint();
  });

  resize.observe(canvas);

  const onPaint = () => {
    ctx.reset?.();
    const transform = ctx.drawElementImage(element, 0, 0);
    element.style.transform = transform.toString();
  };

  canvas.addEventListener('paint', onPaint);
  canvas.requestPaint();
}
```

For WebGL and WebGPU, compute the draw matrix first, then pass it to `getElementTransform(...)` and apply the returned CSS transform.
If the source element already needs an authored transform, keep that transform on a nested wrapper and let the direct canvas child carry only the sync transform.

## Framework Recipes

- Vanilla 2D: use the compact recipe above.
- React: keep the canvas ref stable, wire support detection and `ResizeObserver` in an effect, and call `requestPaint()` after mount and after state changes that affect drawing.
- Three.js: use `HTMLTexture` plus `InteractionManager` only when native HTML-in-Canvas support is present; otherwise redirect to overlay, `three-html-render`, or capture/raster according to the need.
- PlayCanvas: gate on `device.supportsHtmlTextures`; without it, use overlay, `three-html-render`, or capture/raster fallback.
- Export-only: use SnapDOM and keep it out of the runtime live path.

## Anti-Patterns

- Calling draw before the first snapshot exists.
- Treating `layoutsubtree` as optional.
- Drawing arbitrary descendants instead of the direct child root.
- Resizing only CSS size and not the backing store.
- Skipping DOM transform sync.
- Making up API names instead of checking the primary docs.

## Sources

- https://github.com/WICG/html-in-canvas
- https://developer.chrome.com/blog/html-in-canvas-origin-trial
