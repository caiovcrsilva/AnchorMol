# Tutorial 1: Symmetric Functionalization of a Gold Nanoparticle ($\text{Au}_{201}$ + MUA)

**Level:** Beginner → Intermediate &nbsp;|&nbsp; **Estimated Time:** 15–20 minutes  
**Files in this folder:**
- [`AuNP.xyz`](AuNP.xyz) — 201-atom truncated-octahedral gold nanoparticle ($\text{Au}_{201}$)
- [`MUA.xyz`](MUA.xyz) — 35-atom 11-mercaptoundecanoic acid ligand ($\text{S-(CH}_2\text{)}_{10}\text{-COOH}$)
- [`input_host_AuNP.dat`](input_host_AuNP.dat) — Verified 6-site symmetric 3-fold hollow anchor deck
- [`input_ligand_MUA.dat`](input_ligand_MUA.dat) — Verified MUA sulfur anchor definition
- [`input_dihedrals_AuNP_MUA.dat`](input_dihedrals_AuNP_MUA.dat) — Verified 6-row interstructural dihedral deck

<p align="center">
  <img src="../../Gif_NP_MUA.gif" alt="AuNP + MUA Functionalization Demo" width="840"/>
  <br/>
  <em>Overview of symmetric nanoparticle functionalization and inspection in AnchorMol.</em>
</p>

---

## Learning Objectives

By the end of this tutorial, you will know how to:
1. Load a host nanoparticle and an organic ligand into AnchorMol's dual-viewport workspace and style them independently.
2. Peel away outer metallic surface atoms using click-through **Ghost Atoms (`G`)** to reach buried subsurface reference atoms cleanly.
3. Define 3-fold hollow **Centroids (`Ctrl`)** and verify exact equidistant contact geometry via 3D anchor arrows.
4. Preview and adjust ligand orientation live in **Inter-Dihedrals** before assembly.
5. Assemble all ligands symmetrically and relieve steric crowding with the **Steric Clash Optimizer**.

---

## Step 1: Launch AnchorMol with Both Structures

Launch AnchorMol directly with `AuNP.xyz` (Structure 1 / Host) and `MUA.xyz` (Structure 2 / Ligand):

```bash
# Windows / Linux binary (or replace with: python ../../anchormol.py)
AnchorMol AuNP.xyz MUA.xyz
```

*(Alternatively, launch AnchorMol empty and use `File → Open Structure 1 (Host)` and `File → Open Structure 2 (Ligand)`.)*

<p align="center">
  <img src="../../docs/images/01_dual_viewport_overview.png" alt="Dual-Viewport Layout" width="860"/>
  <br/>
  <em>Structure 1 (Host, left) and Structure 2 (Ligand, right) with independent representation and Radius controls.</em>
</p>

### Style Host and Ligand Independently
- Above the **Structure 1 (A)** table (left), try clicking **`VdW`** or **`Ball & Stick`** and adjusting the **Structure 1 `Radius`** slider (`0.20x – 1.00x`).
- Above the **Structure 2 (B)** table (right), select **`Ball & Stick`** (or **`Stick`**). Notice that Structure 2's style and `Radius` slider will also control every mounted MUA ligand inside Viewport 1 after assembly!

---

## Step 2: Peel Outer Surface Atoms Using Ghost Atoms (`G`)

In `AuNP.xyz`, our goal is to anchor each MUA sulfur atom (`S1`) onto a **3-fold hollow site** `(i, j, k)` on the outer Au(111) facet, using the **3-atom subsurface triangle** directly beneath it as the `Opposite` anchor so the alignment vector points strictly outward along the facet normal.

Because the outer gold layer occludes the interior atoms:
1. Rotate **Viewport 1** (Right Drag) to face an Au(111) facet clearly.
2. **Left-Drag** a selection box over the outer surface atoms obscuring the interior layer. Because AnchorMol uses GPU Z-buffer picking, **only the front-most visible surface atoms** are selected—never buried interior atoms!
3. Press **`G`** (or click **Ghost** in the bottom-left `Ghost Atoms (G)` box).

<p align="center">
  <img src="../../docs/images/04_ghost_atoms_nanoparticle.png" alt="Ghost Atoms Layer Peeling on AuNP" width="760"/>
  <br/>
  <em>Outer gold atoms turned into click-through translucent Ghost Atoms (<code>G</code>), exposing the subsurface layer cleanly.</em>
</p>

> **Tip:** Ghost atoms are excluded from the GPU picking buffer—your clicks pass straight through them to interior atoms underneath! When finished, click **All** in the `Ghost Atoms (G)` box (or press `Ctrl+Z`) to restore them instantly.

---

## Step 3: Define the Anchor Points on Structure 1 ($\text{Au}_{201}$)

Follow the color-coded HUD directly under the Structure 1 title (**TARGET** in blue → **OPPOSITE** in green → **LATERAL** in brown):

1. **Select `TARGET` (3-fold hollow centroid):**
   - Hold **`Ctrl`** and left-click atoms **`11`**, **`13`**, and **`12`** on the outer Au(111) facet.
   - **Release `Ctrl`**: the cell fills with `(11,13,12)`, a purple centroid sphere with black dashed spokes appears, and the cursor automatically advances to **`OPPOSITE`**.
2. **Select `OPPOSITE` (subsurface 3-atom centroid):**
   - *(Tip: ghost the outer atoms if needed, or type directly into the cell.)* Hold **`Ctrl`** and click subsurface atoms **`92`**, **`94`**, and **`93`**, then **release `Ctrl`** to commit `(92,94,93)` and advance to **`LATERAL`**.
3. **Select `LATERAL` (shared orientation reference):**
   - Click atom **`69`** (single atom, no `Ctrl` needed).
   - Notice the **Distance** column defaults to **`2.50 Å`** (you can edit it to any target Au–S distance, e.g. `2.40 Å` or `2.50 Å`).
4. **Inspect the 3D Anchor Guide:**
   - Because all 3 points are now complete, AnchorMol dims unselected atoms for visual verification and draws:
     - The **black 3D arrow** from `Opposite` through `Target` ending at the **exact equidistant point** at distance `2.50 Å` from all 3 gold atoms `11`, `12`, and `13`;
     - The **perpendicular dark-blue lateral line** + **3D rotation arc (`↻`)** at midpoint height (`Target + d_eff / 2`) with a vertical dashed drop to atom `69`.

<p align="center">
  <img src="../../docs/images/02_anchor_arrow_rotation_guide.png" alt="3D Anchor Arrow and Rotation Guide" width="760"/>
  <br/>
  <em>3D anchor alignment guide: black arrow ending at the exact equidistant contact point, perpendicular dark-blue lateral line, and 3D rotation arc.</em>
</p>

5. Press **`Enter`** (or click blank table space) to confirm Row 1 and create Row 2.
6. **Check `Show All Active`** (inline with `+` and `-`) to view all active site arrows simultaneously without dimming! Notice that atoms reused across multiple rows (such as shared lateral atom `69`) automatically grow logarithmically in halo radius and opacity so repeated references stand out immediately.

> **Shortcut:** To load all 6 symmetric hollow sites immediately instead of clicking each one manually, click **`Load Input`** in the top toolbar and select [`input_host_AuNP.dat`](input_host_AuNP.dat), [`input_ligand_MUA.dat`](input_ligand_MUA.dat), and [`input_dihedrals_AuNP_MUA.dat`](input_dihedrals_AuNP_MUA.dat).

---

## Step 4: Define the Ligand Anchor on Structure 2 (MUA)

In **Viewport 2 (Structure 2 — MUA)**, we only need **1 single row**—AnchorMol automatically applies it to all 6 host rows in Structure 1:

1. **TARGET:** Click atom **`1`** (the terminal sulfur **`S`** that binds to gold).
2. **OPPOSITE:** Click atom **`5`** (carbon along the alkyl chain backbone so `Opposite → Target` points along the chain toward sulfur).
3. **LATERAL:** Click atom **`2`** (the α-carbon bonded to sulfur, defining the ligand rotation plane).

Verify your table matches [`input_ligand_MUA.dat`](input_ligand_MUA.dat):

| On | Target | Opp | Lat |
| :---: | :---: | :---: | :---: |
| ☑ | `1` | `5` | `2` |

---

## Step 5: Preview Orientation in `Inter-Dihedrals`

1. At the top of the **Structure 1 (A)** panel, switch from **`Point Selection`** to **`Inter-Dihedrals`**.
2. Notice that all 6 completed rows from Structure 1 are automatically populated with:
   `A.lateral | A.target | B.target | B.lateral | 0.00° | P2-P3`.
3. Click **Row 1**: a **translucent ghost preview of MUA** immediately appears anchored on the $\text{Au}_{201}$ facet, accompanied by green dihedral halos and **pink / light-blue triangular dihedral planes**.
4. Try changing the **Angle** value (e.g., from `0.0` to `60.0` or `180.0`) and watch the ghost ligand rotate live around the Au–S axis before anything is mounted!

<p align="center">
  <img src="../../docs/images/05_inter_dihedrals_ghost_preview.png" alt="Inter-Dihedrals Ghost Ligand Preview" width="800"/>
  <br/>
  <em>Live ghost ligand preview and dual pink/light-blue dihedral planes prior to clicking Build Assembly.</em>
</p>

---

## Step 6: Build Assembly & Relieve Steric Clashes

1. Click **`Build Assembly`** (blue button in the top toolbar). All 6 MUA ligands are mounted symmetrically onto $\text{Au}_{201}$ (`201 + 6 × 35 = 411` total atoms), strictly preserving chirality ($\det R = +1$) and leaving $\text{Au}_{201}$ coordinates invariant to machine precision.
2. *(Optional — especially powerful when adding 20–60+ ligands)* Click **`Optimize Ligand Distances`** (green toolbar button) to open the non-modal **Steric Clash Optimizer** pop-up:
   - Leave **`Keep interstructural dihedral`** checked to lock both the Au–S distance and interstructural dihedral (`< 0.1°` drift), or uncheck it to allow full torsional/rotational freedom around the sulfur anchor.
   - Leave **`Show minimal inter-ligand distance`** checked to highlight the closest pair of atoms between neighboring ligands in red directly in 3D.
   - Click **`Run Optimization Cycle`** and observe the live progress bar, clash reduction, minimal inter-ligand distance, Cycle RMSD, and Cumulative RMSD.

<p align="center">
  <img src="../../docs/images/06_clash_optimizer_dialog.png" alt="Steric Clash Optimizer Pop-Up" width="800"/>
  <br/>
  <em>Non-modal Steric Clash Optimizer dialog tracking clash elimination, minimal inter-ligand distance, and RMSD.</em>
</p>

---

## Step 7: Export Structure and Reusable Input Decks

- Save the assembled nanoparticle: **`File → Save Assembled Structure`** (choose `.xyz`, `.pdb`, `.mol`, or `.mol2`).
- Save your anchor definitions for future reproducibility or CLI batch runs: click **`Save Input`** in the top toolbar.

---

<p align="center">
  <a href="../README.md">&larr; Back to Tutorial Index</a> &nbsp;|&nbsp;
  <a href="../02_BNNT_SVD_Plane_Normals/README.md"><strong>Next: Tutorial 2 — Curved Nanotube Functionalization (SVD Plane Normals) &rarr;</strong></a>
</p>
