# Local CAD scripts

This project uses local FreeCAD macros for CAD generation and validation. GitHub Actions are intentionally not used.

## Reference datum macro

Run `freecad/Create_Reference_Datums.FCMacro` from FreeCAD's Macro menu. It creates a new document with reference-only points and lines derived from published VAZ-2114 overall dimensions.

The macro does **not** create body panels, chassis members, suspension geometry or a finished vehicle. It creates a clearly labeled coordinate/dimension scaffold to help align future measured and factory data.

After running:
1. Confirm document units are millimetres.
2. Inspect the axis directions and reference points.
3. Save as `VAZ2114_REFERENCE_DATUMS.FCStd` under a local working directory.
4. Do not place production parts from this scaffold until datum interpretation has been validated.

FreeCAD is required locally. The macro is not executed by GitHub.
