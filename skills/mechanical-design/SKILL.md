---
name: mechanical-design
description: >-
  Use for general mechanical and machine design calculations: material selection
  and temperature derating, 3D stress tensors and Modified Goodman/Gerber fatigue
  or LEFM crack growth, rotating shafts and ISO 281 bearings, AGMA 2001 gear pairs,
  Shigley helical springs, Roark flat plates, ASME Sec VIII pressure vessels, and
  1D linear + CTE tolerance stackups.
---

# General Mechanical & Machine Design

Use the bundled mechanical design tools whenever sizing or auditing machine elements, cyclic fatigue life, pressure containment, or manufacturing tolerances.

## Tool Selection Guide

- **Materials & Units:** Call `lookup_material` (30+ metals, stainless, aluminum, titanium, superalloys, composites, polymers, timber, concrete with thermal knock-down) and `convert_units` first.
- **3D Stress, Fatigue & Fracture (`analyze_stress_fatigue`):** Pass 3D Cauchy tensor `[sx, sy, sz, txy, tyz, tzx]` for exact principal stresses, Von Mises & Tresca yield FoS, Marin endurance limit `Se`, Modified Goodman / Gerber fatigue FoS, Basquin finite life, and optional LEFM crack intensity `K_I / K_Ic`.
- **Rotating Shafts & Bearings (`analyze_shaft_and_bearing`):** Always check **all four** governing criteria: Goodman fatigue FoS with shoulder fillet `Kf/Kfs`, torsional twist (`deg/m`), first critical whirling speed margin (`crit_rpm / rpm >= 1.5`), and `ISO 281` rolling bearing `L10h` hours.
- **Gear Reducers (`analyze_gear_pair`):** Verify both `AGMA 2001` tooth root Lewis bending and surface Hertzian contact pitting stress (pitting typically governs compact steel gears).
- **Helical Springs (`design_helical_spring`):** Check spring index `4 <= C <= 12`, solid-height clash allowance (`>= 10%` of stroke), solid-shear static FoS (`>= 1.15`), Zimmerli fatigue FoS (`>= 1.3`), buckling stability (`L0 <= 5.26 Dm`), and surge frequency (`fn >= 15x` forcing frequency).
- **Flat Plates & Pressure Vessels (`analyze_flat_plate`, `analyze_pressure_vessel`):** Use Roark plate bending for covers/bulkheads/flanges (watch for `large_deflection_warning` when `defl > 0.5*t`); use `ASME BPVC Sec VIII Div. 1` for internal corroded MAWP (`UG-27`), vacuum/subsea external buckling (`UG-28`), and `1.3x` hydrotest bolts (`UG-99`).
- **Tolerance Stackups (`analyze_tolerance_stackup`):** Run Worst-Case, RSS, and 10,000-sample Monte-Carlo `Cpk`/yield with thermal expansion (`cte_ppm_k`, `delta_temp_c`) for any assembly fit or clearance gap.
- **CAD STEP & Manufacturing DFM (`audit_cad_step_dfm` — Pro):** Pass ASCII STEP AP203/AP214 content or explicit geometry to audit CNC (3/5-axis), sheet metal, and 3DP thin walls, corner radii, pocket L/D reach, hole drilling/thread engagement, 3D keep-out clearances, billet mass, and indicative fab cost.
- **KiCad PCB & IPC-2221B DFM (`audit_kicad_pcb_dfm` — Pro):** Pass `.kicad_pcb` S-expression content or board rules to verify JLCPCB/PCBWay/OSHPark trace/via limits, IPC-2221 power trace heating (`ΔT`), IPC-2221B high-voltage clearance, and board surface temperature.
