# Optics and Materiality

## Purpose

This reference turns live HTML/CSS into believable visual material without trashing readability.

## Recipes

### Frosted Glass

- Keep the readable text as real DOM.
- Use clipping, `backdrop-filter`, soft highlights, and contact shadow.
- If you need internal haze, blur a duplicate layer, not the readable one.

### Prism or Refracted Label

- Render a sharp layer and a separate effect layer.
- Mask distortion toward edges and corners.
- Add chromatic split only to the effect duplicate.

### Hologram Strip

- Keep the readable copy boring and sharp.
- Add scan/noise, slight displacement, and glow to a duplicate layer.
- Use `mix-blend-mode` only inside an isolated stacking context.

### Lens or Puck Distortion

- Project the HTML subtree into a texture.
- Sample it through a moving distortion field.
- Keep the strongest distortion away from dense text blocks.

### Tilted or 3D Surface

- Use the HTML subtree as a texture on a plane, card, or glass slab.
- Separate base surface, refraction, highlight, and shadow passes.
- Keep interaction synced with the rendered surface.

## Typography Rules

- Keep meaningful copy as real text whenever possible.
- Preserve selection, copy/paste, right-click, accessibility, and find-in-page.
- Meet contrast requirements on the text the user actually sees.
- Distort the material around the text before distorting the text itself.
- Leave padding around distorted text so spacing overrides do not clip it.
- Put heavy displacement on labels, separators, or display text, not body copy.
- If text must warp heavily, keep an undistorted twin in the DOM.

## Tradeoffs

| Path | Good For | Cost |
|---|---|---|
| 2D canvas / CSS / SVG | Glass, blur, masks, soft depth, mild refraction | Lowest |
| WebGL | Per-pixel refraction, moving lenses, 3D placement | Medium |
| WebGPU | Multi-pass pipelines, compute distortion, many dynamic textures | Highest |
| Native HTML-in-Canvas | Best semantic model | Experimental, fallback required |

## Anti-Patterns

- Smearing the only readable text with blur or RGB split.
- Fake glass with no thickness or contact shadow.
- `mix-blend-mode` without `isolation`.
- Hologram effects on body copy instead of duplicates.
- Cross-origin assets in the live path.
- Using GPU layers where CSS or 2D already solves the effect.

## Sources

- https://github.com/WICG/html-in-canvas
- https://developer.chrome.com/blog/html-in-canvas-origin-trial
- https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Compositing
- https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/filter
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/mix-blend-mode
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/isolation
- https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/feGaussianBlur
- https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/feDisplacementMap
- https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial/Using_textures_in_WebGL
- https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API
- https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG20/Understanding/images-of-text
- https://www.w3.org/WAI/WCAG22/Understanding/text-spacing
- https://www.w3.org/WAI/WCAG20/Techniques/general/G18
