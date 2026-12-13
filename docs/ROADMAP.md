# Roadmap — gated milestones

0. Baseline audit: inspect checkout and git status, license, package manager, scripts, stores, chart/3D pipeline, gamut APIs, localization and tests. Run baseline checks/build; record exact commands and failures in DECISIONS.md. No feature edits. Acceptance: architecture map and actionable plan; owner review.
1. Palette core: P01/P02/P05 (2D first). As a designer I can add/select/reorder colors and see their actual positions while original picker still works. Acceptance: independent swatches, stable IDs, empty/single/large palettes, correct projection semantics, responsive UI, regression tests.
2. Parametric editing: P03/P04/P06/P11 and undo/redo portion of P12. As a designer I can impose equality/steps, drag with modifiers and preserve anchors. Acceptance: all axis combinations, wrap, atomic conflicts, one drag one undo, touch/keyboard alternatives.
3. Gamut and 3D: P05 remainder/P07/P08/P09. As a designer I can compare target gamuts and maximize common chroma or equal relative utilization. Acceptance: verified boundaries, mapping never silently breaks constraints, true 3D markers, display capability distinction.
4. Persistence/interchange: P12 remainder/P13/P14. As a designer I can save, share, import and export. Acceptance: native JSON round-trip lossless, malformed imports safe, URL restore, quota handling, GPL/ASE fixtures and explicit conversion warnings. Test Adobe/Affinity manually if available; otherwise disclose interoperability unverified.
5. Optimization/analysis: P10/P15/P16. As a designer I can improve minimum perceptual distance and evaluate contrast/CVD. Acceptance: seeded reproducibility, feasible result, cancellation, reference contrast fixtures and documented CVD model.
6. Hardening: P17 and all requirements. Browser regression, performance benchmarks (e.g. 10/100/1000 colors, not limits), keyboard/touch, static build, documentation and license review. No deployment without approval.

At every milestone run relevant existing and new checks, report manual steps and remaining risks, stop for review. Keep scope small; do not implement later milestones early except foundational dependencies justified in DECISIONS.md.
