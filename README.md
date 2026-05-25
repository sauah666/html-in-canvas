# HTML in Canvas

HTML in Canvas is a Codex skill for working with HTML-in-Canvas, HTML textures, DOM projection into canvas/WebGL/WebGPU, and the fallback paths that keep browser semantics intact.

I built this for my own workflow first. If it helps you, use it, fork it, adapt it, and improve it.

## What It Covers

- Native HTML-in-Canvas workflows
- Three.js and PlayCanvas engine integrations
- DOM overlays and capture-only fallbacks
- Accessibility and browser feature preservation
- Transform sync, resizing, and redraw rules
- Validation and packaging guidance for AI agents

## Repository Layout

```text
html-in-canvas/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── api-and-lifecycle.md
    ├── accessibility-and-browser-features.md
    ├── ecosystem-and-fallbacks.md
    ├── optics-and-materiality.md
    └── validation-and-packaging.md
```

## Installation

1. Clone this repository.
2. Place the folder in your Codex skills directory.
   - macOS/Linux: `~/.codex/skills/html-in-canvas`
   - Windows: `%USERPROFILE%\.codex\skills\html-in-canvas`
3. Reload Codex or restart the app so the skill is discovered.

## Usage

Invoke the skill when you need to:

- build or review HTML-in-Canvas code
- choose between native, polyfill, overlay, or capture-only paths
- preserve accessibility, selection, copy/paste, and other browser features
- implement live HTML textures for a web app, scene, or UI surface
- validate whether a solution is safe enough to ship

Example prompts:

- `Use $html-in-canvas to pick the right HTML texture path for this UI.`
- `Use $html-in-canvas to review this DOM projection and fallback logic.`
- `Use $html-in-canvas to decide whether this should be native, overlay, or capture-only.`

## Contributing

Issues and pull requests are welcome. If you make a change, please keep the skill practical, explicit, and easy for an AI agent to follow.

## License

MIT. See [LICENSE](LICENSE).
