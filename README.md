# Şeref Kaya

**Mechanical Engineer · Mold Design, CAD Automation & Headless FEA**  
Istanbul, Türkiye (UTC+3) · Open to full-time mechanical design / process roles & CAD/FEA automation work

[Portfolio & Live 3D Showcase](https://serefkaya.info/) · [Engineering Tools Suite](https://serefkaya.info/tools/) · [LinkedIn](https://www.linkedin.com/in/seref-kaya) · `seref_kya@hotmail.com`

---

## 11 Open-Source Engineering Repositories (MIT)

**734 passing pytest tests** (including property-based tests with Hypothesis & Node.js engine checks) + **1,200-view OpenCASCADE HLR check**

All software tools below are open-source and commercial-safe. SolidWorks automation scripts and table generators run inside your own licensed SolidWorks installation; FreeCAD/Gmsh/CalculiX pipelines run headless with zero commercial CAD/FEA licenses; browser calculators run locally with zero external dependencies.

| Repository | Focus | Verification |
|---|---|---|
| [`mechanical-engineering-tools`](https://github.com/seref-ky/mechanical-engineering-tools) | 8 zero-dependency browser engineering calculators (EN/TR): ISO 286 fits & threads, press brake & multi-bend DXF, CNC DFM, bolted joint (ISO 898-1/VDI 2230), helical compression spring (EN 13906-1), shaft/DIN 6885-A key/ISO 281 bearing life, Eurocode 3 fillet weld sizing, and WC/RSS tolerance stack-up | `403/403` `pytest` + Node.js checks (`ezdxf` DXF validation, textbook & ISO/DIN/EN tables) |
| [`drawing-tutor`](https://github.com/seref-ky/drawing-tutor) | Browser-based, **no-AI** mistake checker & practice-sheet generator for hand-drawn engineering drawings (TR/EN, DXF export) | `1,200` views matched vs OpenCASCADE HLR (`0` diffs); `100/105` mistakes on 40 simulated photos (`52` false marks on 10 sheets; real paper test pending) |
| [`calculix-headless-fea`](https://github.com/seref-ky/calculix-headless-fea) | Headless linear-static FEA pipeline: `STEP → Gmsh C3D10 → CalculiX 2.22 → PyVista → ReportLab PDF` | Analytical + ANSYS MAPDL displacement match (`0.00%` diff), equilibrium `< 0.001%` |
| [`freecad-batch-pipeline`](https://github.com/seref-ky/freecad-batch-pipeline) | CSV-to-batch parametric CAD generator (`STEP/STL/FCStd`) + automated OpenCASCADE B-Rep QA | 5/5 flange family in `0.909 s`, `40/40` checks (`ΔV ≤ 9e-9 mm³`), negative control verified |
| [`solidworks-automation-toolkit`](https://github.com/seref-ky/solidworks-automation-toolkit) | 5 Python COM CLI tools (`batch_export`, `sheetmetal_dxf`, `bom_extractor`, `prop_sync`, `dfm_audit`) + 5 ready-to-import VBA `.bas` macros | `30/30` offline `pytest` pass (mock COM harness + local SW type-lib check) |
| [`solidworks-tables-and-materials`](https://github.com/seref-ky/solidworks-tables-and-materials) | SolidWorks `.sldmat` custom material XML library (12 EU/ISO grades), `$CONFIGURATION/$STATE` Design Table `.xlsx`, and Sheet-Metal Gauge/Bend Table generator | `87/87` `pytest` pass (XML schema & `G = E / 2(1+ν)` physics checks) |
| [`dxf-laser-qa-verifier`](https://github.com/seref-ky/dxf-laser-qa-verifier) | Pre-laser DXF QA CLI: open contours, duplicate/overlapping lines, zero-length entities, hole DFM (`d ≥ t`), cut length, pierces, mass + dark blueprint PNG preview | `70/70` `pytest` pass (`SB-180` clean PASS + 4-defect negative control FAIL) |
| [`step-brep-dfm-checker`](https://github.com/seref-ky/step-brep-dfm-checker) | Headless STEP B-Rep & DFM verifier CLI (`FreeCAD/OpenCASCADE`): validity, multi-body interference, molding draft angles, wall-thickness ray sampling, stock size + 3D dark-studio PNG preview | `26/26` `pytest` pass (incl. live headless FreeCAD tests on `IK-120` & zero-draft negative control) |
| [`solidworks-cutlist-and-bom-estimator`](https://github.com/seref-ky/solidworks-cutlist-and-bom-estimator) | SolidWorks Weldment Cut-List VBA macro + 1D 6 m structural bar nesting optimizer (FFD/BFD, kerf, trim, reusable remnants), multi-sheet RFQ `.xlsx` + dark cutting-plan PNG | `35/35` `pytest` pass (`18`-line steel frame packed into `12` bars at `79.11%`, overlength negative control verified) |
| [`strip-layout-nesting-cli`](https://github.com/seref-ky/strip-layout-nesting-cli) | Progressive die strip layout & 180° paired nesting CLI · DXF + dark blueprint PNG | `40/40` `pytest` pass · `-34.8%` estimated scrap on the L-bracket sample |
| [`sheetmetal-mcp-server`](https://github.com/seref-ky/sheetmetal-mcp-server) | Local MCP server (stdio) exposing strip layout, laser DXF QA and STEP DFM checks with path and time limits | `35/35` `pytest` pass over a real stdio client (Windows, Python 3.12) |

---

## Free Browser Engineering Tools (Local Computation, No Upload)

- **6-in-1 Engineering Suite:** Injection clamping force, progressive die tonnage, beam check, sheet-metal bend allowance, ISO 286 fits (`H7/f7…p6`), and SolidWorks VBA Macro Studio → [serefkaya.info/tools/](https://serefkaya.info/tools/)
- **DXF Scrap & Strip Layout Calculator:** Single-row vs paired staggered strip layout, scrap per 1,000 parts, and press class → [serefkaya.info/tools/scrap-calculator/](https://serefkaya.info/tools/scrap-calculator/)
- **Injection Molding Pre-Check (STL):** Clamping force, shot weight, ray-grid undercut scan, and averaged draft check → [serefkaya.info/tools/molding-check/](https://serefkaya.info/tools/molding-check/)
- **STEP + DXF Drawing Check:** Compares 3D model holes, diameters, and radii against DXF callouts and overridden dimensions → [serefkaya.info/tools/drawing-check/](https://serefkaya.info/tools/drawing-check/)
- **ISO 286-2 Fits, Threads & Counterbores:** `1–500 mm` fits, ISO 261/262 tap drills, ISO 273 clearance, DIN 974-1 counterbores, NPT/G tables → [serefkaya.info/tools/thread-tolerance/](https://serefkaya.info/tools/thread-tolerance/)
- **Press Brake, V-Die & Multi-Bend DXF:** Air-bending tonnage, V-die selection, L/U/Z/Hat flat pattern & downloadable R12 DXF → [serefkaya.info/tools/press-brake/](https://serefkaya.info/tools/press-brake/)
- **CNC Milling DFM & Cutting Parameters:** RPM, feed, MRR, power, cutting time, pocket reach & corner-radius checks → [serefkaya.info/tools/cnc-dfm/](https://serefkaya.info/tools/cnc-dfm/)
- **Bolted Joint Preload & Torque (ISO 898-1 / VDI 2230):** `M3–M30`, `4.6–12.9`, tightening torque, clamp force, slip & bearing check → [serefkaya.info/tools/bolted-joint/](https://serefkaya.info/tools/bolted-joint/)
- **Helical Compression Spring Designer (EN 13906-1):** Spring rate, Wahl stress, clash margin, buckling & surge frequency → [serefkaya.info/tools/spring-designer/](https://serefkaya.info/tools/spring-designer/)
- **Shaft, DIN 6885-A Keyway & ISO 281 Bearing Life:** Von Mises shaft sizing, parallel key shear/bearing & `60xx/62xx/63xx` `L10h` → [serefkaya.info/tools/shaft-bearing/](https://serefkaya.info/tools/shaft-bearing/)
- **Fillet Weld Sizing (Eurocode 3 EN 1993-1-8):** Combined `N+V+M+T` directional check (`S235–S460`), throat limits & weld metal mass → [serefkaya.info/tools/weld-sizing/](https://serefkaya.info/tools/weld-sizing/)
- **Tolerance Stack-Up Analyzer (WC / RSS / Cp-Cpk):** Signed multi-link loops, Gaussian DPMO & Pareto variance sensitivity → [serefkaya.info/tools/tolerance-stackup/](https://serefkaya.info/tools/tolerance-stackup/)
- **Hand-Drawn Engineering Drawing Checker:** Finds missing/extra lines, centre lines, and contradictory dimensions in student sheets (no AI needed) → [seref-ky.github.io/drawing-tutor/](https://seref-ky.github.io/drawing-tutor/)

---

## Selected Personal Engineering Studies

*(Personal sample studies, not paid client work)*

- [`IK-120`](https://serefkaya.info/projects/ik120-enclosure/) — Injection-molded ABS enclosure (`32/32` STEP checks, DFM audit, `183k`-node CalculiX 2-case FEA)
- [`SB-180`](https://serefkaya.info/projects/sb180-sheetmetal/) — Heavy-duty S235JR sheet-metal bracket (`30/30` STEP+DXF, A3 ISO 2768-mK drawing, `202k`-node CalculiX compression-only wall contact FEA)
- [`PF-80`](https://serefkaya.info/projects/pf80-batch-cad/) — CSV-to-batch 5-variant bolted flange family (`40/40` STEP QA)
- [`GM-40`](https://serefkaya.info/projects/gm40-gear-stage/) — 2:1 involute spur gear stage (`46/46` checks, `0.000000 mm³` interference across 12 phases, `220k`-node CalculiX tooth-root bending vs Lewis & Hertz)
- [`Side-Core Injection Mold`](https://serefkaya.info/projects/yan-macali-kalip/) — Single-cavity mold with angle-pin side action, 4 ejector pins, 5 cooling channels, and full-cycle interference check
- [`PR-41 Planetary Gear Reducer (4:1)`](https://serefkaya.info/projects/planet-reduktor/) & [`PT-25 Pneumatic Parallel Gripper`](https://serefkaya.info/projects/pnomatik-tutucu/) — Concept assemblies checked for tooth mesh, backlash, stroke clearances, and air passages

---

## Core Stack

- **CAD & Tooling:** SolidWorks (parts, mated assemblies, molds, drawings), FreeCAD 1.1 headless (`freecadcmd`), CadQuery, AutoCAD / Mechanical / MEP (`accoreconsole`)
- **Simulation & QA:** ANSYS Mechanical / MAPDL / Fluent *(personal/academic studies)*, Gmsh (C3D10), CalculiX (`ccx`), PyVista, ReportLab
- **Automation & Standards:** Python 3.12, OpenCASCADE B-Rep checks, `ezdxf`, SolidWorks COM/VBA, ISO 2768 / ISO 286 / DIN 6885 / EN 1993-1-8 / EN 13906-1
