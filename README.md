# Protein Folding QUBO Annealing

A serial C++17 simulated-annealing solver for lattice-protein folding written as a QUBO
(quadratic unconstrained binary optimization) problem. It implements the lattice encoding and
MJ-48 benchmark protocol of Irbäck, Knuthson & Mohanty (2025), see [references](docs/references.md).

The solver reads a sparse QUBO with embedded lattice metadata, runs Metropolis single-bit-flip
annealing under linear, geometric, fixed, or the paper's 25-stage (`paper25`) schedule, and writes
one JSON record per trial. Each record includes the best and final energies, checkpoints, and
fold-validity measurements. Python scripts summarize logs and report when the proven
ground state was first reached.

## Contents

| Path | What it is |
|---|---|
| `qubo_annealing/` | Solver source, Makefile, run scripts, analysis scripts, and tests |
| `qubo_annealing/benchmarks/` | fold8/fold24/fold32 development inputs and the six MJ-48 inputs (`mj48/`) |
| `docs/references.md` | Papers for the model and algorithm |

## Quick start

Linux or WSL with a C++17 compiler, `make`, Bash, and Python 3:

```sh
make -C qubo_annealing
python3 -m unittest discover -s qubo_annealing/tests -v
make -C qubo_annealing check-interface
bash qubo_annealing/run/run_experiment.sh fold8 smoke-check --sweeps 2 --seed 7 --checkpoint 1
```

See [qubo_annealing/README.md](qubo_annealing/README.md) for the command-line options, output
format, schedules, and benchmark details.

## Citing

If you use this software, please cite it using the metadata in [CITATION.cff](CITATION.cff)
(GitHub's "Cite this repository" button), and cite the source model paper listed in
[docs/references.md](docs/references.md).

## License

MIT; see [LICENSE](LICENSE).
