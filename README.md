# Halbach type simulations
In this repository there are two web based simulators for calculating and visualizing the magnetic fields in multiple dipole systems. The first one is a derivation of the known Halbach array in which multiple segments, with defined orientation, lead to a direction controlled magnetic field. The second one is an extension of the Halbach model by using a radial arrangement of dipoles distributed along spherical lattices (C60 fullerene, Lebedev grids, and Fibonacci spheres).

# 1. Halbach Ring Simulator

The `Halbach.html` is an interactive, web-based 3D simulator for calculating and visualizing the magnetic fields of finite-length Halbach rings. This program was initially created in LabVIEW during 2014–2018 for a Hall measuring system (see my repos) and upgraded recently with a local Qwen-Coder 70b, then further improved with Gemini 3.1 and Claude Sonnet 4.6 / Opus 4.7.

Version 2 adds two concentric rings with independent geometry and an optional inter-ring phase optimizer, making it a practical tool for designing shimmed or compound Halbach magnets. Version 2.5 extends the model to **per-ring magnet shape and pole count** — so Ring 1 can be eight cylindrical magnets while Ring 2 is twelve parallelepiped tiles — along with a **STEP (AP214) exporter** for direct import into CAD, and a proper shape-aware **collision check** with a user-defined minimum gap. Version 2.7 refers all field figures to the **mid-plane of the magnet stack**, reports the centre field before and after a rotation search, and uses a more accurate cylinder integration.

## A. Mathematical Model

This simulator does not rely on infinite-length approximations. It computes the exact 3D magnetic field for discrete, finite-size magnets using the **Equivalent Surface Current Method** with **Biot–Savart integration** for cylinders, and the **Furlani closed-form scalar-potential model** for parallelepipeds.

### 1. Cylindrical magnets — equivalent current solenoid
A uniformly magnetized cylinder with remanence $B_r$ is modeled as a solenoid carrying an azimuthal surface current density:

$$K = \frac{B_r}{\mu_0} \text{ [A/m]}$$

The field of a single infinitesimally thin current ring of radius $a$ is given by the exact closed-form Biot–Savart expressions. For a point at radial distance $\rho$ and axial distance $\zeta$ from the ring, the field uses the complete elliptic integrals of the first ($K$) and second ($E$) kind:

$$B_{axial} = \frac{\mu_0 I}{2\pi \sqrt{Q}} \left[ K(m) + E(m) \frac{a^2 - \rho^2 - \zeta^2}{D} \right]$$

$$B_{radial} = \frac{\mu_0 I}{2\pi \rho \sqrt{Q}} \left[ -K(m) + E(m) \frac{a^2 + \rho^2 + \zeta^2}{D} \right]$$

$$Q = (a+\rho)^2 + \zeta^2 \qquad D = (a-\rho)^2 + \zeta^2 \qquad m = \frac{4a\rho}{Q}$$

To find the field of a solid cylindrical magnet, the simulator integrates current loops along the cylinder's axis from $-L/2$ to $+L/2$. Away from the magnet surface (farther than $L/4$ from the current sheet) it uses a 16-point Gauss–Legendre rule, accurate to about $10^{-6}$ or better; closer to the surface it uses a midpoint rule with at least `N_RINGS = 32` loops, refined so the loop spacing stays below half the distance to the surface. This captures the severe 3D end-leakage (fringe fields) that occurs in short arrays.

### 2. Parallelepiped magnets — Furlani analytical model
For cuboid magnets, the simulator uses the closed-form expressions by E. P. Furlani (*Permanent Magnet and Electromechanical Devices*, 2001). The scalar magnetic potential of a uniformly magnetized rectangular block is integrated over its six charge faces, yielding an exact, singularity-free expression for all three components of $\vec{B}$ at any external point. No numerical integration is used — this path is strictly analytical.

### 3. Halbach superposition
For a single ring of $N$ magnets of order $k$, the angular position of the $i$-th magnet is $\theta_i = i \cdot (2\pi/N)$ and its magnetization direction lies in the XY plane at angle:

$$\varphi_i = k \cdot \theta_i$$

* $k=1$: Radial magnetization — zero field on the axis, field mostly outside the ring.
* $k=2$: Uniform dipole field across the bore.
* $k=3$: Quadrupole field (linear gradient).
* $k=4$: Sextupole.

For two rings, each ring has its own pole count $N_r$ and an optional **phase offset** $\Delta_r$ that rigidly rotates the entire pattern — positions *and* moment directions — around the Z axis:

$$\theta_{r,i} = i \cdot \frac{2\pi}{N_r} + \Delta_r \qquad \varphi_{r,i} = k \cdot i \cdot \frac{2\pi}{N_r} + \Delta_r$$

The pattern needs more than $2k$ magnets per ring; with fewer the moments alias to a different order and the tool shows a warning.

The global field at any evaluation point is the linear superposition of the contributions from every magnet in every ring, computed through the appropriate kernel (cylinder or cuboid) for that ring's shape.

## B. Core Functions

### Physics kernels
* **`ellipticKE(m)`** — computes the complete elliptic integrals $K(m)$ and $E(m)$ simultaneously using the fast-converging Arithmetic–Geometric Mean (AGM) algorithm.
* **`ringField(a, I, rho, zeta)`** — returns the $\{B_{axial}, B_{radial}\}$ components for a single current loop in its local cylindrical frame.
* **`cylinderField(px, py, pz, cx, cy, cz, mux, muy, muz, a_mm, halfL_mm, Br)`** — handles the coordinate transformation for a cylindrical magnet. It translates the evaluation point into the local frame of a cylinder centered at `(cx, cy, cz)` with radial magnetization vector `(mux, muy, muz)`, integrates `ringField` along the cylinder length, and transforms the local result back into global $\{B_x, B_y, B_z\}$.
* **`cuboidField(px, py, pz, cx, cy, cz, mux, muy, muz, hW, hH, hL, Br)`** — Furlani analytical formula for a parallelepiped of half-widths $(h_W, h_H, h_L)$. Returns $\{B_x, B_y, B_z\}$ directly in global coordinates.

### Global summation and geometry
* **`_sumField(x, y, z, params)`** — loops over both rings (and every magnet within each ring), reading the ring-specific shape, pole count, placement radius, phase offset and dimensions, then calls the appropriate kernel and accumulates the vector field.
* **`fieldAtWithParams(x, y, z, params)`** — scalar magnitude $|\vec{B}|$ from `_sumField`.
* **`stackCentreZ(params)`** — mid-plane of the magnet stack (midpoint of the lowest and highest ring Z shift). The centre field, the test sphere and the XY map are all taken there, so an asymmetric stack is still evaluated at its own centre.
* **`checkCollisions(params, minGap)`** — shape-aware clearance test based on the Separating Axis Theorem applied to each magnet's oriented bounding box (radial × tangential × axial half-extents), evaluated pairwise (exact for magnets at the same height, conservative for cylinders at different heights). Correctly handles mixed shapes and unequal pole counts between rings, honours the user's **Min Gap** setting, and reports the worst offending pair in the legend and tooltip.

### User Interface & Projections
* **`computeStats(...)`** — evaluates the field at specific geometrical points to populate the UI: centre field on the axis at the stack mid-plane, peak leakage on the holder outer diameter (180 angles in the mid-plane and in each ring plane), and the inhomogeneity over a user-defined test sphere.
* **Inhomogeneity** — peak-to-peak $|\vec{B}|$ over 768 points on the test-sphere surface plus its centre, divided by $|\vec{B}|$ at the centre. Only the surface is sampled because the maximum of $|\vec{B}|$ cannot lie inside a source-free volume. It is defined for $k=2$ only; other orders show "n/a".
* **`estimateOptimalOffset()`** — rotation search for Ring 2 ($k=2$): a 3° scan refined to 0.25°, then validated on the dense point set. Rotations whose holder pockets are valid rank first. The result reports the centre field before and after — rotating a ring improves relative homogeneity partly by cancelling field — and, when it exists, the more homogeneous rotation that the open-top holder cannot accommodate.
* **`drawSingleMap(plane)`** — renders the 2D cross-sectional heatmaps (XY, XZ, YZ). Generates an off-screen bitmap, computes the field scalar at each pixel, maps it to a color gradient, and calculates continuous isolines. Overlays projected 2D vectors or out-of-plane flux indicators ($\odot$, $\otimes$).

## C. Exports
* **PDF report** — parameters, computed stats, 3D render, 2D heatmaps and, if present, the collision warning in a single compressed document.
* **STEP (AP214)** — pure-JavaScript STEP writer emitting `MANIFOLD_SOLID_BREP` entities for every magnet (hidden or not) and the holder. The file is an assembly (`HalbachArray`) in which each magnet (`Ring1_Magnet1`, …) and the `Holder` is a separate named part, already placed in world coordinates. Cylinders are built from two circular `ADVANCED_FACE` caps and a lateral `CYLINDRICAL_SURFACE`; cuboids are six planar faces; the holder is a tube centred on $z=0$ with one open-top rectangular pocket per magnet (magnet envelope plus clearance); stacked magnets with the same footprint share one deeper pocket. Export is refused while magnets collide, pockets overlap, or the holder is too thin. The file opens directly in FreeCAD, SolidWorks, and Fusion 360.

---

# 2. Mandhala — Radial Sphere Simulator

`Mandhala.html` is an interactive 3D simulator for designing and optimizing a spherical arrangement of permanent cylindrical magnets. It models radially oriented dipoles on various spherical lattices and computes the resulting magnetic field using the same exact Biot–Savart formulation as the Halbach ring simulator.

The design intent is to produce a strong, homogeneous field along the X direction (for Hall measurements) while keeping a clear bore along the Z axis for inserting a sample. To achieve this, the polarity pattern is assigned by hemisphere (e.g., $x \geq 0$ facing inward, $x < 0$ facing outward) so that the net field at the center points entirely along +X.

Compared to a commercial Halbach cylinder (typically €1k–10k, with a hard compromise between field strength and bore size), this configuration is cheap to prototype: the holder prints in PLA/PETG/PEEK on a 3D printer, and this tool lets you iterate on the geometry.

---

## A. Features

### Physics-Based Simulation
Uses an exact 3D Biot–Savart surface-current engine: each finite cylindrical magnet of remanence $B_r$ is modeled by its continuous azimuthal surface current sheet $K = B_r / \mu_0$, integrated along the cylinder axis via **adaptive 8-point Gauss–Legendre quadrature** with geometrically graded panels near the current sheet, complete elliptic integrals $K(m), E(m)$ (AGM), and a 6th-order near-axis power series to avoid catastrophic cancellation.

The UI reports $|B|$, $B_x$, $B_y$, $B_z$ at the center, and two dimensionless figures in **parts per million (ppm)** over the spherical test volume:
- **Homogeneity (`ppm |B|`)** — $(|B|_{\max} - |B|_{\min}) / |B(0)| \times 10^6$. This is the quantity the optimizer targets and the one the maps plot.
- **YZ transverse leak (`ppm YZ`)** — $\max \sqrt{B_y^2+B_z^2} / |B_x(0)| \times 10^6$. Reported only: a transverse component of relative size $\varepsilon$ changes $|B|$ by $\varepsilon^2/2$.

A **tolerance check** (Monte-Carlo) estimates how the homogeneity degrades when each magnet has a random remanence error and a random tilt.

### Lattices and Configuration
The simulator supports three spherical distributions, automatically removing polar caps to form the Z-axis bore and YZ-plane ($x = 0$) sites where the hemispheric radial polarity flips:
- **C60 Mandhala (48 dipoles, 7 $D_{2h}$ orbits):** Derived from the $C_{60}$ (truncated icosahedron) vertices. Removing the two hexagonal caps ($|z| \ge 0.8$) leaves 48 dipoles with full $D_{2h}$ symmetry, ensuring $B_y = B_z = 0$ at the center by construction.
- **Lebedev-110 (`ld0110`, 90 dipoles, 14 $D_{2h}$ orbits):** Exact degree-17 octahedral quadrature grid ($A_1 + A_3 + 3B + C = 110$ nodes). Removing polar caps ($|z| \ge 0.9$) and YZ-plane sites ($|x| \le 10^{-3}$) leaves 90 dipoles in 14 symmetry orbits for high-order multipole suppression.
- **Mirrored Fibonacci Sphere (Tunable $N = 20\dots 400$):** One octant is seeded from a golden-angle spiral, relaxed by mutual repulsion, and reflected through the three coordinate planes. It is quasi-uniform with no rotational symmetry, which spreads ("whitens") harmonic errors across multipole orders, but keeps the $D_{2h}$ mirror symmetry so that $B_y = B_z = 0$ at the center by construction. $N$ is rounded to a multiple of 8.

User-adjustable parameters include inner/outer shell radii, test volume radius, magnet diameter and length, minimum physical magnet gap, holder bore clearance, an optional **Z-axis access bore** (automatically bounded against magnet pockets), and remanence ($B_r$). Close dipole pairs are automatically offset outward via per-magnet minimum offset bounds so irregular or dense lattices remain collision-free.

### Visualization and Field Mapping
- **Interactive 3D Scene:** Singularity-free spherical orbit, view-plane pan, and auto-scaled zoom via Three.js, showing the inner cavity, outer bounding shell, Z access bore walls, test volume wireframe, and N/S color-coded dipoles (or symmetry-orbit colors and dipole indices).
- **2D Heatmaps:** Worker-accelerated $|B|$ maps in the XY, XZ, and YZ planes across the test sphere, with adaptive high-precision colorbar bounds and live cursor coordinate/field readout.
- **Bore Z-Profile:** Two-panel Z-axis plot displaying full-bore $B_x, B_y, B_z$ (in Tesla across $\pm R_{\text{outer}}$) alongside test-zone $\Delta B_x / B_{x0}$ and $|B_{yz}| / B_{x0}$ deviations (in ppm across $\pm R_{\text{test}}$).
- **Schlegel Diagram:** Interactive toolbar view and printable PDF map using stereographic projection from the $+Z$ pole, with adaptive local-neighbor topology edges, $+X / +Y$ orientation axes, dynamic node sizing, and hemispheric polarity color coding.

### Optimization (Simulated Annealing)
Parallel multi-threaded simulated annealing in Web Workers optimizes the radial offsets of the dipoles:
- **Constrained Targets:** Two coupled inputs — **Max inhomogeneity (ppm)** (peak-to-peak of $|B|$) and **Min Field $|B_x|$ (T)** — where the last edited box serves as the hard constraint and the other becomes the optimization objective.
- **Tabulated Search & Dense Validation:** Exploiting the Harmonic Maximum Principle ($\nabla^2 \vec{B} = 0$ inside the source-free bore), the workers tabulate each symmetry group's field on 154 boundary points using 4-point cubic Lagrange interpolation, refine each restart with coordinate golden-section polish, and validate finalists by direct Biot–Savart integration on **698 independent volume/boundary points**.
- **Symmetry Locking:** All three lattices are $D_{2h}$-symmetric; locking symmetry groups mirror-equivalent dipoles into orbits (7 or 14 DOF, about $N/8$ for Fibonacci), preserving exact cancellation of $B_y, B_z$ at the center; unlocking optimizes every dipole independently.

### Export (PDF, CSV, STEP)
- **PDF Report:** Generates a multi-page report with simulation parameters, 698-point validated field statistics, multi-angle 3D renders, offscreen-rendered XY/XZ/YZ heatmaps, the two-panel Z-bore profile, the Schlegel diagram, and a complete **Dipole Table**.
- **CSV (Shop):** Exports per-dipole spherical angles ($\theta, \varphi$), direction cosines, radial seat/center/outer positions, pocket machining depth from the outer shell rim, Cartesian pole coordinates, and inward pole orientation (`N`/`S`).
- **STEP (AP214):** Provides two pure-JavaScript manifold `CLOSED_SHELL` B-rep exports for CAD/CAM and 3D printing:
  - **`STEP (holder)`:** The machinable/printable spherical shell from `Inner R` to `Outer R` with **stepped radial pockets** (outer clearance pocket stepping down at an annular planar seat at each magnet's exact optimized radius $R + \text{offset}_i$ to an inner retaining lip aperture), optional polar Z access bores, and exact analytical arc splitting across the `SPHERICAL_SURFACE` periodic seam.
  - **`STEP (magnets)`:** All solid cylindrical magnets placed at their optimized 3D positions for assembly verification and BOM checks.

---

# Notes
## Beyond $C_{60}$: Quasicrystals and Aperiodic Magnetic Geometries

Exploring geometries beyond the $C_{60}$ lattice makes physical sense for improving field homogeneity. While the $C_{60}$ structure is nice, its high degree of **discrete rotational symmetry** dictates the amplitudes of specific harmonic distortions in the bore. By moving to other distributions, we can change how the field decays.

### 1. The Harmonic Problem with $C_{60}$
In the $C_{60}$ Mandhala setup, 48 dipoles are placed on an $I_h$ lattice. The magnetic potential $\Phi$ inside the bore is a solution to Laplace's equation in spherical harmonics. High-symmetry lattices eliminate many low-order terms but "stack" the remaining error into specific, high-amplitude harmonic spikes.

### 2. Lebedev Quadrature Grids
Lebedev grids are designed to integrate polynomials on the surface of a sphere with high precision. By placing magnets at Lebedev points and allowing the SA algorithm to weight their "strengths" (by varying their radial distance), we actively decrease specific multipole moments. The Mandhala simulator now implements the Lebedev-110 solid as a base structure for this exact reason.

### 3. The Case for Fibonacci Spheres
A Fibonacci Lattice on a sphere breaks discrete rotational symmetry entirely. (The simulator keeps only the three mirror planes, which are needed for $B_y = B_z = 0$ at the center.) 
* **Spectral Whitening:** By breaking symmetry, the harmonic distortion is "spread" across the entire spectrum. Instead of massive, specific-order distortions, the error is distributed into many tiny, negligible errors across all orders. This is now fully testable in the simulator.

### 4. Practical Implementation
While Fibonacci and Lebedev distributions offer theoretical improvements, non-standard radial angles make conventional machining complex, making 3D printing (PLA/PETG/PEEK) ideal. Both the stepped spherical holder (with exact mechanical magnet seats and optional Z access bore) and the magnet set can be exported directly as manifold AP214 STEP files for SolidWorks and FreeCAD 1.0+, alongside a shop CSV and a printable Schlegel assembly diagram (a reminder of my old fullerene chemistry work).

---

last updated 4 December 2026