# Agent instructions — OKLCH Palette Lab

Read docs/SPECIFICATION.md, docs/ARCHITECTURE.md, docs/UX.md, docs/COLOR_MATH.md, docs/ROADMAP.md and docs/TESTING.md before implementing. Treat these as product requirements; record conflicts and decisions in docs/DECISIONS.md. Work in German when communicating with the owner; follow upstream code and UI language conventions (including localization).

- Inspect the actual checkout, package manager/version, scripts, CI, stores, rendering and license before changing anything. Do not assume paths or commands from earlier discussions. Preserve upstream license and attribution.
- Keep TypeScript, Vite, Node build tooling, existing dependencies and GPU gamut renderer. No backend, accounts, telemetry additions or framework migration. Remove existing analytics only after identifying them; document changes.
- Preserve single-color mode, keyboard accessibility, responsive behavior and existing exports. Reuse upstream color conversion and gamut functions wherever sound; isolate adapters. Do not duplicate rendering engines.
- Keep mathematical logic pure, deterministic and unit-testable. Never silently clamp, map, unlock or overwrite colors. Explicitly report infeasible constraints. Avoid lossy round trips in canonical state.
- Implement one roadmap milestone at a time; make small reviewable diffs. Do not push, publish, install global tools or rewrite git history without approval. Do not overwrite unrelated user changes. Follow repository dependency conventions.
- Run existing relevant checks and new tests, typecheck and production build. Use actual scripts. Browser-test visual changes if tooling permits; otherwise report exactly what remains untested. Never claim checks passed without execution.
- At each milestone report files changed, decisions, tests and failures, known limitations, and manual verification steps. Stop for owner review before next milestone unless explicitly authorized.
- No arbitrary palette-size cap. Use virtualization, batched rendering and cancellable expensive work; report practical resource limits rather than silently truncating.
