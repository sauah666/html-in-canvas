# Ecosystem and Fallbacks

## Purpose

Use this reference to choose the right implementation path for live HTML textures or capture-only exports.

## Contents

- [Families](#families)
- [Decision Tree](#decision-tree)
- [Fast Paths](#fast-paths)
- [Support Matrix](#support-matrix)
- [Integration Notes](#integration-notes)
- [Useful Checks](#useful-checks)
- [Sources](#sources)

## Families

- Native and engine integrations that require native support:
  - Native HTML-in-Canvas
  - Three.js `HTMLTexture` + `InteractionManager`
  - PlayCanvas HTML textures
- Live fallback paths:
  - `three-html-render`
  - `CSS3DRenderer`
- Legacy non-semantic mesh paths:
  - `HTMLMesh`
- Capture-only paths:
  - SnapDOM
  - `html-to-image`
  - `dom-to-image-more`
  - `html2canvas`

## Decision Tree

1. Need live UI inside the visual surface?
   - No: use capture/export tools.
   - Yes: stay on the live path.
2. Need browser semantics to survive?
   - Yes: prefer native HTML-in-Canvas.
   - If missing, use `three-html-render`, a DOM overlay, `CSS3DRenderer`, or capture/raster output.
   - Do not use Three.js `HTMLTexture` or PlayCanvas HTML textures as fallbacks; they require native support.
   - Do not treat `HTMLMesh` as semantic or overlay-based; it is a legacy non-semantic mesh path.
3. Already inside an engine?
   - Three.js: `HTMLTexture` + `InteractionManager` only when native HTML-in-Canvas is supported.
   - PlayCanvas: gate on `device.supportsHtmlTextures`; without it, use overlay or raster/capture fallback.
4. Export/share/PDF/testing only?
   - Default to SnapDOM.
   - Use `html-to-image` for simple export.
   - Use `dom-to-image-more` when same-origin/blob iframe capture matters.
   - Use `html2canvas` mainly for legacy continuity.
5. Cross-origin live texture required?
   - Stop. Redesign or fallback.

## Fast Paths

- Vanilla 2D:
  - Choose this when the UI is a flat texture with mild distortion.
  - Keep the effect small and readable.
- React:
  - Use an effect for support detection and `ResizeObserver`.
  - Trigger `requestPaint()` after mount and after state changes that change the image.
- Three.js:
  - Prefer `HTMLTexture` + `InteractionManager` only when native HTML-in-Canvas is supported.
  - Use `CSS3DRenderer` only when a DOM overlay is enough.
- PlayCanvas:
  - Use HTML textures only when `device.supportsHtmlTextures` is true.
  - Fall back to DOM overlay or raster/capture placeholders otherwise.
- Export only:
  - Use SnapDOM first.
  - Use `html-to-image`, `dom-to-image-more`, or `html2canvas` only when their capture model fits the need.

## Support Matrix

| Tool | Live | Best Use | Key Caveat |
|---|---:|---|---|
| Native HTML-in-Canvas | Yes | Best semantic live path | Experimental, fallback required |
| Three.js `HTMLTexture` + `InteractionManager` | Yes, requires native support | Live DOM on meshes/surfaces | Not a fallback path |
| `three-html-render` | Yes | Polyfill bridge when native support is missing | Heavier than plain DOM overlay |
| PlayCanvas HTML textures | Yes, requires native support | Existing PlayCanvas app | Not a fallback path |
| `CSS3DRenderer` | Live overlay fallback | Cheap 3D-positioned DOM | Not a texture pipeline |
| `HTMLMesh` | No | Legacy DOM-to-canvas mesh capture | Loses browser semantics |
| SnapDOM | No | Export pipeline | Capture-only |
| `html-to-image` | No | Simple image export | ForeignObject/browser limits |
| `dom-to-image-more` | No | Same-origin/blob iframe export | Browser support varies |
| `html2canvas` | No | Legacy DOM capture | Not the default new stack |

## Integration Notes

- Keep DOM as the source of truth.
- Keep runtime rendering and export rendering separate.
- Use capability checks, not UA sniffing.
- Make fallback mode an explicit app feature flag.
- Use `ResizeObserver` for sharp sizing.
- Avoid heavy engines unless the scene really needs them.
- Freeze animations before capture.
- Capture a dedicated export subtree, not the whole app shell.
- `CSS3DRenderer` is a DOM-overlay fallback, not a texture pipeline. Keep it out of the live texture family.
- Three.js `HTMLTexture` and PlayCanvas HTML textures are engine integrations, not fallbacks.
- `HTMLMesh` is a legacy non-semantic mesh path. Only use it when losing selection, a11y, find-in-page, copy/paste, and autofill is acceptable.

## Useful Checks

```js
const caps = {
  requestPaint: 'requestPaint' in HTMLCanvasElement.prototype,
  getElementTransform: 'getElementTransform' in HTMLCanvasElement.prototype,
  drawElementImage: 'drawElementImage' in CanvasRenderingContext2D.prototype,
  texElementImage2D:
    typeof WebGLRenderingContext !== 'undefined' &&
    'texElementImage2D' in WebGLRenderingContext.prototype,
  copyElementImageToTexture:
    typeof GPUQueue !== 'undefined' &&
    'copyElementImageToTexture' in GPUQueue.prototype,
};
```

## Sources

- https://github.com/WICG/html-in-canvas
- https://wicg.github.io/html-in-canvas/
- https://developer.chrome.com/blog/html-in-canvas-origin-trial
- https://threejs.org/docs/pages/HTMLTexture.html
- https://threejs.org/docs/pages/InteractionManager.html
- https://threejs.org/docs/pages/CSS3DRenderer.html
- https://threejs.org/docs/pages/HTMLMesh.html
- https://developer.playcanvas.com/user-manual/graphics/advanced-rendering/html-in-canvas/
- https://api.playcanvas.com/engine/classes/Texture.html
- https://repalash.com/three-html-render/
- https://github.com/zumerlab/snapdom
- https://github.com/bubkoo/html-to-image
- https://github.com/1904labs/dom-to-image-more
- https://github.com/niklasvh/html2canvas
- https://html2canvas.hertzen.com/configuration/
- https://html2canvas.hertzen.com/faq.html
- https://html2canvas.hertzen.com/documentation/
