# C++ QUBO annealing solver and experiment tools

A C++17 solver with no Python runtime dependency. See the
[references](../docs/references.md) for background reading.

| File | Responsibility |
|---|---|
| `main.cpp` | Short executable entry point |
| `experiment.h/.cpp` | CLI validation, diagnostics, trials, JSONL output |
| `annealing.h/.cpp` | Independent parameters, result, and Metropolis annealing |
| `fold_tracker.h/.cpp` | Fold-validity bookkeeping: valid-fold records and checkpoint statistics |
| `qubo.h/.cpp` | Sparse QUBO and lattice loading, energy, local fields, flip updates, fold validity |
| `Makefile` | C++17 optimized build |
| `tests/test_solver.py` | Arithmetic, reproducibility, benchmark checksums and witnesses, checkpoints, fold measurements, ground-state analysis |
| `tests/test_workflow.py` | Protected run directories and summary grouping |
| `tests/annealing_interface.cpp` | Algorithm links without the command-line layer; repeated seeded calls agree (`make check-interface`) |
| `run/run_experiment.sh` | One protected parameter-driven run |
| `run/` | Also contains fixed-list smoke and benchmark-sweep scripts |
| `benchmarks/` | Fixed fold8/fold24/fold32 inputs and the six MJ-48 inputs (`mj48/`) |
| `analysis/summarize.py` | Summarize experiment logs |
| `analysis/ground_state.py` | Per-trial ground-state first passage from solver logs |

From the repository root under Linux or WSL (C++17, make, Bash, Python 3):

```sh
make -C qubo_annealing
python3 -m unittest discover -s qubo_annealing/tests -v
# Algorithm-only link check (no command-line layer).
make -C qubo_annealing check-interface
# Quick workflow check: 128 proposals, no research run.
bash qubo_annealing/run/run_experiment.sh fold8 smoke-check --sweeps 2 --seed 7 --checkpoint 1
# Select a small benchmark and ordinary solver parameters.
bash qubo_annealing/run/run_experiment.sh fold24 small-example --schedule geometric --temp-start 570 --temp-end 0.00885 --sweeps 10 --trials 2 --seed 42
# Cheap protocol example: 25 stages x 1 sweep, not a paper-length experiment.
bash qubo_annealing/run/run_experiment.sh mj5 mj-example --schedule paper25 --selection random --sweeps-per-temperature 1 --seed 42
# Summarize exactly the selected logs; CSV goes to standard output.
python3 qubo_annealing/analysis/summarize.py qubo_annealing/results/smoke-check/trials.jsonl qubo_annealing/results/small-example/trials.jsonl > qubo_annealing/results/example-summary.csv
```

These are usage examples, not a final experiment matrix or meaningful performance
measurements. Use a fresh run identifier each time. The runner refuses an existing
directory, even for a failed run; absence of `status.txt` containing `complete`
means the run did not finish successfully. Results live in `results/RUN_ID/`:
`trials.jsonl`, one-argument-per-line `arguments.txt`, UTC start time, input/binary
SHA-256 checksums, and a Makefile snapshot. Checksums identify exact artifacts;
the Makefile snapshot does not capture compiler versions or overridden build flags.
Preserve the corresponding source and executable when archiving an experiment.

Set `RESULTS_DIR=/path/to/results` before the runner to choose another parent.
The first argument accepts `fold8`, `fold24`, `fold32`, `mj1` through `mj6`, or an
existing QUBO path (relative to your current directory). The runner never rewrites
input coefficients; arbitrary supplied files retain their own model.

All remaining runner arguments pass directly to `qubo_anneal`; use `qubo_annealing/qubo_anneal --help` for the complete list. `--output` is managed by the runner. `--initial BITS`
sets an initial binary configuration, `--target ENERGY` requests target tracking,
and `--trials N` uses independent RNG seeds `seed, seed+1, ...`. JSONL stores the
zero-based trial index and actual seed. Keep seeds within the uint64 range,
including increments for repetitions. A direct solver command remains supported:

```sh
qubo_annealing/qubo_anneal qubo_annealing/benchmarks/fold8.qubo --sweeps 2 --seed 7
```

Direct `--output` overwrites its destination; use the runner for protected outputs.
For parameter lists, ordinary shell loops suffice; give every setting a distinct
run ID. Runs execute serially:

```sh
for seed in 7 8; do
    bash qubo_annealing/run/run_experiment.sh fold8 "example-seed-$seed" --sweeps 2 --seed "$seed"
done
```

The summarizer accepts explicit file lists or shell-expanded globs such as
`qubo_annealing/results/example-seed-*/trials.jsonl`. It groups by input path,
benchmark, schedule, selection, sweeps/stage, temperatures, total sweeps,
checkpoint interval, initial configuration, and target. It reports trial counts,
best and final energy statistics, mean runtime, and numeric target-hit rates.
Supply each log once; repeated/overlapping seeds are counted as supplied, not deduplicated.
Target-hit rates are not physical-fold success rates. Different paths to identical
inputs remain separate groups; changed files at the same path are not detected by
the summarizer, so consult the run checksums.

The fixed 8/24/32-residue examples are development benchmarks, distinct from
paper-compatible MJ-48 (48 residues, 2,304 bits, full 4x4x3 grid). The
`run_serial.sh` script uses fixed lists and overwrites named outputs; it is not a
standard entry point for new experiments.
`run_smoke.sh` similarly regenerates its dedicated smoke fixture.

Best energy/configuration means the incumbent retained during the trajectory;
final means the state after all updates. They can differ. Reported state energies
are recomputed in full, including the QUBO offset. A numeric target is an energy
threshold, not a feasibility or optimality certificate; hitting it does not stop a run.
`--checkpoint N` samples every N sweeps; `--checkpoints N` instead takes N evenly spaced
samples (N must divide `--sweeps`), for example `--schedule fixed --checkpoints 25` lines up
with the 25 `paper25` stages. `paper25` always samples once per temperature.

Fold measurements are always recorded, for any schedule. The input's metadata must contain
`sequence` and `lattice_edges`, which the loader reads as the lattice; inputs without them are
rejected. A valid fold has one site per residue, no shared sites, and consecutive residues on
adjacent sites. Each checkpoint records `valid`, `best_valid_energy`, and, for the sweeps since
the previous checkpoint, `acceptance_rate`, `mean_energy`, and `valid_fraction` (from
end-of-sweep states). Each record has `best_is_valid`, `final_is_valid`, `best_valid_energy`,
`best_valid_bits`, `first_valid` (the first valid fold of any energy), `first_best_valid` (when
the lowest valid energy was first reached), and `valid_history` (every new lowest valid energy
with its sweep, attempted updates, and seconds). These measurements never draw from the RNG, so
trajectories are unchanged; they add fields to each record without altering existing ones.

`python3 qubo_annealing/analysis/ground_state.py LOG...` prints one CSV row per trial: whether
and when the proven minimum over valid folds was reached. It takes that minimum from the
input file's reference only when the reference is a proven minimum (`feasible_fold_minimum`
or `complete_qubo_global_minimum`). Witnesses such as `fold32` get no ground-state claim.

One sweep attempts N flips. Sequential selection visits each bit once; random
selection draws N times with replacement. Linear/geometric temperatures change
per sweep; fixed uses the starting temperature. `--temp-start` and `--temp-end` are temperatures T
(the acceptance rule is exp(-delta/T)), not inverse temperatures. `paper25` uses 25 plateaus with
T=1.05^(-stage), stages 1-25, overriding total sweeps and checkpoint spacing.
Trial seeds are seed + trial index. Checkpoints record progress; paper stage
checkpoints additionally save current bits/energy and beta. `first_best` and
`first_hit` record the first relevant sweep/update counts. Runtime covers algorithm
initialization, updates, checkpoints, and final energy recomputation, ending before
JSON serialization; loading and output are excluded.

Verification in this repository: `tests/test_solver.py` and `tests/test_workflow.py` check the
benchmark checksums and reference witnesses, the solver's energy and flip arithmetic against Python,
seeded reproducibility, paper25 stages and checkpoints, `--checkpoints`, the fold measurements, the
ground-state analysis, protected run directories, and summary grouping. `make -C qubo_annealing
check-interface` links the algorithm without the command-line layer and checks that two calls with
the same seed produce identical results.
These checks validate execution, logging, and arithmetic, not research performance.

During development, all 210 MJ matrix entries and the six native witness energies were checked
against published values (those audit scripts are not included here). A small pilot did not
reproduce the published SA success rates.

## Benchmark locations

`mj1.qubo` through `mj6.qubo` are committed under `qubo_annealing/benchmarks/mj48/`.
They were generated from the published MJ-48 sequences with the published penalties
(1.5, 2, 2); the generator is not included. Each file is about 8.5 MB.

The filenames `fold8`, `fold24`, and `fold32` count residues (8, 24, and 32); `mj1` through
`mj6` have 48. Use the input file's metadata and checksum to identify its model and penalties.
