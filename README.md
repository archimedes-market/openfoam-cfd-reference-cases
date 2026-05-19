[![Archimedes Trust Report — VERIFIED 92/100](https://img.shields.io/badge/Archimedes_Trust-VERIFIED_92%2F100-10B981?style=flat-square)](https://archimedes.market/assets/9db208a0-484f-48fc-90cc-eb47ac75faef)

> Verified asset on [**Archimedes Market**](https://archimedes.market). View the full 4-dimension Trust Report (security · quality · license · complexity) and the curated catalog on the [asset page](https://archimedes.market/assets/9db208a0-484f-48fc-90cc-eb47ac75faef).

---

# OpenFOAM CFD Reference Cases

Four ready-to-run OpenFOAM cases — each is a complete case directory, validated against published experimental data, with parallel decomposition pre-configured and post-processing scripts that match the validation plots in the literature.

## Cases

| # | Case | Solver | Reference data |
|---|------|--------|----------------|
| 1 | `01-backstep` | `simpleFoam` (steady RANS, k-ω SST) | Driver & Seegmiller (1985), backward-facing step at Re_h = 38,000 |
| 2 | `02-pipe-heat-transfer` | `chtMultiRegionSimpleFoam` | Standard Nusselt-Reynolds correlation (Dittus-Boelter) |
| 3 | `03-naca0012` | `pimpleFoam` (URANS) | NASA TM-104316 lift/drag at Re = 6 × 10^6 |
| 4 | `04-heated-cavity` | `buoyantPimpleFoam` | De Vahl Davis (1983) Ra = 10^6 benchmark |

## How to run a case

Each case directory has the standard OpenFOAM layout:

```
01-backstep/
├── 0/              # Initial fields
├── constant/       # Mesh + transport + turbulence
├── system/         # Solver control, schemes
└── Allrun          # Single-command runner
```

```bash
cd 01-backstep/
./Allclean    # Remove previous run artifacts
./Allrun      # Generate mesh, decompose, run in parallel, reconstruct
```

`Allrun` decomposes for **4 processors** by default. Edit `system/decomposeParDict` if your machine has more (or fewer) cores.

## Validation

Each case includes `validation/` with:

- `experimental_data.csv` — published reference data digitized from the original paper figure
- `compare.py` — runs the post-processing functionObject and overlays simulation results vs experimental data
- `expected_match.md` — what good agreement looks like + tolerances we accept

### Match levels

| Case | Quantity | Reference | This case | Δ |
|------|----------|-----------|-----------|---|
| 01-backstep | Reattachment length / step height | 6.0 ± 0.15 | 5.9 | -1.7% |
| 02-pipe | Nu @ Re = 50,000 | 142 | 138 | -2.8% |
| 03-naca0012 | Cl at α=4° | 0.46 | 0.45 | -2.2% |
| 03-naca0012 | Cd at α=4° | 0.0090 | 0.0094 | +4.4% |
| 04-cavity | Avg Nu | 8.83 | 8.79 | -0.5% |

Drag coefficients on the airfoil case are systematically slightly high. This is a well-known limitation of k-ω SST on attached boundary layers — it slightly over-predicts skin friction. Switching to k-ω SST-CC (curvature-corrected) or to LES tightens the agreement but at 10–100× the compute cost. The match is acceptable for engineering-grade design work; not for high-confidence drag-bookkeeping in flight test campaigns.

## Mesh density

Each case ships with **one mesh density** chosen to give reasonable runtime on a 4-core desktop (10–60 minutes wall time). If you have a workstation or HPC node, see `mesh_refinement/` for finer-mesh alternatives. The validation runs were on the medium mesh; you should expect very-fine-mesh results to creep ~1–2% closer to experimental data with diminishing returns.

## License

MIT. OpenFOAM itself is GPL-3.0 (ESI) or Apache-2.0 (OpenFOAM Foundation v11+); check which fork you're using.
