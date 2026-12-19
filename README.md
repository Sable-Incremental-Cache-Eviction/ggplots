# Sable plots

Jupyter notebooks that turn [Sable](https://github.com/Sable-Incremental-Cache-Eviction/sable)'s experiment logs into the paper's figures. Python parses the logs; R and ggplot2 draw the plots through rpy2's `%%R` cells.

Run the steps below in order. You need Sable's results first (step 3); after that, the notebooks take about 5 minutes.

## How the two repositories fit together

Clone both repositories into the same parent directory. `results/` in this repository is a symbolic link to `../sable/results`, where Sable writes its logs:

```
<parent>/
  sable/
    results/            sable-<config>-<pattern>.log, timing-<config>-<pattern>.log
  ggplots/
    results -> ../sable/results
    data/               committed inputs that Sable does not produce
    csv/                written by results-e2e.ipynb and results-bm.ipynb
    generated/          the PDFs, written by the plot notebooks
```

The notebooks also read three committed inputs in `data/`:

| Path | What it is |
|---|---|
| `data/ovs/` | the OVS baseline: `ovs-vswitchd-*.log` (revalidation times) and `ovs-pmd-*.log` (datapath statistics), measured with OVS on separate hardware |
| `data/caida-packet-size-distribution-1M.txt` | one million packet sizes from a CAIDA trace, used to convert line rate into packet rate |
| `data/bm-traversal-size.csv` | the values of the traversal-size figure |

## 1. Install conda

The notebooks run in their own conda environment. If you already installed conda for Sable, skip to step 2. Otherwise, install [Miniforge](https://github.com/conda-forge/miniforge), which uses the conda-forge channel only:

```bash
curl -fsSL -o /tmp/miniforge.sh \
  "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash /tmp/miniforge.sh -b -p "$HOME/miniforge3"
source "$HOME/miniforge3/etc/profile.d/conda.sh"
```

Miniconda and Anaconda also work. Recent versions of those installers include Anaconda's `defaults` channels, and conda may then refuse to create environments until you accept Anaconda's Terms of Service (`CondaToSNonInteractiveError`). Every package here comes from conda-forge, so either accept those terms yourself (`conda tos accept`) or use Miniforge.

## 2. Clone the repository and create the environment

From the directory that contains `sable/`:

```bash
git clone https://github.com/Sable-Incremental-Cache-Eviction/ggplots.git
cd ggplots

conda env create -f environment.yml    # creates the "ggplots" environment (a few minutes)
conda activate ggplots
```

[environment.yml](environment.yml) installs Python 3.10, R 4.5, rpy2 3.6, Jupyter's command-line tools and the R packages the notebooks load. Check the R bridge:

```bash
python -c "from rpy2.robjects import r; print(r('R.version.string')[0])"   # R version 4.5.x ...
ls -l results                                                                # results -> ../sable/results
```

In every new terminal, activate the environment and work from the repository root before running any command below:

```bash
source "$HOME/miniforge3/etc/profile.d/conda.sh"   # or your conda installation
conda activate ggplots
cd /path/to/ggplots
```

## 3. Produce Sable's results

Follow the [Sable README](https://github.com/Sable-Incremental-Cache-Eviction/sable#readme) through its build step. The notebooks need both the run log and the timing log of these experiments:

| Notebook | Sable experiments |
|---|---|
| `results-e2e` | `cord-ofdpa`, `pisces-l2l3-acl`, `ovn-logical-switch` and `antrea-ovs`, each with `security`, `pruning`, `recovery`, `elasticity` and `telemetry` |
| `results-bm` | the same four pipelines with `benchmark_2percent` … `benchmark_10percent` and `benchmark_cache_size_50K`, plus `ovn-logical-switch` with `benchmark_skipped_tables_0` … `benchmark_skipped_tables_3` |
| `bm-time-series-*`, `bm-tte-cdf` | the five `ovn-logical-switch` end-to-end runs |

Running these two commands in the Sable repository produces all of them (about 45 minutes):

```bash
cd ../sable
make run-all-sable-experiments

for pattern in benchmark_skipped_tables_0 benchmark_skipped_tables_1 benchmark_skipped_tables_2 \
               benchmark_skipped_tables_3; do
  make run config=ovn-logical-switch update_pattern=$pattern
  make sable-timing-profile config=ovn-logical-switch update_pattern=$pattern
done
cd ../ggplots
```

`ls results/` should now list `sable-*.log` and `timing-*.log` files.

## 4. Turn the logs into CSVs

Two notebooks parse the logs and write `csv/`. Run `results-e2e` first; `results-bm` reads one of its CSVs.

```bash
for nb in results-e2e results-bm; do
  jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=1800 --ExecutePreprocessor.kernel_name=python3 $nb.ipynb
done
```

## 5. Draw the plots

Each plot notebook reads `csv/` (some also read `results/` and `data/`) and writes PDFs to `generated/`:

| Notebook | PDFs in `generated/` |
|---|---|
| `e2e-speedup-and-stale-cache-packets-and-latency` | `sable_speedup.pdf`, `sable_stale_cache.pdf`, `sable_stale_cache_and_speedup.pdf`, `sable_forwarding_latency.pdf`, `sable_stale_cache_and_speedup_and_latency.pdf` |
| `e2e-cache-evictions` | `sable_cache_evictions.pdf` |
| `bm-update-size-and-cache-size-and-line-rate` | `bm_update_size.pdf`, `bm_cache_size.pdf`, `bm_line_rate.pdf`, `bm_update_size_and_cache_size.pdf`, `bm_update_size_and_cache_size_and_line_rate.pdf` |
| `bm-optimizations` | `sable_bm_optimizations.pdf` |
| `bm-nuevomatch-gigaflow` | `bm_stale_cache_nuevomatch_gigaflow.pdf` |
| `bm-traversal-size` | `bm_traversal_size.pdf` |
| `bm-time-series-stress-test` | `bm_time_series_stress_test.pdf` |
| `bm-time-series-stale-pkts` | `bm_time_series_stale_pkts.pdf` |
| `bm-tte-cdf` | `bm_tte_cdf.pdf`, `bm_tte_cdf_fit.pdf` |
| `motivation` | `stale-cache-processed-pkts-vs-line-rate.pdf` |

Running a single plot notebook:

```bash
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.timeout=1800 --ExecutePreprocessor.kernel_name=python3 e2e-cache-evictions.ipynb
```

Running all plot notebooks (19 PDFs; `bm-tte-cdf` simulates 24 hours of updates and takes a few minutes, the rest take seconds):

```bash
for nb in e2e-speedup-and-stale-cache-packets-and-latency e2e-cache-evictions \
          bm-update-size-and-cache-size-and-line-rate bm-optimizations bm-nuevomatch-gigaflow \
          bm-traversal-size bm-time-series-stress-test bm-time-series-stale-pkts bm-tte-cdf motivation; do
  jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.timeout=1800 --ExecutePreprocessor.kernel_name=python3 $nb.ipynb
done
```

`bm-time-series-stress-test`, `bm-time-series-stale-pkts` and `bm-tte-cdf` replay the measured update costs of the `ovn-logical-switch` runs through a model of Sable's eviction thread. Their figures are projections from those measurements, not measurements of a sustained-churn run.

## Editing the notebooks

`--inplace` stores the outputs in the notebooks. The committed notebooks have no outputs, so clear them before committing:

```bash
jupyter nbconvert --clear-output --inplace *.ipynb
```

To open the notebooks interactively, run `jupyter lab` from the activated environment. To use the environment from VS Code or another editor, see [.claude/skills/vscode-jupyter-kernels](.claude/skills/vscode-jupyter-kernels/SKILL.md).

## Troubleshooting

| Symptom | Fix |
|---|---|
| `No such file or directory: 'results'`, or `results/` is empty | clone `sable` next to `ggplots` and run its experiments (step 3) |
| `... sable-<config>-<pattern>.log does not exist` (or `timing-...`) | that Sable experiment has not run; run it and its timing profile in the Sable repository |
| `... csv/... does not exist` in a plot notebook | run `results-e2e` and `results-bm` first (step 4) |
| `RuntimeError: Unable to determine R_HOME` | `conda activate ggplots` before running; in an editor, see [vscode-jupyter-kernels](.claude/skills/vscode-jupyter-kernels/SKILL.md) |
| `there is no package called '...'` in a `%%R` cell | the environment is incomplete: `conda env update -n ggplots -f environment.yml` |
| `CondaToSNonInteractiveError` when creating the environment | see [1. Install conda](#1-install-conda) |

## Repository layout

```
results-e2e.ipynb, results-bm.ipynb   logs -> csv/
e2e-*.ipynb, bm-*.ipynb, motivation.ipynb   csv/, results/, data/ -> generated/
results -> ../sable/results           Sable's run and timing logs
data/                                 committed inputs (OVS baseline, CAIDA packet sizes, traversal-size table)
csv/, generated/                      notebook outputs (gitignored)
environment.yml                       the "ggplots" conda environment
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
