# UX and interactions

Keep original picker intact. Add mode switch and palette panel: swatch strip, selectable/reorderable list, add/delete/duplicate/import, generation controls, per-axis rule selectors, target gamut and mapping policy, analysis/export tabs. On small screens stack panels; do not hide core controls. Active swatch drives existing numeric inputs and chart slice. Provide visible legend and keyboard alternatives for all gestures.

## Charts
For each existing 2D slice, plot coordinates of all swatches. A point on slice (within documented numerical tolerance) is solid; projected off-slice point is hollow/dashed and labeled as projection. Gamut validity is computed at actual 3D coordinates, never inferred from projected position. Use independent outline/icon for invalid gamut, anchor icon and active emphasis. Overlap: selectable list and hit cycling or tooltip; dense palettes may suppress labels but not silently drop colors. 3D shows true coordinates using upstream coordinate convention; optional connecting line in palette order. Preserve existing camera controls.

## Proposed modifier mapping (owner can revise)
| Gesture | Behavior |
|---|---|
| Plain drag | Edit active swatch; equal axes propagate, step axes translate their sequence, free axes affect only active swatch. |
| Shift + drag | Translate all swatches on displayed axes, including hue rotation; preserve offsets and rules. |
| Alt + drag | Individual-only edit on free axes; constrained axes stay fixed. Never break a rule silently. |
| Ctrl (Cmd on macOS) + drag | Edit shared/step axes only; free axes stay fixed. |

For conflicting combined modifiers use explicit precedence Ctrl/Cmd > Alt > Shift; show current mode. Offer equivalent toolbar modes for touch and accessibility. Anchors remain immutable in all modes; reject edits that would move them, with explanation. No partial hidden changes. Pointer capture, Escape cancels gesture, one undo per completed gesture. Keyboard nudges follow same transaction logic; provide fine/coarse controls and standard undo/redo shortcuts without hijacking text inputs.

Generation dialog: N, per-axis free/equal/step, start/end/step, hue wrap, seeded random option, gamut policy, preview and apply. Relative mode labels C as gamut utilization where edited and shows actual C separately. Mapping actions preview changed swatches and constraint conflicts. Import preview lists invalid entries and format limitations; explicit append/replace. Export preview identifies target gamut and lossy formats.

Contrast matrix: choose foreground/background, show WCAG ratio and APCA signed Lc separately, allow filtering and text size/weight context. CVD preview toggle, original alongside simulation. Never imply simulation guarantees accessibility.
