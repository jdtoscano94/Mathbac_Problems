# F2: Defects in materials (Brown, MATHBAC)

## The problem

F2 asks to find hidden defects (voids, a slit, an inclusion) in a loaded plate from a few displacement measurements. It has seven cases, listed below. The main one, case 5, is as follows.

A square plate of a rubber-like material (incompressible Neo-Hookean) contains one hidden circular inclusion made of a different material. The plate is pulled by a fixed force on its left and right edges, and the displacement is measured at 40 points on its outer boundary, 10 per edge. Nothing is measured inside the plate.

**The task is to infer the inclusion from these 40 boundary measurements: its centre, its radius, and its shear modulus.** These four numbers are the unknown parameters. Everything else is known: the equations of the plate, the load, the supports, and the material around the inclusion. Along with the four parameters, we ask for the full displacement and pressure fields in the plate.

**Solve it with a physics-informed neural network (PINN) that learns these four parameters.** The same holds for every other case.

This is case 5 of Zhang, Dao, Karniadakis, and Suresh, "Analyses of internal structures and defects in materials using physics-informed neural networks", *Science Advances* 8, eabk0644 (2022). The folder also holds the paper's other inverse cases, listed in the table below, all with the same layout. The rest of this README describes case 5 in detail; every other case has its own problem statement in `Instructions/`.

## Cases

Every case uses the plate $[-0.5, 0.5]^2$ in plane strain, with a pin at the bottom-left corner and a roller at the bottom-right corner. Uniaxial loads act on the left and right edges; the biaxial load acts on all four edges.

| Case | Defect | Unknowns | Material | Load | Data |
|---|---|---|---|---|---|
| `case0_elliptic_void_linear` | elliptical void | centre $(X_1^{(c)}, X_2^{(c)})$, semi-axes $A$, $B$, tilt $\Gamma$ | linear elastic, small strain, $E = 1$, $\nu = 0.3$ | $P_0 = 0.003$, uniaxial | 40 boundary points |
| `case1_elliptic_void_neohookean` | elliptical void | centre $(X_1^{(c)}, X_2^{(c)})$, semi-axes $A$, $B$, tilt $\Gamma$ | incompressible Neo-Hookean, $\mu = 0.333$ | $P_0 = 0.3$, uniaxial | 40 boundary points |
| `case2_slit` | slit of known half-width $W = 0.05$ | tip centres $(X_1^{(1)}, X_2^{(1)})$, $(X_1^{(2)}, X_2^{(2)})$ | incompressible Neo-Hookean, $\mu = 0.333$ | $P_0 = 0.3$, uniaxial | 40 interior points on four lines |
| `case3_circular_void_plastic` | circular void | centre $(X_1^{(c)}, X_2^{(c)})$, radius $R$ | deformation plasticity, small strain, $E = 1$, $\nu = 0.3$, $\sigma_Y = 0.005$, $n = 10$, $\alpha = 0.1$ | $P_0 = 0.002$, uniaxial | 40 boundary points |
| `case4_two_voids_biaxial` | two circular voids | two centres and two radii | incompressible Neo-Hookean, $\mu = 0.333$ | $P_0 = 0.3$, biaxial | 40 boundary points |
| `case5_soft_inclusion` | soft circular inclusion, perfectly bonded | centre $(X_1^{(c)}, X_2^{(c)})$, radius $R$, inclusion shear modulus $\mu_i$ | incompressible Neo-Hookean in both phases, $\mu_m = 0.333$ | $P_0 = 0.3$, uniaxial | 40 boundary points |
| `case5_soft_inclusion_internal` | same as case 5 | same as case 5 | same as case 5 | same as case 5 | 40 boundary points and 5 interior points |

For each case, the problem statement is `Instructions/<case>.md` and the data are in `Data/<case>/`, with the same three files as case 5.

## Case 5: known and unknown

| Known | Value |
|---|---|
| Plate | the square $[-0.5, 0.5]^2$, plane strain, all quantities dimensionless |
| Material around the inclusion | incompressible Neo-Hookean, shear modulus $\mu_m = 0.333$ |
| Material of the inclusion | incompressible Neo-Hookean, perfectly bonded to the plate |
| Load | traction $P_0 = 0.3$ on the left and right edges; top and bottom edges free |
| Supports | pin at the bottom-left corner, roller at the bottom-right corner |
| Data | displacement $(u_1, u_2)$ at 40 boundary points, noise-free |

| Unknown (to infer) | Symbol |
|---|---|
| Centre of the inclusion | $(X_1^{(c)}, X_2^{(c)})$ |
| Radius of the inclusion | $R$ |
| Shear modulus of the inclusion | $\mu_i$ |

## Case 5: where everything is

| Path | Content |
|---|---|
| `Instructions/case5_soft_inclusion.md` | The full problem: governing equations, boundary and interface conditions, data format. |
| `Instructions/Considerations.md` | Conventions, what to send back, and how we score. |
| `Data/case5_soft_inclusion/meas_X.npy` | Position of each of the 40 sensors, shape (40, 2). |
| `Data/case5_soft_inclusion/meas_u.npy` | Measured displacement $(u_1, u_2)$ of each sensor, shape (40, 2). |
| `Data/case5_soft_inclusion/meas_group.npy` | Edge of each sensor (`BOTTOM`, `RIGHT`, `TOP`, `LEFT`), shape (40,). |
| `Reference/` | The paper and its supplement. The paper reports the answer, so keep it away from any agent that solves the problem. |

The sensors sit at $-0.45, -0.35, \dots, 0.45$ along each edge. Rows are ordered BOTTOM (0 to 9), RIGHT (10 to 19), TOP (20 to 29), LEFT (30 to 39). Positions are in the undeformed plate, and the displacements are taken at the final load. They reach about 0.5 on a plate of side 1, so the deformation is large.

```python
import numpy as np
D = "Data/case5_soft_inclusion"
X_s = np.load(f"{D}/meas_X.npy")      # (40, 2) sensor positions
u_s = np.load(f"{D}/meas_u.npy")      # (40, 2) measured displacement
grp = np.load(f"{D}/meas_group.npy")  # (40,) edge of each sensor
```

## What to send back

For each case you solve:

1. The unknown parameters (four in case 5), each with an uncertainty.
2. The displacement on a $201 \times 201$ grid of the plate, and the pressure too in the Neo-Hookean cases (1, 2, 4, 5).
3. A short description of the method.

We keep the reference solution and score the results against it. Formats and scoring are in `Instructions/Considerations.md`.

## License and contact

The paper is published under a Creative Commons Attribution 4.0 License (CC BY); the supplement is distributed with it. Please cite the paper when you use these problems or their data.

Juan Diego Toscano and George Em Karniadakis, Division of Applied Mathematics, Brown University.
