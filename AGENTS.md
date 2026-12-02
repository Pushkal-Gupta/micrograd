# AGENTS.md

## Project

A scalar-valued autograd engine (`Value`) and a tiny MLP library built on it, plus notebooks that derive backpropagation step by step. Based on Karpathy's micrograd. Core idea: every node holds one scalar and a `_backward` closure; `backward()` walks a topological sort in reverse. Readability is the priority, not performance.

## Setup

No requirements file. Notebooks record Python 3.13.

```bash
brew install graphviz
pip install graphviz numpy matplotlib jupyter
pip install torch scikit-learn   # intermediate/advanced notebooks, demo.ipynb
```

## Commands

```bash
# from the repo root: build a graph, run backward, render Visualize/computation_graph.svg
python3 -m Visualize.demoVisualize
```

There is no test suite, linter config or build step.

## Layout

- `Code/valueClass.py`: `Value` class, operator overloads, `tanh`, `relu`, `exp`, `backward()`.
- `Code/neuralNet.py`: `Neuron`, `Layer`, `MLP` (tanh activations, `parameters()`, `zero_grad()`).
- `Visualize/visualizeGraph.py`: `trace()` and `draw_dot()` using Graphviz.
- `Visualize/demoVisualize.py`: demo that renders `Visualize/computation_graph.svg`.
- `visualizeGraph.ipynb`: root-level notebook using `Code/` and `Visualize/`; run from repo root.
- `Intution/`: four teaching notebooks, meant to be read in order: basics, intermediate, advanced, demo. Folder name is spelled `Intution`; do not rename it.
- `Intution/images/`, `Basic_DAG-MLP.png`: images referenced by READMEs.

## Conventions

- Plain Python, standard library only in `Code/` (`math`, `random`). Graphviz only in `Visualize/`.
- camelCase file names; existing style uses `otherVar`/`output` names and short explanatory comments. Match the surrounding code.
- Modules are imported as packages from the repo root (`from Code.valueClass import Value`), not run directly.
- Each `_backward` accumulates with `+=`; never assign gradients.
- Notebooks are committed with outputs.

## Rules / don't

- Do not vectorize or add tensors to `Code/`. Scalars only.
- Do not add dependencies to `Code/`.
- basics/intermediate/advanced notebooks define their own `Value` copies; `demo.ipynb` and `visualizeGraph.ipynb` import from `Code/`. When fixing a gradient bug, check both places.
- Do not hand-edit `Visualize/computation_graph.svg`; regenerate it. Do not commit the extensionless `Visualize/computation_graph` file Graphviz also writes.
- `demoVisualize.py` calls `render(..., view=True)`, which opens a viewer; expect that.
- Do not rename files or folders; READMEs link to them.
- Do not commit `.ipynb_checkpoints/`, `__pycache__/`, `.DS_Store`.

## Before you finish

```bash
python3 -m py_compile Code/valueClass.py Code/neuralNet.py Visualize/visualizeGraph.py Visualize/demoVisualize.py
python3 -m Visualize.demoVisualize
```

Then re-run every notebook you changed top to bottom with a fresh kernel (`Intution/demo.ipynb` from inside `Intution/`). For gradient changes, check against a hand derivation or PyTorch.
