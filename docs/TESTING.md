# Test plan

Use upstream test runner and browser tooling where possible. Record baseline failures separately. Test pure domain functions with deterministic fixtures and property tests; integration tests for stores and UI; browser checks for GPU charts. Use tolerances justified by numeric precision, not visual approximation.

| Area | Acceptance cases |
|---|---|
| Generation | N=1,2,100,1000; invalid N; full-circle no duplicated endpoint; partial range endpoints; seeded random repeatability. |
| Constraints | Each axis free/equal/step and combinations; negative steps; H=350 + 25 -> 15; L outside [0,1] rejected; C negative rejected; add/reorder/delete; incompatible anchors atomic. |
| History | Drag many events -> one undo; redo restores exact state; new edit clears redo; canceled drag no history; failed edits no history. |
| Gamut | Neutral endpoints, known RGB primaries converted with reference library, inside/outside boundary epsilon for all targets, common C min, relative r=0/1, Cmax=0, anchor conflicts, no silent clipping. |
| Charts | Active slice correct, off-slice projection distinct, actual gamut validity independent, overlapping markers selectable, 3D coordinates match source, single mode unchanged. |
| Optimizer | Identical colors distance zero; symmetry; N<2; seeded deterministic iteration-budget run; feasible baseline never worsened; cancellation; impossible constraints handled. |
| Persistence | JSON exact round-trip, version migration/rejection, malformed payload, reload, URL fragment, quota failure, large URL warning. |
| Formats | GPL RGB integer channels and names; ASE signature/block lengths/endianness/model fixtures; CSS parsing safe; SVG escaping; wide-gamut loss warning; external app import if available. |
| Contrast | Black/white WCAG 21:1; same color 1:1; threshold without rounding; APCA reference fixtures and polarity; mapped wide-gamut label. |
| CVD | Reference model fixtures, neutral behavior, original state unchanged, simulation label. |
| Accessibility | Keyboard-only workflow, focus, accessible names, non-color status, touch mode alternatives, reduced motion. |
| Build | Actual upstream scripts pass, static output served without Node runtime, no required external services. |

Performance: record machine/browser, N, marker rendering and drag responsiveness, memory, analysis/optimizer duration and cancellation. Compare baseline; do not promise arbitrary frame rates. Verify long lists remain usable. Manual visual checks in at least Chromium and Firefox where available; test WebGL failure behavior and wide-gamut fallback. Report unavailable hardware or browser testing explicitly.
