# MIT 6.S184 Labs

This repository contains my completed notebooks for MIT 6.S184 generative modeling labs.

## Contents

| Notebook | Topic |
| --- | --- |
| `lab_one.ipynb` | Simulating ODEs and SDEs, Brownian motion, Ornstein-Uhlenbeck processes, and distribution transforms |
| `lab_two.ipynb` | Flow matching, score matching, Gaussian conditional probability paths, and vector field learning |
| `lab_three.ipynb` | Conditional image generation on MNIST with classifier-free guidance, diffusion transformers, and latent-space generation |

## Setup

The notebooks are intended to be run in a Python environment with PyTorch, torchvision, matplotlib, tqdm, einops, and Jupyter installed.

Example environment setup:

```bash
pip install torch torchvision matplotlib tqdm einops notebook
```

For CUDA acceleration, install the PyTorch build that matches your local CUDA version from the official PyTorch installation guide.

## Running

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Then open the notebooks in order:

1. `lab_one.ipynb`
2. `lab_two.ipynb`
3. `lab_three.ipynb`

Generated datasets, checkpoints, and training outputs are intentionally ignored by git. Re-running the notebooks may create local `data/` and `runs/` directories.

## Notes

Some default training settings in the original lab text are designed for large GPUs such as A100s. On smaller GPUs, reduce batch size, transformer width/depth, or image token count to avoid CUDA out-of-memory errors.
