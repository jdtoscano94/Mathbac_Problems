# Identification of a Circular Inclusion and its Stiffness in a Hyperelastic Plate from Boundary and Interior Displacements

## Setting

A square plate of incompressible Neo-Hookean material contains a single circular inclusion of another incompressible Neo-Hookean material, perfectly bonded to it. The location and radius of the inclusion and its shear modulus are not known. The plate is stretched by a uniaxial dead traction on two opposite edges, and the in-plane displacement is measured at 40 points on the outer boundary and at 5 points inside the plate. The goal is to **identify the inclusion (its centre, its radius and its shear modulus)** from these 45 measurements, and to recover the full deformation of the plate.

## Governing equations (forward model)

Plane strain, finite deformation, quasi-static, no body force. All quantities are dimensionless (lengths in units of the plate side length, stresses in the same units as $\mu$). Coordinates $\mathbf{X} = (X_1, X_2)$ are in the reference (undeformed) configuration; $\mathbf{u}(\mathbf{X})$ is the displacement, so the deformed position is $\mathbf{x} = \mathbf{X} + \mathbf{u}$.

Kinematics:

$$
\mathbf{F} = \mathbf{I} + \frac{\partial \mathbf{u}}{\partial \mathbf{X}}, \qquad J = \det \mathbf{F},
$$

where $\mathbf{F}$ is the $2\times 2$ in-plane deformation gradient (plane strain: $F_{33} = 1$, no out-of-plane displacement).

Both materials are incompressible Neo-Hookean, with strain energy $W = \frac{\mu}{2}(I_1 - 3)$ and the constraint $J = 1$, each with its own shear modulus: $\mu = \mu_m$ in the matrix and $\mu = \mu_i$ in the inclusion. The first Piola-Kirchhoff stress is

$$
\mathbf{P} = \mu \mathbf{F} - p \mathbf{F}^{-T},
$$

where $p(\mathbf{X})$ is the hydrostatic pressure (Lagrange multiplier of the incompressibility constraint), an unknown field. The Cauchy stress is $\boldsymbol{\sigma} = \mu \mathbf{F}\mathbf{F}^{T} - p \mathbf{I}$.

Equilibrium and incompressibility in each phase:

$$
\nabla_{\mathbf{X}} \cdot \mathbf{P} = \mathbf{0}, \qquad \det \mathbf{F} = 1, \qquad \mathbf{X} \in \Omega_m \cup \Omega_i.
$$

### Known parameters
- Shear modulus of the matrix $\mu_m = 0.333$.
- Load magnitude $P_0 = 0.3$.

## Domain and inclusion

The plate occupies the reference square $S = [-0.5, 0.5]^2$. Inside it there is exactly one inclusion $\Omega_i$, whose location and size are not known. The matrix is the rest of the plate:

$$
\Omega_m = S \setminus \overline{\Omega_i}.
$$

What is known about the inclusion:
- It is a disc: $\Omega_i = \left\lbrace \mathbf{X} : \lvert \mathbf{X}-\mathbf{c} \rvert \lt R \right\rbrace$, with centre $\mathbf{c} = (X_1^{(c)}, X_2^{(c)})$ and radius $R \gt 0$.
- It lies strictly inside the plate: $\overline{\Omega_i} \subset (-0.5, 0.5)^2$.
- Its material is incompressible Neo-Hookean with an unknown shear modulus $\mu_i \gt 0$.

Nothing else is known about it.

## Boundary and interface conditions

All conditions are stated on the reference configuration, with $\mathbf{N}$ the outward reference normal.

- **Loaded edges** $X_1 = \pm 0.5$: dead (non-follower) traction, force $P_0$ per unit undeformed length in a fixed direction,
  $$\mathbf{P} \mathbf{N} = P_0 \mathbf{N}.$$
- **Unloaded edges** $X_2 = \pm 0.5$: traction-free, $\mathbf{P} \mathbf{N} = \mathbf{0}$.
- **Interface** $\Gamma_{int} = \partial \Omega_i$: perfect bonding, continuity of displacement and of traction,
  $$\mathbf{u}^{(m)} = \mathbf{u}^{(i)}, \qquad \mathbf{P}^{(m)}\mathbf{N} = \mathbf{P}^{(i)}\mathbf{N}, \qquad \mathbf{X} \in \Gamma_{int},$$
  where the superscripts refer to the matrix and the inclusion and $\mathbf{N}$ is the unit normal of the interface. The pressure is in general discontinuous across it.
- **Rigid-body supports** (the edge loads are self-equilibrated; these only remove rigid motion):
  - corner $(-0.5, -0.5)$ pinned: $u_1 = u_2 = 0$;
  - corner $(0.5, -0.5)$ roller: $u_2 = 0$.

## Data

**Path:** `Data/case5_soft_inclusion_internal/`. All files are plain `.npy` (`np.load(f)`, no pickle).

### Measurements

| File | Shape | Content |
|---|---|---|
| `meas_X.npy` | (45, 2) | measurement points, reference coordinates: 10 per outer edge at $-0.45, -0.35, \dots, 0.45$, then 5 interior points |
| `meas_u.npy` | (45, 2) | measured displacement $(u_1, u_2)$ at those points, at the final load |
| `meas_group.npy` | (45,) | edge of each point (`BOTTOM`, `RIGHT`, `TOP`, `LEFT`), or `INTERNAL` for the interior points |

Rows are ordered BOTTOM (0 to 9), RIGHT (10 to 19), TOP (20 to 29), LEFT (30 to 39), each in increasing coordinate, then the 5 interior points (40 to 44). The 40 edge rows are the same as in `Data/case5_soft_inclusion/`. The interior points may lie in either material. The measurements are noise-free. Displacements are large (up to $\lvert \mathbf{u} \rvert \approx 0.53$ on a plate of side 1), so the deformation is strongly nonlinear.

## Inverse problem statement

Given only the 45 displacement measurements (40 on the boundary, 5 inside), the known matrix material ($\mu_m$), the load ($P_0$), the boundary and interface conditions and what is known about the inclusion, find the inclusion (centre $\mathbf{c}$, radius $R$, shear modulus $\mu_i$) and fields $\mathbf{u}$, $p$ on $S$ such that $\mathbf{u}, p$ satisfy the governing equations in each phase, the boundary and interface conditions, and $\mathbf{u}$ matches the measured displacements at the measurement points.

## Method

Solve the problem with a physics-informed neural network (PINN) that learns the centre, radius, and shear modulus of the inclusion.
