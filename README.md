# 16-745 Optimal Control — Notebook Setup

These are Julia notebooks (IJulia kernels), not Python. Each lecture/homework folder has its
own `Project.toml`, so dependencies are pinned per folder.

## A) Install Jupyter

You don't install Jupyter separately — **IJulia brings its own**. From Julia:

```julia
import Pkg
Pkg.add("IJulia")          # one-time
using IJulia
jupyterlab()               # or notebook(); installs a private Jupyter via Conda on first run
```

That Jupyter lives under `~/.julia/conda/3/.../bin/jupyter` and is not on your `PATH` —
always launch it through `using IJulia; jupyterlab()` (or prepend that dir to `PATH`).

## B) We use Julia 1.11

Every `Project.toml` here sets `[compat] julia = "1.11"`. **Select the `Julia 1.11.x` kernel**
in JupyterLab (kernel picker, top-right). Other versions may precompile differently or fail.

## C) juliaup (optional, recommended)

[juliaup](https://github.com/JuliaLang/juliaup) manages multiple Julia versions. It's optional —
a plain Julia 1.11 install works too — but it makes switching versions painless:

```bash
juliaup add 1.11
```

**juliaup interfaces with JupyterLab directly.** The installed kernelspec launches
`~/.juliaup/bin/julia +1.11.x ...`, so there's nothing extra to wire up — just pick the
matching kernel (it shows as **"Julia 1.11.4 (juliaup)"**) and juliaup resolves the right
version automatically.

## Running a notebook (important)

A fresh or **restarted** kernel knows nothing until the setup cells at the top run. So:

1. **Run cells top-to-bottom**, or use *Run → Run All Cells*.
2. The **first cell** activates the folder's environment:
   ```julia
   import Pkg; Pkg.activate(@__DIR__); Pkg.instantiate()
   ```
   Until it runs, the kernel is in the *global* environment and imports like
   `using ForwardDiff` / `plot(...)` will fail with "not found in current path" / "not defined".
   **After every kernel restart, re-run this cell before any `using`.**

## Troubleshooting

- **"Kernel died" / "Kernel does not exist" on first run** — almost always first-run
  precompilation exceeding the startup timeout, not a real error. The actual message goes to the
  kernel's stderr, which the web UI hides. Fixes:
  - Just **re-run the cell** (second launch uses the cached precompile and boots fast), or
  - Precompile ahead of time:
    ```bash
    julia +1.11 --project="<lecture folder>" -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'
    ```
- **See the real error** (instead of "died") by executing headlessly:
  ```bash
  jupyter nbconvert --to notebook --execute \
    --ExecutePreprocessor.kernel_name=julia-1.11 --ExecutePreprocessor.timeout=600 \
    "<lecture folder>/<notebook>.ipynb"
  ```
- **`ForwardDiff`/`plot` not found** — not a missing package; the activation cell (above)
  hasn't run yet in this kernel session. Run it first.
