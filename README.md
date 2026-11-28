# Reliable Field Plant Disease Recognition with Verified Egyptian Disease-Management Information

**CET351 - Machine Learning | Individual Project | Phase I**

Student: `240101617` - `habiba moahmed karam`  |  Supervisor: Dr. Ashraf Adel Mohamed

## 1. What this project does

A tomato leaf image classifier that is trained on lab images (PlantVillage), tested on field images (PlantDoc), and that sends uncertain or unsupported cases to an expert instead of always returning a label. A small information database (crop - disease - product, with source, registration details and verification date, checked against APC records) will be connected to confident predictions later.

**Status at Phase I:** data inspected, mapped, cleaned, split and preprocessed; exploratory analysis done. **No model is trained in Phase I.** The baseline, the deep learning model and the verified information database are the next steps.

## 2. Scope decisions

* Crop: tomato only.
* **6 supported classes:** bacterial spot, early blight, late blight, Septoria leaf spot, leaf mold, healthy.
* **Unsupported classes** (not trained, used to test "refer to an expert"): tomato mosaic virus, tomato yellow leaf curl virus (viral diseases), Target Spot (absent from PlantDoc), spider mites (2 PlantDoc images). All non-tomato PlantDoc images are also used as out-of-scope inputs.
* PlantVillage is used for training, validation and the internal test. **PlantDoc is never used for training**; it is the external field test.
* `leaf_mold` and `healthy` are matched between the datasets by folder name only and still need a visual check (notebook 03, section 7).

## 3. Project structure

```
project/
├── README.md
├── requirements.txt
├── make_submission_zip.py        helper that builds the submission ZIP
├── docs/                         Phase I documentation (PDF/Word) and progress report
├── data/
│   ├── plantvillage/             RAW PlantVillage tomato folders (unchanged)
│   ├── plantdoc/PlantDoc-Dataset-master/   RAW PlantDoc (train/ and test/, unchanged)
│   └── processed/                224x224 RGB copies created by notebook 02
├── notebooks/
│   ├── 01_inspect_datasets.ipynb         counts, plots, first class mapping, sample images
│   ├── 02_split_and_preprocessing.ipynb  mapping, cleaning, split 70/15/15, resizing
│   └── 03_eda.ipynb                      exploratory data analysis
├── outputs/                      CSV lists, tables and figures/ produced by the notebooks
└── models/                       empty in Phase I (no model trained yet)
```

## 4. Dependencies

Python 3.9 or newer. Install the libraries with:

```
pip install -r requirements.txt
```

Main libraries: pandas, numpy, matplotlib, scikit-learn, pillow, joblib, jupyter. No GPU is needed for Phase I. The deep learning framework will be added when the CNN is trained.

## 5. Data

| Dataset | Source | Licence |
|---|---|---|
| PlantVillage | Kaggle: https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset (original collection by Hughes & Salathe, 2015) | `<confirm on the Kaggle page>` |
| PlantDoc (Cropped-PlantDoc) | GitHub: https://github.com/pratikkayal/PlantDoc-Dataset | CC-BY-4.0 (credit the authors: Singh et al., CoDS-COMAD 2020) |

Put the raw data exactly here (do not edit it):

* `data/plantvillage/Tomato_Bacterial_spot/`, `data/plantvillage/Tomato_Early_blight/`, ... (the 10 tomato class folders)
* `data/plantdoc/PlantDoc-Dataset-master/train/` and `.../test/`

## 6. How to run (reproduce the results)

Open the project in VS Code (or Jupyter) and run the three notebooks **in order**. Every notebook must be run from the `notebooks/` folder, because all paths are relative to it (for example `../data/plantvillage`). Run the cells from top to bottom.

1. `01_inspect_datasets.ipynb` - first look at the data (counts, plots, sample images).
2. `02_split_and_preprocessing.ipynb` - the main data step. It creates `outputs/class_mapping.csv`, `outputs/image_inventory.csv`, `outputs/removed_images.csv`, `outputs/flagged_for_review.csv`, the split lists (`pv_train.csv`, `pv_val.csv`, `pv_test.csv`, `plantdoc_field_test.csv`, ...) and the preprocessed images in `data/processed/`. It takes several minutes on the full data.
3. `03_eda.ipynb` - statistics, plots and the lab-versus-field comparison; figures go to `outputs/figures/`.

The split uses a fixed random seed (`SEED = 42`), so the lists are identical on every run.

## 7. Results so far

No model has been trained in Phase I. The results of this phase are the data statistics, the cleaning log and the figures:

* `outputs/preprocessing_summary.csv`, `removed_images.csv`, `flagged_for_review.csv` - what was removed or flagged and why.
* `outputs/figures/` and notebook 03 - class distribution, image sizes, brightness, and lab-versus-field sample images.
* Headline numbers: `<fill in after running the notebooks>`.

## 8. Known limitations

* PlantVillage may contain near-duplicate photos of the same leaf and capture bias. A hash finds only exact copies, so the lab test score can be optimistic.
* PlantDoc is small, so per-class field results are uncertain, and its labels may contain noise.
* The verified information database (APC records) is not built yet.

## 9. Next steps

1. Train a simple baseline, then fine-tune a pretrained CNN on the 6 supported classes, and evaluate both on PlantVillage (lab) and PlantDoc (field).
2. Calibrate the model (temperature scaling) and choose a rejection threshold.
3. Finish the literature review on field generalization, calibration and rejection.
4. Build a small verified information database from official APC records and get supervisor approval.
