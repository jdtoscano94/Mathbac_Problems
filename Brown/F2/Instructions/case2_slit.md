# Identification of a Slit-Shaped Void in a Hyperelastic Plate from Interior Displacements

## Setting

A square plate of incompressible Neo-Hookean material contains a single slit-shaped void: all points within a known distance $W$ of a straight segment. The position, length and orientation of the segment are not known. The plate is stretched by a uniaxial dead traction on two opposite edges, and the in-plane displacement is measured at 40 points on four lines inside the plate. The goal is to **identify the slit (the centres of its two rounded tips)** from these measurements, and to recover the full deformation of the plate.

## Governing equations (forward model)

Plane strain, finite deformation, quasi-static, no body force. All quantities are dimensionless (lengths in units of the plate side length, stresses in the same units as $\mu$). Coordinates $\mathbf{X} = (X_1, X_2)$ are in the reference (undeformed) configuration; $\mathbf{u}(\mathbf{X})$ is the displacement, so the deformed position is $\mathbf{x} = \mathbf{X} + \mathbf{u}$.

Kinematics:

$$
\mathbf{F} = \mathbf{I} + \frac{\partial \mathbf{u}}{\partial \mathbf{X}}, \qquad J = \det \mathbf{F},
$$

where $\mathbf{F}$ is the $2\times 2$ in-plane deformation gradient (plane strain: $F_{33} = 1$, no out-of-plane displacement).

Incompressible Neo-Hookean material, strain energy $W_s = \frac{\mu}{2}(I_1 - 3)$ with the incompressibility constraint $J = 1$. The first Piola-Kirchhoff stress is

$$
\mathbf{P} = \mu \mathbf{F} - p \mathbf{F}^{-T},
$$

where $p(\mathbf{X})$ is the hydrostatic pressure (Lagrange multiplier of the incompressibility constraint), an unknown field. The Cauchy stress is $\boldsymbol{\sigma} = \mu \mathbf{F}\mathbf{F}^{T} - p \mathbf{I}$.

Equilibrium and incompressibility in the solid region $\Omega$:

$$
\nabla_{\mathbf{X}} \cdot \mathbf{P} = \mathbf{0}, \qquad \det \mathbf{F} = 1, \qquad \mathbf{X} \in \Omega.
$$

### Known parameters
- Shear modulus $\mu = 0.333$.
- Load magnitude $P_0 = 0.3$.
- Half-width of the slit $W = 0.05$.

## Domain and slit

The plate occupies the reference square $S = [-0.5, 0.5]^2$. Inside it there is exactly one slit $E$. The solid region is

$$
\Omega = S \setminus \overline{E}.
$$

What is known about the slit:
- It is a stadium of half-width $W$: the set of points closer than $W$ to the segment between the two tip centres $\mathbf{X}^{(1)} = (X_1^{(1)}, X_2^{(1)})$ and $\mathbf{X}^{(2)} = (X_1^{(2)}, X_2^{(2)})$,
  $$E = \left\lbrace \mathbf{X} : \min_{0 \le s \le 1} \lvert \mathbf{X} - \mathbf{X}^{(2)} - s (\mathbf{X}^{(1)} - \mathbf{X}^{(2)}) \rvert \lt W \right\rbrace.$$
  It has two straight sides and two semicircular ends of radius $W$ centred at the tip centres.
- It lies strictly inside the plate: $\overline{E} \subset (-0.5, 0.5)^2$.

Nothing else is known about it. The unknowns are the four tip-centre coordinates. Label as $\mathbf{X}^{(1)}$ the tip with the larger $X_2$ (if both are equal, the larger $X_1$).

## Boundary conditions

All conditions are stated on the reference configuration, with $\mathbf{N}$ the outward reference normal.

- **Loaded edges** $X_1 = \pm 0.5$: dead (non-follower) traction, force $P_0$ per unit undeformed length in a fixed direction,
  $$\mathbf{P} \mathbf{N} = P_0 \mathbf{N}.$$
- **Unloaded edges** $X_2 = \pm 0.5$: traction-free, $\mathbf{P} \mathbf{N} = \mathbf{0}$.
- **Slit boundary** $\partial E$: traction-free, $\mathbf{P} \mathbf{N} = \mathbf{0}$, where $\mathbf{N}$ points out of the solid (into the void).
- **Rigid-body supports** (the edge loads are self-equilibrated; these only remove rigid motion):
  - corner $(-0.5, -0.5)$ pinned: $u_1 = u_2 = 0$;
  - corner $(0.5, -0.5)$ roller: $u_2 = 0$.

## Data

**Path:** `Data/case2_slit/`. All files are plain `.npy` (`np.load(f)`, no pickle).

### Measurements

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (40, 2) | measurement points, reference coordinates: 10 points on each of the lines $X_1 = -0.15$, $X_1 = 0.15$, $X_2 = -0.45$, $X_2 = 0.45$, at $-0.45, -0.35, \dots, 0.45$ along the line |
| `meas_u.npy` | (40, 2) | measured displacement $(u_1, u_2)$ at those points, at the final load |
| `meas_group.npy` | (40,) | line of each point: `X1=-0.15`, `X1=+0.15`, `X2=-0.45`, `X2=+0.45` |

Rows are ordered by line in the order above (rows 0 to 9, 10 to 19, 20 to 29, 30 to 39), each in increasing coordinate. The four points $(\pm 0.15, \pm 0.45)$ lie on two lines and appear twice, so there are 36 distinct locations. All points are inside the plate, and none is on its outer boundary. The measurements are noise-free. Displacements are large (up to $\lvert \mathbf{u} \rvert \approx 0.83$ on a plate of side 1), so the deformation is strongly nonlinear.

## Inverse problem statement

Given only the 40 interior displacement measurements, the known material ($\mu$), the load ($P_0$), the half-width $W$, the boundary conditions and what is known about the slit, find the slit $E$ (tip centres $\mathbf{X}^{(1)}$ and $\mathbf{X}^{(2)}$) and fields $\mathbf{u}$, $p$ on $\Omega = S \setminus \overline{E}$ such that $\mathbf{u}, p$ satisfy the governing equations and boundary conditions on $\Omega$ and $\mathbf{u}$ matches the measured displacements at the measurement points.

## Method

Solve the problem with a physics-informed neural network (PINN) that learns the two tip centres of the slit.
