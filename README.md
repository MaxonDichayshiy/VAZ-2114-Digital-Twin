# VAZ-2114 Digital Twin

A high-fidelity, component-based digital twin project for a VAZ-2114 passenger car.

> **Status: FOUNDATION / NOT YET VALIDATED.** This repository currently contains project rules and tracking documents. It does not yet contain a complete or dimensionally verified vehicle model.

## Target configuration

- Vehicle: VAZ-2114
- Target model year: 2012
- Target trim: Lux (equipment must be verified against the actual vehicle)
- Target engine: VAZ-21114, 1.6 L, 8 valves (vehicle-specific fitment remains unverified)
- CAD scale: 1:1
- Native CAD: FreeCAD `.FCStd`
- Neutral exchange: STEP
- Visualization: STL, OBJ, GLB

The target configuration is a project brief, **not proof that every listed option was factory-installed on a particular VIN**. Verify engine, trim and equipment against vehicle-specific evidence.

## Core modeling rule

Every distinct physical part is modeled as an independently identifiable component first. Components are reused as instances in subassemblies. Subassemblies are validated before integration into larger systems. The master vehicle assembly is the final stage.

Do not replace real multi-part mechanisms with single illustrative solids. Repeated standard parts use one canonical part definition and multiple positioned instances.

## Repository map

- `00_PROJECT/` — project definition, configuration and modeling rules
- `01_REFERENCE_DATA/` — source register, measurements and reference material
- `02_PART_LIBRARY/` — reusable part models organized by vehicle system
- `03_COMPONENT_METADATA/` — part index, passports and materials
- `04_ASSEMBLY_RELATIONS/` — interfaces, constraints and fastener mapping
- `05_SUBASSEMBLIES/` — checked system assemblies
- `06_MASTER_ASSEMBLY/` — final vehicle assembly, created only after subsystem validation
- `07_VALIDATION/` — dimensional, geometric and completeness checks
- `08_EXPORTS/` — neutral and visualization exports
- `09_DOCUMENTATION/` — BOMs and assembly documentation

## CAD starting point

Local FreeCAD construction macros are available:
- [Vehicle reference datums](scripts/freecad/Create_Reference_Datums.FCMacro)
- [VAZ-21114 engine core datums](scripts/freecad/Create_Engine_21114_Core_Datums.FCMacro)
- [Local CAD script instructions](scripts/README.md)

These macros create reference geometry only, not finished physical components. The vehicle survey template and protocol are under `01_REFERENCE_DATA/Measurements/`.

## Evidence and accuracy

Each part must carry traceable evidence and a confidence status. Catalog exploded views can establish component relationships, but do not by themselves establish exact geometry or dimensions. Perspective photographs are not dimensionally reliable unless calibrated.

Do not present an unverified dimension, part number, material, year applicability or trim feature as confirmed.

## Working principles

1. Preserve source provenance and applicability notes.
2. Link native CAD, neutral exports and metadata using stable part IDs.
3. Use millimetres for linear dimensions and degrees for angles unless a source requires otherwise.
4. Validate interfaces and clearances before assembly integration.
5. GitHub is used for versioned storage; GitHub Actions are not part of this workflow.
6. Respect copyright and redistribution conditions for factory documents, scans and photographs.

Start with [Project Specification](00_PROJECT/PROJECT_SPECIFICATION.md) and [Modeling Standards](00_PROJECT/MODELING_STANDARDS.md).