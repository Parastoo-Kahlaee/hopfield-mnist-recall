# Hopfield Networks for MNIST Recall

This notebook treats a Hopfield network as an associative memory. It stores binarized MNIST digits, flips pixels to add noise, and measures how closely the network recovers the original pattern.

## What the notebook does

- Implements Hebbian and Storkey learning and supports synchronous and asynchronous state updates.
- Examines pattern recall using overlap, energy, and digit recovery accuracy.
- Runs a Hebbian recall demonstration and explores storage size, noise, and update settings.

## Run locally

Start JupyterLab from the repository root and open [the notebook](hopfield-mnist-recall.ipynb). The data-loading cells fetch MNIST using Hugging Face Datasets. Run the cells in order. The larger parameter sweeps can take longer than the initial demonstration. [MNIST dataset](https://huggingface.co/datasets/ylecun/mnist)

```bash
python -m pip install jupyterlab datasets numpy matplotlib pandas pillow tqdm
jupyter lab
```
