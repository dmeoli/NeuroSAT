# NeuroSAT

[![Graph-Q-SAT on Colab](https://img.shields.io/static/v1.svg?logo=google-colab&label=Colab&message=Graph%2FGAT-Q-SAT&color=4b2e83)](https://colab.research.google.com/github/dmeoli/GATQSAT/blob/main/notebooks/gatqsat.ipynb)
[![AlphaZeroSAT on Colab](https://img.shields.io/static/v1.svg?logo=google-colab&label=Colab&message=AlphaZeroSAT&color=7a4fb5)](https://colab.research.google.com/github/dmeoli/NeuroSAT/blob/master/notebooks/alphazero_sat.ipynb)
[![Python Version](https://img.shields.io/badge/python-3.12%20%7C%203.13-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Neuro-symbolic approaches to the SAT problem**: learning branching heuristics
for a Boolean SAT solver with reinforcement learning, CNNs and Graph Neural
Networks.

Developed for the Pattern Recognition and Reinforcement Learning courses @
[Department of Computer Science](https://www.di.unipi.it/en/),
[University of Pisa](https://www.unipi.it/index.php/english), under the
supervision of prof. [Davide Bacciu](http://pages.di.unipi.it/bacciu/). The
original implementations (TensorFlow 1.x, GSL, pinned legacy libraries) have been
ported to a single self-contained PyTorch stack, and the port of Graph-Q-SAT is
tested against its released checkpoints.

## Approaches

| Model | Method | Framework | Where |
|-------|--------|-----------|-------|
| **AlphaZeroSAT** | Alpha(Go)Zero + MCTS over a CNN policy/value net [[1]](#ref-1) | PyTorch | [`AlphaZeroSAT/`](AlphaZeroSAT) |
| **Graph-Q-SAT** | DQN + Graph Neural Network ([GNN](https://arxiv.org/abs/1806.01261)) [[2]](#ref-2) | PyTorch + PyG | [`GATQSAT/`](GATQSAT) |
| **GAT-Q-SAT** | Graph-Q-SAT + [Graph Attention](https://arxiv.org/abs/1710.10903) (this project) | PyTorch + PyG | [`GATQSAT/`](GATQSAT) |

**Results.** Those of Graph-Q-SAT and GAT-Q-SAT are in the note in
[`GATQSAT/report/`](https://github.com/dmeoli/GATQSAT/tree/main/report), those of
AlphaZeroSAT in the README of [AlphaZeroSAT](https://github.com/dmeoli/AlphaZeroSAT); the slides
(`slides/`) take the frames on Graph-Q-SAT and GAT-Q-SAT from the talk on the note
(`GATQSAT/slides/frames/`). The figures below are those of the note, read from
GATQSAT, so that they follow it whenever its figures are regenerated.

| Graph-Q-SAT | GAT-Q-SAT |
|:-:|:-:|
| <img src="https://raw.githubusercontent.com/dmeoli/GATQSAT/main/report/img/graphqsat.png" width="420"> | <img src="https://raw.githubusercontent.com/dmeoli/GATQSAT/main/report/img/gatqsat.png" width="420"> |

## Repository layout

```
neuroSAT/
├── AlphaZeroSAT/       # Alpha(Go)Zero + MCTS (PyTorch), submodule, see its README
├── GATQSAT/            # Graph-Q-SAT and GAT-Q-SAT (DQN + GNN), the note, its talk
│                       # and its notebook, submodule, see its README
├── notebooks/          # alphazero_sat.ipynb (the notebook of GATQSAT is in GATQSAT)
├── data/               # links to GATQSAT/data, the small-world coloring families of
│                       # SATLIB, and uf20-91 (the splits of AlphaZeroSAT)
├── papers/             # reference PDFs (see papers/README.md)
├── slides/             # the slides of the project (cd slides && latexmk neurosat-slides.tex)
└── requirements.txt    # those of GATQSAT
```

## Getting the code

```sh
git clone --recurse-submodules https://github.com/dmeoli/NeuroSAT.git
```

## Usage

The training, the evaluation and the figures of Graph-Q-SAT and GAT-Q-SAT are
described, with the installation and the build of MiniSat, in the README of
[GATQSAT](https://github.com/dmeoli/GATQSAT), and run end to end on Colab by its
notebook
([`GATQSAT/notebooks/gatqsat.ipynb`](https://colab.research.google.com/github/dmeoli/GATQSAT/blob/main/notebooks/gatqsat.ipynb));
those of AlphaZeroSAT in the README of
[AlphaZeroSAT](https://github.com/dmeoli/AlphaZeroSAT), and on Colab by
[`notebooks/alphazero_sat.ipynb`](notebooks/alphazero_sat.ipynb).

## License

Released under the MIT License, see [LICENSE](LICENSE).

## References

<a id="ref-1"></a>[1] Wang, Fei, and Tiark Rompf, [*From Gameplay to Symbolic Reasoning: Learning SAT
Solver Heuristics in the Style of Alpha(Go) Zero*](https://arxiv.org/abs/1802.05340).

<a id="ref-2"></a>[2] Kurin, Vitaly, et al., [*Can Q-Learning with Graph Networks Learn a Generalizable
Branching Heuristic for a SAT Solver?*](https://arxiv.org/abs/1909.11830).

See [`papers/`](papers) for the full reference list (NeuroSAT, NeuroCore,
NeuroBack, …). This repository is the course project, and compares the two
approaches; the scientific note on the attention model alone lives with its
code, in [`GATQSAT/report/`](https://github.com/dmeoli/GATQSAT/tree/main/report).
