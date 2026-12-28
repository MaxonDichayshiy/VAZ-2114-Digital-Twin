# Accuracy and Evidence Policy

## Meaning of exact
The target is a vehicle-specific digital twin, not a generic nominal VAZ-2114. Exactness is assessed per attribute and component. A complete model can only be called vehicle-accurate when configuration identity, geometry, interfaces, materials where relevant, and installed equipment are supported by traceable evidence.

## Evidence hierarchy
1. Applicable AVTOVAZ engineering drawings, specifications and change notices for the exact body, variant and year.
2. Verified measurements or 3D scans of the target physical vehicle, with calibration, datum scheme and uncertainty.
3. VIN- or serial-number-linked factory build data and original part-number catalogues.
4. Applicable repair documentation and service specifications.
5. Multiple independent specialist references.
6. Photographs, listings and generic illustrations (visual guidance only).

A source's authority is attribute-specific. A repair body-control drawing can validate repair datums but does not automatically define every stamped panel surface.

## Mandatory per-part evidence record
- exact source ID, revision/date, page/figure/table and applicability
- measured or nominal status
- dimensions, units, tolerance and uncertainty
- coordinate frame and datum construction
- geometry provenance (drawing, scan, measurement or derived)
- material/finish evidence or UNKNOWN
- part number and supersession evidence or UNKNOWN
- left/right, engine, trim, market and production-date applicability
- validation method and result

## Accuracy states
- VERIFIED_FACTORY: applicable factory engineering source and revision identified
- VERIFIED_MEASURED: measured on the target vehicle with documented equipment, method and uncertainty
- CROSS_CHECKED: independent evidence agrees within stated tolerance
- REFERENCE_BASED: catalog/manual-derived; useful for identification, not exact geometry
- APPROXIMATE: provisional geometry; never presented as exact
- UNKNOWN: insufficient evidence

Do not promote a part based on appearance alone. A mesh traced from a photo is APPROXIMATE unless calibrated and independently validated.

## Datum and geometry rules
- Preserve the original source coordinate frame and transform it explicitly into the project frame.
- Never infer three-dimensional coordinates from a two-dimensional drawing unless the projection, scale and datums are unambiguous.
- Never use a dimension chain as an XYZ coordinate without interpreting the original drawing and extension lines.
- Record drawing tolerance separately from measurement uncertainty.
- Separate nominal design geometry from as-found vehicle geometry. A repaired or damaged body may differ from nominal.
- For scanned surfaces, retain scan registration report and raw data provenance; do not silently smooth away deviations.

## Acceptance gates
Gate A — configuration: VIN/body number, production date, engine marking, gearbox and equipment variant established.
Gate B — datum: global coordinate frame tied to identifiable factory datums and/or measured reference points.
Gate C — component: every component independently modeled, identified, sourced and validated.
Gate D — interface: mating geometry, hole patterns, fasteners, clearances and movement checked.
Gate E — assembly: subsystem BOM and assembly validation complete.
Gate F — vehicle: full assembly, completeness report, dimensional comparison and unresolved-issue register complete.

Until all applicable gates pass, use the label "in progress" or "provisional", never "absolutely exact".

## Critical limitations
Publicly available operating manuals, aftermarket catalogues and repair documents are not a substitute for the complete controlled factory drawing set. Where that data is unavailable, the route to higher accuracy is measured inspection/3D scanning of the specific vehicle and documented uncertainty—not invented dimensions.
