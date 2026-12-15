# Repository overview

This repository is a buildless, client-side educational simulator for convex-lens optics. The deployable application is a single `index.html`; it combines HTML, CSS, and vanilla JavaScript, with no package manager or runtime dependency.

## Working with the project

### Preview

There is no build step. Serve the repository root for local browser testing:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

Static files can also be served by any other local HTTP server. Prefer HTTP over opening `index.html` as `file://` so browser behavior is consistent.

### Build, test, and lint

- **Build:** none; `index.html` is the deployed artifact.
- **Automated tests:** none are configured.
- **Lint/type-check:** none are configured.
- **Single-test command:** none; there is no test runner or test suite to target.
- **Deployment:** pushing to `main`, or running the workflow manually, deploys the repository root to GitHub Pages through `.github/workflows/pages.yml`.

For changes, perform a browser smoke test covering:

1. `a > 2f`, `a = 2f`, `f < a < 2f`, `a = f`, and `a < f`.
2. Slider updates and direct dragging of the object and both focus points.
3. Candle/arrow shape switching, the three ray toggles, and the half-lens cover.
4. Summary-table preset selection and all five quiz questions.
5. Desktop and narrow responsive layouts.

## Architecture

- `index.html` is the whole application:
  - The `<style>` block contains all responsive layout and component styling.
  - The `<script>` block is a single IIFE.
  - The canvas is the optical bench; DOM controls update the same application state and re-render both the canvas and readouts.
- `state` is the central mutable model for object distance `a`, focal length `f`, object height `h`, shape, ray visibility, cover state, and pointer dragging.
- `computeOptics()` is the physics source of truth. It implements the thin-lens relation `1/a + 1/b = 1/f`, signed magnification `mag = -b/a`, and image height `yi = mag * h`.
- `render()` performs the high-DPI canvas drawing. The coordinate system is in centimetres; `worldToPx()` and `pxToWorld()` translate that model to canvas pixels.
- `updateUI()` derives slider values, formulas, image metrics, regime text, and active preset/table states from `computeOptics()`.
- Presets and table rows use the same `data-preset` regime names: `gt2f`, `eq2f`, `between`, `eqf`, and `ltf`.
- Pointer interactions share the same centimetre-space hit testing and state updates as the range controls.
- The quiz is generated from `quizData` and keeps answers only in browser memory.

## Repository-specific conventions

- Preserve the Japanese educational UI and terminology. The main labels distinguish real/virtual, upright/inverted, and the five object-distance regimes.
- Keep all application code in `index.html` unless a change requires introducing a real build structure. Do not add tooling merely for a small feature.
- The canvas uses its own centimetre world coordinates rather than pixel coordinates for physics and interaction. Keep optical calculations in `state.a`, `state.f`, and `state.h`; use conversion helpers before drawing or hit testing.
- Keep object coordinates on the left side of the lens (`x = -a`) and positive-side real-image coordinates on the right. Negative `b` values represent virtual images on the object side.
- Treat `a = f` as the parallel-ray regime; `computeOptics()` intentionally leaves `b`, `mag`, and `yi` null rather than returning infinity.
- The drawn lens thickness is a visual cue that varies inversely with focal length; keep it synchronized with `state.f` when changing the lens or focus rendering.
- Use gentle snap behavior near `f` and `2f` for pointer dragging, consistent with the existing control code.
- Keep ray colors and meanings stable:
  - Sky blue: parallel ray to the rear focus.
  - Amber: straight-through ray through the lens centre.
  - Pink: ray through the front focus to become parallel.
- Keep preset names and `data-preset` values synchronized across preset buttons, summary-table rows, `applyPreset()`, and `updateUI()`.
- Canvas rendering is state-driven: update `state`, call `updateUI()` or `render()` as appropriate, and keep DOM readouts synchronized with the same `computeOptics()` result.
