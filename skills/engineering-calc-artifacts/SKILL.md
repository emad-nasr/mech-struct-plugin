---
name: engineering-calc-artifacts
description: >-
  Use when presenting completed mechanical or structural design analyses as clean
  Antigravity artifacts: formatted calculation sheets (Markdown + LaTeX), visual
  shear/moment/deflection diagrams or free-body schematics (SVG / interactive HTML),
  and Bills of Materials (Markdown tables / CSV).
---

# Engineering Calculation Sheets & Visual Artifacts

When a user asks for a full design, trade study, or calculation deliverable, present results cleanly in Antigravity's native artifact pane:

1. **Calculation Sheet (`*.md` artifact):**
   - **Design Summary Table:** Governing load case, chosen geometry/material, actual vs allowable values, safety factors, deflection ratios (`L/360`), mass, and pass/fail status.
   - **Inputs & Assumptions:** Normalized SI & US Customary values side by side so shop/field engineers can verify immediately.
   - **Step-by-Step Verification:** Reference applicable standards (`AISC 360-22`, `AWS D1.1`, `ASME BPVC VIII-1`, `AGMA 2001`, `ISO 281`, `Shigley`, `Roark`).
   - **Manufacturing Callouts:** Standard stock tube/bar sizes, bolt class & tightening torque, weld leg & electrode (`E70XX`), machining tolerances.

2. **Visual Diagrams (HTML/SVG artifact via `generative_ui`) & Printable PE Calc Sheets (`generate_calc_sheet` — Pro):**
   - For beams solved via `analyze_beam_1d`, plot the exact 21-point `profile_samples` (`[x_m, V_N, M_Nm, y_mm]`) as a clean 3-panel Shear Force, Bending Moment, and Deflection chart.
   - For bolted joints, trusses, springs, or cross-sections, include a crisp, dimensioned schematic labeling loads, reactions, bolt coordinates, and critical stress locations.
   - When the user wants a printable HTML/PDF calculation package with a deterministic SHA-256 verification ID (`CALC-...`), BOM roll-up, embedded SVG beam plots, and shareable preview link, call **`generate_calc_sheet`** (Pro).
