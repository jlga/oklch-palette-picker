# Architecture (proposed; adapt to inspected checkout)

Reuse existing stores and renderer via adapters. Actual module names are not prescribed. Suggested boundaries: palette domain (pure constraints, generation, transactions); color/gamut adapter (upstream conversions); optimizer (worker if needed); palette store (UI state and history); persistence/share codec; import/export codecs; contrast/CVD analysis; chart marker overlays and UI.

Canonical state uses finite numeric OKLCH: L in [0,1], C >= 0, H normalized [0,360). Preserve full precision; UI percentages are presentation only. Achromatic hue is retained as editing metadata. Opaque colors for v1; alpha imports require explicit rejection or user-selected flattening, never silent discard.

```ts
type AxisRule = {kind:'free'} | {kind:'equal', value:number} | {kind:'step', start:number, delta:number};
type Swatch = {id:string; name:string; l:number; c:number; h:number; anchored:boolean};
type Palette = {schemaVersion:1; id:string; name:string; colors:Swatch[]; rules:{l:AxisRule;c:AxisRule;h:AxisRule}; gamut:'srgb'|'display-p3'|'rec2020'; chromaMode:'absolute'|'relative'; relativeFraction?:number; gamutPolicy:'warn'|'strict'|'global'|'individual'};
```
This is a conceptual schema, not a mandatory implementation. In relative mode C rules operate on utilization rather than absolute C; persist the intended utilization parameters separately from derived C. Never store two conflicting authoritative values. Validate consistency on import. Selection, hover, camera and transient drag state are separate from document state.

Transactions: propose edit -> resolve constraints -> validate anchors -> apply gamut policy -> revalidate -> atomic commit or reject. Undo stores committed document snapshots or reversible patches; coalesce drag and slider gestures. Reorder/add/delete under step rules requires preview of recomputation and anchor validation. Activating a rule previews changed values and requires confirmation if existing colors change materially.

Persistence: versioned JSON, migration and validation; localStorage or IndexedDB based on measured needs. Handle quota failures. Share URLs use versioned encoded payload in fragment; validate untrusted input, never execute it, warn when URL becomes impractical and offer JSON. No external requests needed for core functionality. Avoid injection in SVG/CSS/name fields; parse imports as data, not executable CSS/HTML. Bound parser resource usage by available resources and explicit errors, not arbitrary palette size limits.

Performance: virtualize long lists; batch marker updates; avoid rebuilding gamut textures per swatch; use active slice and existing GPU rendering. Pairwise analysis O(N²): compute on demand, virtualize matrix, cancel stale tasks; optimization off main thread where beneficial. Benchmark before major refactors.
