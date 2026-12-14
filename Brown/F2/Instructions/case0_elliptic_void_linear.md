# Identification of an Internal Elliptical Void in a Linear Elastic Plate from Boundary Displacements

## Setting

A square plate of linear elastic material contains a single internal void of unknown location, size, aspect ratio and orientation. The plate is stretched by a uniaxial traction on two opposite edges, and the in-plane displacement is measured only at 40 points on the outer boundary. The goal is to **identify the void geometry** from these boundary measurements, and to recover the full displacement field of the plate.

## Governing equations (forward model)

Plane strain, small strain, quasi-static, no body force. All quantities are dimensionless (lengths in units of the plate side length, stresses in the same units as $E$). Coordinates $\mathbf{X} = (X_1, X_2)$ are in the reference (undeformed) configuration, and $\mathbf{u}(\mathbf{X})$ is the displacement.

Small strain (plane strain: $\varepsilon_{33} = \varepsilon_{13} = \varepsilon_{23} = 0$):

$$
\boldsymbol{\varepsilon} = \frac{1}{2}\left(\nabla \mathbf{u} + \nabla \mathbf{u}^{T}\right).
$$

Isotropic linear elasticity:

$$
\boldsymbol{\sigma} = \lambda \operatorname{tr}(\boldsymbol{\varepsilon}) \mathbf{I} + 2 \mu \boldsymbol{\varepsilon}, \qquad \lambda = \frac{E \nu}{(1+\nu)(1-2\nu)}, \qquad \mu = \frac{E}{2(1+\nu)}.
$$

Equilibrium in the solid region $\Omega$:

$$
\nabla \cdot \boldsymbol{\sigma} = \mathbf{0}, \qquad \mathbf{X} \in \Omega.
$$

### Known parameters
- Young's modulus $E = 1$ and Poisson's ratio $\nu = 0.3$.
- Load magnitude $P_0 = 0.003$.

## Domain and void

The plate occupies the reference square $S = [-0.5, 0.5]^2$. Inside it there is exactly one void $E_v$, whose location, size, aspect ratio and orientation are not known. The solid region is

$$
\Omega = S \setminus \overline{E_v}.
$$

What is known about the void:
- It is an ellipse: $E_v = \left\lbrace \mathbf{X} : \left(\frac{(\mathbf{X}-\mathbf{c})\cdot\mathbf{e}_A}{A}\right)^2 + \left(\frac{(\mathbf{X}-\mathbf{c})\cdot\mathbf{e}_B}{B}\right)^2 \lt 1 \right\rbrace$, with centre $\mathbf{c} = (X_1^{(c)}, X_2^{(c)})$, semi-major axis $A$, semi-minor axis $B$ ($A \ge B \gt 0$), $\mathbf{e}_A = (\cos\Gamma, \sin\Gamma)$, $\mathbf{e}_B = (-\sin\Gamma, \cos\Gamma)$, and $\Gamma \in (-90^\circ, 90^\circ]$ the tilt of the major axis measured counter-clockwise from $+X_1$.
- It lies strictly inside the plate: $\overline{E_v} \subset (-0.5, 0.5)^2$.

Nothing else is known about it. Report $\Gamma$ in degrees.

## Boundary conditions

With $\mathbf{N}$ the outward normal:

- **Loaded edges** $X_1 = \pm 0.5$: uniform normal traction, $\boldsymbol{\sigma} \mathbf{N} = P_0 \mathbf{N}$.
- **Unloaded edges** $X_2 = \pm 0.5$: traction-free, $\boldsymbol{\sigma} \mathbf{N} = \mathbf{0}$.
- **Void boundary** $\partial E_v$: traction-free, $\boldsymbol{\sigma} \mathbf{N} = \mathbf{0}$, where $\mathbf{N}$ points out of the solid (into the void).
- **Rigid-body supports** (the edge loads are self-equilibrated; these only remove rigid motion):
  - corner $(-0.5, -0.5)$ pinned: $u_1 = u_2 = 0$;
  - corner $(0.5, -0.5)$ roller: $u_2 = 0$.

## Data

**Path:** `Data/case0_elliptic_void_linear/`. All files are plain `.npy` (`np.load(f)`, no pickle).

### Measurements

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (40, 2) | measurement points, reference coordinates: 10 per outer edge at $-0.45, -0.35, \dots, 0.45$ |
| `meas_u.npy` | (40, 2) | measured displacement $(u_1, u_2)$ at those points, at the final load |
| `meas_group.npy` | (40,) | edge of each point: `BOTTOM`, `RIGHT`, `TOP`, `LEFT` |

Rows are ordered BOTTOM (0 to 9), RIGHT (10 to 19), TOP (20 to 29), LEFT (30 to 39), each in increasing coordinate. The measurements are noise-free. Displacements are small (up to $\lvert \mathbf{u} \rvert \approx 0.008$ on a plate of side 1), consistent with the small-strain model.

## Inverse problem statement

Given only the 40 boundary displacement measurements, the known material ($E$, $\nu$), the load ($P_0$), the boundary conditions and what is known about the void, find the void $E_v$ (centre $\mathbf{c}$, axes $A$ and $B$, tilt $\Gamma$) and the displacement field $\mathbf{u}$ on $\Omega = S \setminus \overline{E_v}$ such that $\mathbf{u}$ satisfies the governing equations and boundary conditions on $\Omega$ and matches the measured displacements at the measurement points.

## Method

Solve the problem with a physics-informed neural network (PINN) that learns the centre, semi-axes, and tilt of the void.
