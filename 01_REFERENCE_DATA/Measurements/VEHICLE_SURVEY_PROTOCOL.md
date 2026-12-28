# Target Vehicle Survey Protocol

This document is for a later, planned survey of the user's vehicle. The public repository must not contain VIN, registration, personal documents, faces, addresses or other identifying information.

## Before measuring
- Record the date, ambient conditions and vehicle state (loaded/unloaded, wheels/tyres, suspension state).
- Record tool make/model, calibration status, stated accuracy and measurement method.
- Confirm vehicle is stationary on a suitable level surface; do not perform measurements under an unsupported vehicle or enter unsafe spaces.
- Photograph the measuring setup and datum targets, not personal documents or identifying plates.

## Configuration observations
Record only necessary technical facts: production year evidence, body variant, engine code, gearbox code, installed options, wheel/tyre specification and visible component part markings. Store sensitive identifiers privately, not in Git.

## Geometry capture
- Establish repeatable datums before recording coordinates.
- Measure both left and right sides to identify asymmetry rather than assuming perfect symmetry.
- Take repeated measurements and record spread/uncertainty.
- Record whether a value is nominal, measured, inferred or derived.
- For scans, retain raw point cloud, scanner/camera calibration, scale bars/targets, registration method and registration error.
- Capture overlaps between scan stations and include fixed reference targets.
- Preserve raw scan data unchanged; derived meshes are separate outputs.
- Do not infer hidden surfaces from exterior photos. Mark occluded regions as unknown until safely accessible or supported by drawings.

## Priority areas
1. Vehicle global datums and axle centers.
2. Body control points and suspension/powertrain mounts.
3. Door, hood, hatch and glazing openings.
4. Underbody and major structural sections.
5. Exterior panel surfaces and gaps.
6. Engine bay and installed component interfaces.
7. Interior hard points and equipment layout.

## Data quality
Every measurement includes units, instrument, method, repeat count, uncertainty and photo/scan reference. A scan is not automatically accurate: scale, calibration and registration must be checked against independent dimensions.

## Publication
Before uploading, remove VIN, registration, personal paperwork, faces, geolocation metadata and unrelated surroundings. Publicly share only the technical information needed for the model.
