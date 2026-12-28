# Modeling Roadmap

## Immediate objective
Move from repository scaffolding to CAD-ready references and a repeatable part workflow. Do not fabricate detailed component surfaces before their geometry is supported by drawings or measurements.

## Work packages

### WP-01 — configuration freeze
Collect target vehicle identity and establish exact production variant. Current status: pending vehicle-specific confirmation. Keep 2012 / VAZ-21114 / Lux as target configuration only.

### WP-02 — coordinate and datum baseline
Transcribe published overall dimensions as reference values, inspect original drawing sheets, and define the project coordinate frame. Do not assign uncertain width callouts or suspension mounting coordinates from text-only extraction.

### WP-03 — first CAD reference scaffold
Use the FreeCAD macro under scripts/freecad to generate a reference-only datum document. It contains axle planes and envelope references, not physical vehicle parts. Save the resulting FCStd locally and validate units/orientation before use.

### WP-04 — body geometry acquisition
Use applicable factory body drawings and later a calibrated survey/scan of the target car. Prioritize body control points, door/window openings, suspension and powertrain mounting interfaces, then major panel surfaces. Keep nominal factory geometry and as-found scan geometry as separate datasets.

### WP-05 — first real part
Select a simple, well-documented component only after a dimensioned source is available. Create its independent FreeCAD file, passport, STEP export and validation record. Do not start with a complex body shell assembled from guessed surfaces.

### WP-06 — progressive component library
Work by system and evidence quality. Track identified, modeled, validated and assembled counts separately. Every repeated part uses one canonical model and multiple instances.

## Suggested first modeling order
1. A simple fastener or bracket with a fully dimensioned drawing.
2. Body control-point reference geometry (not counted as a physical part).
3. Front suspension components after exact pivot/mount coordinates are established.
4. Engine components after the exact 21114 sub-variant and source drawings are established.
5. Body panels and closures after the body datum and scan/drawing alignment is stable.

The sequence may change when stronger source material becomes available. The acceptance criterion is evidence quality, not visual prominence.

## Vehicle survey later
When access to the actual car is scheduled, record vehicle identity privately, capture calibrated overall and interface measurements, photograph all sides and accessible component markings, and scan critical surfaces. Do not publish VIN, registration, owner details or identifiable documents. Record only non-identifying configuration facts in the public repository.
