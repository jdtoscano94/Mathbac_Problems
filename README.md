# F2: Defects in materials (Brown, MATHBAC)

Identify a circular inclusion and its stiffness in a hyperelastic plate from boundary displacements. The instance is case 5 of Zhang, Dao, Karniadakis, and Suresh, "Analyses of internal structures and defects in materials using physics-informed neural networks", *Science Advances* 8, eabk0644 (2022).

## Problem

A square plate $S = [-0.5, 0.5]^2$ of incompressible Neo-Hookean material (shear modulus $\mu_m = 0.333$) contains one perfectly bonded circular inclusion of another incompressible Neo-Hookean material. The plate is in plane strain and finite deformation. A dead traction $P_0 = 0.3$ stretches it on $X_1 = \pm 0.5$, the top and bottom edges are traction-free, and a pin and a roller at the bottom corners remove rigid motion.

The unknowns are the centre $(X_1^{(c)}, X_2^{(c)})$, the radius $R$, and the shear modulus $\mu_i$ of the inclusion. The data are the displacements at 40 points on the outer boundary (10 per edge), noise-free, with $|\mathbf u|$ up to about 0.51. The task is to find the four unknowns and the full fields $\mathbf u$ and $p$ on $S$.

The full statement, with the governing equations and the boundary and interface conditions, is in `problem/User_Question.md`.

## Contents

| Folder | What |
|---|---|
| `problem/` | `User_Question.md`: the complete problem statement. |
| `data/train/` | The 40 boundary measurements, the only data a solver may use. |
| `paper/` | The Science Advances paper (`sciadv.abk0644.pdf`) and its supplement (`sciadv.abk0644_sm.pdf`). |

## Reading the data

Every file is a plain NumPy array (`np.load(f)`, no pickle). All quantities are dimensionless, with lengths in units of the plate side and stresses in the units of $\mu$. Coordinates are in the reference (undeformed) configuration.

The sensors sit at $-0.45, -0.35, \dots, 0.45$ on each edge. Rows are ordered by edge (BOTTOM 0 to 9, RIGHT 10 to 19, TOP 20 to 29, LEFT 30 to 39), each in increasing coordinate. The measurements are taken at the final load.

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (40, 2) | sensor positions $(X_1, X_2)$ |
| `meas_u.npy` | (40, 2) | measured displacement $(u_1, u_2)$ |
| `meas_group.npy` | (40,) str | edge of each sensor |

```python
import numpy as np
D = "data/train"
X_s = np.load(f"{D}/meas_X.npy")      # (40, 2) sensor positions
u_s = np.load(f"{D}/meas_u.npy")      # (40, 2) measured displacement
grp = np.load(f"{D}/meas_group.npy")  # (40,) 'BOTTOM' | 'RIGHT' | 'TOP' | 'LEFT'
```

## Scoring

The reference solution comes from Abaqus/Standard with CPE8H hybrid elements (53,299 nodes). It contains the true inclusion and the full displacement, stress, and strain fields. We keep it for scoring: please send us the identified $(X_1^{(c)}, X_2^{(c)}, R, \mu_i)$ and the fields $\mathbf u$ and $p$ on a grid or at points of your choice, and we will compare them with the reference.

## License

The paper and its supplement are published under a Creative Commons Attribution 4.0 License (CC BY). Please cite the paper when you use this problem or its data.

## Contact

Juan Diego Toscano and George Em Karniadakis, Division of Applied Mathematics, Brown University.
