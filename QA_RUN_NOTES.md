# Deterministic QA run: GCMR E5 (watts_exec_GCMR_A_E5_enr_15p_5y)

Output: `examples/watts_exec_GCMR_A_E5_enr_15p_5y_output.xlsx`

## How it was produced
- Code: INL MOUSE at commit `18e0265` (IdahoLabResearch/MOUSE, 2026-11-30), with only the E5 example script changed (commits `eebdae6`, `11c6e90` in this repo). `cost/Cost_Database.xlsx` is unchanged from INL.
- OpenMC not run. Its four outputs are fixed at the values INL recorded in the E5 script (commit `e2c1ef9`, 2026-09-08):
  Fuel Lifetime 1,786 days; Mass U235 85,655.76 g; Mass U238 484,226.28 g; Uranium Mass 569.88 kg.
  `fuel_calculations()` then derives natural uranium mass and SWU from these masses.
  The lifetime falls within the simulated depletion range (about 47 of 120 MWd/kg), so it is not an extrapolated value.
- Cost uncertainty: 1,000 Monte Carlo samples, `np.random.seed(4)`. Reported costs are Monte Carlo means; std columns are sample standard deviations.
- Escalation year: 2025 dollars.
- Environment: Python 3.13, numpy 2.5.3, pandas 3.0.5, scipy 1.18.1. Import-only stand-ins were used for `watts` and `openmc` (not installed); neither is used in the cost calculation when OpenMC is bypassed. Physics safety metrics (keff, temperature coefficient, shutdown margin) are therefore not reported.

## Reproducibility
- Re-running seed 4 gives identical results.
- A seed only fixes the result for the same code, database and numpy version. Any change to these reshuffles the draws.

## Seed check (1,000 samples each, seeds 1-8)

| Metric | Seed 4 | 8-seed mean | Range (seeds 1-8) | Seed 4 vs mean |
|---|---|---|---|---|
| FOAK OCC ($M) | 183.8 | 185.1 | 183.8 - 186.0 | -0.7% |
| NOAK OCC ($M) | 78.6 | 79.3 | 78.6 - 79.9 | -0.9% |
| FOAK OCC ($/kW) | 30,628 | 30,858 | 30,628 - 31,002 | -0.7% |
| NOAK OCC ($/kW) | 13,095 | 13,209 | 13,095 - 13,314 | -0.9% |
| FOAK LCOE ($/MWh) | 522 | 524 | 522 - 526 | -0.5% |
| NOAK LCOE ($/MWh) | 223 | 224 | 223 - 225 | -0.6% |

Seed 4 gave the lowest value of the eight seeds for every metric above; the difference from the 8-seed mean is under 1%.
