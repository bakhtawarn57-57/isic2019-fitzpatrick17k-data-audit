# ISIC 2019 & Fitzpatrick17k Data Integrity Audit and Centralized ResNet-18 Baseline

This repository contains the data integrity audit, cleaned dataset manifests, manual near-duplicate verification, and 3-seed centralized ResNet-18 baseline evaluation across **ISIC 2019** (internal test set) and **Fitzpatrick17k** (external cross-skin-tone benchmark), prepared prior to Federated Averaging (FedAvg) experiments.

---

## 1. Dataset Integrity & Deduplication Audit

### 1.1 Within-Dataset & Cross-Dataset Deduplication
* **ISIC 2019 Initial Manifest:** 25,327 images across 8 diagnostic classes (`MEL`, `NV`, `BCC`, `AK`, `BKL`, `DF`, `VASC`, `SCC`) sourced from the Kaggle ISIC 2019 Challenge.
* **Mixed-Diagnosis Cluster Exclusion:** Perceptual hash (pHash) clustering identified **22 mixed-diagnosis clusters (66 images)** (`manifests/mixed_diagnosis_22_clusters.csv`) where visually similar images carried conflicting ground-truth labels (`same_label = FALSE`). As a conservative choice to avoid label noise and cross-split leakage, all 66 conflicting images were excluded, yielding **25,261 clean ISIC 2019 images** (`train`: 20,107 | `val`: 2,491 | `test`: 2,663).
* **50-Pair Manual Visual Verification (`manifests/visual_check_50_pairs_filled.csv`, unblinded):**
  * **34 / 50 pairs (68.0%)** were visually confirmed as true duplicates/near-duplicates (`Yes`). Every confirmed duplicate belonged to same-diagnosis clusters (`34 / 34 = 100%` of sampled `same_label = TRUE` pairs).
  * **16 / 50 pairs (32.0%)** were visually distinct lesions (`No`). All 16 non-duplicates came from mixed-diagnosis clusters (`0 / 16` true duplicates), confirming that mixed-label pHash matches represent false-positive hash collisions rather than identical lesions and validating their exclusion.
  * Only the completed audit file (`manifests/visual_check_50_pairs_filled.csv`) is stored; the unfilled pre-review version was not retained.
* **Cross-Dataset Overlap Removal (ISIC 2019 vs. Fitzpatrick17k):**
  * Sourced from Hugging Face (`Layered-Labs/Fitzpatrick17k`). Exact MD5 checksum comparison between ISIC 2019 and the Hugging Face Fitzpatrick17k mirror yielded 0 exact byte matches because the mirror stores re-encoded JPEG images.
  * Perceptual hash (pHash, `hash_size = 8`, Hamming distance `<= 4`) screening across all **2,225 mapped Fitzpatrick17k images** flagged **23 candidate matches** covering **6 distinct Fitzpatrick17k images** (2 matches at distance 2 and 21 at distance 4; 22 of 23 cross-class, including one dermatofibroma image matching 17 ISIC images across `BCC`, `BKL`, `MEL`, and `NV` — a distance-4 hash collision rather than a duplicate). All 6 candidates were excluded conservatively without visual confirmation (`2,225 -> 2,219`), and resolving 3 duplicate `computed_md5` pairs (6 `dermaamin` SCC rows) yields the final deduplicated external set of **2,216 clean Fitzpatrick17k evaluation images** (`1,808` malignant or premalignant, `408` benign).
  * *Regenerated from `manifests/` CSVs via `notebooks/step1_Audit_and_checks.ipynb` and `notebooks/step2_clean_manifest_and_check.ipynb`.*
* **Federated / Privacy Unit Assumption:**
  * Because public dermatology datasets lack hospital or device identifiers, upcoming Federated Averaging (FedAvg) simulations treat **collection-level sources** (e.g., BCN_20000, HAM10000, MSK subsets in ISIC 2019) as proxy institutional clients, while lesion/patient pHash cluster IDs serve as the strict privacy and split boundary.

---

## 2. Experimental Setup & Reproducibility

* **Architecture & Training:** ImageNet-pretrained **ResNet-18** trained for 10 epochs (`batch_size = 32`, `AdamW`, `lr = 1e-4`, cosine annealing schedule, inverse-frequency class weights) across **3 independent random seeds (`SEED = 0, 1, 2`)**.
* **Model Selection Rule:** For each seed, validation balanced accuracy was tracked at every epoch and the checkpoint achieving the highest validation balanced accuracy (`best_resnet18_seed{0,1,2}.pt`) was saved and evaluated on the held-out ISIC 2019 test set (`N = 2,663`) and the deduplicated clean Fitzpatrick17k external set (`N = 2,216`).
* **Statistical Uncertainty:** Point estimates are reported directly on the evaluation sets (not bootstrap means), alongside **95% non-parametric bootstrap confidence intervals** computed from the 2.5th and 97.5th percentiles over 2,000 resamples using a fixed random seed (`seed = 42`).

---

## 3. Centralized ResNet-18 Baseline Results (3-Seed Mean ± SD)

### 3.1 ISIC 2019 Internal Test Set (`N = 2,663`)

| Evaluation Task | Metric | 3-Seed Mean ± SD |
| :--- | :--- | :---: |
| **8-Class Multi-Class** | Balanced Accuracy | **0.6118 ± 0.0168** |
| **8-Class Multi-Class** | Macro-F1 | **0.5625 ± 0.0275** |
| **8-Class Multi-Class** | Macro-AUROC (OvR) | **0.9243 ± 0.0021** |
| **Binary (Malignant or Premalignant vs. Benign)** | Sensitivity | **0.8168 ± 0.0117** |
| **Binary (Malignant or Premalignant vs. Benign)** | Specificity | **0.8349 ± 0.0076** |
| **Binary (Malignant or Premalignant vs. Benign)** | Balanced Accuracy | **0.8259 ± 0.0021** |
| **Binary (Malignant or Premalignant vs. Benign)** | AUROC | **0.9061 ± 0.0019** |

*Regenerated from the three released ResNet-18 checkpoints and committed 2,663-row files in `results/predictions/` without retraining.*
#### Per-Class Recall on ISIC 2019 Test Set (`N = 2,663`, 3-Seed Mean ± SD)
Performance is strongest on `VASC` (**0.8933 ± 0.0231**), `NV` (**0.7913 ± 0.0145**), and `BCC` (**0.7890 ± 0.0248**), while minority and visually overlapping classes show lower recall—specifically **`AK` (0.3965 ± 0.0374)**, **`DF` (0.4231 ± 0.0000)**, **`SCC` (0.4250 ± 0.0573)**, `BKL` (**0.5777 ± 0.0245**), and **`MEL` (0.5987 ± 0.0436)**.

> **Confusion Matrix:** The 3-seed averaged test confusion matrix is saved at `figures/isic2019_mean_confusion_matrix.png`.

---

### 3.2 Fitzpatrick17k Clean External Evaluation by Skin-Type Group (`N = 2,216`)

Malignant or premalignant probability on Fitzpatrick17k is computed by summing predicted softmax probabilities across the four malignant or premalignant classes (`MEL`, `BCC`, `AK`, `SCC`, threshold = `0.5`). Deduplication changed no mean by more than `0.0005` relative to the earlier `N = 2,219` files (kept for audit history only): `ALL` sensitivity moved from `0.4246` to `0.4244`, `Type I–II` AUROC from `0.6715` to `0.6719`, `Type III–IV` balanced accuracy from `0.5858` to `0.5856`, and `Type V–VI` remained unchanged to three decimals.

| Fitzpatrick Group | Total (`N`) | Malignant/Premalignant (`n`) | Benign (`n`) | Sensitivity (Mean ± SD) | Specificity (Mean ± SD) | Balanced Accuracy (Mean ± SD) | AUROC (Mean ± SD) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ALL (Clean External)** | **2,216** | 1,808 | 408 | **0.4244 ± 0.0374** | **0.7810 ± 0.0520** | **0.6027 ± 0.0124** | **0.6560 ± 0.0117** |
| **Type I–II (Light)** | **1,209** | 984 | 225 | **0.4140 ± 0.0341** | **0.8044 ± 0.0512** | **0.6092 ± 0.0181** | **0.6719 ± 0.0151** |
| **Type III–IV (Medium)** | **727** | 588 | 139 | **0.4013 ± 0.0619** | **0.7698 ± 0.0401** | **0.5856 ± 0.0142** | **0.6290 ± 0.0313** |
| **Type V–VI (Dark)** | **189** | 151 | 38 | **0.4768 ± 0.0369** | **0.6666 ± 0.0804** | **0.5718 ± 0.0412** | **0.6063 ± 0.0637** |

*Regenerated from the committed 2,216-image external prediction files via `notebooks/step4_clean_evaluation.ipynb` without retraining.*
*Notes:*
* The `ALL` row includes **91** images with Unknown Fitzpatrick skin type (`85` malignant or premalignant, only `6` benign), so the three skin-type groups do not sum to `ALL`; no conclusions are drawn from the Unknown subgroup, and specificity comparisons must account for the **38** benign images in `Type V–VI` alongside differences in source composition between groups.
* For the cross-group duplicate pair, the `scale-2` row was retained and the `scale-4` row was dropped because the `centaur` estimate (`2`) agreed with the retained row, moving one image out of `Type III–IV`.
* Across the three skin-type groups, only **specificity** decreases monotonically in every seed (`sensitivity` and `balanced accuracy` are non-monotone in all three seeds, and `AUROC` is non-monotone in seed 1), keeping in view the **38** benign images in `Type V–VI` and source-composition differences between groups.
* * Of the 18 between-group differences reported, only 3 exclude zero: seed-0 specificity (barely, lower bound +0.0005), seed-0 AUROC, and seed-1 sensitivity (in the opposite direction, with V–VI higher than I–II).
* Any interpretation of the specificity gap must be read alongside the small benign sample in Type V–VI (38 benign images) and differences in source composition across skin-type groups.
*

#### Between-Group Differences: Sensitivity, Specificity, and AUROC (`N = 2,216`, Point Estimate & 95% Bootstrap CI)

Computed from `results/predictions/fitzpatrick17k_predictions_dedup2216_seed{0,1,2}.csv` (`2,000` group-level bootstrap resamples, `seed = 42`; saved in `results/fitzpatrick17k_between_group_diff_95ci_dedup2216.csv`).

| Seed | Comparison | Metric | Diff | 95% CI |
| :---: | :--- | :--- | :---: | :---: |
| 0 | `I-II` minus `V-VI` | Sensitivity | -0.0230 | [-0.1107, 0.0631] |
| 0 | `I-II` minus `V-VI` | Specificity | +0.1677 | [0.0005, 0.3455] |
| 0 | `I-II` minus `V-VI` | AUROC | +0.1270 | [0.0200, 0.2317] |
| 0 | `I-II` minus `III-IV` | Sensitivity | -0.0256 | [-0.0771, 0.0261] |
| 0 | `I-II` minus `III-IV` | Specificity | +0.0200 | [-0.0752, 0.1126] |
| 0 | `I-II` minus `III-IV` | AUROC | +0.0093 | [-0.0599, 0.0751] |
| 1 | `I-II` minus `V-VI` | Sensitivity | -0.1375 | [-0.2179, -0.0480] |
| 1 | `I-II` minus `V-VI` | Specificity | +0.1380 | [-0.0151, 0.2987] |
| 1 | `I-II` minus `V-VI` | AUROC | -0.0081 | [-0.1132, 0.1002] |
| 1 | `I-II` minus `III-IV` | Sensitivity | +0.0134 | [-0.0382, 0.0610] |
| 1 | `I-II` minus `III-IV` | Specificity | +0.0452 | [-0.0383, 0.1307] |
| 1 | `I-II` minus `III-IV` | AUROC | +0.0633 | [-0.0022, 0.1277] |
| 2 | `I-II` minus `V-VI` | Sensitivity | -0.0281 | [-0.1178, 0.0552] |
| 2 | `I-II` minus `V-VI` | Specificity | +0.1076 | [-0.0312, 0.2665] |
| 2 | `I-II` minus `V-VI` | AUROC | +0.0777 | [-0.0277, 0.1861] |
| 2 | `I-II` minus `III-IV` | Sensitivity | +0.0500 | [-0.0025, 0.0977] |
| 2 | `I-II` minus `III-IV` | Specificity | +0.0387 | [-0.0408, 0.1194] |
| 2 | `I-II` minus `III-IV` | AUROC | +0.0561 | [-0.0061, 0.1228] |

---

### 3.3 Key Takeaways (Like-for-Like Binary Comparison)
1. **Substantial External Domain Shift:** Comparing identical binary malignant or premalignant versus benign metrics, ResNet-18 drops from **0.8259 ± 0.0021** Balanced Accuracy (**0.9061 ± 0.0019** AUROC) on ISIC 2019 (`N = 2,663`) to **0.6027 ± 0.0124** Balanced Accuracy (**0.6560 ± 0.0117** AUROC) on Fitzpatrick17k (`N = 2,216`).
2. **Skin-Tone Generalization Patterns:** Across the three skin-type groups (`Type I–II`, `Type III–IV`, `Type V–VI`), only **specificity** decreases monotonically in every seed (mean **0.8044** → **0.7698** → **0.6666**); sensitivity and balanced accuracy are non-monotone in all three seeds, and AUROC is non-monotone in seed 1. Of the 18 between-group differences reported, only 3 exclude zero (seed-0 specificity barely at lower bound `+0.0005`, seed-0 AUROC, and seed-1 sensitivity running higher for `Type V–VI` than `Type I–II`). Skin-type groups also differ in source composition, and `Type V–VI` contains only **38** benign images.

---

## 4. Repository Structure

```text
├── notebooks/
│   ├── step1_Audit_and_checks.ipynb                  # Initial pHash & split leakage audit
│   ├── step2_clean_manifest_and_check.ipynb          # Removal of 66 mixed-label ISIC & 6 overlapping Fitz images
│   ├── step3_train_resnet18_3seeds.ipynb             # Clean 3-seed (0, 1, 2) ResNet-18 training & inference
│   └── step4_clean_evaluation.ipynb                  # Point estimates, 95% bootstrap CIs, & confusion matrix
├── manifests/
│   ├── CLEAN_ISIC2019_FEDERATED_SPLIT_MANIFEST.csv   # 25,261 clean ISIC 2019 images (train/val/test)
│   ├── mixed_diagnosis_22_clusters.csv               # 66 excluded ISIC 2019 images across 22 mixed-label clusters
│   ├── CLEAN_FITZPATRICK17K_MAPPED.csv               # 2,219 clean external Fitzpatrick17k images (history)
│   ├── CLEAN_FITZPATRICK17K_MAPPED_DEDUP_2216.csv    # 2,216 deduplicated clean external Fitzpatrick17k images
│   ├── fitzpatrick17k_3_duplicate_md5_resolution.csv # Resolution log for 3 duplicate computed_md5 pairs
│   └── visual_check_50_pairs_filled.csv              # 50-pair manual duplicate check (34 Yes, 16 No)
├── results/
│   ├── predictions/                                  # 6 saved prediction CSVs (ISIC 2019 + Fitzpatrick17k, seeds 0–2)
│   ├── training_history_seed0.csv                    # Per-epoch loss & validation metrics (Seed 0)
│   ├── training_history_seed1.csv                    # Per-epoch loss & validation metrics (Seed 1)
│   ├── training_history_seed2.csv                    # Per-epoch loss & validation metrics (Seed 2)
│   ├── isic2019_test_3seed_metrics.csv               # ISIC 2019 multi-class & binary metrics + 95% CIs
│   ├── isic2019_per_class_recall_3seeds.csv          # ISIC 2019 per-class recall across all 3 seeds
│   ├── fitzpatrick17k_skin_group_3seed_metrics.csv   # Earlier N = 2,219 skin-group metrics (history)
│   ├── fitzpatrick17k_skin_group_3seed_metrics_dedup2216.csv # Deduplicated N = 2,216 skin-group metrics + 95% CIs
│   └── fitzpatrick17k_between_group_diff_95ci_dedup2216.csv  # Between-group differences + 95% bootstrap CIs
└── figures/
    └── isic2019_mean_confusion_matrix.png            # 3-seed mean confusion matrix (N = 2,663)
```

## 5. FedAvg Deliverables & Deduplicated External Evaluation

- **Deduplicated external manifest (`N = 2,216`):** `manifests/CLEAN_FITZPATRICK17K_MAPPED_DEDUP_2216.csv` resolves the 3 duplicate `computed_md5` pairs (6 `dermaamin` SCC rows) from the earlier `N = 2,219` manifest (`manifests/CLEAN_FITZPATRICK17K_MAPPED.csv`, kept for the 18 Dec record). The resolution log is saved in `manifests/fitzpatrick17k_3_duplicate_md5_resolution.csv`.
- **Regenerated external metrics (`N = 2,216`):** `results/fitzpatrick17k_skin_group_3seed_metrics_dedup2216.csv` reports per-seed (`0`, `1`, `2`) metrics and 95% bootstrap CIs across `I-II` (`1,209`), `III-IV` (`727`), `V-VI` (`189`), `Unknown` (`91`), and `ALL` (`2,216`; `1,808` malignant/premalignant, `408` benign). The earlier `results/fitzpatrick17k_skin_group_3seed_metrics.csv` (`N = 2,219`) is retained for audit history.
- **Saved checkpoints (3 seeds, `best_val_bal_acc` rule, release [`v1.0-centralised-baseline`](https://github.com/bakhtawarn57-57/isic2019-fitzpatrick17k-data-audit/releases/tag/v1.0-centralised-baseline)):**
  - `best_resnet18_seed0.pt` (epoch 8) — `44803211 bytes`, `sha256:d1f9f07a0da53504642f929521fb8c16973bcf58d07d1ff431f8980374c348dc`
  - `best_resnet18_seed1.pt` (epoch 10) — `44803211 bytes`, `sha256:9fc91598e6639a779795eb13beefe3228cf521ced89c971f4d133c967d554835`
  - `best_resnet18_seed2.pt` (epoch 6) — `44803211 bytes`, `sha256:e720476328041bce2615ebe56ff64e10b66b37f9bfd8ccedffb980988d466f4b`
- **Prediction files:** Six saved prediction CSVs (3 ISIC 2019 test + 3 Fitzpatrick17k, seeds `0`, `1`, `2`) are stored under `results/predictions/` and were used to regenerate the `N = 2,216` external tables without retraining.
