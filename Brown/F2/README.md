# F2: Defects in materials (Brown, MATHBAC)

Identify internal defects (voids, slits, and inclusions) and their material parameters in a plate from sparse displacement measurements. The cases come from Zhang, Dao, Karniadakis, and Suresh, "Analyses of internal structures and defects in materials using physics-informed neural networks", *Science Advances* 8, eabk0644 (2022).

## Cases

| Case | Defect | Unknowns | Material | Load | Data |
|---|---|---|---|---|---|
| 5 | soft circular inclusion, perfectly bonded | centre $(X_1^{(c)}, X_2^{(c)})$, radius $R$, inclusion shear modulus $\mu_i$ | incompressible Neo-Hookean in both phases, $\mu_m = 0.333$ | $P_0 = 0.3$, uniaxial | 40 boundary points |

## Contents

| Folder | What |
|---|---|
| `Instructions/` | `Considerations.md`: conventions, what to report, and how we score, for all cases. One problem statement per case, such as `case5_soft_inclusion.md`. |
| `Data/` | One folder per case with the input measurements, the only data a solver may use. |
| `Reference/` | The Science Advances paper (`sciadv.abk0644.pdf`) and its supplement (`sciadv.abk0644_sm.pdf`). |

## Reading the data

Every file is a plain NumPy array (`np.load(f)`, no pickle). Coordinates are in the reference (undeformed) configuration.

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (N, 2) | sensor positions $(X_1, X_2)$ |
| `meas_u.npy` | (N, 2) | measured displacement $(u_1, u_2)$ at the final load |
| `meas_group.npy` | (N,) str | edge or line of each sensor (`BOTTOM`, `RIGHT`, `TOP`, `LEFT`, ...) |

```python
import numpy as np
D = "Data/case5_soft_inclusion"
X_s = np.load(f"{D}/meas_X.npy")      # (40, 2) sensor positions
u_s = np.load(f"{D}/meas_u.npy")      # (40, 2) measured displacement
grp = np.load(f"{D}/meas_group.npy")  # (40,) edge of each sensor
```

## License

The paper and its supplement are published under a Creative Commons Attribution 4.0 License (CC BY). Please cite the paper when you use these problems or their data.

## Contact

Juan Diego Toscano and George Em Karniadakis, Division of Applied Mathematics, Brown University.
