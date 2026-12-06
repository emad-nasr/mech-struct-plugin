---
name: structural-analysis
description: >-
  Use for general structural engineering calculations: cross-section properties,
  1D beams (cantilever, simply supported, fixed-fixed, propped) with arbitrary
  point/distributed loads and SFD/BMD/deflection profiles, 3D trusses and frames,
  AISC 360 column buckling, eccentric bolted joints, AWS D1.1 fillet welds, and
  spread footing foundations.
---

# General Structural Engineering Analysis

Use the bundled structural analysis tools (paired with `lookup_material` and `convert_units`) whenever designing, checking, or comparing structural members, frames, connections, or foundations.

## Standard Workflow

1. **Normalize Units & Material First**
   - Convert Imperial/US Customary loads and spans (`lbf`, `kip`, `psi`, `ksi`, `in`, `ft`) with `convert_units` before calling structural solvers.
   - Fetch exact `youngs_modulus_gpa`, `yield_strength_mpa`, `ultimate_strength_mpa`, and `density_kg_m3` with `lookup_material` (pass `operating_temp_c` if elevated).

2. **Section Sizing (`calc_section_properties` & Pro `optimize_standard_section`)**
   - Supports `solid_rect`, `solid_circle`, `hollow_circle`, `rect_tube`, `i_beam`, `c_channel`, `l_angle`, and `t_section`.
   - Always check `slenderness_b_t` (`D/t` or `b/t`) against local buckling limits on thin-walled sections.
   - When asked to select the lightest, cheapest, or shallowest off-the-shelf member, call **`optimize_standard_section`** (Pro) to sweep 72 real stock profiles (AISC W-beams, ASTM A500 HSS, DOM round tube/Sch 40 pipe, and 80/20 & metric T-slot extrusions) in one pass.

3. **Member & Frame Analysis**
   - **Single-span beams (`analyze_beam_1d`):** Supports arbitrary combinations of `point_loads`, `distributed_loads` (partial or full), `point_moments`, and self-weight. Inspect `yield_safety_factor`, `max_deflection_mm`, `span_to_deflection_ratio` (`L/240` or `L/360`), and `equilibrium_residual`.
   - **2D/3D trusses, portal frames, workbenches, gantries, towers (`analyze_frame_3d`):** Model arbitrary 3D node/element topologies with 6-DOF/node stiffness, `AISC 360` axial-flexural buckling interaction, and fundamental modal frequency `f1`.
   - **Columns (`check_column_buckling`):** Verify `AISC 360-22` elastic/inelastic flexural buckling (`KL/r <= 200`) and combined axial + bending utilization.

4. **Connections & Foundations**
   - **Bolted joints (`analyze_bolted_joint`):** Pass the exact 2D bolt coordinate pattern `[x_mm, y_mm]`, eccentric shear, tension, and overturning moment to verify combined shear-tension interaction, plate bearing, joint separation FoS, and recommended tightening torque (`N·m`).
   - **Fillet welds (`analyze_weld_joint`):** Check `AWS D1.1` allowable throat stress for linear or all-around rectangular hollow tube weld groups.
   - **Foundations (`analyze_foundation`):** Pass frame base reactions to verify Meyerhof bearing (`FoS >= 3`), overturning (`>= 2`), sliding (`>= 1.5`), middle-third kern uplift (`e/B <= 1/6`), and elastic settlement.
