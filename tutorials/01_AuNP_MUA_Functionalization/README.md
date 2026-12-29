# Tutorial 1: Symmetric Functionalization of a Gold Nanoparticle ($\text{Au}_{201}$ + MUA)

**Level:** Beginner → Intermediate &nbsp;|&nbsp; **Estimated Time:** 15–20 minutes  
**Files in this folder:**
- [`AuNP.xyz`](AuNP.xyz) — 201-atom truncated-octahedral gold nanoparticle ($\text{Au}_{201}$)
- [`MUA.xyz`](MUA.xyz) — 35-atom 11-mercaptoundecanoic acid ligand ($\mathrm{S\text{-}(CH_2)_{10}\text{-}COOH}$)
- [`input_host_AuNP.dat`](input_host_AuNP.dat) — Verified 6-site symmetric 3-fold hollow anchor deck
- [`input_ligand_MUA.dat`](input_ligand_MUA.dat) — Verified MUA sulfur anchor definition
- [`input_dihedrals_AuNP_MUA.dat`](input_dihedrals_AuNP_MUA.dat) — Verified 6-row interstructural dihedral deck

<p align="center">
  <img src="../../docs/images/T.01.NP+MUA.png" alt="AuNP + MUA Final Result Overview" width="760"/>
  <br/>
  <em>Overview of the final symmetrically functionalized Au<sub>201</sub>–MUA nanoparticle built in this tutorial.</em>
</p>

---

## Learning Objectives

By the end of this tutorial, you will know how to:
1. Define a reusable 3-point geometric anchor on a ligand (Structure 2).
2. Peel away outer metallic surface atoms using click-through **Ghost Atoms (`G`)** to expose buried subsurface atoms cleanly.
3. Select 3-fold hollow **Centroids (`Ctrl`)** on $\text{Au}_{201}$, inspect the automatic row-focus review guides, and confirm rows with **`Enter`**.
4. Assemble all ligands symmetrically with **`Build Assembly`** and restore ghost atoms back to their solid representation.
5. Switch to **VdW** visualization using per-structure representation controls and relieve inter-ligand crowding with **`Optimize Ligand Distances`**.

---

## Step 1: Launch AnchorMol with Both Structures

Launch AnchorMol directly with `AuNP.xyz` (Structure 1 / Host, left) and `MUA.xyz` (Structure 2 / Ligand, right). Both structures open by default in **Ball & Stick** mode:

```bash
# Windows / Linux binary (or replace with: python ../../anchormol.py)
AnchorMol AuNP.xyz MUA.xyz
```

*(Alternatively, launch AnchorMol empty and use `File → Open Structure 1 (Host)` and `File → Open Structure 2 (Ligand)`.)*

---

## Step 2: Define the Ligand Anchor on Structure 2 (MUA)

Start on **Viewport 2 (Structure 2 — MUA)** by defining the ligand's contact frame. You only need **1 single row**—AnchorMol automatically applies this ligand anchor to every active host row you add in Structure 1:

1. **`TARGET` (Blue HUD):** Left-click atom **`1`** (the terminal sulfur **`S`** that binds to the gold surface).
2. **`OPPOSITE` (Green HUD):** Left-click atom **`5`** (carbon along the alkyl chain backbone so `Opposite → Target` points along the chain toward sulfur).
3. **`LATERAL` (Brown HUD):** Left-click atom **`2`** (the α-carbon bonded to sulfur, defining the local rotation plane).

<p align="center">
  <img src="../../docs/gifs/T.01.1.Anchor_Ligand.gif" alt="Defining the Ligand Anchor on MUA" width="820"/>
  <br/>
  <em>Step 2: Selecting Target (<code>1</code>), Opposite (<code>5</code>), and Lateral (<code>2</code>) on MUA in Structure 2.</em>
</p>

Verify your Structure 2 table matches [`input_ligand_MUA.dat`](input_ligand_MUA.dat):

| On | Target | Opp | Lat |
| :---: | :---: | :---: | :---: |
| ☑ | `1` | `5` | `2` |

---

## Step 3: Peel Outer Surface Atoms on $\text{Au}_{201}$ Using Ghost Atoms (`G`)

On `AuNP.xyz`, we want to anchor each MUA sulfur onto a **3-fold hollow site** `(i, j, k)` on the outer Au(111) facet, using the **3-atom subsurface triangle** directly beneath it as the `Opposite` anchor so the alignment vector points strictly radially outward.

Because outer gold atoms occlude the interior subsurface layer:
1. Rotate **Viewport 1** (Right Drag) to orient the nanoparticle comfortably.
2. **Left-Drag** a selection marquee across the outer surface atoms blocking the interior layer. Because AnchorMol uses GPU Z-buffer picking, **only the visible front surface atoms** are selected—never hidden interior atoms.
3. Press **`G`** (or click **Ghost** in the bottom-left `Ghost Atoms (G)` box) to convert them into light, translucent, **click-through** ghost atoms.

<p align="center">
  <img src="../../docs/gifs/T.01.2.Ghost_Atoms.gif" alt="Turning Outer Surface Atoms into Ghost Atoms" width="820"/>
  <br/>
  <em>Step 3: Box-selecting outer surface atoms and pressing <code>G</code> to convert them into click-through translucent Ghost Atoms.</em>
</p>

> **Tip:** Ghost atoms are omitted from the GPU picking buffer—your clicks pass straight through them to interior atoms underneath, while keeping the outer silhouette softly visible for orientation.

---

## Step 4: Select the Anchor Sites on Structure 1 ($\text{Au}_{201}$)

Follow the color-coded HUD below the Structure 1 title (**TARGET** in blue → **OPPOSITE** in green → **LATERAL** in brown):

### 4A. Selecting the First Symmetric Hollow Site
1. **`TARGET` (3-fold hollow centroid):**
   - Hold **`Ctrl`** and left-click the 3 outer facet atoms **`11`**, **`13`**, and **`12`**.
   - **Release `Ctrl`**: the cell fills with `(11,13,12)`, a purple centroid sphere with black dashed spokes appears, and focus advances automatically to **`OPPOSITE`**.
2. **`OPPOSITE` (subsurface 3-atom centroid):**
   - Hold **`Ctrl`** and click the 3 subsurface atoms directly underneath (**`92`**, **`94`**, and **`93`**), then **release `Ctrl`** to commit `(92,94,93)` and advance to **`LATERAL`**.
3. **`LATERAL` (orientation reference):**
   - Left-click atom **`69`** (single atom, no `Ctrl` needed).
   - The **Distance** column defaults to **`2.50 Å`** (editable to any desired Au–S distance).
4. **Automatic Row-Focus Review & Confirmation (`Enter`):**
   - As soon as `Lateral` is selected, AnchorMol automatically dims all unselected atoms and renders the **black anchor arrow** (ending at the exact equidistant point at distance `2.50 Å` from atoms `11`, `12`, `13`), the **perpendicular dark-blue lateral line**, and the **3D rotation arc (`↻`)**.
   - Verify the alignment direction, then press **`Enter`** (or click a blank area) to confirm Row 1 and advance to Row 2 (or press **`Ctrl+Z`** to redo `Lateral`).

<p align="center">
  <img src="../../docs/gifs/T.01.3A.Anchor_NP.gif" alt="Selecting the First Anchor Site on AuNP" width="820"/>
  <br/>
  <em>Step 4A: Building 3-atom centroids with <code>Ctrl</code>, reviewing the highlighted anchor arrow &amp; rotation guide while unselected atoms dim, and confirming with <code>Enter</code>.</em>
</p>

### 4B. Continuing with the Remaining Symmetric Sites
Repeat the same selection flow around the remaining symmetric sites on $\text{Au}_{201}$ (enabling **`Show All Active`** lets you keep all active site arrows visible simultaneously without dimming, with reused atoms growing logarithmically in halo size and opacity):

<p align="center">
  <img src="../../docs/gifs/T.01.3B.Anchor_NP_Continuation.gif" alt="Selecting Remaining Symmetric Anchor Sites (Accelerated)" width="820"/>
  <br/>
  <em>Step 4B: Selecting the remaining symmetric anchor sites around Au<sub>201</sub> (accelerated playback).</em>
</p>

> **Shortcut (Skip Manual Selection of Remaining Rows):** Instead of clicking every site manually, click **`Load Input`** in the top toolbar and load the ready-made decks in this folder: [`input_host_AuNP.dat`](input_host_AuNP.dat), [`input_ligand_MUA.dat`](input_ligand_MUA.dat), and [`input_dihedrals_AuNP_MUA.dat`](input_dihedrals_AuNP_MUA.dat).

---

## Step 5: Build Assembly *(Optional: Preview Dihedrals First)*

- *(Optional)* Before building, you can switch Structure 1's panel to **`Inter-Dihedrals`** and click any row to inspect the **live ghost ligand preview** with pink/light-blue dihedral planes and rotate the ligand angle in real time:
  <p align="center">
    <img src="../../docs/images/05_inter_dihedrals_ghost_preview.png" alt="Inter-Dihedrals Ghost Preview" width="760"/>
    <br/>
    <em>Optional: Previewing and adjusting interstructural dihedral angles prior to assembly.</em>
  </p>

- Click **`Build Assembly`** (blue button in the top toolbar). All 6 MUA ligands are mounted symmetrically onto $\text{Au}_{201}$ (`201 + 6 × 35 = 411` total atoms) with strict chirality preservation ($\det R = +1$) and machine-precision host invariance:

<p align="center">
  <img src="../../docs/gifs/T.01.4.Build.gif" alt="Building the AuNP-MUA Assembly" width="820"/>
  <br/>
  <em>Step 5: Clicking <code>Build Assembly</code> to mount all active MUA ligands symmetrically onto Au<sub>201</sub>.</em>
</p>

---

## Step 6: Restore Ghost Atoms to Their Original Representation

Now that all anchor sites are mounted, restore the ghosted gold surface atoms back to their solid opaque state:
1. In the bottom-left **`Ghost Atoms (G)`** panel, click **`All`** (or select specific entries and click **`Restore`** / press **`Delete`**).
2. All previously ghosted Au atoms immediately return to full opacity, showing the complete functionalized $\text{Au}_{201}$–MUA nanoparticle!

<p align="center">
  <img src="../../docs/gifs/T.01.5.Restore_Atoms.gif" alt="Restoring Ghost Atoms to Original Representation" width="820"/>
  <br/>
  <em>Step 6: Restoring all ghosted Au atoms back to their original opaque representation.</em>
</p>

---

## Step 7: Inspect in VdW Mode & Relieve Steric Clashes (`Optimize Ligand Distances`)

To check for Van der Waals steric overlaps between neighboring alkyl chains—especially noticeable at moderate or high ligand coverage:

1. **Switch to VdW Visualization (Per-Structure Controls):**
   - Above the **Structure 1 (A)** table (left), click **`VdW`** to display the $\text{Au}_{201}$ core at full Van der Waals radii (use the **Structure 1 `Radius`** slider `0.20x – 1.00x` to fine-tune).
   - Above the **Structure 2 (B)** table (right), click **`VdW`** (or **`Ball & Stick`** / **`Stick`**) and adjust the **Structure 2 `Radius`** slider—this independently controls both Structure 2 and all mounted MUA ligands in Viewport 1!
2. **Run the Steric Clash Optimizer:**
   - Click **`Optimize Ligand Distances`** (green toolbar button) to open the non-modal floating optimizer pop-up.
   - Leave **`Keep interstructural dihedral`** checked to preserve both the Au–S distance and interstructural dihedral (`< 0.1°` drift), or uncheck it to allow full rotational freedom around the sulfur anchor.
   - Leave **`Show minimal inter-ligand distance`** checked to highlight the closest inter-ligand atom pair directly in 3D with red halos and a live distance label.
   - Click **`Run Optimization Cycle`** and watch VdW clashes drop while tracking Cycle RMSD, Cumulative RMSD, and the live iteration progress bar. *(On this 6-ligand deck, even 1 single cycle reduces VdW clashes from `36 → 13` and increases the minimum inter-ligand distance from `1.256 Å → 1.754 Å`!)*

<p align="center">
  <img src="../../docs/images/06_clash_optimizer_dialog.png" alt="Steric Clash Optimizer Dialog in VdW Mode" width="820"/>
  <br/>
  <em>Step 7: Inspecting steric crowding in VdW mode and running the floating Steric Clash Optimizer.</em>
</p>

---

## Step 8: Export Structure and Reusable Input Decks

- Export the assembled nanoparticle via **`File → Save Assembled Structure`** (`.xyz`, `.pdb`, `.mol`, or `.mol2`).
- Save your anchor and dihedral definitions via **`Save Input`** in the top toolbar so you can reload or reproduce the exact build from the CLI at any time.

---

<p align="center">
  <a href="../README.md">&larr; Back to Tutorial Index</a> &nbsp;|&nbsp;
  <a href="../02_BNNT_SVD_Plane_Normals/README.md"><strong>Next: Tutorial 2 — Curved Nanotube Functionalization (SVD Plane Normals) &rarr;</strong></a>
</p>
