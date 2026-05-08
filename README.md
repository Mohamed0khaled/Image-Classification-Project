# Comparative Study: ML vs Deep Learning for Image Classification

This project compares simple Machine Learning models (SVM, KNN) with transfer-learning Deep Learning models (MobileNetV2, ResNet50) on a lightweight Cat vs Dog dataset.

## Project Structure

```
ProgrammingForAI/
├── main.py
├── project.ipynb
├── README.md
├── dataset/
│   ├── train/
│   │   ├── Cat/
│   │   └── Dog/
│   └── test/
│       ├── Cat/
│       └── Dog/
├── figures/
├── models/
├── notebooks/
└── results/
```

- `main.py` - Sectioned script (copy each section into Jupyter cells if desired).
- `project.ipynb` - Notebook (same pipeline, cell-organized).
- `dataset/` - Your images. `train/` must contain class subfolders. `test/` is optional (see notes).
- `models/`, `results/`, `figures/` - outputs saved by the script.

## Requirements

- Python 3.8+ (use `python3` on macOS)
- Recommended packages (install in a virtualenv):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy pandas matplotlib seaborn scikit-learn opencv-python pillow tensorflow
```

Note: `tensorflow` can be heavy. If you run into issues, consider installing a compatible TensorFlow wheel for your macOS/CPU or use the notebook without running the DL sections.

## How to Run (Script)

From the project root:

```bash
cd /Users/mohamedkhaled/Documents/Practicle/ProgrammingForAI
python3 main.py
```

This will:
- Load images from `dataset/train` (resizes to 64×64)
- Train and evaluate SVM and KNN on flattened images
- Split training images into train/val/test for CNNs (unless you add a real `dataset/test`)
- Train MobileNetV2 and ResNet50 (frozen pretrained bases)
- Show confusion matrices and accuracy curves
- Save models to `models/` and results to `results/final_results.csv`

## How to Run (Jupyter Notebook)

1. Open `project.ipynb` in Jupyter Lab / Notebook.
2. Run cells from top to bottom in order. The notebook is split with markdown headings matching the script sections.

## Using a Real External Test Set

If you have a separate test set, place images as:

```
dataset/test/Cat/
 dataset/test/Dog/
```

Then edit the `CNN DATA PREPARATION` cell (or `main.py`) to load and evaluate from `TEST_DIR` instead of creating an internal split:

- Load test images from `TEST_DIR` and preprocess the same way (resize and scale to 0-1).
- Convert labels to indices and use `test_generator` built from those arrays.

If you want, I can update the code to automatically detect and use `dataset/test` when non-empty.

## Notes & Tips

- Keep images small (64×64) to keep computation lightweight.
- Reduce `EPOCHS` and `BATCH_SIZE` if your machine is slow.
- If `tensorflow` install fails, you can still run SVM/KNN parts by commenting out DL sections.

## Next Steps (optional)

- I can create a `requirements.txt` or `environment.yml` for reproducibility.
- I can update the notebook to automatically use `dataset/test` when present.
- I can export the notebook into a polished presentation version for your oral defense.

---

If you'd like, I will now update the notebook to use `dataset/test` when available (or create the `requirements.txt`). Which would you prefer next?