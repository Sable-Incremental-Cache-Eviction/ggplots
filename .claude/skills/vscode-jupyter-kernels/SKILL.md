---
name: vscode-jupyter-kernels
description: Make the ggplots conda environment usable as a Jupyter kernel in VS Code or another editor. Use when the kernel picker does not list the environment, when a kernel disappears, or when %%R cells fail inside the editor but work from a terminal.
---

# The ggplots kernel in an editor

Two separate problems show up when an editor runs the notebooks:

1. **The kernel is not listed.** The editor did not find the conda installation.
2. **The kernel is listed but `%%R` fails** with `Unable to determine R_HOME`. The
   editor started the environment's Python without activating the environment, so rpy2
   cannot find R.

A kernelspec that names the interpreter and sets `R_HOME` fixes both. It is a static
file in a directory Jupyter always scans, so there is nothing to discover or cache.
Prefer it over tuning editor settings such as `python.condaPath`.

## Register the kernel

```bash
conda activate ggplots
python -m ipykernel install --user --name ggplots --display-name "Python (ggplots)"
jupyter kernelspec list        # shows the path of the new kernel.json
```

Then add an `env` block to that `kernel.json`, using the environment's real path
(`echo $CONDA_PREFIX` while it is active):

```json
"env": {
  "R_HOME": "<CONDA_PREFIX>/lib/R",
  "PATH": "<CONDA_PREFIX>/bin:/usr/local/bin:/usr/bin:/bin",
  "CONDA_PREFIX": "<CONDA_PREFIX>",
  "CONDA_DEFAULT_ENV": "ggplots"
}
```

`R_HOME` alone is enough for rpy2; the other entries make shell-outs from the kernel
behave like an activated environment.

The notebooks record the kernel name `python3`. An editor can still run them on the
`ggplots` kernel; select it in the kernel picker. For command-line runs, pass
`--ExecutePreprocessor.kernel_name=python3` from the activated environment, as the
README does.

## Verify the way an editor launches it

An activated shell hides the `R_HOME` problem. Test with an empty environment:

```bash
env -i HOME=$HOME PATH=/usr/bin:/bin \
  <CONDA_PREFIX>/bin/jupyter nbconvert --to notebook --execute \
  --ExecutePreprocessor.kernel_name=ggplots --output /tmp/out.ipynb motivation.ipynb
```

Then reload the editor window; editors re-scan kernels only on reload. In VS Code,
*Select Another Kernel… → Jupyter Kernel…* reads kernelspecs directly.
