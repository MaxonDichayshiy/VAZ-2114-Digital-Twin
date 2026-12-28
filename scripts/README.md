# Local CAD scripts

This project uses local FreeCAD macros for CAD generation and validation. GitHub Actions are intentionally not used.

## Vehicle and engine reference macros

Run `freecad/Create_Reference_Datums.FCMacro` from FreeCAD's Macro menu to create vehicle axle/envelope reference stations. Run `freecad/Create_Engine_21114_Core_Datums.FCMacro` to create the engine crank axis, provisional cylinder axes, nominal bore circles and deck-height gauge.

The macro does **not** create body panels, chassis members, suspension geometry or a finished vehicle. It creates a clearly labeled coordinate/dimension scaffold to help align future measured and factory data.

After running either macro:
1. Confirm document units are millimetres.
2. Inspect the axis directions and reference points.
3. Save as `VAZ2114_REFERENCE_DATUMS.FCStd` under a local working directory.
4. Do not place production parts from this scaffold until datum interpretation has been validated.

FreeCAD is required locally. The macro is not executed by GitHub.
