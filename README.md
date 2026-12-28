<p align="center">
  <img src="AnchorMol/assets/anchormol_icon.png" alt="AnchorMol Logo" width="128"/>
</p>

<h1 align="center">AnchorMol — Geometric Anchor Molecular Builder</h1>

<p align="center">
  <strong>A cross-platform 3D computational chemistry desktop application and headless CLI tool for symmetric, anchor-based molecular and nanostructure functionalization.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue.svg" alt="Version 1.0.0"/>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg" alt="Platform Windows | Linux"/>
  <img src="https://img.shields.io/badge/python-3.6%2B-3776AB.svg" alt="Python 3.6+"/>
  <img src="https://img.shields.io/badge/license-GPL--3.0-green.svg" alt="License GPL-3.0"/>
</p>

---

## Overview

**AnchorMol** streamlines the construction of complex functionalized materials—such as ligand-capped metallic nanoparticles (`AuNP`, `AgNP`), functionalized nanotubes (`BNNT`, `CNT`), surfaces, slabs, MOFs, and supramolecular complexes—with **strict geometric precision and chirality preservation**.

Unlike generic molecular editors that assume a single workspace, AnchorMol opens directly in a **dual-viewport split-screen environment** (Host / Structure 1 on the left, Ligand / Structure 2 on the right), allowing you to interactively define 3-point geometric anchors (`Target`, `Opposite`, `Lateral`), multi-atom centroids, SVD plane normals (`N+`/`N-`), and interstructural dihedrals—and then assemble dozens of ligands symmetrically in a single click or reproduce the exact workflow headlessly from the command line.

<p align="center">
  <img src="Gif_AnchorMol_1.gif" alt="AnchorMol Interactive Demo" width="880"/>
  <br/>
  <em>Interactive dual-viewport anchor selection, assembly, and visualization in AnchorMol.</em>
</p>

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 1: Main Dual-Viewport Overview                        -->
<!-- Capture a crisp maximized screenshot showing Structure 1 (e.g., AuNP   -->
<!-- or BNNT) on the left and Structure 2 (e.g., MUA ligand) on the right,  -->
<!-- with the side panels, Ball & Stick / VdW / Stick bars, Radius sliders, -->
<!-- and top toolbar clearly visible. Save as:                              -->
<!--   docs/images/01_dual_viewport_overview.png                            -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/01_dual_viewport_overview.png" alt="AnchorMol Dual-Viewport Interface" width="900"/>
  <br/>
  <em>Figure 1. AnchorMol dual-viewport interface showing independent host (left) and ligand (right) workspaces.</em>
</p>
-->

---

## Table of Contents

- [Key Features](#key-features)
- [Visual Tour & Geometry Guides](#visual-tour--geometry-guides)
- [Installation & Launching](#installation--launching)
  - [Windows (Standalone Executable / Installer)](#windows-standalone-executable--installer)
  - [Linux (Standalone Binary & EGL Note)](#linux-standalone-binary--egl-note)
  - [Running from Python Source](#running-from-python-source)
- [Interactive GUI Workflow](#interactive-gui-workflow)
- [Command-Line Interface (CLI)](#command-line-interface-cli)
- [Input File (`.dat`) Syntax](#input-file-dat-syntax)
- [Mouse & Keyboard Controls](#mouse--keyboard-controls)
- [Preferences & Customization](#preferences--customization)
- [Supported File Formats & Periodic Table Data](#supported-file-formats--periodic-table-data)
- [Running Automated Tests](#running-automated-tests)
- [Citation](#citation)
- [License](#license)

---

## Key Features

### 1. Exact Anchor-Based Molecular Alignment Engine
- **100% Pure Python Scientific Core (`NumPy` + `SciPy`)**: Performs all coordinate transformations in memory with zero temporary files.
- **Strict Chirality Preservation**: Aligns the `Opposite → Target` vectors of Structure 1 and Structure 2 at the exact target distance using proper rigid rotations ($\det R = +1$, including proper $C_2(z)$ 180° orientation)—never mirroring enantiomers.
- **N-Point Centroids with Exact Equidistant Placement**: Specify hollow/bridge/top sites with `(i,j,k,...)` syntax. When a host `Target` is a centroid, AnchorMol computes the exact equidistant anchor point at distance $d$ from every constituent atom.
- **SVD Plane-Normal Anchors (`N+` / `N-`)**: Offset any $\ge 3$-atom centroid by $\pm 1.0\text{ \AA}$ along the best-fit plane normal computed via Singular Value Decomposition (ideal for hollow ring sites on nanotubes, graphene, and metal facets).
- **Incremental Assembly**: Adding new rows and clicking **Build Assembly** mounts only newly added active rows while preserving previously assembled and clash-optimized ligands untouched.

### 2. Dual-Viewport OpenGL 3.3 Core 3D Visualization
- **GPU Color-ID Buffer Picking**: Pixel-accurate single-atom picking right up to the silhouette edge of any Van der Waals sphere, plus occlusion-aware superficial marquee box selection.
- **Ghost Atoms (`G` Key) — Layer-by-Layer Peeling**: Convert outer shell atoms of dense nanoparticles into light, translucent, **click-through** ghost atoms (with customizable opacity and Fresnel rim visibility) to easily pick inner subsurface atoms without visual clutter or severed half-bonds. Full `Ctrl+Z` / `Ctrl+Y` Undo/Redo support.
- **Independent Host & Ligand Styling**: Separate `Ball & Stick | VdW | Stick` toggles and `Radius (0.20x – 1.00x)` sliders for Structure 1 and Structure 2. Structure 2's controls also dynamically style assembled ligands inside Viewport 1 and the `Inter-Dihedrals` ghost preview.
- **Orthographic & Perspective Projection**: Opens in Orthographic projection by default for distortion-free geometric inspection, with one-click switching to Perspective.
- **Logarithmic Cumulative Selection Halos**: Atoms reused across multiple cells or rows grow progressively in halo radius and opacity following a smooth logarithmic curve (`r(k) = r_base * (1 + s * ln k)`), keeping multi-row selections immediately readable even with `Show All Active` enabled.

### 3. Interactive `Inter-Dihedrals` with Live Ghost Preview
- **1-to-1 Synchronization**: Automatically tracks completed Structure 1 anchor rows with editable dihedral syntax (`A.lateral`, `A.target`, `B.target`, `B.lateral`, or explicit `A.i` / `B.j` indices and centroids) and selectable rotation axis (`P2-P3` or `P1-P2`).
- **Pre-Assembly Ghost Preview**: Clicking an unmounted `Inter-Dihedrals` row renders a live, unpickable preview of the ligand anchored at that site with pink/light-blue dihedral planes; typing or adjusting the dihedral angle rotates the ghost ligand in real time before assembly.
- **Post-Assembly Live Editing**: Once mounted, atom index cells lock to real assembled indices while the dihedral angle remains live-editable and synchronized bidirectionally with the Geometry Builder dock.

### 4. GaussView-Style Dockable Geometry Builder & Connectivity Editor
- **Measure & Edit Bonds, Angles, and Dihedrals**: Interactive tables with toggleable 3D overlays (aligned bond labels, green filled angle arcs, dual pink & light-blue dihedral planes + central hinge + arc) supporting atoms, centroids, and clickable purple centroid/normal spheres.
- **Smart Group Movement**: Choose `Fix Start`, `Fix End`, or `Free Both` and `Move/Rotate Atom` vs. `Move/Rotate Group`—automatically using graph traversal for acyclic bonds and perpendicular-plane partitioning for cyclic rings, while isolating mounted ligands from modifying the host structure.
- **Interactive Bond & Atom Editing**: Explicitly **Add Bond** / **Remove Bond** (updating the connectivity graph immediately) and **Delete Atoms** (`Delete` key in viewport) with automatic index remapping across tables, dihedrals, ghost lists, and full Undo/Redo.

### 5. Purely Geometric Steric Clash Optimizer (`Optimize Ligand Distances`)
- **Non-Modal Floating Optimizer Dialog**: Inspect and rotate the 3D scene while tuning Van der Waals clash scale, target separation factor, bond/angle tolerance (default ±20% or ±10%), step limit, and max iterations per cycle, with live progress bar (`cycle / total`).
- **Analytical Dihedral Gradients**: Uses L-BFGS-B optimization with exact analytical Blondel–Karplus dihedral gradients to relieve inter-ligand VdW clashes while strictly freezing Structure 1 and keeping each ligand's anchor distance fixed.
- **Optional `Keep interstructural dihedral`**: Keep the host–ligand dihedral locked (`< 0.1°` drift) or uncheck to allow full rigid + conformational rotation around the anchor point.
- **Live Diagnostics**: Reports VdW clashes before/after, Cycle RMSD, Cumulative RMSD, and optionally highlights the minimal inter-ligand distance pair directly in 3D.

---

## Visual Tour & Geometry Guides

> **Note for Release Assets:** Add the suggested screenshots below to `docs/images/` and uncomment the corresponding `<img>` blocks to showcase each visual feature directly on the repository page.

### Anchor Alignment Arrow & Rotation Guide
When selecting a row (or with `Show All Active` enabled), AnchorMol draws:
- A **black 3D anchor arrow** from `Opposite` through `Target` to the exact placement point of `B.target` (automatically shortened to the exact equidistant point when `Target` is a centroid);
- A **strictly perpendicular dark-blue lateral line** at midpoint height (`Target + d_eff / 2`) with a **3D rotation arc (`↻`)** showing the orientation reference, connected by a **black dashed vertical drop** to the `Lateral` atom/centroid.

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 2: Anchor Arrow + Lateral Line + Rotation Arc         -->
<!-- Close-up of a host structure (e.g., AuNP or BNNT) with a completed row -->
<!-- selected (preferably with a centroid Target so the purple sphere,      -->
<!-- black dashed centroid spokes, black arrow Opposite->Target+Dist,       -->
<!-- perpendicular dark-blue line, 3D rotation arc, and vertical dashed     -->
<!-- line to Lateral are all clearly visible). Save as:                     -->
<!--   docs/images/02_anchor_arrow_rotation_guide.png                       -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/02_anchor_arrow_rotation_guide.png" alt="Anchor Arrow and Rotation Guide" width="760"/>
  <br/>
  <em>Figure 2. 3D geometric anchor guide showing the Opposite &rarr; Target + Distance arrow, perpendicular lateral reference, and rotation arc.</em>
</p>
-->

### Plane-Normal Anchors (`N+` / `N-`)
While holding `Ctrl` on a $\ge 3$-atom centroid, clicking the toolbar **Plane Normal (`⊥`)** button offsets the anchor point by $\pm 1.0\text{ \AA}$ along the SVD plane normal and displays an **orange polygonal plane**, a **3D normal arrow**, and a **right-angle symbol (`∟`)**. Clicking `⊥` again flips seamlessly between `N+` and `N-`.

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 3: Orange Plane + Normal Arrow + Right-Angle Symbol   -->
<!-- Capture while holding Ctrl after clicking the Plane Normal (⊥) button  -->
<!-- on a 6-atom hexagon of BNNT-8,0 or a 3-atom facet of AuNP, showing the -->
<!-- translucent orange polygon bounded by the ring atoms, the rustic 3D    -->
<!-- normal arrow, the right-angle square ∟, and the active ⊥ toolbar icon. -->
<!-- Save as:                                                               -->
<!--   docs/images/03_plane_normal_guide.png                                -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/03_plane_normal_guide.png" alt="SVD Plane Normal Guide" width="760"/>
  <br/>
  <em>Figure 3. Interactive SVD plane-normal definition (<code>N+</code>/<code>N-</code>) showing the bounded polygonal plane, normal arrow, and right-angle symbol.</em>
</p>
-->

### Ghost Atoms (`G`) for Dense Nanostructures
Drag-select outer surface layers and press `G` to convert them into translucent, click-through **ghost atoms** so inner atoms can be selected cleanly as `Opposite` references without occlusion.

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 4: Ghost Atoms on Nanoparticle                        -->
<!-- Capture AuNP.xyz with the front hemisphere converted to Ghost Atoms    -->
<!-- (Key G), clearly showing the light Fresnel-rimmed translucent outer    -->
<!-- shell and crisp opaque interior atoms underneath, plus the Ghost Atoms -->
<!-- list in the side panel. Save as:                                       -->
<!--   docs/images/04_ghost_atoms_nanoparticle.png                          -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/04_ghost_atoms_nanoparticle.png" alt="Ghost Atoms Layer Peeling" width="760"/>
  <br/>
  <em>Figure 4. Layer-by-layer peeling of a metallic nanoparticle using click-through Ghost Atoms (<code>G</code>).</em>
</p>
-->

### `Inter-Dihedrals` Ghost Ligand Preview & Dual Dihedral Planes
Selecting an unmounted row in the **Inter-Dihedrals** tab previews the incoming ligand directly on the host with **pink and light-blue dihedral planes** and live angle rotation before clicking **Build Assembly**.

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 5: Inter-Dihedrals Ghost Preview + Dihedral Planes    -->
<!-- Switch Structure 1 panel to the Inter-Dihedrals tab and click an       -->
<!-- unmounted row so the translucent ghost ligand appears anchored on the  -->
<!-- host with green dihedral halos, pink & light-blue triangular planes,   -->
<!-- dihedral arc, and angle readout label. Save as:                        -->
<!--   docs/images/05_inter_dihedrals_ghost_preview.png                     -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/05_inter_dihedrals_ghost_preview.png" alt="Inter-Dihedrals Ghost Preview" width="820"/>
  <br/>
  <em>Figure 5. Live ghost ligand preview and dual-plane dihedral visualization prior to assembly.</em>
</p>
-->

### Steric Clash Optimizer & Geometry Builder
Relieve severe inter-ligand steric overlaps after high-coverage functionalization while preserving host coordinates, anchor distances, and (optionally) interstructural dihedrals.

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 6: Steric Clash Optimizer (Before vs. After)          -->
<!-- Side-by-side or single screenshot showing a densely functionalized     -->
<!-- structure with the floating "Optimize Ligand Distances" pop-up open    -->
<!-- (showing clash count drop, Cycle/Cumulative RMSD, progress bar, and    -->
<!-- red minimal inter-ligand distance highlight). Save as:                 -->
<!--   docs/images/06_clash_optimizer_dialog.png                            -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/06_clash_optimizer_dialog.png" alt="Steric Clash Optimizer" width="840"/>
  <br/>
  <em>Figure 6. Floating Steric Clash Optimizer dialog with minimal inter-ligand distance highlighting and RMSD tracking.</em>
</p>
-->

<!-- ====================================================================== -->
<!-- IMAGE SUGGESTION 7: GaussView-Style Geometry Builder Dock              -->
<!-- Screenshot showing the bottom Bond / Angle / Dihedral measurement and  -->
<!-- editing dock open with aligned bond label, green filled angle arc,     -->
<!-- pink/light-blue dihedral planes, and Add/Remove Bond controls.         -->
<!-- Save as:                                                               -->
<!--   docs/images/07_geometry_builder_measurements.png                     -->
<!-- ====================================================================== -->
<!--
<p align="center">
  <img src="docs/images/07_geometry_builder_measurements.png" alt="Geometry Measurement and Builder Dock" width="840"/>
  <br/>
  <em>Figure 7. Dockable Geometry Builder displaying aligned bond distances, filled angle arcs, and dihedral planes.</em>
</p>
-->

---

## Installation & Launching

### Windows (Standalone Executable / Installer)
1. Download the latest Windows release (`AnchorMol.exe` or `AnchorMol-Setup-1.0.0.exe`) from the [**Releases**](../../releases) page.
2. **Option A (Installer):** Run `AnchorMol-Setup-1.0.0.exe` to automatically install AnchorMol with Start Menu shortcut, Windows Search integration, `.xyz`/`.pdb`/`.mol`/`.mol2` *"Open with"* registration, and optional `PATH` CLI integration.
3. **Option B (Portable `.exe`):** Double-click `AnchorMol.exe` directly—no Python installation required.
   - To open files via Windows Explorer, right-click any `.xyz` file → **Open with** → select `AnchorMol.exe`.

### Linux (Standalone Binary & EGL Note)
1. Download the latest Linux binary (`anchormol`) from the [**Releases**](../../releases) page and make it executable:
   ```bash
   chmod +x anchormol
   ./anchormol
   ```
2. **Note for older Linux / Mesa / X11 systems using EGL contexts:**
   If your Linux system uses Qt's `xcb_egl` OpenGL backend (common on older distributions or certain GPU driver setups), launch with matching EGL environment variables so PyOpenGL queries the EGL context instead of GLX:
   ```bash
   PYOPENGL_PLATFORM=egl QT_QPA_PLATFORM=xcb QT_XCB_GL_INTEGRATION=xcb_egl ./anchormol
   ```

### Running from Python Source
Requirements: **Python 3.6+**, `numpy`, `scipy`, `PySide6`, `PyOpenGL` (OpenGL 3.3 Core capable GPU/driver).

```bash
pip install -r requirements.txt
# Optional editable install (registers the `anchormol` CLI command):
pip install -e .

# Launch empty split-screen GUI
python anchormol.py

# Launch GUI with 1 or 2 structures preloaded
python anchormol.py host.xyz
python anchormol.py host.xyz ligand.xyz
```

---

## Interactive GUI Workflow

1. **Load Structures**: Use `File → Open Structure 1 (Host)` and `File → Open Structure 2 (Ligand)` (or pass filenames via CLI / *"Open with"*).
2. **Define Anchor Points (`Point Selection`)**:
   - Follow the color-coded HUD below each structure title (**TARGET** in blue → **OPPOSITE** in green → **LATERAL** in brown).
   - **Single atom:** Left-click an atom to fill the active cell and advance automatically.
   - **Centroid `(i,j,k,...)`:** Hold **`Ctrl`** while clicking multiple atoms; release **`Ctrl`** to commit the centroid and advance.
   - **Plane Normal `N+(...)` / `N-(...)`:** While still holding **`Ctrl`** on a $\ge 3$-atom centroid, click the toolbar **`⊥`** button (click again to flip `+` ↔ `-`), then release **`Ctrl`**.
   - **Set Target Distance**: Edit the `Dist` column (Å) in Structure 1 (defaults to `2.50 Å` and carries forward to new rows).
   - **Multi-site functionalization**: Each active row in Structure 1 places one ligand copy. Structure 2 uses a single global anchor row by default, or expands 1-to-1 when you add a 2nd row.
3. **Preview & Adjust Dihedrals (`Inter-Dihedrals`)**:
   - Switch Structure 1's side panel to **Inter-Dihedrals**, click any row to inspect the live ghost ligand preview, customize `P1..P4` or rotation axis (`P2-P3` / `P1-P2`), and dial in the exact dihedral angle.
4. **Assemble**: Click **Build Assembly** (blue toolbar button).
5. **Relieve Steric Clashes *(optional, $\ge 2$ ligands)***: Click **Optimize Ligand Distances**, choose whether to keep the interstructural dihedral locked, and run one or more optimization cycles.
6. **Inspect & Export**: Fine-tune internal coordinates with the Bond / Angle / Dihedral tools if needed, then export via `File → Save Assembled Structure` (`.xyz`, `.pdb`, `.mol`, `.mol2`) and save reusable `.dat` inputs via **Save Input**.

---

## Command-Line Interface (CLI)

AnchorMol preserves 100% compatibility with headless batch workflows and legacy input flags:

```bash
# GUI launch modes
anchormol                                     # Empty split-screen GUI
anchormol host.xyz                            # GUI with Structure 1 loaded
anchormol host.xyz ligand.xyz                 # GUI with both structures loaded

# Headless batch assembly
anchormol -ref host.xyz -lig ligand.xyz -im input_host.dat -il input_ligand.dat

# With explicit per-row dihedrals, custom output path, and 3 clash-optimization cycles
anchormol -ref AuNP.xyz -lig MUA.xyz \
          -im input_host.dat -il input_ligand.dat -id input_dihedrals.dat \
          --optimize-clashes 3 -o AuNP_MUA_assembled.xyz -v
```

| Flag | Description |
| :--- | :--- |
| `-ref`, `--reference` | Structure 1 (host/material) coordinate file (`.xyz`, `.pdb`, `.mol`, `.mol2`). |
| `-lig`, `--ligand` | Structure 2 (ligand/guest) coordinate file. |
| `-im`, `--input-material` | Structure 1 anchor definitions file (`.dat`). |
| `-il`, `--input-ligand` | Structure 2 anchor definitions file (`.dat`). |
| `-id`, `--input-dihedrals` | Optional per-row interstructural dihedral file (`.dat`). |
| `-o`, `--output` | Output coordinate file path (default: `<ref>-<lig>-FINAL-realigned.xyz`). |
| `--optimize-clashes N` | Run `N` geometric steric clash relief cycles after assembly. |
| `-v`, `--verbose` | Print detailed assembly and clash-optimization logs. |
| `--version` | Show AnchorMol version and exit. |

---

## Input File (`.dat`) Syntax

All atom indices are **1-based**. Prefix any row with `#` to keep it saved in the file while marking it **inactive** (`On` toggle unchecked in GUI, skipped in CLI).

### Structure 1 (`input_host.dat`)
```text
# Target       Opposite   Lateral   Distance(Angstrom)
(1,2,3)        14         5         2.50
N+(10,11,12)   22         13        2.35
# 8            15         9         2.50   <- inactive row
```

### Structure 2 (`input_ligand.dat`)
```text
# Target   Opposite   Lateral   [Optional legacy default dihedral]
1          2          3         0.0
```
*(A single row applies globally to all Structure 1 sites; multiple rows map 1-to-1 with Structure 1 rows.)*

### Interstructural Dihedrals (`input_dihedrals.dat`, optional)
```text
# P1         P2        P3        P4         Angle(deg)   Axis(P2-P3|P1-P2)
A.lateral    A.target  B.target  B.lateral  60.0         P2-P3
A.5          A.(1,2)   B.1       B.4        180.0        P2-P3
```

---

## Mouse & Keyboard Controls

All mouse and keyboard bindings can be customized in **`Edit → Preferences → Controls`**.

| Input | Default Action |
| :--- | :--- |
| **Left Click** | Pick atom (or visible centroid/normal in Measurement Tools) |
| **Hold `Ctrl` + Left Click** | Accumulate multiple atoms into a centroid `(i,j,k,...)`; release `Ctrl` to advance |
| **Left Drag** | Occlusion-aware superficial box selection |
| **Right Drag** | Rotate 3D structure |
| **Shift + Right Drag** | Translate (pan) 3D view |
| **Ctrl + Right Drag** | Rotate 3D structure |
| **Shift + Left Drag** | Rotate 3D structure |
| **Middle Drag / Middle Click** | Translate / Reset camera |
| **Mouse Wheel** | Zoom in / out |
| **Arrow Keys** | Rotate structure |
| **`Ctrl` + Arrow Keys** | Translate structure |
| **`Shift` + Arrow Keys** | Zoom in / out |
| **`G`** | Turn selected atom(s) into click-through Ghost Atoms |
| **`Delete`** | Delete selected atom(s) in viewport, or clear active cell in tables |
| **`Enter`** | Confirm completed row (during focus review) and advance to next row |
| **`Ctrl+Z` / `Ctrl+Y`** | Undo / Redo (step-by-step selections, ghosts, atom deletions, bonds, builds, optimizations) |

---

## Preferences & Customization

Open **`Edit → Preferences`** to customize every visual and interactive aspect with **real-time live preview** (and instant revert on `Cancel`):
- **Appearance:** Background color (white default), Orthographic / Perspective projection, global font sizes (UI/menus, tables/lists, 3D measurement labels), independent opacity & Fresnel rim sliders for **Ghost Atoms (`G`)**, **Row Selection Dimming**, and **Inter-Dihedral Ghost Preview**, measurement plane colors, and persistent vs. transient plane-normal toggle.
- **Halos & Guides:** Atom selection halo color/opacity/radius, **Multi-Selection Halo Growth (log)** rate, centroid halo & core colors, anchor arrow and lateral guide color/thickness, and per-tool measurement halo colors & radius.
- **Controls:** Full remapping of mouse drags, middle-click, arrow keys, and ghost shortcut.
- **Element Colors:** Full 118-element Avogadro CPK color customization with one-click reset.

Preferences are automatically saved to:
- **Windows:** `%APPDATA%\.anchormol\preferences.json`
- **Linux / macOS:** `~/.anchormol/preferences.json`

---

## Supported File Formats & Periodic Table Data

- **Coordinate Formats (Read & Write):** `.xyz`, `.pdb`, `.mol` / `.sdf` (MDL V2000), `.mol2` (Tripos Sybyl).
- **Connectivity:** Uses explicit bond records when present (`.mol`, `.mol2`, `.pdb` `CONECT`) with automatic covalent-radius bond perception as fallback, while preventing artificial inter-ligand bonds across assembled ligands.
- **Complete Periodic Table (`Z = 1..118`):** Literature Van der Waals radii (Bondi / Mantina / Alvarez), Cordero/Avogadro covalent radii, and standard Avogadro CPK element colors.

---

## Running Automated Tests

```bash
python -m unittest discover -s tests -v
```

---

## Citation

If you use **AnchorMol** in your research, please cite it using the metadata in [`CITATION.cff`](CITATION.cff) (or via GitHub's **"Cite this repository"** button):

```bibtex
@software{silva_anchormol_2026,
  author  = {da Silva, Caio Vinicius C. R.},
  title   = {AnchorMol: Geometric Anchor Molecular Builder},
  version = {1.0.0},
  year    = {2026},
  license = {GPL-3.0-or-later}
}
```

---

## License

AnchorMol is distributed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [`LICENSE`](LICENSE) file for full details.

> *Note: If distributing pre-release closed-source beta binaries without source code, replace the GPL-3.0 `LICENSE` in the binary-only distribution repository with a binary beta license until the source code is published publicly.*
