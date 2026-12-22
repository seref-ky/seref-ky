# Şeref Kaya

**Mechanical Engineer · CAD Automation, Mold DFM, Headless FEA & AI Engineering Evaluation**  
Istanbul, Türkiye (UTC+3) · Open to remote engineering, CAD/FEA automation & AI eval contracts

[Portfolio & Live 3D Showcase](https://serefkaya.info/) · [6-in-1 Engineering Tools & SW Macro Studio](https://serefkaya.info/tools/) · [LinkedIn](https://www.linkedin.com/in/seref-kaya) · `seref_kya@hotmail.com`

---

## 9 Open-Source Engineering Repositories (MIT)

**331 passing pytest tests**, including property-based tests (Hypothesis)

All software tools below are open-source and commercial-safe. SolidWorks automation scripts and table generators run inside your own licensed SolidWorks installation; FreeCAD/Gmsh/CalculiX pipelines run completely headless with zero commercial CAD/FEA licenses.

| Repository | Focus | Verification |
|---|---|---|
| [`calculix-headless-fea`](https://github.com/seref-ky/calculix-headless-fea) | Headless linear-static FEA pipeline: `STEP → Gmsh C3D10 → CalculiX 2.22 → PyVista → ReportLab PDF` | Analytical + ANSYS MAPDL displacement match (`0.00%` diff), equilibrium `< 0.001%` |
| [`freecad-batch-pipeline`](https://github.com/seref-ky/freecad-batch-pipeline) | CSV-to-batch parametric CAD generator (`STEP/STL/FCStd`) + automated OpenCASCADE B-Rep QA | 5/5 flange family in `0.909 s`, `40/40` checks (`ΔV ≤ 9e-9 mm³`), negative control verified |
| [`solidworks-automation-toolkit`](https://github.com/seref-ky/solidworks-automation-toolkit) | 5 Python COM CLI tools (`batch_export`, `sheetmetal_dxf`, `bom_extractor`, `prop_sync`, `dfm_audit`) + 5 ready-to-import VBA `.bas` macros | `30/30` offline `pytest` pass (mock COM harness + local SW type-lib check) |
| [`solidworks-tables-and-materials`](https://github.com/seref-ky/solidworks-tables-and-materials) | SolidWorks `.sldmat` custom material XML library (12 EU/ISO grades), `$CONFIGURATION/$STATE` Design Table `.xlsx`, and Sheet-Metal Gauge/Bend Table generator | `87/87` `pytest` pass (XML schema & `G = E / 2(1+ν)` physics checks) |
| [`dxf-laser-qa-verifier`](https://github.com/seref-ky/dxf-laser-qa-verifier) | Pre-laser DXF QA CLI: open contours, duplicate/overlapping lines, zero-length entities, hole DFM (`d ≥ t`), cut length, pierces, mass + dark blueprint PNG preview | `70/70` `pytest` pass (`SB-180` clean PASS + 4-defect negative control FAIL) |
| [`step-brep-dfm-checker`](https://github.com/seref-ky/step-brep-dfm-checker) | Headless STEP B-Rep & DFM verifier CLI (`FreeCAD/OpenCASCADE`): validity, multi-body interference, molding draft angles, wall-thickness ray sampling, stock size + 3D dark-studio PNG preview | `26/26` `pytest` pass (incl. live headless FreeCAD tests on `IK-120` & zero-draft negative control) |
| [`solidworks-cutlist-and-bom-estimator`](https://github.com/seref-ky/solidworks-cutlist-and-bom-estimator) | SolidWorks Weldment Cut-List VBA macro + 1D 6 m structural bar nesting optimizer (FFD/BFD, kerf, trim, reusable remnants), multi-sheet RFQ `.xlsx` + dark cutting-plan PNG | `35/35` `pytest` pass (`18`-line steel frame packed into `12` bars at `79.11%`, overlength negative control verified) |
| [`strip-layout-nesting-cli`](https://github.com/seref-ky/strip-layout-nesting-cli) | Progressive die strip layout & 180° paired nesting CLI · DXF + dark blueprint PNG | `40/40` `pytest` pass · `-34.8%` estimated scrap on the L-bracket sample |
| [`sheetmetal-mcp-server`](https://github.com/seref-ky/sheetmetal-mcp-server) | Local MCP server (stdio) that lets AI assistants call the strip layout, laser DXF QA and STEP DFM tools with path and time limits | `35/35` `pytest` pass over a real stdio client (Windows, Python 3.12) |

---

## Selected Engineering Studies & Live Tools

- **CADBench (AI + CAD Evals):** 25 headless FreeCAD benchmark tasks graded deterministically on B-Rep validity, analytical volume, `isInside` feature probes, helix-pitch periodicity, gear interference, and phase-masked Monte Carlo IoU → [Write-up & 2-page PDF](https://serefkaya.info/projects/cadbench/)
- **6-in-1 Browser Engineering Suite (`/tools/`):** Injection clamping force, progressive die tonnage, beam check, sheet-metal bend allowance, ISO 286 fits (`H7/f7…p6`), and an interactive **SolidWorks VBA Macro & K-Factor Table Studio** → [Open Tools](https://serefkaya.info/tools/)
- **Commercial-Free CAD / DFM / FEA Sample Deliverables** *(personal engineering studies, not client work)*:
  - [`IK-120`](https://serefkaya.info/projects/ik120-enclosure/) — Injection-molded ABS enclosure (`32/32` STEP checks, DFM audit, `183k`-node CalculiX 2-case FEA)
  - [`SB-180`](https://serefkaya.info/projects/sb180-sheetmetal/) — Heavy-duty S235JR sheet-metal bracket (`30/30` STEP+DXF, A3 ISO 2768-mK drawing, `202k`-node CalculiX compression-only wall contact FEA)
  - [`PF-80`](https://serefkaya.info/projects/pf80-batch-cad/) — CSV-to-batch 5-variant bolted flange family (`40/40` STEP QA)
  - [`GM-40`](https://serefkaya.info/projects/gm40-gear-stage/) — 2:1 involute spur gear stage (`46/46` checks, `0.000000 mm³` interference across 12 phases, `220k`-node CalculiX tooth-root bending vs Lewis & Hertz)

---

## Core Stack

- **CAD & Automation:** FreeCAD 1.1 headless (`freecadcmd`), OpenCASCADE B-Rep, Python 3.12, `ezdxf`, SolidWorks API (COM/VBA), AutoCAD (`accoreconsole` / AutoLISP)
- **Simulation & QA:** Gmsh (C3D10), CalculiX (`ccx`), PyVista, ReportLab, ANSYS MAPDL / Fluent *(personal/academic studies)*
- **AI Evaluation:** Deterministic geometry verifiers, rubric engineering, failure-mode auditing (`CADBench`)
