# TEMPORARY: add the remaining F2 cases to MATHBAC_Problems (do not commit this file)

## Goal

Public repo https://github.com/jdtoscano94/MATHBAC_Problems shares MATHBAC problems between the Brown and UCLA teams. Brown's problem F2 (defects in materials) is in `Brown/F2/`; `UCLA/` belongs to the UCLA team, so do not touch it. F2 holds only case 5 (soft circular inclusion) for now. Add the other inverse cases of Zhang, Dao, Karniadakis, Suresh, Sci. Adv. 8, eabk0644 (2022), giving each case a problem statement and its input data only. UCLA solves them, and we score their answers against the reference solutions, which stay with us.

## Source

On Oscar, inside the Open-GRAFT-ATHENA working copy: `Library/Data/PIML/Deformation/pinn_reference_data.zip`. Find it with
`find / -name pinn_reference_data.zip 2>/dev/null` (or under the Open-GRAFT-ATHENA checkout). Unzip into a scratch folder, never inside the repo.

Existing problem statements in Open-GRAFT-ATHENA to reuse:
- case 1: `Examples/PIML/NeoHookean_EllipticVoid_Inverse_20261018/User_Question.md`
- case 5: `Library/Data/PIML/NeoHookean_CircularInclusion_Inverse_20261018/` (already in the repo as `Brown/F2/Instructions/case5_soft_inclusion.md`)
- search `Examples/PIML/` and `Library/Data/PIML/` for any other `*Inverse*` folder with a `User_Question.md`.

## Cases to add

| folder | defect | unknowns | material | load | sensors |
|---|---|---|---|---|---|
| case0 | elliptical void | X1c, X2c, A, B, Γ | linear elastic, E = 1, ν = 0.3 | P0 = 0.003, uniaxial | 40 edge points |
| case1 | elliptical void | X1c, X2c, A, B, Γ | incompressible Neo-Hookean, μ = 0.333 | P0 = 0.3, uniaxial | 40 edge points |
| case2 | slit (stadium), half-width W = 0.05 known | tip centres X1⁽¹⁾, X2⁽¹⁾, X1⁽²⁾, X2⁽²⁾ | Neo-Hookean, μ = 0.333 | P0 = 0.3, uniaxial | 10 points on each line X1 = ±0.15, X2 = ±0.45 (interior) |
| case3 | circular void | X1c, X2c, R | deformation plasticity, E = 1, ν = 0.3, σY = 0.005, n = 10, α = 0.1 | P0 = 0.002, uniaxial | 40 edge points |
| case4 | two circular voids | X1⁽¹⁾, X2⁽¹⁾, R⁽¹⁾, X1⁽²⁾, X2⁽²⁾, R⁽²⁾ | Neo-Hookean, μ = 0.333 | P0 = 0.3, **biaxial** | 40 edge points |
| case5 | soft circular inclusion | X1c, X2c, R, μi | Neo-Hookean, μm = 0.333, both phases | P0 = 0.3, uniaxial | 40 edge points (already in repo) |
| case5_internal | same as case5 | same | same | same | 40 edge points + 5 interior points (`meas_group == 'INTERNAL'`) |

Skip `s5_forward` (forward problem, nothing to identify).

Common set-up (state it in every problem statement): plate [−0.5, 0.5]², plane strain, dimensionless; corner (−0.5, −0.5) pinned, corner (0.5, −0.5) roller; dead traction P·N = P0·N on loaded edges (uniaxial: X1 = ±0.5; biaxial: all four edges); unloaded edges and void boundaries traction-free; displacements measured at the final load. Ellipse convention for cases 0 and 1: eA = (cos Γ, sin Γ), Γ counter-clockwise from +X1. Slit (case 2): the void is all points within W of the segment between the two tip centres.

## Layout (already in place for case 5)

All paths below are inside `Brown/F2/`.

```
README.md                          F2 README, with a table of cases
Reference/                         paper + supplement (unchanged)
Instructions/
  Considerations.md                conventions, what to report, scoring (all cases)
  case5_soft_inclusion.md          problem statement, one file per case
Data/
  case5_soft_inclusion/            meas_X.npy, meas_u.npy, meas_group.npy
```

For each new case add `Instructions/<case>.md` and `Data/<case>/`, with these names:

- case0_elliptic_void_linear
- case1_elliptic_void_neohookean
- case2_slit
- case3_circular_void_plastic
- case4_two_voids_biaxial
- case5_soft_inclusion_internal

## What to copy, per case

ONLY these three files, into `Data/<case>/`: `meas_X.npy`, `meas_u.npy`, `meas_group.npy`.
- case5_soft_inclusion is done (40 edge points).
- case5_soft_inclusion_internal: copy the full 45-row case5 measurement files from the zip.

## NEVER copy (they reveal the answer or are internal)

- `params.json` (contains θ*), `theta_ref.npy`, `theta_names.npy`
- any `nodes_*.npy`, `elements*.npy`, `bnd_*.npy` (reference solution, defect geometry)
- the zip's own `README` (has the θ* table and says which interior points lie in the inclusion)
- `Evaluation_details.md`, `User_Question_PINN.md` unless asked, any code, results, slides, metrics, or proposal files
- true parameter values written anywhere in a problem statement or README

## Problem statements

For each new case, write `Instructions/<case>.md` with the same sections as `case5_soft_inclusion.md`: Setting, Governing equations, Known parameters, Domain and defect (what is known about it, never its true values), Boundary conditions, Data (path `Data/<case>/`, table of the three files), Inverse problem statement. Case 1 already has a statement in Open-GRAFT-ATHENA (`Examples/PIML/NeoHookean_EllipticVoid_Inverse_20261018/User_Question.md`); reuse it. Take equations and settings from the paper, its supplement, and the zip README's "Common set-up" and "Conventions" sections. Fix internal paths (`Library/Data/...`) to `Data/<case>/` and delete lines like `> Part of [[...]]`.

If a case needs a convention not in `Instructions/Considerations.md` (small-strain linear elasticity in case 0, deformation plasticity in case 3, the ellipse angle convention, the slit shape), state it in that case's problem statement. Add a pass criterion per case to the Scoring section of `Considerations.md` only if George or Juan gives one.

GitHub markdown math: never put a backslash before punctuation (`\{`, `\}`, `\,`, `\;`, `\!`, `\|`), because GitHub strips it. Use `\lbrace`, `\rbrace`, `\lvert`, `\rvert`, and plain spaces instead. Never write `<` or `>` inside math either (GitHub double-escapes them); use `\lt` and `\gt`. Check with `grep -n -E '\\[][!"#$%&()*+,./:;<=>?@^_`{|}~-]' Brown/F2/Instructions/*.md`.

## README update

- `Brown/F2/README.md`: add one row per case to the Cases table (defect, unknowns, material, load, data). No true values.
- Top-level `README.md`: leave as is.

## Check before pushing

1. `git status` shows only changes under `Brown/F2/`. Nothing under `UCLA/`. This TODO file must not be staged.
2. Under `Brown/F2/`, the only tracked files are `Data/*/meas_*.npy`, `Instructions/*.md`, `README.md`, and the two PDFs in `Reference/`: `git ls-files Brown`.
3. For each case, read the reference values from that case's `params.json` in the unzipped data (never from this repo), grep every new text file for each value, and inspect each hit. A hit is fine only if it is a known quantity (for example a sensor line in case 2), never an unknown's value.
4. Load every `.npy` with `np.load(f)` (no pickle) and confirm shapes: (40, 2), (40, 2), (40,) per case; (45, 2), (45, 2), (45,) for case5_soft_inclusion_internal.
5. Commit with a plain message (e.g. "Add cases 0 to 4 and case 5 with internal data"), then `git push`. No force push.

Delete this file when done.
