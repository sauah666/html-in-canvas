# Accessibility and Browser Features

## Purpose

HTML-in-Canvas is only useful if the browser still understands the content as real content.

## Must Preserve

- Real DOM, not screenshot pixels.
- Text selection.
- Copy/paste.
- Right-click and context menus.
- Accessibility tree exposure.
- Find-in-page.
- Translation.
- Extension integration.
- DevTools inspection.
- Autofill for real form controls.
- Spatial sync between the drawn surface and the DOM.

## Limits

- Cross-origin content is blocked.
- Cross-origin iframes do not work in the live path.
- Cross-origin images, URL-backed resources, tainted canvases, and some SVG references are excluded from painting.
- Sensitive details such as visited links, system theme state, and pending autofill information are intentionally not exposed.
- Scroll-heavy or animation-heavy live content is a bad fit because updates remain JS-driven.

## Do Not Break

- Always support-detect.
- Always use `layoutsubtree`.
- Only draw eligible direct children.
- Keep the root generated and visible.
- Keep a DOM or DOM-overlay fallback for unsupported browsers.

## Author Checklist

- Check support first.
- Use real semantic text.
- Use real form controls with correct `autocomplete`.
- Render in `paint`.
- Apply the transform returned by the draw call.
- Verify keyboard focus, selection, right-click, a11y, find-in-page, translation, extensions, DevTools, and autofill.
- Ship a usable fallback path.

## Sources

- https://developer.chrome.com/blog/html-in-canvas-origin-trial
- https://github.com/WICG/html-in-canvas
- https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance-src/main/guides/user-experience/expose-canvas-content-to-browser-features/guide.md
- https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance-src/main/guides/user-experience/interactive-content-in-3d-scenes/guide.md
- https://developer.chrome.com/docs/modern-web-guidance/use-cases
- https://html.spec.whatwg.org/dev/form-control-infrastructure.html
