# EGAF — reproducibility materials

**Goal-Directed Behavior: A Neural Network Account**

This repository contains the R implementations, realized input data, numerical
outputs, and validation references for the Emergent Goal Action Framework (EGAF)
simulations and mathematical-analysis checks reported in the manuscript's
Sections 2–4 and Supplementary Materials S1–S4.

## Reproduce the reported simulations

Use **R 4.1 or later** (tested with R 4.5.0, x86_64 Linux). Everything uses base
R and the packages included with R; no third-party packages, Python, or internet
access are required.

Unzip the archive, open a terminal in the extracted repository, and run:

```sh
Rscript run_all.R
```

On macOS or Linux, parallelize the independent graphs for a faster run:

```sh
Rscript run_all.R --cores 8
```

The large-network analyses are computationally substantial: on the verification
machine, the 100-graph calculation took approximately 2–3 minutes with eight
workers (about 17 CPU-minutes); runtime varies by hardware. Windows uses the
serial path. The remaining simulations are much faster. The scripts write into
`results/` and fail with a nonzero exit status if a required validation fails.

For a quick test, run `Rscript run_all.R --graphs 1`. This still reproduces
Simulations 2a–2c and 3, but tests only the first large network. The corresponding
localist outputs are kept separately in `results/localist_smoke/`; they are not
the manuscript's full results.

Individual runs:

| Command | Purpose | Outputs |
|---|---|---|
| `Rscript run_localist.R --only sim1` | Simulation 1: computation of goal influence, first-action progress, attainment | `results/localist/sim1_*.csv` |
| `Rscript run_sim2a.R` | Exerting control; time courses and tolerance grid | `results/sim2a/` |
| `Rscript run_sim2b.R` | Failure of self-control; execution vs. counterfactual equilibrium, fine grid and graded goal input | `results/sim2b/` |
| `Rscript run_sim2c.R` | Habit connectivity and graded goal input | `results/sim2c/` |
| `Rscript run_localist.R --only sim2d` | Explicit-plan widest-path and independent threshold-reachability analysis | `results/localist/sim2d_*.csv` |
| `Rscript run_localist.R --only section3` | Local/global inhibition, equilibrium sensitivity, recruitment and self-connections | `results/localist/section3_*.csv` |
| `Rscript run_global_influence.R` | Matched initial equilibria under global and normalized inhibition | `results/localist/section3_1_goal_influence.csv` |
| `Rscript run_sim3.R` | Distributed state/action learning, NM exposures, controls, and lesions | `results/sim3/` |
| `Rscript run_search.R --verify-selected` | Re-assess the reported selected configuration against the original exploration criteria | `results/search_selected/` |
| `Rscript verify_results.R` | Independently check the full saved outputs without rerunning the long trials | printed PASS / assertion |

The complete run runs the shared localist calculations once. When Simulation 2d
is run alone, its attainment column comes from the archived Simulation 1
outcomes; the initial activations, widest path and first decisions are
recomputed. In the complete run the attainment values are obtained from
Simulation 1's recomputed outcomes.

## Inputs and numerical conventions

**Keep the archived input CSVs unchanged.** Identical random seeds need not
produce identical random realizations in different languages or RNGs.

- `inputs/graphs.csv`: 100 directed graphs, 50 states and 100 actions each;
  one-based graph, action, source and target IDs. Each state has two incoming
  and two outgoing transitions. Every row represents a possible state
  transition, not the directionality of a neural connection.
- `inputs/pairs.csv`: 2,000 ordered current-state/goal pairs balanced within
  each graph across directed shortest-path distances 1–4; one-based IDs.
- `inputs/sim3_states.csv`, `sim3_actions.csv`, `sim3_good_actions.csv`:
  exact sensory feature patterns, motor patterns, and environment transition
  mapping. All published developmental identifiers are zero-based; R converts
  them to one-based indices only when indexing matrices.
- `inputs/sim3_initial_Q.csv`: exact realized **initial** 64 × 24 sensory/motor
  feature-weight matrix from original initialization seed 74863, exported at
  17 significant digits. (Rows are hidden units, columns are feature units.)
  It is not a trained network. All subsequent learning is performed by R.
- `inputs/sim3_parameters.csv`: selected model parameters, ordinary episode
  count (216), NM rounds (1), original candidate trial number (92), and seeds.
- `inputs/sim3_prior_parameters.csv` and `sim3_prior_initial_Q.csv`:
  preserved prior exploratory starting configuration and its realized initial
  feature weights (seed 9727). Used only for optional exploration.

For the localist model, state activations occupy positions 1–50 and action
activations positions 51–150; CSV action identifiers remain 1–100. Every unit
updates synchronously, with positive outgoing activation rectified. The
settling criterion is the maximum absolute unit change below 1e-8; the maximum
settling time is 3,000 cycles. Only currently afforded actions are considered.
The action threshold is 0.20 with tie tolerance 1e-7. A trial ends at first
arrival, failure to execute, nonconvergence, or 30 actions.

The action criterion for Simulations 2a–2c is deliberately different:
the first eligible winner above 0.20 whose own activation change is below
0.001 and whose lead exceeds 1e-7 executes. These scripts also perform the
counterfactual equilibrium/sensitivity analyses described in the supplement.

Section 3.3 self-connection coefficients enter the net-input equation directly:
`w * max(a_goal, 0)`. They are **effective coefficients**, whereas an ordinary
unit-strength excitatory connection has an effective gain of 0.10. The
within-trial median of the 48 other state activations excludes both goal and
current state. The normalized-global condition's nonconvergent trials are
failures under the same 3,000-cycle rule (31 total, including 17 at the initial
settling stage); they remain in the denominator. The unnormalized-global
condition converges initially for every goal and control trial.

In Simulation 3, the reference diagnostic column
`mean_within_ensemble_R` includes zero diagonal entries, matching the original
reproduction script. The added column `mean_within_ensemble_R_offdiag`
excludes the diagonal, as required for the manuscript's reported means among
constituent units. The ensemble activation readout uses rectified activation
over the same final population at both time points.

## What the reference and result files contain

`reference/` is validation data, not precomputed model input:

- `sim1_results.csv`: the original 4,000-trial archived results.
- `section3_trials.csv`: independent prior Python rerun of the 14,000
  competition/self-connection trials (the original Section 3 executable
  package was not available). Includes the five self-connection conditions,
  strong global and normalized global conditions.
- `sim3/`: original model/reproduction code's independently re-executed
  results for the selected developmental trajectory: paths, exposure history,
  evoked activation codes, goal-population diagnostics, and 13 learned
  weight/threshold arrays. The selected search record is additionally
  preserved as `selected_search_margins.csv`.
  Matrix files without a header have the same row and column order as the
  original arrays; threshold arrays are one-column matrices.

`results/` contains the outputs regenerated by R. The localist filenames
identify the section/result; they include per-pair observations, spectra,
counts and medians. `sim1_results.csv` includes first action, progress,
attainment, execution count, outcome and settling-time sum. First-action
negative codes: -1 below threshold, -2 tie, -4 no settled initial decision.
`sim2d_trials.csv` records bottleneck scores and plan flags for all four strict
thresholds. The recruitment CSV contains one row for every non-current state
in each distinct graph/current-state condition. The developmental outputs
include the full learned weights, all probe trajectories through the actual
transition table, and selectively lesioned trajectories. Numerical plots
can be recreated from these CSVs. The manuscript's schematic diagrams are not
simulation outputs.

## Exploratory search (optional; not required for the paper's replication)

The reported developmental model is an existence demonstration from a selected
configuration, not an estimate of robustness over parameters. The selected
trajectory is rebuilt exactly by `run_sim3.R`. The separate
`run_search.R --verify-selected` re-evaluates the historical selection criteria
and matches the recorded selected margins and score.

The exploratory algorithms are also available in R:

```sh
Rscript run_search.R --trials 400 --seed 124
Rscript run_refine.R --start results/search/best_parameters.csv --trials 45
```

These are R-native exploratory searches, not reproductions of the original
NumPy random draw sequence. A newly selected candidate's input weight matrix
is saved alongside its parameter and diagnostic CSVs. They can take a long
time and may not yield the same discoveries. The original refinement
starting file was not available; the refinement script accepts an explicitly
specified candidate. Refinement did not define the reported selected run.
The exploration workflow does not overwrite the exact archived inputs.

An optional `Rscript generate_graphs.R` samples new degree-regular graphs
from the same distribution with R's RNG, saving them separately in
`results/generated_inputs/`. It never modifies the paper's fixed inputs.

## Validation

See `VALIDATION.md` for the recorded replication results and scope of testing.
The checks use exact decision comparisons and numerical tolerances for
floating-point values; no rounded manuscript numbers are used as inputs to
the neural dynamics.
