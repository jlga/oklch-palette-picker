# Product specification

## Goal
Extend evilmartians/oklch-picker into a client-side parametric palette editor while retaining the original single-color picker and gamut visualization. Working name: OKLCH Palette Lab. No new backend; static build output. Preserve MIT notices after verifying checkout license.

## Required behavior
| ID | Requirement |
|---|---|
| P01 | Switch between single-color and palette mode without losing either state. |
| P02 | Add, duplicate, delete, reorder, rename and select colors; generate N colors; import palettes. No artificial maximum N. Empty palette is allowed, generation requires positive integer N. |
| P03 | Per axis L/C/H support independent values, shared equality or fixed signed step in palette order. Allow simultaneous constraints; no arbitrary dependency graphs or subgroups. |
| P04 | Generate linear ranges, full-circle hue distributions, seeded random variants and manual palettes; choose start/end or step as appropriate. Full circle uses 360/N, partial range includes endpoints for N>1. |
| P05 | Show all palette markers on existing 2D charts and 3D view; distinguish active, anchored, out-of-plane and out-of-gamut points independently. |
| P06 | Drag individual points, edit shared properties, rotate/translate palette with modifiers; respect constraints and anchors. See UX. |
| P07 | Support sRGB, Display P3 and Rec.2020 as target gamuts; distinguish target gamut from physical display capability. |
| P08 | Allow out-of-gamut values with warning, strict rejection, global common chroma mapping, explicit individual mapping and optimization. |
| P09 | Support absolute common chroma and equal relative gamut utilization; clearly distinguish them. |
| P10 | Optimize minimum pairwise Delta E OK under active constraints, target gamut and anchors. Report achieved score and infeasibility; no global-optimality claim without proof. |
| P11 | Lock individual colors as immutable anchors. Conflicting edits are rejected atomically with explanation. |
| P12 | Undo/redo all committed palette edits; one drag = one transaction. Local named palettes, autosave working state, shareable versioned URL. |
| P13 | Import JSON, CSS color lists, HEX lists, GPL and ASE (supported models explicitly documented). Preview, validate, choose replace/append; no silent data loss. |
| P14 | Export native JSON, CSS (OKLCH plus optional mapped HEX/RGB), SVG swatches, GPL and ASE. Warn about gamut conversion, quantization and format limitations. |
| P15 | Pairwise WCAG 2.x contrast and APCA analysis with foreground/background direction, explicit gamut mapping and compositing policy. |
| P16 | Simulate protanopia, deuteranopia and tritanopia; preview only, never mutate palette. |
| P17 | Responsive, keyboard-operable controls, accessible labels, visible focus, non-color status indicators and reduced-motion support. |

## Exclusions
No groups/subpalettes, arbitrary per-color dependency graphs, automatic light/dark palette generation, backend, login or cloud sync. No redesign of upstream renderer without demonstrated necessity.

## Completion
Every requirement has a reproducible test or manual acceptance procedure. Production build runs on static hosting; no runtime Node requirement. Preserve upstream behavior and attribution. Document limitations of browser gamut support and export interoperability.
