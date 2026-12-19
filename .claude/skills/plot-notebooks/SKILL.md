---
name: plot-notebooks
description: Run or edit the plotting notebooks in this repo. Use when asked to regenerate plots, execute notebooks, rename series or legend labels, change colors or axes, or trace where a figure's data comes from. Covers the inputs (Sable's results and data/), the two-stage pipeline, run order, safe notebook editing, and which strings are display labels versus data keys.
---

# Working with the plots

## Inputs

| path | what | where it comes from |
|---|---|---|
| `results/` | Sable run logs (`sable-*.log`) and timing logs (`timing-*.log`) | a symbolic link to `../sable/results`; produced by running the experiments in the Sable repository |
| `data/ovs/` | OVS baseline logs (`ovs-pmd-*`, `ovs-vswitchd-*`) | measured once with OVS on separate hardware; committed |
| `data/caida-packet-size-distribution-1M.txt` | packet sizes, for packet rates at line rate | committed |
| `data/bm-traversal-size.csv` | the traversal-size figure's values | committed; no notebook produces it |

`results/` only resolves when the `sable` and `ggplots` repositories are cloned side by
side, and it is empty until the Sable experiments have run.

## The pipeline

```
results/ + data/ ─> results-e2e.ipynb ─> csv/e2e-sable-*/
                    results-bm.ipynb  ─> csv/bm-*/           (reads csv/e2e-sable-stale-cache-traffic/)
csv/ + results/ + data/ ─> bm-*.ipynb, e2e-*.ipynb, motivation.ipynb ─> generated/*.pdf
```

- `results-e2e` and `results-bm` parse the logs and write `csv/`.
- The plot notebooks read `csv/` (and some read `results/` and `data/` directly) and
  write `generated/`. Together they produce 19 PDFs.
- `csv/` and `generated/` are gitignored except for their `.gitkeep`.

**Order:** `results-e2e`, then `results-bm`, then the plot notebooks in any order.

### Sable runs the notebooks need

- `results-e2e`: `cord-ofdpa`, `pisces-l2l3-acl`, `ovn-logical-switch` and `antrea-ovs`
  with `security`, `pruning`, `recovery`, `elasticity` and `telemetry`.
- `results-bm`: the same four pipelines with `benchmark_2percent` … `benchmark_10percent`
  and `benchmark_cache_size_50K`, plus `ovn-logical-switch` with
  `benchmark_skipped_tables_0` … `_3`.
- `bm-time-series-*` and `bm-tte-cdf`: the `ovn-logical-switch` end-to-end runs.

Each needs both the `sable-*.log` and the `timing-*.log`. In the Sable repository,
`make run-all-sable-experiments` covers everything except the `skipped_tables` runs,
which its README runs in a separate loop. `openflow-ttp-l2l3-acl` is not plotted.

## Running notebooks

Run from the repository root; every path is relative (`"csv/..."`, `"results"`,
`"data/..."`).

```bash
conda activate ggplots
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.timeout=1800 --ExecutePreprocessor.kernel_name=python3 <notebook>.ipynb
```

`--inplace` writes the outputs into the notebook. Clear them before committing (see
below). `bm-tte-cdf` simulates 24 hours of updates and takes a few minutes; the others
take seconds.

## Editing notebooks safely

Edit with a script using `nbformat`, not by hand:

```python
import nbformat
nb = nbformat.read(path, as_version=4)
# ... change nb.cells[i].source ...
nbformat.validate(nb)
nbformat.write(nb, path)
```

Then read the full `git diff` to confirm only the intended lines changed.

Committed notebooks have **no outputs** and start with the copyright cell. To clear
outputs after a run: set `outputs = []` and `execution_count = None` on every code
cell, or run `jupyter nbconvert --clear-output --inplace <notebook>.ipynb`.

## Display labels vs data keys

Plot series names live in R cells as `legend_labels`:

```r
legend_labels <- c('Iterative', 'Sable (-Gate, -Prop)', 'Sable')
```

The lowercase values in `techniques_order` are data keys that must match the
`technique` column of the CSVs:

```r
techniques_order <- c('revalidation', 'sable-naive', 'sable')
```

Renaming a display label must not touch the keys, or the plots silently lose their
series. Also leave alone: file paths, `sable-*.log`, the `csv/e2e-sable-*` directory
names, Python variable names and `print()` output. To rename a series, change
`legend_labels` only.

## Notes

- Notebooks use a Python kernel plus the `%%R` magic; see `rpy2-r-stack`.
- `bm-time-series-stress-test`, `bm-time-series-stale-pkts` and `bm-tte-cdf` share one
  model; see `stress-test-trace` before changing any of them.
