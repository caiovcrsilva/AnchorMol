# Tutorial 2: Preparing a Molecular Adsorption Complex on a Curved Nanotube (`(8,0)-BNNT` + Chlorothalonil)

**Level:** Intermediate &nbsp;|&nbsp; **Estimated Time:** 10–15 minutes  
**Files in this folder:**
- [`BNNT-8,0.xyz`](BNNT-8,0.xyz) — 368-atom hydrogen-terminated `(8,0)` boron nitride nanotube (substrate)
- [`CLT.xyz`](CLT.xyz) — 14-atom planar aromatic adsorbate (chlorothalonil, $\text{C}_6\text{Cl}_4\text{(CN)}_2$)
- [`input_host_BNNT.dat`](input_host_BNNT.dat) — Verified adsorption-site deck on `(8,0)-BNNT` hexagonal $\text{B}_3\text{N}_3$ rings using `N-(...)` SVD plane normals (`3.50 Å`)
- [`input_ligand_CLT.dat`](input_ligand_CLT.dat) — Verified aromatic ring centroid + `N+(...)` SVD plane normal on `CLT` for strictly parallel $\pi$–$\pi$ adsorption
- [`input_dihedrals_BNNT_CLT.dat`](input_dihedrals_BNNT_CLT.dat) — Verified interstructural dihedral deck controlling adsorbate orientation relative to the nanotube axis

<p align="center">
  <img src="../../Gif_Nanotubo.gif" alt="BNNT + CLT Adsorption Complex Overview" width="840"/>
  <br/>
  <em>Overview of a prepared (8,0)-BNNT + chlorothalonil &pi;&ndash;&pi; adsorption complex ready for electronic-structure (DFT / GFN2-xTB / PM7) adsorption energy calculations.</em>
</p>

---

## Learning Objectives

Unlike covalent functionalization, preparing an **adsorption complex** on a curved nanostructure (such as a boron nitride nanotube or carbon nanotube) requires placing an intact adsorbate molecule at an exact non-covalent distance (e.g., `3.50 Å` for $\pi$–$\pi$ stacking) with a well-defined parallel plane alignment and controlled rotational orientation relative to the nanotube axis—even though there is no subsurface atom beneath a hexagonal ring to act as an `Opposite` reference.

By the end of this tutorial, you will know how to:
1. Define a 6-atom **aromatic ring centroid (`Ctrl`)** and one-click **SVD Plane Normal (`N+` / `N-`)** on the adsorbate (`CLT.xyz`).
2. Use **Ghost Atoms (`G`)** to clear obstructing nanotube wall atoms and isolate the target adsorption site cleanly.
3. Anchor the adsorption site on `(8,0)-BNNT` at an exact $\pi$–$\pi$ stacking distance (`3.50 Å`).
4. Preview and rotate the incoming adsorbate live as a **phantom (ghost) molecule** in **`Inter-Dihedrals`** before building.
5. Fine-tune the adsorption dihedral **live after `Build Assembly`** via the synchronized **Dihedral Geometry Builder** dock, then export the geometry for DFT / xTB / PM7 adsorption calculations.

---

## Step 1: Launch AnchorMol with `(8,0)-BNNT` and `CLT`

```bash
# Windows / Linux binary (or replace with: python ../../anchormol.py)
AnchorMol BNNT-8,0.xyz CLT.xyz
```

*(Structure 1 on the left loads the `(8,0)-BNNT` nanotube substrate; Structure 2 on the right loads the chlorothalonil adsorbate.)*

---

## Step 2: Define the Adsorbate Plane Anchor on Structure 2 (`CLT.xyz`)

To stack `CLT`'s planar benzene ring strictly parallel above a hexagonal $\text{B}_3\text{N}_3$ ring of the nanotube, we define its `Target` as the 6-atom aromatic ring centroid and its `Opposite` as the SVD normal vector perpendicular to the ring plane.

### 2A. Select the 6-Atom Ring Centroid (`TARGET`)
1. In **Viewport 2 (Structure 2 — `CLT.xyz`)**, hold **`Ctrl`** and left-click the 6 aromatic ring carbons (**`3, 4, 8, 9, 10, 11`**).
2. **Release `Ctrl`** to commit `(3,4,8,9,10,11)` as the `TARGET` purple centroid sphere and advance automatically to `OPPOSITE`.

<p align="center">
  <img src="../../docs/gifs/T.02.1.Ring_Centroid.gif" alt="Selecting the 6-Atom Aromatic Ring Centroid on CLT" width="820"/>
  <br/>
  <em>Step 2A: Holding <code>Ctrl</code> to select the 6 aromatic ring carbons of chlorothalonil and releasing <code>Ctrl</code> to create the centroid.</em>
</p>

### 2B. Create the SVD Plane-Normal Vector (`OPPOSITE`)
1. With the cursor now on **`OPPOSITE`**, hold **`Ctrl`** and click those same 6 aromatic carbons (**`3, 4, 8, 9, 10, 11`**).
2. Once $\ge 3$ non-collinear atoms are selected, the toolbar **Plane Normal (`⊥`)** button lights up blue with a **`+`** badge.
3. **While still holding `Ctrl`**, click **`⊥`** in the top toolbar: AnchorMol computes the exact SVD plane normal, offsets the centroid by `1.0 Å` (`N+(3,4,8,9,10,11)`), and displays the **orange hexagonal plane**, **3D normal arrow**, and **right-angle symbol (`∟`)**. *(Click `⊥` a second time while holding `Ctrl` if you want to flip between `N+` and `N-`.)*
4. **Release `Ctrl`** to commit `N+(3,4,8,9,10,11)` and advance to `LATERAL`.

<p align="center">
  <img src="../../docs/gifs/T.02.2.Normal_vector.gif" alt="Defining the SVD Plane Normal Vector on CLT" width="820"/>
  <br/>
  <em>Step 2B: Clicking the toolbar Plane Normal (<code>&perp;</code>) button while holding <code>Ctrl</code> to generate <code>N+(3,4,8,9,10,11)</code> with the orange polygon and normal arrow.</em>
</p>

### 2C. Select the `LATERAL` Orientation Atom
1. Click a peripheral reference atom (such as nitrile nitrogen **`5`**) to define the adsorbate's rotational reference (`B.lateral`).
2. Inspect the 3D anchor arrow and perpendicular dark-blue lateral rotation guide confirming that the alignment axis is strictly perpendicular to the aromatic ring.

<p align="center">
  <img src="../../docs/gifs/T.02.3.Lateral_atom.gif" alt="Selecting the Lateral Atom on CLT" width="820"/>
  <br/>
  <em>Step 2C: Selecting the <code>LATERAL</code> reference atom to complete the 3-point adsorbate anchor frame.</em>
</p>

---

## Step 3: Prepare the Adsorption Site on Structure 1 (`(8,0)-BNNT`)

### 3A. Clear Obstructing Nanotube Atoms Using Ghost Atoms (`G`)
On a tubular geometry, atoms on the back wall (or neighboring rings) can visually clutter the chosen hexagonal adsorption site. Use **Left Drag** (superficial box selection) to select obstructing regions of the nanotube and press **`G`** to convert them into click-through translucent **Ghost Atoms**:

<p align="center">
  <img src="../../docs/gifs/T.02.4.Elimination_by_Ghost_Atoms.gif" alt="Clearing Obstructing Nanotube Atoms with Ghost Atoms" width="820"/>
  <br/>
  <em>Step 3A: Using Ghost Atoms (<code>G</code>) to visually isolate the target hexagonal B<sub>3</sub>N<sub>3</sub> adsorption site on (8,0)-BNNT.</em>
</p>

### 3B. Define the Nanotube Ring Anchor (`Target`, `Opposite`, `Lateral`, `Dist`)
Now select the adsorption site on the exposed hexagonal $\text{B}_3\text{N}_3$ ring (for example `(169,171,172,199,200,202)`):
1. **`TARGET`:** Hold **`Ctrl`**, click the 6 atoms of the hexagonal $\text{B}_3\text{N}_3$ ring, and release `Ctrl`.
2. **`OPPOSITE`:** Hold **`Ctrl`**, click the same 6 ring atoms, click **`⊥`** twice to set the inward normal `N-(...)` (so `Opposite (inside) → Target (ring)` points **radially outward** from the nanotube wall!), and release `Ctrl`. *(Keep `N+(...)` instead if you want to place the adsorbate inside the nanotube cavity for endohedral adsorption!)*
3. **`LATERAL`:** Click one atom of the same ring (e.g., `169`) and set **`Dist`** to **`3.50 Å`** (typical $\pi$–$\pi$ adsorption distance).

<p align="center">
  <img src="../../docs/gifs/T.02.4.Nanotube_Anchor.gif" alt="Defining the Adsorption Anchor on BNNT" width="820"/>
  <br/>
  <em>Step 3B: Defining the hexagonal ring centroid, SVD plane-normal Opposite, and Lateral atom on (8,0)-BNNT.</em>
</p>

> **Shortcut (Load 4 Symmetric Adsorption Sites):** Click **`Load Input`** in the toolbar and select [`input_host_BNNT.dat`](input_host_BNNT.dat), [`input_ligand_CLT.dat`](input_ligand_CLT.dat), and [`input_dihedrals_BNNT_CLT.dat`](input_dihedrals_BNNT_CLT.dat) to load 4 symmetric sites around the tube circumference (`0°`, `90°`, `180°`, `270°`) instantly.

---

## Step 4: Preview & Align Adsorption Orientation Live (`Inter-Dihedrals` Phantom Molecule)

Before mounting the adsorbate, switch Structure 1's panel to **`Inter-Dihedrals`** and click your adsorption row:
1. A translucent **phantom (ghost) chlorothalonil molecule** immediately appears suspended parallel to the nanotube ring at `3.50 Å`, with green dihedral halos and **pink / light-blue dihedral planes**.
2. Edit the **Angle** value (e.g., `0°`, `45°`, `90°`) to rotate the adsorbate live around the surface normal—aligning its `-C≡N` substituents parallel or perpendicular to the nanotube axis—before clicking `Build Assembly`.

<p align="center">
  <img src="../../docs/gifs/T.02.5.Dihedrals_Phatom_Molecule.gif" alt="Live Phantom Molecule Preview in Inter-Dihedrals" width="820"/>
  <br/>
  <em>Step 4: Rotating the translucent phantom adsorbate live in <code>Inter-Dihedrals</code> prior to assembly.</em>
</p>

---

## Step 5: Build the Adsorption Complex & Fine-Tune Dihedrals After Assembly

1. Click **`Build Assembly`** in the top toolbar to place the adsorbate(s) onto `(8,0)-BNNT` (remember to click **`All`** in `Ghost Atoms (G)` to restore any ghosted nanotube atoms).
2. Notice that in the **`Inter-Dihedrals`** tab, the atom indices are now automatically converted into real assembled indices (locked gray) while the **Angle** column remains editable.
3. Click the mounted row in **`Inter-Dihedrals`**: the **Dihedral Geometry Builder** dock opens automatically with the adsorption dihedral pre-selected—allowing you to continuously rotate the adsorbed molecule with the slider or exact angle spinbox (synchronized bidirectionally with the table) to generate multiple initial adsorption configurations!

<p align="center">
  <img src="../../docs/gifs/T.02.6.Dihedrals_control_after_build.gif" alt="Live Dihedral Control After Build Assembly" width="820"/>
  <br/>
  <em>Step 5: Post-assembly live dihedral rotation synchronized between <code>Inter-Dihedrals</code> and the Geometry Builder dock.</em>
</p>

---

## Step 6: Export for Adsorption Energy Calculations

Export each prepared adsorption configuration via **`File → Save Assembled Structure`** (`.xyz`, `.pdb`, `.mol`, or `.mol2`) to use directly as clean starting inputs for **GFN2-xTB**, **PM7**, or **DFT** adsorption energy calculations ($E_{\text{ads}} = E_{\text{BNNT+CLT}} - E_{\text{BNNT}} - E_{\text{CLT}}$).

---

<p align="center">
  <a href="../01_AuNP_MUA_Functionalization/README.md">&larr; Tutorial 1: Gold Nanoparticle</a> &nbsp;|&nbsp;
  <a href="../README.md">Tutorial Index</a> &nbsp;|&nbsp;
  <a href="../03_Molecule_Coupling_and_Builder/README.md"><strong>Next: Tutorial 3 — Molecule Coupling & Geometry Builder &rarr;</strong></a>
</p>
