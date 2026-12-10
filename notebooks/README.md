# Notebooks

Self-contained, end-to-end Colab pipelines, one per model (set the runtime to
**GPU**); that of Graph-Q-SAT and GAT-Q-SAT is kept with its code, in GATQSAT.
Each notebook reproduces the whole pipeline from scratch (setup → data → training → evaluation → results) by orchestrating the `.py`
implementation in the submodules; reading it top-to-bottom mirrors the slides.

| Notebook | Model(s) | Pipeline |
|----------|----------|----------|
| [`gatqsat.ipynb`](https://colab.research.google.com/github/dmeoli/GATQSAT/blob/main/notebooks/gatqsat.ipynb) | Graph-Q-SAT · GAT-Q-SAT, in [GATQSAT](https://github.com/dmeoli/GATQSAT/tree/main/notebooks) | the trainings and the evaluations of the note, described in the notebook itself |
| [`alphazero_sat.ipynb`](alphazero_sat.ipynb) | AlphaZeroSAT (`AlphaZeroSAT/`) | clone+build → train self-play (`train_torch.py`) → evaluate branching decisions (`eval_torch.py`) |

Each notebook clones the repo with submodules, installs the modern stack
(`torch`, `torch-geometric`, `gymnasium`, `numpy>=2`) and builds the native C++
MiniSat environment, so there is no manual setup. Checkpoints are written to
Google Drive, and the training auto-resumes after a disconnect.
