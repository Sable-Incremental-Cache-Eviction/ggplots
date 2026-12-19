# CLAUDE.md

This file provides guidance to coding agents (claude, codex, opencode, etc.) when working with code in this repository.

## What this repository is

The plotting notebooks for [Sable](https://github.com/Sable-Incremental-Cache-Eviction/sable). Jupyter notebooks parse Sable's run and timing logs with Python and draw the figures with R/ggplot2 through rpy2's `%%R` cells. See [README.md](README.md) for the full workflow.

## Skills

Detailed procedures live in `.claude/skills/`. Read the relevant one before acting.

| Skill | Use it for |
|---|---|
| `conda-env-install` | creating the `ggplots` environment, adding packages, the Anaconda ToS gate |
| `rpy2-r-stack` | `%%R` cells failing, `R_HOME` errors, verifying the R bridge |
| `vscode-jupyter-kernels` | an editor that cannot see the kernel, or `%%R` failing only inside an editor |
| `plot-notebooks` | running and editing notebooks, run order, display labels vs data keys |
| `stress-test-trace` | the three sustained-churn notebooks and their shared model |
| `no-ai-slop` | editing prose (README, docs, skills) to remove AI-writing patterns; from [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop), MIT |
| `technical-writing` | writing and revising READMEs, docs and skills: concise, direct technical prose; use together with `no-ai-slop` |

## Environment

```bash
source <conda>/etc/profile.d/conda.sh    # e.g. $HOME/miniforge3
conda activate ggplots                    # created from environment.yml
cd <path to this repo>
```

Python 3.10, R 4.5 and rpy2 3.6, all from conda-forge. Never install into `base`; add packages as `conda-env-install` describes and record them in `environment.yml`.

## Layout

```
ggplots/
├── results -> ../sable/results     # Sable run + timing logs (symbolic link; needs sable cloned alongside)
├── data/                           # Committed inputs: OVS baseline logs (ovs/), CAIDA packet sizes, the traversal-size table
├── csv/                            # Written by results-e2e and results-bm; gitignored except .gitkeep
├── generated/                      # Written by the plot notebooks (19 PDFs); gitignored except .gitkeep
├── results-e2e.ipynb               # Logs -> csv/
├── results-bm.ipynb                # Logs -> csv/
├── bm-*.ipynb                      # csv/ + logs -> generated/*.pdf
├── e2e-*.ipynb                     # csv/ + logs -> generated/*.pdf
└── motivation.ipynb                # csv/ + logs -> generated/*.pdf
```

Order: `results-e2e`, `results-bm`, then the plot notebooks.

## Working rules

- Run notebooks with the repository root as the working directory; all paths are relative.
- Edit notebooks with `nbformat` in a script, then validate and read the full diff.
- Committed notebooks have no outputs and start with the copyright cell; clear outputs after running.
- `legend_labels` are display names; `techniques_order` and the CSV `technique` column are data keys (`revalidation`, `sable-naive`, `sable`). Renaming a key silently drops a series.
- `results/` belongs to the Sable repository; never write into it from here.
