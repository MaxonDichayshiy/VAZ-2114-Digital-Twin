# VAZ-21114 reference geometry

This is a datum set for early CAD layout, not a complete engine drawing.

## Supported values
- Nominal cylinder bore: 82 mm.
- Piston stroke: 75.6 mm.
- Block height from crankshaft axis to upper deck: 197.1 mm.
- Cylinder-head attachment thread: M12 × 1.25.
- Four cylinders, eight valves.

The March 2005 Za Rulem technical article describes the 21114 block as 2.3 mm taller than the earlier 2110 block and gives the 197.1 mm crank-axis-to-deck dimension and M12 × 1.25 head-bolt thread. It also distinguishes the 21114 from the 21124 16-valve block. See source register SRC-0007.

The 89 mm cylinder pitch is a secondary reference value (SRC-0008), not yet confirmed against a controlled factory drawing. It must remain provisional.

## Local reference frame for the macro
- X: crankshaft axis / cylinder row direction.
- Y: transverse direction across the engine.
- Z: cylinder axis, positive from crankshaft axis toward cylinder head.
- Origin: crankshaft axis at the midpoint between cylinders 2 and 3.
- Cylinder center X positions: -133.5, -44.5, +44.5, +133.5 mm (derived from four cylinders and 89 mm pitch).
- Deck reference plane: Z = 197.1 mm.
- Nominal bore reference diameter: 82 mm.

These values generate only construction axes and circles. They do not define the block's outer casting, oil galleries, main bearing saddles, deck perimeter, head bolt coordinates, water jackets or machining tolerances.

## Required before block solid modeling
Obtain the exact block drawing or a calibrated scan/measurement set for the target engine. Confirm engine suffix/modification, production changes, casting number, machining features, and all interfaces. Then create the block as its own native FreeCAD part and validate all critical dimensions.
