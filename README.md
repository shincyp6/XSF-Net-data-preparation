# Esophageal cancer endoscopy classification: data preparation release

Data-preparation files for leakage-aware esophageal cancer classification on the Kaggle Esophageal Cancer Endoscopy Image Dataset: cleaned-image manifest with SHA-256 hashes, near-duplicate groups, fixed train/validation/test splits, preprocessing notebook and dependency versions.

## Source data
Esophageal Cancer Endoscopy Image Dataset (Kaggle):
https://www.kaggle.com/datasets/ucimachinelearning/esophageal-cancer-endoscopy-image-dataset

4964 RGB PNG images, 256 x 256 pixels (2730 EC, 2234 Normal).
The images are not redistributed here; download them from Kaggle.

## Pipeline (Esophagal_cancer.ipynb)
1. Integrity check: 0 corrupted files.
2. Exact duplicates removed by SHA-256: 2530 copies removed, 2434 unique images kept (1353 EC, 1081 Normal).
3. Near-duplicate grouping: 256-bit difference hash (17 x 16 grayscale), flip-aware Hamming distance, same-class links only; tau* = 32 (largest value with no group above 10 images): 2154 groups, largest 9.
4. Group-stratified split: StratifiedGroupKFold(n_splits=7, shuffle=True, random_state=42), fold 0 = test, fold 1 = validation, folds 2-6 = training: 1743 / 338 / 353 images.
5. Preprocessing: corner mask rho = 0.25, overlay-fragment removal (band 0.10, threshold 50, max. area 400 px), area-interpolation resize to 224 x 224. ImageNet normalization is applied in the training data loader.
6. Offline augmentation of training images only (2 variants per image, seed 42): flip (p = 0.5), rotation +/-10.8 deg, translation +/-5 %, zoom +/-8 %, contrast +/-10 %, reflection padding -> 5229 training images.
7. Threshold sensitivity: tau in {16, 24, 32, 40, 48}, ten partitions (seeds 0-9); audit threshold 40.

## Data files
- dataset_manifest.csv: one row per retained image (filename, split, class, group, original Kaggle file, SHA-256, copies in Kaggle)
- kaggle_inventory.csv: all 4964 original Kaggle files with SHA-256
- exact_duplicates_removed.csv: the 2530 removed copies and the kept copy
- threshold_search.csv: groups and largest group per Hamming threshold
- tau_sensitivity.csv: grouping and residual neighbor rate R(40) for tau = 16-48
- cross_class_pairs.csv: the 13 opposite-class pairs within tau* (retained)
- test_neighbor_audit.csv: nearest training/validation image of every test image
- split_summary.csv, cleaning_summary.csv: counts per split and per cleaning stage
- corner_marks_*.csv: corner-mark prevalence before and after preprocessing
- augmentation_manifest.csv: source image of every augmented training image

Retained file names = first 16 characters of the SHA-256 hash + original Kaggle name
(e.g. 0034f734ea1f862b_EC_0463.png -> EC/EC_0463.png).

## Reproduction
Install requirements.txt, download the Kaggle dataset as esophageal.zip, set DRIVE_PATH in the notebook and run all cells. The run is deterministic and reproduces every CSV file in this repository.

The code of the hyperparameter optimizer (AD-MShOA–ABC) used to tune the classification model (XSF-Net) is available from the corresponding author upon request.
