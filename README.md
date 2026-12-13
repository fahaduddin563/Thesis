# Leakage-controlled evaluation of lung cancer classification on chest CT

MS thesis code repository. **Work in progress.** The working title and scope are to be settled with
the supervisor.

**Research focus:** measure how much random slice-level splitting inflates the reported accuracy
of CT-slice classifiers on public lung cancer datasets, and test whether models still work on data
from a different source.

## Current status

| Item | Status |
|---|---|
| `notebooks/00_original_baseline.ipynb` | Original Kaggle notebook (September 2024), kept unchanged for the record. Its results are **not valid**; see the known issues below. |
| `notebooks/01_baseline_fixed.ipynb` | Corrected baseline CNN with a leakage diagnostic. Smoke-tested end to end on synthetic data; **not yet run on the real dataset**. |
| Data audit (deduplication, grouped splits) | Not started |
| Comparison models (SVM, pretrained CNN, ViT) | Not started |
| Cross-source tests | Not started |

## Known issues in the original notebook

The original notebook reported 96.8% test accuracy. That number should not be used, because:

1. **Leakage:** the split is random at the slice level, so slices from the same patient appear in
   both training and test sets.
2. **Wrong preprocessing at prediction time:** single-image predictions used raw 0–255 pixels,
   but the model was trained on 0–1 pixels. That is why every prediction showed confidence 1.0.
3. **Demo images probably seen in training:** they came from a Kaggle dataset that redistributes
   IQ-OTH/NCCD.
4. **Untrained model saved:** the model was saved before compiling and training.
5. **Augmentation and early stopping were defined but never used.**
6. **No seeds and no stratification;** the benign class is about 11% of the images.
7. **Over-parameterised:** 54 M parameters, 49 M of them in one dense layer.
8. **Accuracy was the only metric.**

`01_baseline_fixed.ipynb` fixes items 2–8. Item 1 is measured there (Section 4) and is the
subject of the next step.

## Repository layout

```
notebooks/
  00_original_baseline.ipynb   original work, unchanged
  01_baseline_fixed.ipynb      corrected baseline (model M2)
requirements.txt
```

Generated files (models, figures, CSVs) are written to `outputs/`, which git ignores.

## Running the notebook

**On Kaggle (recommended):**

1. Create a new notebook and upload `notebooks/01_baseline_fixed.ipynb` (File → Import Notebook).
2. Add the dataset *The IQ-OTH/NCCD lung cancer dataset* (`hamdallak/the-iqothnccd-lung-cancer-dataset`).
3. Turn on a GPU accelerator and choose Run All.
4. Download `outputs/01_baseline_fixed/` from the output panel.

**Locally:**

```bash
pip install -r requirements.txt
```

```bash
LUNGCT_DATA_DIR="/path/to/The IQ-OTHNCCD lung cancer dataset" jupyter lab notebooks/01_baseline_fixed.ipynb
```

`LUNGCT_DATA_DIR`, `LUNGCT_OUT_DIR`, `LUNGCT_IMG_SIZE`, `LUNGCT_EPOCHS` and `LUNGCT_SEED`
override the defaults in the configuration cell.

## Data

| Dataset | Source | License |
|---|---|---|
| D1: IQ-OTH/NCCD lung cancer dataset | H. Alyasriy and M. Al-Huseiny, Mendeley Data v4, 2023, doi:10.17632/bhmdr45bh2.4 (Kaggle mirror used) | CC BY 4.0 |
| D2: Chest CT-Scan images (adenocarcinoma, large-cell, squamous, normal) | M. Hany, Kaggle, 2020, `mohamedhanyyy/chest-ctscan-images` | **To be confirmed from the dataset page** |

No data is stored in this repository.

## Roadmap

1. Run `01_baseline_fixed` on the real data and record the leakage diagnostic.
2. Data audit: check whether the Mendeley release groups slices by case; perceptual-hash
   deduplication within D1, within D2, and across D2's predefined train/test folders.
3. Grouped splits (`StratifiedGroupKFold`), 5-fold cross-validation, 3 seeds.
4. Models: SVM on texture features, this baseline CNN, one pretrained CNN, one vision transformer.
5. Random vs. grouped split comparison (RQ2); cross-source tests and source probe (RQ3).

## AI assistance

Parts of the code in this repository were written with the help of an AI assistant (Claude).
All code is reviewed and run by the author, who is responsible for it.
