# Model Description

## Type
Linear static structural finite-element analysis (Abaqus/CAE 6.14-5), model "Airfoil Project", step `pressure_analysis`. Structural only — not CFD.

## Geometry
Tapered planar wing surface (`base_plane-1`) modeled as a shell, narrowing from root to tip.

## Material — Woven CFRP 2510 (elastic, Lamina / plane-stress orthotropic)
| Property | Value |
|---|---|
| E₁ | 55 GPa |
| E₂ | 55 GPa |
| ν₁₂ | 0.04 |
| G₁₂ | 4.3 GPa |
| G₁₃ | 1.0 GPa |
| G₂₃ | 1.0 GPa |

E�� = E₂ reflects a balanced woven (0/90) fabric.

## Boundary conditions
- `fixed`: wing root fully constrained (encastre) — cantilever configuration.

## Loading
- `lifting_force`: distributed static pressure on the wing surface (prescribed structural load; no fluid simulation).

## Mesh
Structured shell mesh over the wing surface.

## Outputs (pressure_analysis step)
- Von Mises stress: peak ≈ 3.31×10⁸ Pa (331 MPa), concentrated near the fixed root.
- Displacement magnitude: cantilever shape, zero at root → max at tip (peak ≈ 1.57 model units — see README limitations).
- Max in-plane principal strain: peak ≈ 5.5×10⁻³.

## Files
- `abaqus/composite_airfoil_wing_model.cae` — model database (binary, Abaqus/CAE 6.14-5).
- `abaqus/composite_airfoil_wing_model.jnl` — journal / command-replay file.
