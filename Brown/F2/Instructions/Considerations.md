# Considerations

These apply to every F2 case. Each case has its own problem statement in this folder (for example `case5_soft_inclusion.md`) and its own data folder in `Data/`.

## Method

Solve each case with a physics-informed neural network (PINN) that learns the unknown parameters of the defect, such as the location, radius, and shear modulus of the inclusion in case 5.

## Blind solving

The paper in `Reference/` reports the reference values of the defects (Table 1). When an agent or an automated pipeline solves a case, withhold the paper and its supplement from it, as we do in our own runs. The problem statement and the data are the only inputs it should see.

## Conventions

- All quantities are dimensionless. Lengths are in units of the plate side, and stresses are in the units of the material modulus ($\mu$ or $E$).
- Coordinates are in the reference (undeformed) configuration, and $\mathbf u = \mathbf x - \mathbf X$.
- Loads are dead: a first Piola-Kirchhoff traction $\mathbf P\mathbf N = P_0\mathbf N$, a force per unit undeformed length in a fixed direction. They do not follow the deforming boundary.
- Cases 0 and 3 are small-strain (linear elasticity and deformation plasticity), so there the traction is simply $\boldsymbol\sigma \mathbf N = P_0 \mathbf N$. Cases 1, 2, 4 and 5 are finite-strain Neo-Hookean.
- The pin at $(-0.5, -0.5)$ and the roller at $(0.5, -0.5)$ only remove rigid-body motion, because the edge loads are balanced.
- The measurements are noise-free and taken at the final load. Edge sensors sit on nodes of the reference finite-element mesh. Interior sensors (case 2, and the 5 extra points of case 5 with internal data) were interpolated in that mesh with the element shape functions.
- In the Neo-Hookean cases, $p$ is the pressure in $\mathbf P = \mu\mathbf F - p \mathbf F^{-T}$. In plane strain it equals $\mu - \sigma_{33}$ of the local phase. Across a bonded inclusion it is discontinuous, so it is compared in each phase separately, away from the interface.

## What to report, per case

1. The identified parameters, with the names used in the problem statement.
2. An uncertainty for each parameter, and how it was obtained.
3. The displacement $\mathbf u$ and, in the Neo-Hookean cases, the pressure $p$ on a uniform $201 \times 201$ grid of the reference square $[-0.5, 0.5]^2$. Points inside a void may be NaN.
4. A short description of the method.

Parameters as JSON and fields as `.npz` with arrays `X1`, `X2`, `u1`, `u2`, `p` are easiest for us to score.

## Scoring

The reference solutions come from Abaqus/Standard with 8-node quadratic elements (hybrid elements for the incompressible cases), with 120 elements per unit length, and they reproduce the paper's figures. We score each parameter by its relative error, normalized as in the paper: coordinates by the plate side (1), lengths and moduli by their reference values, and the tilt $\Gamma$ by $180^\circ$. In case 4 the two voids are matched to the reference before scoring. We score the fields by the relative $L^2$ error of $\mathbf u$, and of $p$ in the Neo-Hookean cases, over the material. For case 5, a result passes when the centre and radius are within 10 % and the shear modulus of the inclusion is within 20 % of the reference.
