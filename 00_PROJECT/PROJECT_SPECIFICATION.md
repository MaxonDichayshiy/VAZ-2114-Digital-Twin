# Project Specification

## Objective
Develop an auditable, high-fidelity 1:1 digital twin of the target VAZ-2114. This is an engineering model, not merely an exterior visualization.

## Scope
The intended inventory includes body-in-white, panels, reinforcements, doors and closures; exterior trim, glazing, lamps, bumpers and seals; interior structure, trim, seats and controls; engine and its intake, fuel, cooling, lubrication, ignition and exhaust systems; clutch, gearbox and driveshafts; front and rear suspension, hubs, wheels and tyres; steering; brakes; wiring, connectors and electrical equipment; fuel system; fasteners, clips, grommets and seals.

Completeness is tracked by component and evidence status. The scope does not imply that components have already been identified or modeled.

## Mandatory modeling sequence
1. Collect and register evidence.
2. Establish component inventory and stable part IDs.
3. Model each unique physical part independently.
4. Validate each part against its evidence.
5. Reuse canonical parts as instances; do not duplicate identical geometry without reason.
6. Build and validate small subassemblies.
7. Integrate validated subassemblies into system assemblies.
8. Build the master vehicle assembly last.
9. Run completeness, dimensional, interference and export checks.

Final component geometry must not be created directly inside the master assembly. Temporary layout references are allowed only when clearly marked and excluded from finished-part counts.

## Target configuration
- Model year: 2012
- Engine target: VAZ-21114, 1.6 L, 8-valve
- Trim target: Lux
- Scale: 1:1

These are target attributes, not verified factory facts for a specific car. Record conflicts rather than silently selecting one source.

## CAD and data formats
- Native: FreeCAD `.FCStd`
- Neutral solid exchange: STEP
- Visualization: STL, OBJ, GLB
- Metadata: YAML, CSV, JSON
- Units: mm, kg, s and degrees unless stated otherwise

A mesh export is not a substitute for an editable native part model.

## Part definition of done
A part requires a stable ID and revision, independent native CAD file, documented local coordinate frame, units and key dimensions, material assignment or explicit unknown status, interface data where applicable, evidence references, confidence status, geometry validation and linked neutral export when required.

## Assembly definition of done
An assembly requires a BOM, instance placements, constraints or interface relations, revision references and a validation report. Unresolved collisions and uncertain interfaces must be documented.

## Accuracy policy
Do not invent exact dimensions from perspective photographs. If exact geometry is unavailable, create a clearly labeled provisional model with uncertainty notes; never present approximation as factory-accurate geometry.

## Current status
The repository is a project foundation. No complete vehicle geometry, verified factory configuration or validated assembly is claimed.