# Expected match — Backward-facing step

## Reference

Driver, D.M. & Seegmiller, H.L. (1985), "Features of a Reattaching Turbulent Shear Layer in Divergent Channel Flow," NASA TM-86821.

Step height *h* = 0.0127 m. Inlet velocity 44.2 m/s. Reynolds number based on step height: 38,000.

## Quantity of interest

**Reattachment length** *x_r* / *h* — the streamwise distance from the step to where the time-averaged wall shear stress changes sign on the lower wall.

## Reference value

*x_r* / *h* = **6.0 ± 0.15** (experimental, multiple repeat measurements).

## This case

*x_r* / *h* = **5.9** with the medium mesh, 5000 iterations, k-ω SST turbulence model, default near-wall y+ ~ 1 mesh resolution.

## Acceptance criteria

| Result | Verdict |
|--------|---------|
| 5.7 ≤ x_r/h ≤ 6.3 | Acceptable engineering accuracy |
| 5.5 ≤ x_r/h ≤ 6.5 | Within mesh-and-model uncertainty; usable but flag |
| Outside that range | Investigate: check y+, residual convergence, turbulence model coefficients |

## Tightening the match

Switching from k-ω SST to k-ω SST-CC (curvature-corrected) typically tightens the result to 5.95-6.05. The cost is small; we use SST as the default because it is the more common comparison point in published validation studies.
