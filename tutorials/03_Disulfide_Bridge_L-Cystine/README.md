# Tutorial 3: Covalent Molecule–Molecule Coupling — Disulfide Bridge Formation (2 L-Cysteine → L-Cystine)

**Level:** Intermediate &nbsp;|&nbsp; **Estimated Time:** 10 minutes  
**Files in this folder:**
- [`L-CYS.xyz`](L-CYS.xyz) — 14-atom **L-Cysteine** ($\text{HS-CH}_2\text{-CH(NH}_2\text{)-COOH}$)

<p align="center">
  <img src="../../docs/images/T.03.L-CYS.png" alt="L-Cysteine Coupling to L-Cystine Overview" width="840"/>
  <br/>
  <em>Covalent disulfide bridge (<code>S&ndash;S</code>) formation linking two chiral L-Cysteine molecules into L-Cystine while strictly preserving L-chirality on both &alpha;-carbons (det R = +1).</em>
</p>

---

## Learning Objectives

AnchorMol is not limited to nanostructures—it is equally powerful for **covalent molecule–molecule coupling**, **fragment condensation**, and **internal-coordinate editing**. Because L-Cysteine is a chiral amino acid, forming **L-Cystine** (`L-Cys–S–S–L-Cys`) is also an ideal demonstration of AnchorMol's **strict chirality preservation** ($\det R = +1$): the second L-Cysteine is aligned strictly by proper rigid rotation and is never mirrored into D-Cysteine.

By the end of this tutorial, you will know how to:
1. Delete leaving/thiol hydrogens (`-SH` → `-S·`) directly inside both 3D viewports using **`Delete`** with automatic connectivity and index remapping.
2. Define matching 3-point covalent anchor frames on both fragments and set the exact disulfide **`S–S`** bond length (`~2.05 Å`).
3. Couple both fragments into **L-Cystine** via **`Build Assembly`** while strictly preserving L-stereochemistry.
4. Register the explicit covalent **`S–S`** bond via **`Add Bond`** in the **Geometry Builder** so connectivity-aware group movement recognizes the bridge.
5. Adjust the **`Cβ–S–S–Cβ'`** disulfide dihedral angle live (e.g., toward the canonical `±90°` gauche conformation) using the **Dihedral** builder tool.

---

## Step 1: Launch AnchorMol with L-Cysteine in Both Viewports

Open `L-CYS.xyz` simultaneously as **Structure 1 (left)** and **Structure 2 (right)**:

```bash
# Windows / Linux binary (or replace with: python ../../anchormol.py)
AnchorMol L-CYS.xyz L-CYS.xyz
```

*(Alternatively, open AnchorMol empty and load `L-CYS.xyz` into both `File → Open Structure 1` and `File → Open Structure 2`.)*

---

## Step 2: Delete the Thiol Hydrogens (`-SH`) on Both L-Cysteine Molecules

Before forming the `S–S` disulfide bridge, remove the thiol hydrogen (`H13`, bonded to sulfur `S1`) from each L-Cysteine molecule:

1. In **Viewport 1**, left-click the thiol hydrogen (**`H13`** bonded to the yellow sulfur atom **`S1`**) and press **`Delete`**.
2. In **Viewport 2**, left-click the thiol hydrogen (**`H13`** bonded to **`S1`**) and press **`Delete`**.
   - AnchorMol immediately removes the hydrogen atom, updates the connectivity graph, removes the deleted atom's index from the selection table, and records a full Undo snapshot (`Ctrl+Z`). Each fragment now has `13` atoms.

<p align="center">
  <img src="../../docs/gifs/T.03.1.Delete_hydrogens.gif" alt="Deleting Thiol Hydrogens on Both L-Cysteine Molecules" width="820"/>
  <br/>
  <em>Step 2: Selecting and deleting the thiol hydrogen (<code>H13</code>) directly in both 3D viewports with the <code>Delete</code> key.</em>
</p>

---

## Step 3: Define the 3-Point Covalent Anchor on Both L-Cysteine Fragments

Define the reactive sulfur anchor frame on **Structure 1** and **Structure 2** (using the same three atoms on each molecule):
- **`TARGET`:** Sulfur atom **`1`** (`S`) — the atom forming the new `S–S` covalent bond;
- **`OPPOSITE`:** β-carbon **`6`** (`Cβ`) — so `Opposite → Target` aligns along the `Cβ → S` bond vector;
- **`LATERAL`:** Chiral α-carbon **`5`** (`Cα`) — defining the local `Cα–Cβ–S` reference plane.

<p align="center">
  <img src="../../docs/gifs/T.03.2.Anchor_L-CYS.gif" alt="Selecting Target, Opposite, and Lateral Anchors on Both L-Cysteine Molecules" width="820"/>
  <br/>
  <em>Step 3: Defining <code>Target</code> (<code>S1</code>), <code>Opposite</code> (<code>C&beta;6</code>), and <code>Lateral</code> (<code>C&alpha;5</code>) on both L-Cysteine molecules.</em>
</p>

---

## Step 4: Set the Interstructural Distance to the Disulfide `S–S` Bond Length

By default, Structure 1's `Dist` column starts at `2.50 Å`. Double-click the **`Dist`** cell in Row 1 of Structure 1 and change it to the covalent disulfide `S–S` bond length (e.g., **`2.05 Å`**):

<p align="center">
  <img src="../../docs/gifs/T.03.3.Change_interstructure_distance.gif" alt="Setting the S-S Disulfide Bond Distance" width="820"/>
  <br/>
  <em>Step 4: Updating the interstructural target distance in Structure 1 to the covalent <code>S&ndash;S</code> bond length (~<code>2.05 &Aring;</code>).</em>
</p>

---

## Step 5: Build L-Cystine (`Build Assembly`)

Click **`Build Assembly`** (blue button in the top toolbar). AnchorMol aligns the two `Cβ–S` vectors anti-parallel via proper $C_2(z)$ rotation ($\det R = +1$), places the two sulfur atoms at the exact `S–S` bond distance, and produces intact **L-Cystine** (`13 + 13 = 26` atoms) with **both chiral α-carbons strictly preserved in L-configuration**:

<p align="center">
  <img src="../../docs/gifs/T.03.4.Build_L-Cystine.gif" alt="Building L-Cystine via Build Assembly" width="820"/>
  <br/>
  <em>Step 5: Clicking <code>Build Assembly</code> to unite the two L-Cysteine fragments into L-Cystine without inverting chirality.</em>
</p>

---

## Step 6: Add the Explicit `S–S` Disulfide Bond (`Add Bond`)

Because AnchorMol intentionally suppresses automatic inter-fragment bond perception during assembly (to prevent artificial bonds between crowded ligands), formalize the new covalent disulfide bond explicitly so the connectivity graph connects both cysteine halves:

1. Click the **Bond** measurement/builder icon in the top toolbar to open the bottom **Geometry Builder** dock.
2. In **Viewport 1**, click the two sulfur atoms (**`S1`** and **`S14`**) — red selection halos and the aligned `S–S` distance label appear.
3. Click **`Add Bond`** in the Bond dock: the covalent `S–S` cylinder is drawn immediately and added to the structure's connectivity graph.

<p align="center">
  <img src="../../docs/gifs/T.03.5.Add_Bond.gif" alt="Adding the Explicit S-S Disulfide Bond" width="820"/>
  <br/>
  <em>Step 6: Selecting the two sulfur atoms in the Bond Geometry Builder and clicking <code>Add Bond</code> to formalize the disulfide bridge.</em>
</p>

---

## Step 7: Adjust the Disulfide Dihedral (`Cβ–S–S–Cβ'`)

Disulfide bridges in peptides and proteins characteristically adopt a gauche `Cβ–S–S–Cβ'` torsion angle near **`±90°`** (rather than planar `0°` or `180°`). Now that the explicit `S–S` bond is in the connectivity graph:

1. Switch to the **Dihedral** tab in the **Geometry Builder** (or click the mounted row in **`Inter-Dihedrals`**).
2. Select the 4 dihedral atoms **`Cβ` (`6`) – `S` (`1`) – `S'` (`14`) – `Cβ'` (`19`)**: green halos and **pink / light-blue triangular dihedral planes** appear with the live dihedral arc and angle readout.
3. With **`Rotate Group`** active, drag the dihedral slider or type **`90.0°`** (or **`-90.0°`**) to cleanly rotate the entire second cysteine moiety around the `S–S` bond!

<p align="center">
  <img src="../../docs/gifs/T.03.5.Change_Dihedral.gif" alt="Adjusting the C-S-S-C Disulfide Dihedral Angle" width="820"/>
  <br/>
  <em>Step 7: Interactively adjusting the <code>C&beta;&ndash;S&ndash;S&ndash;C&beta;&prime;</code> disulfide dihedral angle with <code>Rotate Group</code>.</em>
</p>

4. Click **`Hide`** to close the Geometry Builder and export your finished **L-Cystine** structure via **`File → Save Assembled Structure`** (`.xyz`, `.pdb`, `.mol`, or `.mol2`).

---

## Bonus: Multi-Stage Heterogeneous (Janus) Functionalization

The same export-and-reload workflow lets you build **Janus nanoparticles** or **mixed-ligand surfaces** in two quick stages:
1. **Stage 1:** Functionalize one hemisphere of a nanoparticle (e.g., `AuNP.xyz`) with **Ligand A**, click `Build Assembly`, and save as `AuNP_LigA.xyz`.
2. **Stage 2:** Reopen `AuNP_LigA.xyz` as **Structure 1** and **Ligand B** as **Structure 2** *(tip: ghost Ligand A with `G` if needed to expose bare surface sites)*, anchor Ligand B on the opposite hemisphere, and click `Build Assembly`!

---

<p align="center">
  <a href="../02_BNNT_SVD_Plane_Normals/README.md">&larr; Tutorial 2: Curved Nanotube Adsorption</a> &nbsp;|&nbsp;
  <a href="../README.md">Tutorial Index</a> &nbsp;|&nbsp;
<!--  
  <a href="../04_Headless_CLI_Batch_Workflows/README.md"><strong>Next: Tutorial 4 — Headless CLI & Batch Automation &rarr;</strong></a>
  -->
</p>
