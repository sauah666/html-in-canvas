---
name: html-in-canvas
description: Use when building or reviewing HTML-in-Canvas, interactive HTML textures, DOM projection into canvas/WebGL/WebGPU, Three.js or PlayCanvas HTML surfaces, CSS3DRenderer overlays, HTMLMesh legacy mesh paths, or export DOM to image paths for browser-semantic web apps/sites; preserving accessibility, choosing live vs capture-only paths, and implementing support-aware fallbacks for drawElementImage, HTMLTexture, canvas accessibility, meshes, planes, cards, and DOM overlays.
---

# HTML in Canvas

## Overview

Use this skill when HTML/CSS should stay real and interactive, but the rendered result also needs to behave like visual material inside canvas, WebGL, or WebGPU. The core job is to choose the right path, keep semantics intact, and avoid turning a live UI into a blurry screenshot machine.

## Currentness Gate

This area is still experimental in Chromium. Before a production decision, re-check the current WICG and Chrome docs for the exact API names, browser status, and fallback constraints.
If you cannot re-check those official docs, do not emit a native HTML-in-Canvas implementation. Choose `overlay`, `capture`, or `off` instead.
If you plan to use a Three.js or PlayCanvas path, re-check the matching official engine docs before coding. If you cannot verify those docs, do not rely on that engine path; choose `overlay`, `capture`, or `off` instead.

## Decision Tree

1. Do you need live interactivity inside the visual surface?
   - No: use capture/export tools or plain DOM.
   - Yes: stay on the live path.
2. Do browser semantics need to survive?
   - Yes: prefer native HTML-in-Canvas when available.
   - If native support is missing, use a true fallback such as `three-html-render`, a DOM overlay, `CSS3DRenderer`, or capture/raster output.
   - Three.js `HTMLTexture`/`InteractionManager` and PlayCanvas HTML textures are engine integrations that require native HTML-in-Canvas support.
3. Is this only for export, share, PDF, thumbnails, or test snapshots?
   - Use capture-only tools such as SnapDOM, `html-to-image`, `dom-to-image-more`, or `html2canvas`.
4. Is the effect just a flat or slightly warped panel?
   - Prefer plain DOM/CSS or 2D canvas first.
   - Escalate to WebGL/WebGPU only when a real shader, mesh, or multi-pass pipeline is justified.
5. Would the live path depend on cross-origin content or heavy scrolling?
   - Stop and redesign the surface or fallback.

## Mode Contract

| Mode | Prerequisites | Allowed use | Forced fallback when |
|---|---|---|---|
| `native` | Verified current WICG and Chrome docs; supported browser; `layoutsubtree` + `paint` + sync APIs available | Live HTML texture where semantics must survive | Docs cannot be re-checked, support is missing, or cross-origin/heavy-scroll constraints apply |
| `polyfill` | Native path unavailable, but live HTML texture still required | Bridge path such as `three-html-render` | Live interactivity is not required or the bridge is overkill |
| `overlay` | Real DOM overlay is acceptable | 3D-positioned or scene-adjacent UI that must stay interactive | A real texture/material pipeline is required |
| `capture` | Export/share/snapshot/test is the goal | DOM-to-image or image export only | Live interaction or browser semantics must survive |
| `off` | No safe path yet | Defer implementation or fall back to plain DOM | Requirements are ambiguous or support cannot be verified |

## Core Workflow

- Start with the DOM as the source of truth.
- Support-detect before upgrading behavior.
- Use `<canvas layoutsubtree>` and keep drawable roots as direct canvas children.
- Render in `paint`.
- Sync the DOM transform with the returned transform or `getElementTransform(...)`.
- Resize the backing store with `ResizeObserver` so the effect stays sharp.
- Call `requestPaint()` only when a redraw is actually needed.
- Keep runtime rendering separate from export rendering.
- If you are about to ship the native path, re-read the reference files that match the task before coding.
- If you need an authored transform, keep it on a nested wrapper and reserve the direct canvas child for the sync transform.
- Before finalizing, make sure the answer or implementation explicitly states: `mode`, `support detection`, `fallback path`, `transform sync`, `resize strategy`, `accessibility checks`, and `performance risks`.

## Reference Map

| Need | Read |
|---|---|
| API names, lifecycle, and redraw order | [API and Lifecycle](references/api-and-lifecycle.md) |
| Browser semantics, accessibility, and limits | [Accessibility and Browser Features](references/accessibility-and-browser-features.md) |
| Optics, depth, and typography rules | [Optics and Materiality](references/optics-and-materiality.md) |
| Native/live vs capture-only path choice | [Ecosystem and Fallbacks](references/ecosystem-and-fallbacks.md) |
| Validation contract and packaging rules | [Validation and Packaging](references/validation-and-packaging.md) |

## What This Skill Must Preserve

- Text selection
- Copy/paste
- Right-click and context menus
- Accessibility tree exposure
- Find-in-page
- Translation
- Extensions and DevTools
- Autofill for real form controls

## What This Skill Must Avoid

- Screenshot-first thinking
- Turning live UI into a capture-only stack
- Relying on cross-origin content in the live path
- Treating scroll-heavy content as a safe default
- Adding heavy frameworks when plain DOM or 2D composition is enough
- Breaking transform sync between the DOM and the rendered surface

## Practical Rule

If the visual result can be built cleanly in plain DOM/CSS, do that. If the UI must stay real but needs to live inside a texture or scene, use the lightest live path that preserves behavior. If the content is only being exported, use a capture tool and keep it out of the runtime path.
