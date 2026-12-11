# F2: Defects in materials (Brown, MATHBAC)

## The problem

A square plate of a rubber-like material (incompressible Neo-Hookean) contains one hidden circular inclusion made of a different material. The plate is pulled by a fixed force on its left and right edges, and the displacement is measured at 40 points on its outer boundary, 10 per edge. Nothing is measured inside the plate.

**The task is to infer the inclusion from these 40 boundary measurements: its centre, its radius, and its shear modulus.** These four numbers are the unknown parameters. Everything else is known: the equations of the plate, the load, the supports, and the material around the inclusion. Along with the four parameters, we ask for the full displacement and pressure fields in the plate.

The instance is case 5 of Zhang, Dao, Karniadakis, and Suresh, "Analyses of internal structures and defects in materials using physics-informed neural networks", *Science Advances* 8, eabk0644 (2022). Other cases from the same paper (voids, a slit, two voids) will be added here with the same layout.

## Known and unknown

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

## Where everything is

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

1. The four parameters, each with an uncertainty.
2. The displacement and pressure on a $201 \times 201$ grid of the plate.
3. A short description of the method.

We keep the reference solution and score the results against it. Formats and scoring are in `Instructions/Considerations.md`.

## License and contact

The paper and its supplement are published under a Creative Commons Attribution 4.0 License (CC BY). Please cite the paper when you use this problem or its data.

Juan Diego Toscano and George Em Karniadakis, Division of Applied Mathematics, Brown University.
