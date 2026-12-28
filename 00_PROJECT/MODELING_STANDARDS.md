# Modeling Standards

## Independent part rule
Every distinct physical component receives its own stable ID and native CAD document. Model geometry in the part's local coordinate frame. Do not create final component geometry inside a large assembly.

Keep a multi-piece mechanism as multiple parts when physical construction, movement, material, serviceability or interfaces make that distinction meaningful.

## Reuse
- One canonical definition per genuinely identical part.
- Multiple occurrences are assembly instances referencing that definition.
- Variants receive separate IDs when geometry, dimensions, material, finish or applicability differs.
- Do not merge left/right parts merely because they look similar.
- Model a unique fastener specification once and reuse it by instance.

## Geometry
Prefer constrained sketches and feature-based solids. Use meaningful feature names. Preserve real holes, slots, bends, flanges, ribs, bosses, seats and interfaces. Cosmetic thread detail may be simplified only when documented and when fit/function requirements are unaffected. A monolithic placeholder must not stand in for a complex assembly.

## File naming and IDs
Example filename: `BODY-DOOR-FRONT-LEFT-OUTER-PANEL.FCStd`

Recommended ID pattern: `SYSTEM-SUBSYSTEM-PART-NNNN`. IDs are immutable. Superseded parts retain their IDs and lifecycle history.

## Evidence confidence
- `VERIFIED_FACTORY` — applicable factory engineering data
- `VERIFIED_MEASURED` — target-vehicle measurement with method and uncertainty
- `CROSS_CHECKED` — multiple independent reliable sources
- `REFERENCE_BASED` — catalog, manual or calibrated reference
- `APPROXIMATE` — provisional geometry with explicit uncertainty
- `UNKNOWN` — insufficient evidence

Record model-year, variant, market and other applicability caveats for every source.

## Validation
For each part: solid validity, units, scale, orientation, key dimensions, interface geometry and unresolved assumptions.
For each assembly: missing components, duplicate instances, fastener count/position where known, interference, clearances, degrees of freedom and motion limits where applicable. Produce a BOM and report.

## Revisions
Use semantic revisions. `0.1.0` is an early provisional revision; `1.0.0` is a verified baseline. Preserve source evidence and record changes.

## Large files
Use Git LFS for appropriate CAD and mesh binaries when enabled and within storage limits. Keep metadata, scripts and documentation as ordinary Git text. Do not commit caches, temporary exports or backups.