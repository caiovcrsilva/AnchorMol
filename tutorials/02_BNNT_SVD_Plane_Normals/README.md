# Tutorial 2: Curved Nanotube $\pi$–$\pi$ Functionalization via SVD Plane Normals (`(8,0)-BNNT` + Chlorothalonil)

**Level:** Intermediate &nbsp;|&nbsp; **Estimated Time:** 10–15 minutes  
**Files in this folder:**
- [`BNNT-8,0.xyz`](BNNT-8,0.xyz) — 368-atom hydrogen-terminated `(8,0)` boron nitride nanotube
- [`CLT.xyz`](CLT.xyz) — 14-atom planar aromatic molecule (chlorothalonil, $\text{C}_6\text{Cl}_4\text{(CN)}_2$)
- [`input_host_BNNT.dat`](input_host_BNNT.dat) — 4 symmetric hexagonal $\text{B}_3\text{N}_3$ rings at `0°`, `90°`, `180°`, `270°` using `N-(...)` SVD plane normals
- [`input_ligand_CLT.dat`](input_ligand_CLT.dat) — Aromatic ring centroid + `N+(...)` SVD plane normal for strictly parallel $\pi$–$\pi$ stacking
- [`input_dihedrals_BNNT_CLT.dat`](input_dihedrals_BNNT_CLT.dat) — 4-row dihedral alignment deck

<p align="center">
  <img src="../../Gif_Nanotubo.gif" alt="BNNT Nanotube Functionalization Demo" width="840"/>
  <br/>
  <em>Curved nanotube functionalization using centroids, SVD plane normals, and interstructural dihedral control.</em>
</p>

---

## Learning Objectives

On curved tubular nanostructures like boron nitride nanotubes (BNNTs) or carbon nanotubes (CNTs), there is **no subsurface atom** directly beneath a hexagonal ring to serve as an `Opposite` reference. In this tutorial, you will learn how to:
1. Use **SVD Plane-Normal Anchors (`N+` / `N-`)** to construct exact radial surface normals on any $\ge 3$-atom ring in one click.
2. Flip seamlessly between outward (`N+`) and inward (`N-`) normal directions using the dynamic toolbar **`⊥`** button.
3. Achieve perfectly parallel **$\pi$–$\pi$ stacking** (`3.50 Å`) by defining an SVD plane normal on both the nanotube ring and the planar aromatic adsorbate (`CLT.xyz`).
4. Control whether the adsorbate's nitrile (`-C≡N`) groups lie parallel or perpendicular to the nanotube axis via `Inter-Dihedrals`.

---

## Step 1: Open `(8,0)-BNNT` and `CLT`

```bash
AnchorMol BNNT-8,0.xyz CLT.xyz
```

---

## Step 2: Create a Hexagonal Ring Target and an Inward SVD Plane Normal (`N-`) on `(8,0)-BNNT`

To make the `Opposite → Target` vector point **radially outward** from a hexagonal $\text{B}_3\text{N}_3$ ring on the nanotube wall:
- Set **`TARGET`** = the 6-atom hexagonal ring centroid `(169,171,172,199,200,202)`;
- Set **`OPPOSITE`** = the inward plane-normal point `N-(169,171,172,199,200,202)` located `1.0 Å` inside the tube along the ring's SVD normal!

### Interactive Steps in Viewport 1
1. **`TARGET` cell:** Hold **`Ctrl`**, click the 6 atoms of a hexagonal $\text{B}_3\text{N}_3$ ring (for example `169`, `171`, `172`, `199`, `200`, `202`), then **release `Ctrl`** to commit `(169,171,172,199,200,202)`.
2. **`OPPOSITE` cell (SVD Plane Normal!):**
   - Hold **`Ctrl`** and click those same 6 ring atoms (`169`, `171`, `172`, `199`, `200`, `202`).
   - Notice the toolbar **Plane Normal (`⊥`)** button turns **active blue** with a **`+`** badge once $\ge 3$ non-collinear atoms are selected!
   - **While still holding `Ctrl`**, move the mouse up to the toolbar and click **`⊥`**:
     - An **orange translucent hexagon**, a **3D normal arrow**, and a **right-angle square (`∟`)** appear immediately, pointing `1.0 Å` outward (`N+(...)`).
     - Notice the button badge automatically changes from **`+`** to **`-`**.
   - **Click `⊥` a second time** (still holding `Ctrl`) to flip the normal inward (`N-(169,171,172,199,200,202)`), so that `Opposite (inside) → Target (ring)` points **radially outward**!
   - **Release `Ctrl`**: the temporary orange plane/arrow disappears cleanly (leaving the purple normal sphere and dashed spokes) and the cursor advances to `LATERAL`.

<p align="center">
  <img src="../../docs/images/03_plane_normal_guide.png" alt="SVD Plane Normal Orange Polygon and Arrow" width="760"/>
  <br/>
  <em>Interactive SVD plane-normal anchor showing the translucent orange polygon bounded by the selected atoms, 3D normal arrow, and right-angle symbol (<code>∟</code>).</em>
</p>

3. **`LATERAL` cell:** Click one atom of the same ring (e.g., `169`) to lock the local orientation plane.
4. **`Dist` cell:** Set the target $\pi$–$\pi$ stacking distance to **`3.50`** Å.

> **Want endohedral (interior) encapsulation instead?** Simply keep `N+(...)` as `Opposite` and `(ring)` as `Target` so `Opposite → Target` points **inward** into the nanotube cavity!

---

## Step 3: Define the Aromatic Plane Anchor on Structure 2 (Chlorothalonil, `CLT.xyz`)

To stack `CLT`'s benzene ring strictly parallel to the nanotube's $\text{B}_3\text{N}_3$ ring:
1. **`TARGET`:** Hold **`Ctrl`**, click the 6 aromatic ring carbons **`3, 4, 8, 9, 10, 11`**, and release `Ctrl` → `(3,4,8,9,10,11)`.
2. **`OPPOSITE`:** Hold **`Ctrl`**, click those same 6 ring carbons **`3, 4, 8, 9, 10, 11`**, click the toolbar **`⊥`** button once to offset `1.0 Å` along the benzene ring normal → `N+(3,4,8,9,10,11)`, and release `Ctrl`.
3. **`LATERAL`:** Click nitrile nitrogen **`5`** (`-C≡N`).

> **Quick Load:** Click **`Load Input`** in the toolbar and load [`input_host_BNNT.dat`](input_host_BNNT.dat), [`input_ligand_CLT.dat`](input_ligand_CLT.dat), and [`input_dihedrals_BNNT_CLT.dat`](input_dihedrals_BNNT_CLT.dat) to populate all 4 symmetric sites around the nanotube circumference (`0°`, `90°`, `180°`, `270°`) instantly!

---

## Step 4: Rotate the Adsorbate Orientation Live in `Inter-Dihedrals`

1. Switch Structure 1's panel to **`Inter-Dihedrals`** and click any row.
2. Observe the translucent ghost chlorothalonil stacked strictly parallel above the hexagonal $\text{B}_3\text{N}_3$ ring.
3. Change the **Angle** column between **`0.0`**, **`45.0`**, and **`90.0`** degrees to rotate the `-C≡N` axis parallel or perpendicular to the nanotube axis in real time.

<p align="center">
  <img src="../../docs/images/05_inter_dihedrals_ghost_preview.png" alt="Inter-Dihedrals Preview" width="760"/>
  <br/>
  <em>Inspecting and adjusting adsorbate orientation live using the Inter-Dihedrals ghost preview.</em>
</p>

---

## Step 5: Assemble and Export

1. Click **`Build Assembly`**: all 4 chlorothalonil molecules are positioned symmetrically around `(8,0)-BNNT` (`368 + 4 × 14 = 424` atoms) with exact radial alignment.
2. Export via **`File → Save Assembled Structure`** (`.xyz`, `.pdb`, `.mol`, or `.mol2`).

---

<p align="center">
  <a href="../01_AuNP_MUA_Functionalization/README.md">&larr; Tutorial 1: Gold Nanoparticle</a> &nbsp;|&nbsp;
  <a href="../README.md">Tutorial Index</a> &nbsp;|&nbsp;
  <a href="../03_Molecule_Coupling_and_Builder/README.md"><strong>Next: Tutorial 3 — Molecule Coupling & Geometry Builder &rarr;</strong></a>
</p>
