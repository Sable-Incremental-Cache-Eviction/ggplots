---
name: conda-env-install
description: Create the "ggplots" conda environment from environment.yml, or add a package to it without breaking it. Use when setting up the repo, when a notebook needs a package that is missing, or when conda refuses to create the environment. Covers Miniforge, the Anaconda Terms-of-Service gate, the dry-run check and conda-forge naming gotchas.
---

# The ggplots conda environment

All notebooks run in one conda environment, **`ggplots`**, defined by
[environment.yml](../../../environment.yml): Python 3.10, R 4.5, rpy2 3.6 and the R
packages the `%%R` cells load, all from conda-forge.

## Create it

```bash
source <conda>/etc/profile.d/conda.sh     # e.g. $HOME/miniforge3
conda env create -f environment.yml       # creates "ggplots"
conda activate ggplots
```

If there is no conda on the machine, install Miniforge (conda-forge only, no
Terms-of-Service gate). Ask where it should go rather than assuming:

```bash
curl -fsSL -o /tmp/miniforge.sh \
  "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash /tmp/miniforge.sh -b -p "$HOME/miniforge3"
```

### Anaconda's Terms of Service

Miniconda and Anaconda configure Anaconda's `defaults` channels, and conda ≥ 25
refuses to install from them until their commercial terms are accepted
(`CondaToSNonInteractiveError`). `environment.yml` lists `nodefaults`, but some conda
versions add `defaults` anyway. **Do not run `conda tos accept` on the user's behalf**;
it accepts a license for them. Use Miniforge, or let the user decide.

## Add a package

1. **Never install into `base`**; it hosts conda itself.
2. Dry-run against the existing environment and read the plan:

   ```bash
   conda install -n ggplots --override-channels -c conda-forge --dry-run -y \
     python=3.10 <packages...> > /tmp/dry.txt 2>&1
   grep -nE "will be (INSTALLED|UPDATED|SUPERSEDED|DOWNGRADED|REMOVED)" /tmp/dry.txt
   ```

   A safe install shows only `The following NEW packages will be INSTALLED`. Any
   UPDATED, SUPERSEDED, DOWNGRADED or REMOVED section disturbs existing packages: stop
   and report before going on.
3. Run the same command without `--dry-run`, then **add the package to
   `environment.yml`** so a fresh environment gets it too.

Pin `python=3.10` on every install, or the solver may try to move Python.

## Gotchas

- conda-forge spells some names differently from PyPI (`jupyterlab_widgets`, not
  `jupyterlab-widgets`). One bad name aborts the whole solve with
  `PackagesNotFoundInChannelsError`.
- R packages are `r-<name>` in lowercase: `r-data.table`, `r-rcolorbrewer`.
- `r-essentials` pulls about 100 extra R packages; say so before installing it.
- Avoid the `jupyter` metapackage: it drags in `qtconsole` and Qt. Install `nbconvert`,
  `ipykernel` or `jupyterlab` individually.
- Verify R packages through R, not a Python import; see `rpy2-r-stack`.
