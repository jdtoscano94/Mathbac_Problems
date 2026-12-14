# Identification of Two Circular Voids in a Hyperelastic Plate under Biaxial Load from Boundary Displacements

## Setting

A square plate of incompressible Neo-Hookean material contains two circular voids of unknown locations and radii. The plate is stretched by the same dead traction on all four edges (biaxial load), and the in-plane displacement is measured only at 40 points on the outer boundary. The goal is to **identify both voids (their centres and their radii)** from these boundary measurements, and to recover the full deformation of the plate.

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
- Load magnitude $P_0 = 0.3$, on all four edges.

## Domain and voids

The plate occupies the reference square $S = [-0.5, 0.5]^2$. Inside it there are exactly two voids $E_1$ and $E_2$, whose locations and sizes are not known. The solid region is

$$
\Omega = S \setminus \left(\overline{E_1} \cup \overline{E_2}\right).
$$

What is known about the voids:
- Each is a disc: $E_k = \left\lbrace \mathbf{X} : \lvert \mathbf{X}-\mathbf{c}_k \rvert \lt R_k \right\rbrace$, with centre $\mathbf{c}_k = (X_1^{(k)}, X_2^{(k)})$ and radius $R_k \gt 0$, for $k = 1, 2$.
- Both lie strictly inside the plate, $\overline{E_k} \subset (-0.5, 0.5)^2$, and they do not touch: $\overline{E_1} \cap \overline{E_2} = \emptyset$.

Nothing else is known about them. The six unknowns are $(X_1^{(1)}, X_2^{(1)}, R_1, X_1^{(2)}, X_2^{(2)}, R_2)$. The two voids may be reported in either order; we match them to the reference before scoring.

## Boundary conditions

All conditions are stated on the reference configuration, with $\mathbf{N}$ the outward reference normal.

- **All four edges** $X_1 = \pm 0.5$ and $X_2 = \pm 0.5$: dead (non-follower) traction, force $P_0$ per unit undeformed length in a fixed direction,
  $$\mathbf{P} \mathbf{N} = P_0 \mathbf{N}.$$
- **Void boundaries** $\partial E_1$, $\partial E_2$: traction-free, $\mathbf{P} \mathbf{N} = \mathbf{0}$, where $\mathbf{N}$ points out of the solid (into the void).
- **Rigid-body supports** (the edge loads are self-equilibrated; these only remove rigid motion):
  - corner $(-0.5, -0.5)$ pinned: $u_1 = u_2 = 0$;
  - corner $(0.5, -0.5)$ roller: $u_2 = 0$.

## Data

**Path:** `Data/case4_two_voids_biaxial/`. All files are plain `.npy` (`np.load(f)`, no pickle).

### Measurements

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (40, 2) | measurement points, reference coordinates: 10 per outer edge at $-0.45, -0.35, \dots, 0.45$ |
| `meas_u.npy` | (40, 2) | measured displacement $(u_1, u_2)$ at those points, at the final load |
| `meas_group.npy` | (40,) | edge of each point: `BOTTOM`, `RIGHT`, `TOP`, `LEFT` |

Rows are ordered BOTTOM (0 to 9), RIGHT (10 to 19), TOP (20 to 29), LEFT (30 to 39), each in increasing coordinate. The measurements are noise-free. Displacements are large (up to $\lvert \mathbf{u} \rvert \approx 0.51$ on a plate of side 1), so the deformation is strongly nonlinear.

## Inverse problem statement

Given only the 40 boundary displacement measurements, the known material ($\mu$), the load ($P_0$), the boundary conditions and what is known about the voids, find the two voids (centres $\mathbf{c}_1$, $\mathbf{c}_2$ and radii $R_1$, $R_2$) and fields $\mathbf{u}$, $p$ on $\Omega$ such that $\mathbf{u}, p$ satisfy the governing equations and boundary conditions on $\Omega$ and $\mathbf{u}$ matches the measured displacements at the measurement points.

## Method

Solve the problem with a physics-informed neural network (PINN) that learns the centres and radii of both voids.
