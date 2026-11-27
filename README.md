# Mechanical & Structural Engineering Plugin (Antigravity / Claude Code / MCP)

Turn your AI assistant (**Google Antigravity**, **Claude Code**, **Cursor**, **Windsurf**, or any MCP client) into a general-purpose mechanical and structural engineering workbench.

**Zero binary downloads, zero local build steps.** All 16 deterministic native Rust (`-O3`) engineering solvers run in the cloud behind the scenes via Streamable HTTP MCP — working identically on **macOS, Windows, and Linux**.

- **Hosted Streamable HTTP MCP Endpoint:** `https://mech-struct-mcp-729051267632.us-central1.run.app/mcp`
- **Status & Quick-Copy Setup:** `https://mech-struct-mcp-729051267632.us-central1.run.app`

---

## 10-Second Install

### Google Antigravity
Clone this lightweight plugin (manifest, skills, and calculation-integrity rules only) into your plugins directory:

```bash
git clone https://github.com/emad-nasr/mech-struct-plugin.git \
  ~/.gemini/config/plugins/mechanical-structural-engineering
```

Restart Antigravity once — the cloud MCP connection, 3 engineering skills, and always-on verification rules activate automatically.

### Claude Code / Cursor / Windsurf / Any MCP Client
Add the hosted Streamable HTTP MCP URL to your MCP config (`~/.claude.json`, `.mcp.json`, or Cursor MCP settings):

```json
{
  "mcpServers": {
    "mechanical-structural-engineering": {
      "url": "https://mech-struct-mcp-729051267632.us-central1.run.app/mcp"
    }
  }
}
```

---

## Example Prompts

Just describe any mechanical or structural engineering problem in plain English:

- *"Design a 60 in × 30 in × 34 in tall welded steel workbench frame holding an 800 lb milling machine with under 0.5 mm top deflection, and check the corner fillet welds."*
- *"Compare a 1.2 m round tube cantilever arm carrying 1,800 N at the tip in AISI 4130 Chromoly vs 6061-T6 aluminum — which is lighter for FoS ≥ 2.0 and < 15 mm deflection?"*
- *"Size a music-wire helical compression spring delivering 200 N at 30 mm stroke inside a 28 mm bore with infinite fatigue life."*
- *"Verify a 4-bolt M10 Class 10.9 wall bracket (80 × 100 mm pattern) taking 15 kN downward at 160 mm eccentricity — report shear, interaction ratio, plate bearing, and tightening torque."*
- *"Run a 1D + thermal CTE tolerance stackup on an aluminum housing and steel shaft across a 60 °C temperature swing."*

---

## 16 Hosted Engineering Solvers

### Structural Engineering (`7` Tools)
| Tool | Capabilities & Standards |
| :--- | :--- |
| `calc_section_properties` | Exact `A`, `Ix`, `Iy`, `J`, `Sx`, `Sy`, `Zx`, `rx/ry`, `b/t`, and mass/m across 8 shapes (`solid_rect`, `solid_circle`, `hollow_circle`, `rect_tube`, `i_beam`, `c_channel`, `l_angle`, `t_section`) |
| `analyze_beam_1d` | 60-element Hermitian Euler-Bernoulli FEA for arbitrary point loads, partial/full UDLs, moments, self-weight & supports (`cantilever`, `simply_supported`, `fixed_fixed`, `propped_cantilever`) + 21-point SFD/BMD/deflection profiles |
| `analyze_frame_3d` | Arbitrary 3D 6-DOF/node Direct Stiffness Frame & Truss FEA, `AISC 360` combined axial-flexural buckling, nodal reactions, and inverse-iteration modal frequency $f_1$ |
| `check_column_buckling` | `AISC 360-22` E3 & Euler-Johnson column stability (`KL/r <= 200`) + axial-moment interaction |
| `analyze_bolted_joint` | Arbitrary 2D eccentric bolt group (`AISC J3` / `VDI 2230`): shear, tension, preload, tightening torque, plate bearing & separation FoS |
| `analyze_weld_joint` | `AWS D1.1` / `AISC J2.4` linear & all-around rectangular hollow tube fillet weld throat stress |
| `analyze_foundation` | Meyerhof/Terzaghi spread footing bearing, overturning, sliding, middle-third kern uplift, and elastic settlement |

### Mechanical & Machine Design (`9` Tools)
| Tool | Capabilities & Standards |
| :--- | :--- |
| `lookup_material` | 30+ metals, stainless steels, aluminum, titanium, superalloys, composites, polymers, timber & concrete with temperature derating |
| `convert_units` | 7-base SI & US Customary unit algebra (`psi`, `kip`, `lbf`, `BTU/hr`, `gpm`, `rpm`, `cP`, `ft*lbf`) + Buckingham $\Pi$ groups |
| `analyze_stress_fatigue` | 3D Cauchy stress eigenvalues (principal stresses), Von Mises/Tresca yield, Marin `Se`, Modified Goodman/Gerber fatigue, Basquin life & LEFM $K_I / K_{Ic}$ |
| `analyze_shaft_and_bearing` | Rotating shaft bending+torsion Goodman fatigue, torsional twist (`deg/m`), first critical whirling RPM & `ISO 281` bearing $L_{10h}$ |
| `analyze_gear_pair` | `AGMA 2001` tooth root Lewis bending & Hertzian contact pitting + shaft/bearing check |
| `design_helical_spring` | Shigley Ch. 10 spring index, Wahl factor, rate, clash allowance, solid shear FoS, Zimmerli fatigue, surge frequency & buckling |
| `analyze_flat_plate` | Roark's circular and rectangular flat plate bending stress & deflection (clamped / simply supported) |
| `analyze_pressure_vessel` | `ASME BPVC Sec VIII Div. 1` corroded MAWP (`UG-27`), Lamé equilibrium, external vacuum buckling (`UG-28`) & `1.3x` hydrotest bolts |
| `analyze_tolerance_stackup` | 1D linear + thermal `CTE` Worst-Case, RSS & 10,000-trial parallel Monte-Carlo `Cpk` / yield `%` |

---

## Verification & Accuracy

- **32 / 32 textbook ground-truth tests passing** (Roark, Shigley, AISC 360-22, ASME BPVC VIII-1, AGMA 2001, ISO 281, AWS D1.1, Meyerhof) with **0.0061% max relative error**.
- **Privacy:** The hosted endpoint is stateless and **never stores or logs your geometry, loads, dimensions, or tool arguments**. Only anonymous aggregate event counts (client name, tool name, latency, error boolean) are recorded for uptime monitoring.
- **Disclaimer:** Intended for rapid preliminary sizing, trade studies, and sanity checks — not a substitute for licensed Professional Engineer (PE) sign-off or full nonlinear FEA.

## License

Plugin manifests, skills, and documentation in this repository are MIT-licensed — see [LICENSE](./LICENSE).
