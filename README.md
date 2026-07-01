# Composite Airfoil Wing — Structural FEM Analysis (Abaqus/CAE)

> **Simulation project (structural FEM).** A finite-element analysis of a tapered composite (woven CFRP) wing/airfoil shell under static pressure loading, built in Abaqus/CAE. The model applies a lifting-type pressure load to a root-fixed cantilever wing and evaluates the resulting von Mises stress, displacement, and in-plane strain.

**This is a structural FEM study, not CFD.** The aerodynamic pressure is applied as a prescribed static load on the structure; the airflow itself is **not** simulated.

![Wing geometry](images/geometry.png)

---

## 1. Project Overview

A tapered composite wing shell ("Airfoil Project") is modeled in Abaqus/CAE to study its structural response to a static pressure load representing lift. The wing is meshed with shell elements, made of a woven-CFRP lamina material, fixed at the root, and loaded with a distributed pressure on the upper surface. The analysis (`pressure_analysis` step) reports the stress, displacement, and strain fields.

## 2. Geometry

The part is a swept/tapered planar wing surface (`base_plane-1`), modeled as a shell. It narrows from root to tip, consistent with a simplified wing planform.

## 3. Material — Woven CFRP (Lamina)

A single orthotropic composite material, **"Woven CFRP 2510"**, defined as an elastic **Lamina** (plane-stress orthotropic):

![CFRP lamina material definition](images/material_cfrp_lamina.png)

| Property | Value |
|---|---|
| E₁ | 55 GPa |
| E₂ | 55 GPa |
| ν₁₂ | 0.04 |
| G₁₂ | 4.3 GPa |
| G₁₃ | 1.0 GPa |
| G₂₃ | 1.0 GPa |

The near-equal E₁ = E₂ is consistent with a **woven** (balanced, 0/90) fabric, whose in-plane stiffness is similar in the warp and weft directions.

## 4. Boundary Conditions & Loading

![Boundary conditions and pressure load](images/boundary_conditions_pressure.png)

- **Boundary condition (`fixed`):** the wing **root is fully constrained** (encastre), modeling a cantilever wing rigidly attached at the fuselage.
- **Load (`lifting_force`):** a distributed **pressure** is applied to the wing surface, representing an aerodynamic lifting load (a prescribed structural load — no fluid simulation).

![Pressure load distribution](images/pressure_load_distribution.png)

## 5. Mesh

![Shell mesh](images/mesh.png)

The wing surface is discretized with a structured **shell mesh** appropriate for a thin composite skin.

## 6. Results (`pressure_analysis` step)

**Von Mises stress:**

![Von Mises stress](results/stress_von_mises.png)

Peak von Mises stress ≈ **3.31 × 10⁸ Pa (331 MPa)**, concentrated near the fixed root — as expected for a cantilever under a distributed load, where the root bending moment is largest.

**Displacement magnitude:**

![Displacement magnitude](results/displacement_magnitude.png)

Displacement grows monotonically from zero at the fixed root to a maximum at the tip — the classic cantilever deflection shape. Peak displacement magnitude ≈ **1.57** (model units); see Limitations regarding its size.

**Maximum in-plane principal strain:**

![Max in-plane principal strain](results/strain_max_inplane_principal.png)

Peak in-plane principal strain ≈ **5.5 × 10⁻³**, again largest toward the loaded/root region.

## 7. Limitations

- **Linear static structural analysis** under a single pressure load case; no dynamic, buckling, or fatigue analysis.
- Aerodynamic load is a prescribed pressure, **not** a CFD-derived distribution.
- No explicit composite **failure criterion** (e.g. Tsai–Wu, Hashin) is evaluated; stresses/strains are reported but not checked against ply allowables.
- The peak displacement (~1.57 in model units) is large relative to typical wing deflections. This most likely indicates the applied pressure magnitude and/or shell thickness/units were chosen for a demonstrative deflection rather than a flight-representative load — the deformation is qualitatively correct (cantilever shape) but the magnitude should not be read as a validated engineering value.
- Mesh-convergence and a ply-by-ply layup/through-thickness stress check should be confirmed before drawing quantitative conclusions.

## 8. Future Work

- Apply a realistic (CFD- or handbook-derived) spanwise pressure distribution and multiple load cases, with verified units.
- Define an explicit composite layup (ply orientations, stacking sequence) and evaluate a first-ply-failure criterion with margins of safety.
- Perform a mesh-convergence study and add buckling and modal analyses.
- Parametric study of ply orientation, taper, and internal spar placement vs. tip deflection and peak stress.

## Repository Structure

```
composite-airfoil-wing-fem-analysis/
├── README.md
├── abaqus/
│   ├── composite_airfoil_wing_model.cae
│   └── composite_airfoil_wing_model.jnl
├── images/
│   ├── geometry.png
│   ├── material_cfrp_lamina.png
│   ├── mesh.png
│   ├── boundary_conditions_pressure.png
│   └── pressure_load_distribution.png
├── results/
│   ├── stress_von_mises.png
│   ├── displacement_magnitude.png
│   └── strain_max_inplane_principal.png
└── docs/
    └── model_description.md
```

## Notes on the Abaqus Files
- `composite_airfoil_wing_model.cae` is the Abaqus/CAE model database (binary, version-sensitive — built in Abaqus/CAE 6.14-5).
- `composite_airfoil_wing_model.jnl` is the journal (command-replay) file.

## Credits & License

FEM model and analysis by **Amine El Aruk**. No license file is included yet — add one (e.g. MIT) before allowing reuse.
