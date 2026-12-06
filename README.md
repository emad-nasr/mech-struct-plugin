# Mechanical & Structural Engineering Plugin (`v2.0`)

Turn your AI coding agent (**Google Antigravity**, **Claude Code**, **Cursor**, **Windsurf**, or any MCP client) into a deterministic mechanical, structural, and hardware DFM engineering workbench.

**Zero binary downloads, zero local build steps.** All **20 compiled native Rust (`-O3`) engineering solvers** run behind the scenes via Streamable HTTP MCP (2025-03-26) — working identically on **macOS, Windows, and Linux**.

- **Live Storefront, Interactive Stock Auto-Sizer & Pricing:** https://mech-struct-mcp-729051267632.us-central1.run.app
- **Hosted Streamable HTTP MCP Endpoint:** `https://mech-struct-mcp-729051267632.us-central1.run.app/mcp`

---

## 10-Second Install (Free Core Tier — Zero Signup)

### Google Antigravity
Clone this lightweight plugin (manifest, skills, and calculation-integrity rules only) into your plugins directory:

```bash
git clone https://github.com/emad-nasr/mech-struct-plugin.git \
  ~/.gemini/config/plugins/mechanical-structural-engineering
```

Restart Antigravity once — the cloud MCP connection, 3 engineering skills, and always-on verification rules activate automatically.

### Cursor / Windsurf / Any MCP Client
Add the hosted Streamable HTTP MCP URL to your MCP config (`.mcp.json` or Cursor/Windsurf MCP settings):

```json
{
  "mcpServers": {
    "mechanical-structural-engineering": {
      "url": "https://mech-struct-mcp-729051267632.us-central1.run.app/mcp"
    }
  }
}
```

### Claude Code CLI
```bash
claude mcp add --transport http mech-struct \
  "https://mech-struct-mcp-729051267632.us-central1.run.app/mcp"
```

### Unlocking Pro / Team Tier (Unlimited + 4 Pro Hardware & Calc-Sheet Tools)
Pass your Bearer API key (`ms_pro_...` or `ms_team_...`) in the MCP `headers` block (or as `?key=ms_pro_...` on clients without custom headers):

```json
{
  "mcpServers": {
    "mechanical-structural-engineering": {
      "url": "https://mech-struct-mcp-729051267632.us-central1.run.app/mcp",
      "headers": {
        "Authorization": "Bearer ms_pro_YOUR_API_KEY"
      }
    }
  }
}
```

---

## Plans & Pricing

| Tier | Price | Included Tools & Quota |
| :--- | :--- | :--- |
| **Free Core** | `$0 / mo` | All **16 Core Mechanical & Structural Solvers**, `25` calls/day per IP, zero signup |
| **Pro Engineer** | `$49 / mo` | **Unlimited calls** across all **20 Rust Solvers** including Stock Auto-Optimizer (72 profiles), Printable PE Calc Sheets + SVG plots, CAD STEP DFM & KiCad PCB DFM |
| **Hardware Team** | `$149 / mo` | Up to 5 seats, shared Team API key, GitHub Actions CI PR hardware audits, custom catalog & material additions |

Upgrade or try the live interactive Stock Auto-Sizer at https://mech-struct-mcp-729051267632.us-central1.run.app/#pricing.

---

## 20 Hosted Engineering Solvers

### Pro Hardware, DFM & Reporting Solvers (`4` Tools — Pro / Team)
| Tool | Capabilities & Standards |
| :--- | :--- |
| `optimize_standard_section` | Searches **72 real stock profiles** (AISC W-beams, ASTM A500 HSS, DOM round tube / Sch 40 pipe, 80/20 & metric T-slot extrusions) using 60-element Hermitian FEA or AISC 360-22 buckling to rank top-5 compliant stock sections by min mass, min cost, or min depth in `< 2 ms` |
| `generate_calc_sheet` | Generates PE-reviewable printable HTML/PDF calculation sheets with governing pass/fail summary table, inline SVG SFD/BMD/Deflection diagrams, BOM mass/cost totals, deterministic SHA-256 `calc_id`, and hosted preview URL |
| `audit_cad_step_dfm` | Native ASCII STEP AP203/AP214 parser + CNC (3/5-axis), sheet-metal, and 3DP DFM auditor (thin walls, internal corner radii, deep pocket L/D, hole drilling & thread depth, 3D assembly keep-out interference, billet mass & fab cost) |
| `audit_kicad_pcb_dfm` | Native `.kicad_pcb` S-expression parser + JLCPCB/PCBWay/OSHPark DFM auditor, IPC-2221 external-layer power trace heating ($\Delta T$), IPC-2221B Table 6-1 HV clearance, and board thermal budget |

### Structural Engineering (`7` Core Free Tools)
| Tool | Capabilities & Standards |
| :--- | :--- |
| `calc_section_properties` | Exact `A`, `Ix`, `Iy`, `J`, `Sx`, `Sy`, `Zx`, `rx/ry`, `b/t`, and mass/m across 8 shapes (`solid_rect`, `solid_circle`, `hollow_circle`, `rect_tube`, `i_beam`, `c_channel`, `l_angle`, `t_section`) |
| `analyze_beam_1d` | 60-element Hermitian Euler-Bernoulli FEA for arbitrary point loads, partial/full UDLs, moments, self-weight & supports (`cantilever`, `simply_supported`, `fixed_fixed`, `propped_cantilever`) + 21-point SFD/BMD/deflection profiles |
| `analyze_frame_3d` | Arbitrary 3D 6-DOF/node Direct Stiffness Frame & Truss FEA, `AISC 360` combined axial-flexural buckling, nodal reactions, and inverse-iteration modal frequency $f_1$ |
| `check_column_buckling` | `AISC 360-22` E3 & Euler-Johnson column stability (`KL/r <= 200`) + axial-moment interaction |
| `analyze_bolted_joint` | Arbitrary 2D eccentric bolt group (`AISC J3` / `VDI 2230`): shear, tension, preload, tightening torque, plate bearing & separation FoS |
| `analyze_weld_joint` | `AWS D1.1` / `AISC J2.4` linear & all-around rectangular hollow tube fillet weld throat stress |
| `analyze_foundation` | Meyerhof/Terzaghi spread footing bearing, overturning, sliding, middle-third kern uplift, and elastic settlement |

### Mechanical & Machine Design (`9` Core Free Tools)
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

## Verification & Privacy

- **42 / 42 deterministic ground-truth, stock-optimizer, PE calc-sheet, and CAD/PCB DFM evals passing (20/20 tool coverage)** with **0.0061% max textbook relative error**.
- **Zero Payload Logging:** The hosted endpoint is stateless and **never stores or logs your CAD files, PCB layouts, loads, dimensions, or tool arguments**. Only anonymous aggregate event counts (tool name, tier, latency, error boolean) are recorded for uptime monitoring.
- **Disclaimer:** Intended for rapid preliminary sizing, DFM audits, and trade studies — not a substitute for licensed Professional Engineer (PE) sign-off or full nonlinear FEA.

## License

Plugin manifests, skills, and documentation in this repository are MIT-licensed — see [LICENSE](./LICENSE).
