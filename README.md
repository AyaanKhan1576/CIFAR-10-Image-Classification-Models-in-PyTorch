# CIFAR-10 Image Classification Models in PyTorch

This repository contains three PyTorch notebooks for CIFAR-10 image classification:

- `ANN.ipynb`: a fully connected baseline that classifies flattened images.
- `CNN.ipynb`: a custom convolutional model for learning spatial features.
- `Hybrid.ipynb`: a CNN feature extractor followed by a dense classifier.

Each notebook includes data loading, reproducible training settings, model evaluation, and confusion-matrix visualizations. Pretrained checkpoints are included so the final results can be reproduced without retraining.

## What the project does

The goal is to compare three different neural-network approaches on the CIFAR-10 dataset and inspect how each one performs on the same ten image classes. The notebooks can train models from scratch, save checkpoints, reload trained weights, and generate test-set metrics and confusion matrices.

## Repository layout

- `notebooks/ANN.ipynb` - fully connected classifier workflow.
- `notebooks/CNN.ipynb` - custom convolutional classifier workflow.
- `notebooks/Hybrid.ipynb` - CNN + dense classifier workflow.
- `checkpoints/` - saved model weights used for quick evaluation.
- `data/` - CIFAR-10 dataset cache.

## Setup

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment.

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install the required packages.

   ```powershell
   pip install --upgrade pip
   pip install torch torchvision matplotlib numpy pandas tqdm jupyter
   ```

If you use a CUDA-enabled GPU, install the PyTorch build that matches your system from the official PyTorch instructions.

## Run

1. Open one of the notebooks in VS Code or Jupyter.
2. Select the Python environment from the setup step.
3. Run the cells from top to bottom.
4. If the CIFAR-10 data is not already present, the notebooks will download it into `./data` automatically.
5. To reproduce the final evaluation quickly, run the last evaluation cell in the notebook you want to inspect. It loads the saved checkpoint, evaluates on the CIFAR-10 test split, and displays the confusion matrix plots.

## Checkpoints

The repository does not already includes trained weights in `checkpoints/`:

- `checkpoints/ann.pth`
- `checkpoints/cnn.pt`
- `checkpoints/hybrid.pt`

If you retrain a model, keep the updated checkpoint in the same folder so the evaluation cells can find it easily.

## Notes

- The notebooks use a fixed random seed for reproducible runs.
- The code is notebook-first and does not require a separate application entry point.
- The included `data/cifar-10-batches-py/` folder can be reused if you already have the CIFAR-10 batch files locally.