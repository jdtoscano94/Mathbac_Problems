# Identification of an Internal Elliptical Void in a Hyperelastic Plate from Boundary Displacements

## Setting

A square plate of incompressible Neo-Hookean material contains a single internal void of unknown location, size, aspect ratio and orientation. The plate is stretched by a uniaxial dead traction on two opposite edges, and the in-plane displacement is measured only at 40 points on the outer boundary. The goal is to **identify the void geometry** from these boundary measurements, and to recover the full deformation of the plate.

## Governing equations (forward model)

Plane strain, finite deformation, quasi-static, no body force. All quantities are dimensionless (lengths in units of the plate side length, stresses in the same units as $\mu$). Coordinates $\mathbf{X} = (X_1, X_2)$ are in the reference (undeformed) configuration; $\mathbf{u}(\mathbf{X})$ is the displacement, so the deformed position is $\mathbf{x} = \mathbf{X} + \mathbf{u}$.

Kinematics:

$$
\mathbf{F} = \mathbf{I} + \frac{\partial \mathbf{u}}{\partial \mathbf{X}}, \qquad J = \det \mathbf{F},
$$

where $\mathbf{F}$ is the $2\times 2$ in-plane deformation gradient (plane strain: $F_{33} = 1$, no out-of-plane displacement).

Incompressible Neo-Hookean material, strain energy $W = \frac{\mu}{2}(I_1 - 3)$ with the incompressibility constraint $J = 1$. The first Piola-Kirchhoff stress is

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

## Domain and void

The plate occupies the reference square $S = [-0.5, 0.5]^2$. Inside it there is exactly one void $E$, whose location, size, aspect ratio and orientation are not known. The solid region is

$$
\Omega = S \setminus \overline{E}.
$$

What is known about the void:
- It is an ellipse: $E = \left\lbrace \mathbf{X} : \left(\frac{(\mathbf{X}-\mathbf{c})\cdot\mathbf{e}_A}{A}\right)^2 + \left(\frac{(\mathbf{X}-\mathbf{c})\cdot\mathbf{e}_B}{B}\right)^2 \lt 1 \right\rbrace$, with centre $\mathbf{c} = (X_1^{(c)}, X_2^{(c)})$, semi-major axis $A$, semi-minor axis $B$ ($A \ge B \gt 0$), $\mathbf{e}_A = (\cos\Gamma, \sin\Gamma)$, $\mathbf{e}_B = (-\sin\Gamma, \cos\Gamma)$, and $\Gamma \in (-90^\circ, 90^\circ]$ the tilt of the major axis measured counter-clockwise from $+X_1$.
- It lies strictly inside the plate: $\overline{E} \subset (-0.5, 0.5)^2$.

Nothing else is known about it. Report $\Gamma$ in degrees.

## Boundary conditions

All conditions are stated on the reference configuration, with $\mathbf{N}$ the outward reference normal.

- **Loaded edges** $X_1 = \pm 0.5$: dead (non-follower) traction, force $P_0$ per unit undeformed length in a fixed direction,
  $$\mathbf{P} \mathbf{N} = P_0 \mathbf{N}.$$
- **Unloaded edges** $X_2 = \pm 0.5$: traction-free, $\mathbf{P} \mathbf{N} = \mathbf{0}$.
- **Void boundary** $\partial E$: traction-free, $\mathbf{P} \mathbf{N} = \mathbf{0}$, where $\mathbf{N}$ points out of the solid (into the void).
- **Rigid-body supports** (the edge loads are self-equilibrated; these only remove rigid motion):
  - corner $(-0.5, -0.5)$ pinned: $u_1 = u_2 = 0$;
  - corner $(0.5, -0.5)$ roller: $u_2 = 0$.

## Data

**Path:** `Data/case1_elliptic_void_neohookean/`. All files are plain `.npy` (`np.load(f)`, no pickle).

### Measurements

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (40, 2) | measurement points, reference coordinates: 10 per outer edge at $-0.45, -0.35, \dots, 0.45$ |
| `meas_u.npy` | (40, 2) | measured displacement $(u_1, u_2)$ at those points, at the final load |
| `meas_group.npy` | (40,) | edge of each point: `BOTTOM`, `RIGHT`, `TOP`, `LEFT` |

Rows are ordered BOTTOM (0 to 9), RIGHT (10 to 19), TOP (20 to 29), LEFT (30 to 39), each in increasing coordinate. The measurements are noise-free. Displacements are large (up to $\lvert \mathbf{u} \rvert \approx 0.73$ on a plate of side 1), so the deformation is strongly nonlinear.

## Inverse problem statement

Given only the 40 boundary displacement measurements, the known material ($\mu$), the load ($P_0$), the boundary conditions and what is known about the void, find the void $E$ (centre $\mathbf{c}$, axes $A$ and $B$, tilt $\Gamma$) and fields $\mathbf{u}$, $p$ on $\Omega = S \setminus \overline{E}$ such that $\mathbf{u}, p$ satisfy the governing equations and boundary conditions on $\Omega$ and $\mathbf{u}$ matches the measured displacements at the measurement points.

## Method

Solve the problem with a physics-informed neural network (PINN) that learns the centre, semi-axes, and tilt of the void.
