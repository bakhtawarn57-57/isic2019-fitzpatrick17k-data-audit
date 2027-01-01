# ISIC 2019 & Fitzpatrick17k Data Integrity Audit and Centralized ResNet-18 Baseline

This repository contains the data integrity audit, cleaned dataset manifests, manual near-duplicate verification, and 3-seed centralized ResNet-18 baseline evaluation across **ISIC 2019** (internal test set) and **Fitzpatrick17k** (external cross-skin-tone benchmark), prepared prior to Federated Averaging (FedAvg) experiments.

---

## 1. Dataset Integrity & Deduplication Audit

### 1.1 Within-Dataset & Cross-Dataset Deduplication
* **ISIC 2019 Initial Manifest:** 25,327 images across 8 diagnostic classes (`MEL`, `NV`, `BCC`, `AK`, `BKL`, `DF`, `VASC`, `SCC`) sourced from the Kaggle ISIC 2019 Challenge.
- **Mixed-Diagnosis Cluster Exclusion:** Perceptual hash (pHash) clustering identified **22 genuine mixed-diagnosis clusters (64 images)** where visually similar images carried conflicting ground-truth labels (`same_label = FALSE`). The repaired manifest (`manifests/mixed_diagnosis_22_clusters.csv`) holds **65 records** (66 physical lines including the header): those **64 images** plus **1 singleton/orphan record** (`ISIC_0069663` in `DUP_GRP_22896`). In total, **66 images** were excluded from the 25,327 initial ISIC 2019 images, yielding **25,261 clean ISIC 2019 images** (`train`: 20,107 | `val`: 2,491 | `test`: 2,663).
-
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
### External Fairness Evaluation (`dedup2216`, Shared Fixed Bootstrap)

Both external evaluation tables in `results/` (`fitzpatrick17k_skin_group_3seed_metrics_dedup2216.csv` and `fitzpatrick17k_between_group_diff_95ci_dedup2216.csv`) are generated in a single clean run of `notebooks/step4_clean_evaluation.ipynb` using `BOOTSTRAP_SEED = 42` (`np.random.default_rng(42)`) and `N_BOOT = 2000`, drawing one shared resample index array per skin-type group (`ALL`, `I-II`, `III-IV`, `V-VI`, `Unknown`) and reusing those exact arrays across both tables and all three seeds (`0`, `1`, `2`).

Across all 18 between-group 95% confidence intervals below, 16 straddle zero and only 2 intervals exclude zero (`seed 0`, `I-II minus V-VI` AUROC `[0.0192, 0.2293]`, and `seed 1`, `I-II minus V-VI` Sensitivity `[-0.2245, -0.0473]`). Only the specificity ordering (`I-II` higher than `III-IV` and `V-VI`) is consistent across all three seeds. At the available Fitzpatrick17k `V-VI` sample size (`189` images total, including `38` benign images), most individual group differences cannot be separated from zero.

| Seed | Comparison | Metric | Diff | 95% CI |
| :--- | :--- | :--- | ---: | :--- |
| 0 | I-II minus V-VI | Sensitivity | -0.0230 | [-0.1080, 0.0590] |
| 0 | I-II minus V-VI | Specificity | 0.1677 | [-0.0140, 0.3429] |
| 0 | I-II minus V-VI | AUROC | 0.1270 | [0.0192, 0.2293] |
| 0 | I-II minus III-IV | Sensitivity | -0.0256 | [-0.0768, 0.0251] |
| 0 | I-II minus III-IV | Specificity | 0.0200 | [-0.0730, 0.1080] |
| 0 | I-II minus III-IV | AUROC | 0.0093 | [-0.0559, 0.0745] |
| 1 | I-II minus V-VI | Sensitivity | -0.1375 | [-0.2245, -0.0473] |
| 1 | I-II minus V-VI | Specificity | 0.1380 | [-0.0170, 0.3038] |
| 1 | I-II minus V-VI | AUROC | -0.0081 | [-0.1185, 0.1079] |
| 1 | I-II minus III-IV | Sensitivity | 0.0134 | [-0.0376, 0.0601] |
| 1 | I-II minus III-IV | Specificity | 0.0452 | [-0.0414, 0.1287] |
| 1 | I-II minus III-IV | AUROC | 0.0633 | [-0.0040, 0.1264] |
| 2 | I-II minus V-VI | Sensitivity | -0.0281 | [-0.1130, 0.0598] |
| 2 | I-II minus V-VI | Specificity | 0.1076 | [-0.0431, 0.2554] |
| 2 | I-II minus V-VI | AUROC | 0.0777 | [-0.0298, 0.1882] |
| 2 | I-II minus III-IV | Sensitivity | 0.0500 | [-0.0009, 0.1014] |
| 2 | I-II minus III-IV | Specificity | 0.0387 | [-0.0420, 0.1201] |
| 2 | I-II minus III-IV | AUROC | 0.0561 | [-0.0121, 0.1174] |

### Manifest Reconciliation and Audit Scope

- Repaired `manifests/mixed_diagnosis_22_clusters.csv` (rejoining the split `md5_hash` line on `ISIC_0069663` to `00e53bfd87eaf242bd0a9895693adea1`) contains **65 records** (`66` physical lines including header): **64 images** across 22 genuine mixed-diagnosis duplicate clusters plus **1 singleton/orphan record** (`ISIC_0069663` in `DUP_GRP_22896`). In total, **66 images** were removed from the `25,327` ISIC 2019 training images, leaving `25,261` clean rows (`25,327 - 66 = 25,261`, enforced via assertions in `notebooks/step1_Audit_and_checks.ipynb`).
- Raw source images are not committed to this repository, so verification against the committed audit and split manifests is the strongest check available in-repo.
-
- Clean Colab execution: `notebooks/step1_Audit_and_checks.ipynb` and `notebooks/step4_clean_evaluation.ipynb` clone this repository directly into a local Colab directory (`REPO_ROOT` / `REPO_DIR`) without Google Drive mounts or external Drive paths, reading manifests from `manifests/` and evaluating committed `N = 2,216` prediction CSVs (`results/predictions/fitzpatrick17k_predictions_dedup2216_seed{0,1,2}.csv`) with `BOOTSTRAP_SEED = 42` and `N_BOOT = 2000`.




---

### 3.3 Key Takeaways (Like-for-Like Binary Comparison)
1. **Substantial External Domain Shift:** Comparing identical binary malignant or premalignant versus benign metrics, ResNet-18 drops from **0.8259 ± 0.0021** Balanced Accuracy (**0.9061 ± 0.0019** AUROC) on ISIC 2019 (`N = 2,663`) to **0.6027 ± 0.0124** Balanced Accuracy (**0.6560 ± 0.0117** AUROC) on Fitzpatrick17k (`N = 2,216`).
2. **Skin-Tone Generalization Patterns:** Across the three skin-type groups (`Type I–II`, `Type III–IV`, `Type V–VI`), only **specificity** decreases monotonically in every seed (mean **0.8044** → **0.7698** → **0.6666**); sensitivity and balanced accuracy are non-monotone in all three seeds, and AUROC is non-monotone in seed 1. Across all 18 between-group 95% confidence intervals reported in Section 3.2, 16 straddle zero and 2 exclude zero (seed 0 `I-II minus V-VI` AUROC `[0.0192, 0.2293]` and seed 1 `I-II minus V-VI` Sensitivity `[-0.2245, -0.0473]`), so at this sample size (`189` Type V–VI images, including `38` benign) and with differing source composition across groups, most individual group differences cannot be separated from zero.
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
│   ├── mixed_diagnosis_22_clusters.csv               # 65 records (64 in 22 mixed clusters + 1 orphan); 66 total removed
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

- ## 6.  4-Client FedAvg Baseline (ISIC 2019)

- **Backbone:** ImageNet-pretrained ResNet-18 (`resnet18-f37072fd.pth`)
- **Setup:** 4 clients, 10 communication rounds, 3 seeds (`0`, `1`, `2`)
- **Split sizes:** `train = 20,107` | `val = 2,491` | `test = 2,663`
- **Client sizes (imbalance):**
  - `Client_1_HAM10000`: `8,016` (39.9%)
  - `Client_2_BCN20000`: `9,769` (48.6%)
  - `Client_3_MSK_Legacy_Inferred`: `1,656` (8.2%)
  - `Client_4_Legacy_Unverified`: `666` (3.3%)

Note: Training volume is heavily skewed toward `Client_2_BCN20000` and `Client_1_HAM10000` (88.5% combined), while `Client_3_MSK_Legacy_Inferred` and `Client_4_Legacy_Unverified` together account for 11.5% of the training split.

### ISIC 2019 Test Results

| Seed | Test Loss | Balanced Accuracy (`bacc`) | Macro F1 (`macro_f1`) |
| --- | --- | --- | --- |
| `0` | `1.0344` | `0.4714` | `0.4955` |
| `1` | `0.9951` | `0.4902` | `0.5018` |
| `2` | `1.0124` | `0.4876` | `0.4842` |
| **Mean ± SD (sample)** | **`1.0140 ± 0.0197`** | **`0.4831 ± 0.0102`** | **`0.4938 ± 0.0089`** |

Saved summary: `results/fedavg/fedavg_isic2019_test_summary.csv`
- **Prediction files:** Six saved prediction CSVs (3 ISIC 2019 test + 3 Fitzpatrick17k, seeds `0`, `1`, `2`) are stored under `results/predictions/` and were used to regenerate the `N = 2,216` external tables without retraining.
