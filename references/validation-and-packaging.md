# Validation and Packaging

## Purpose

This reference defines how to decide whether a generated solution is safe and where the skill content should live.

## Validation

- Confirm the target browser path first.
- Verify the solution keeps browser semantics intact.
- Verify rendering sync between the canvas and the DOM.
- Verify fallback correctness for unsupported browsers.
- Verify update behavior: repaint only when needed.
- Verify privacy and policy constraints.
- Verify resize behavior and device-pixel sharpness.

## Agent Output Contract

Any solution generated with this skill should explicitly state:

- chosen mode: `native`, `polyfill`, `overlay`, `capture`, or `off`
- support detection used
- fallback path chosen
- transform sync strategy
- resize strategy
- accessibility checks performed
- performance risks and why they were accepted

If any of those are missing, the result is incomplete.

## Forced Fallback Test

Every implementation should define a switch like `htmlInCanvasMode = native | polyfill | overlay | capture | off` so QA can force each path.

The skill should prefer the simplest working mode first, then only escalate when the target effect truly needs more complexity.

## Performance

### Red Flags

- Per-frame redraws for mostly static content.
- Scroll-heavy or animation-heavy content inside the live path.
- Huge canvases far above the display need.
- Using WebGL/WebGPU for an effect that 2D can handle.
- Treating the feature as a full-document capture system.
- Repainting on every transform change when transform sync can be handled separately.

### Guardrails

- Prefer the simplest path that achieves the effect.
- Keep live content small and focused.
- Limit redraw scope to the changed subtree.
- Size the canvas to device pixels.
- Escalate to WebGL/WebGPU only when the visual payoff justifies the cost.
- Prefer plain DOM or a fallback surface for complex scrollable content.

## Anti-Hallucination Rules

- Do not invent APIs such as `drawHTMLElement`, `drawDOM`, or `htmlCanvasTexture`.
- If a helper name is only mentioned in prose, verify it against the primary docs before relying on it.
- If the browser or engine docs disagree, prefer the primary API docs and code samples.
- If a task depends on a current browser capability, re-check the official docs before shipping.

## Packaging

- Put in `SKILL.md`:
  - What the skill is.
  - When to stop using it.
  - The decision tree.
  - The safety checklist.
  - The short workflow.
- Put in `references/`:
  - API names and lifecycle details.
  - Support matrix and browser notes.
  - Validation recipes and test cases.
  - Fallback guidance and anti-patterns.
  - Performance notes that are too detailed for `SKILL.md`.
- Put in `scripts/` only if you need deterministic helpers.
- Put in `assets/` only if the skill needs reusable templates, fixtures, or demo files.
- Keep duplication out.

## Recommended Shape

- `SKILL.md`
- `references/api-and-lifecycle.md`
- `references/accessibility-and-browser-features.md`
- `references/optics-and-materiality.md`
- `references/ecosystem-and-fallbacks.md`
- `references/validation-and-packaging.md`

## Sources

- https://github.com/WICG/html-in-canvas
- https://developer.chrome.com/blog/html-in-canvas-origin-trial
