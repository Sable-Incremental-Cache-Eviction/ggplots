---
name: rpy2-r-stack
description: Verify or repair the R + rpy2 bridge that every notebook in this repo depends on. Use when %%R cells fail, when R_HOME errors appear, after installing or upgrading R packages, or when asked to check that the plotting stack works.
---

# The R + rpy2 stack

## How the notebooks use R

Every notebook runs on a **Python 3 kernel** and reaches R through rpy2:

```python
%load_ext rpy2.ipython
```
```r
%%R
library(tidyverse)
```

There is no native R kernel. Python does the parsing and arithmetic (`numpy`, `pandas`,
the standard library); all plotting is R/ggplot2. Every R package comes from the
`ggplots` conda environment; the notebooks never install anything.

The R packages the notebooks load: `tidyverse`, `glue`, `dplyr`, `colorspace`,
`ggpattern`, `ggthemes`, `plotrix`, `wesanderson`, `gridExtra`, `ggplot2`, `data.table`,
`Hmisc`, `lattice`, `scales`, `stringr`, `RColorBrewer` and `grid` (part of base R).

## `Unable to determine R_HOME`

rpy2 finds R through `R` on `PATH` or the `R_HOME` environment variable. Running the
environment's Python by absolute path without activating the environment fails:

```
RuntimeError: Unable to determine R_HOME.
```

The install is fine. Either activate the environment (`conda activate ggplots`), or,
where activation does not happen (a kernel started by an editor), set
`R_HOME=$CONDA_PREFIX/lib/R`, where `$CONDA_PREFIX` is the environment's directory. See
`vscode-jupyter-kernels`.

## Verify

Check through R itself; a Python import proves nothing about R.

```bash
conda activate ggplots

# 1. every R library loads
Rscript -e 'for (p in c("tidyverse","glue","dplyr","colorspace","ggpattern","ggthemes","plotrix",
  "wesanderson","gridExtra","ggplot2","data.table","Hmisc","lattice","scales","stringr",
  "RColorBrewer","grid")) cat(sprintf("%-14s %s\n", p,
  if (suppressMessages(require(p, character.only=TRUE, quietly=TRUE))) "OK" else "FAILED"))'

# 2. the bridge, end to end
python -c "from rpy2.robjects import r; print(r('R.version.string')[0])"
```

To test the `%%R` magic itself, execute a notebook with
`jupyter nbconvert --to notebook --execute`. Running it under `env -i` with only
`R_HOME` set reproduces how an editor launches a kernel and catches problems an activated
shell hides.

## Notes

- rpy2 3.6 has no `rpy2.__version__`; use `importlib.metadata.version("rpy2")`.
- `IPython.testing.globalipapp` needs `pytest`, which is not installed. Use
  `IPython.core.interactiveshell.InteractiveShell.instance()` instead.
