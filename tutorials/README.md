<p align="center">
  <img src="../assets/anchormol_icon.png" alt="AnchorMol Logo" width="96"/>
</p>

<h1 align="center">AnchorMol Tutorials</h1>

<p align="center">
  <strong>Hands-on, step-by-step computational chemistry tutorials with ready-to-run molecular structures and anchor input decks.</strong>
</p>

<p align="center">
  <img src="../docs/images/01_dual_viewport_overview.png" alt="AnchorMol Dual-Viewport Interface" width="880"/>
</p>

---

## Welcome

These tutorials follow a hands-on, workflow-oriented format (inspired by the classic GROMACS tutorials) designed to take you from opening **AnchorMol** for the first time to constructing high-coverage functionalized nanoparticles, curved nanotubes, covalent molecular conjugates, and automated command-line pipelines.

Every tutorial folder contains all required coordinate files (`.xyz`) and verified reference input decks (`.dat`) so you can follow along interactively in the GUI or reproduce every assembly identically from the terminal.

---

## Tutorial Roadmap

| # | Tutorial | System | Key Skills Covered | Level | Est. Time |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | [**Gold Nanoparticle Functionalization**](01_AuNP_MUA_Functionalization/README.md) | $\text{Au}_{201}$ + MUA (`35` atoms/ligand) | Dual-viewport navigation, **Ghost Atoms (`G`)** layer peeling, 3-fold hollow **Centroids (`Ctrl`)**, 3D anchor arrows, `Show All Active`, `Inter-Dihedrals` ghost preview, and **Steric Clash Optimization** | Beginner → Intermediate | 15–20 min |
| **2** | [**Preparing a Molecular Adsorption Complex on a Curved Nanotube (`(8,0)-BNNT` + Chlorothalonil) via SVD Plane Normals**](02_BNNT_SVD_Plane_Normals/README.md) | `(8,0)-BNNT` (`368` atoms) + Chlorothalonil (`14` atoms) | 6-atom hexagonal ring centroids, **SVD Plane Normals (`N+`/`N-`)**, orange normal polygon guide, parallel $\pi$–$\pi$ stacking, and live dihedral alignment (`0°` vs. `90°`) | Intermediate | 10–15 min |
<!-- | **3** | [**Molecule–Molecule Coupling, Geometry Builder & Janus Nanoparticles**](03_Molecule_Coupling_and_Builder/README.md) | MUA + Chlorothalonil (and dual-ligand Janus workflow) | Covalent fragment coupling, **Delete Atoms (`Delete`)**, **GaussView-style Bond/Angle/Dihedral Builder**, **Add/Remove Bond** connectivity editing, and multi-stage Janus functionalization | Intermediate | 10–15 min |
| **4** | [**Reproducible Headless CLI & Batch Automation**](04_Headless_CLI_Batch_Workflows/README.md) | $\text{Au}_{201}$–MUA & BNNT–CLT decks | Headless CLI flags (`-ref`, `-lig`, `-im`, `-il`, `-id`), automated clash relief (`--optimize-clashes`), multi-format export (`.xyz`/`.pdb`/`.mol`/`.mol2`), and Bash/PowerShell dihedral sweeps | Intermediate → Advanced | 10 min |
-->
---

## Prerequisites

- **AnchorMol** installed or downloaded from the [**Releases**](../releases) page (Windows `.exe` or Linux binary) — or running from Python source (`python anchormol.py`).
- **Linux note:** On Debian/Ubuntu/Mint, ensure system OpenGL libraries are installed (`sudo apt install -y libopengl0 libgl1`). On Wayland or older EGL-based Linux systems, see the launch notes in the main [README](../README.md#linux-standalone-binary--opengl-notes).
- Download or clone the tutorial files directly from each tutorial folder above.

---

## Quick Reference: Core GUI Controls

| Action | Default Input |
| :--- | :--- |
| Pick atom / deselect active cell atom | **Left Click** |
| Build multi-atom centroid `(i,j,k,...)` | **Hold `Ctrl` + Left Click** *(release `Ctrl` to advance)* |
| Offset centroid along SVD plane normal (`N+`/`N-`) | **Hold `Ctrl` + click toolbar `⊥`** *(click again to flip `+` ↔ `-`)* |
| Superficial box selection (surface atoms only) | **Left Drag** |
| Rotate 3D view | **Right Drag** *(or Arrow keys)* |
| Translate (pan) 3D view | **Shift + Right Drag** *(or `Ctrl` + Arrow keys)* |
| Zoom in / out | **Mouse Wheel** *(or `Shift` + Arrow keys)* |
| Turn selected atom(s) into click-through Ghost Atoms | **`G`** |
| Delete selected atom(s) in viewport / clear table cell | **`Delete`** |
| Undo / Redo | **`Ctrl+Z` / `Ctrl+Y`** |

---

<p align="center">
  <strong>Ready to start?</strong> Jump into <a href="01_AuNP_MUA_Functionalization/README.md"><strong>Tutorial 1: Gold Nanoparticle Functionalization &rarr;</strong></a>
</p>
