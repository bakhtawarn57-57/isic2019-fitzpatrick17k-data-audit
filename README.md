# ISIC 2019 & Fitzpatrick17k Data Audit and Centralised ResNet-18 Baseline

This repository contains the data audit, leakage-free splitting pipeline, multi-seed centralised ResNet-18 baseline training, and subgroup fairness evaluation (with 95% bootstrap confidence intervals) across **ISIC 2019** and **Fitzpatrick17k**.

---

## 1. Datasets & Preprocessing

* **ISIC 2019 (Internal Training & Evaluation):**
  * **Source:** Kaggle ISIC 2019 Skin Lesion Classification Challenge (`25,331` images across 8 diagnostic classes: `AK`, `BCC`, `BKL`, `DF`, `MEL`, `NV`, `SCC`, `VASC`).
  * **Leakage & Duplicate Handling:** Exact/near-duplicate images and multi-view lesion groups were clustered prior to splitting so all images belonging to the same lesion/patient group reside strictly within a single split (Train / Validation / Test), preventing data leakage.
* **Fitzpatrick17k (External Subgroup Generalization Audit):**
  * **Source:** Hugging Face (`Layered-Labs/Fitzpatrick17k`), mapped to ISIC diagnostic categories and evaluated on the binary clinical triage task (`Malignant_or_Premalignant` vs. `Benign`, N = 561 mapped evaluation samples).
  * **Skin Tone Grouping:** Stratified by Fitzpatrick Skin Type into three groups: **I–II** (N = 194), **III–IV** (N = 293), and **V–VI** (N = 74).
* **Federated / Privacy Unit Assumption:**
  * Because public datasets lack hospital/device identifiers, future federated learning simulations treat **collection-level sources** (e.g., BCN_20000, HAM10000, MSK subsets in ISIC 2019) as proxy institutional clients, while lesion/patient cluster IDs serve as the strict privacy and split boundary.

---

## 2. Final 3-Seed Results (Mean ± SD)

All models were trained from ImageNet-pretrained **ResNet-18** across **3 random seeds (`Seed 0`, `Seed 1`, `Seed 2`)** and evaluated using 1,000-iteration stratified bootstrap 95% confidence intervals.

### Summary Table (Mean ± SD across Seeds 0, 1, 2)

| Dataset / Subgroup | Samples (N) | Accuracy (Mean ± SD) | Macro F1 (Mean ± SD) |
| :--- | :---: | :---: | :---: |
| **ISIC 2019 Test (8-Class)** | — | `0.6875 ± 0.0130` | `0.5469 ± 0.0192` |
| **Fitzpatrick17k — Skin Type I–II** | 194 | `0.5374 ± 0.0387` | `0.3681 ± 0.0184` |
| **Fitzpatrick17k — Skin Type III–IV** | 293 | `0.4885 ± 0.0288` | `0.3584 ± 0.0211` |
| **Fitzpatrick17k — Skin Type V–VI** | 74 | `0.6362 ± 0.0010` | `0.3881 ± 0.0004` |

### Key Findings
* **Domain Shift:** Centralised ResNet-18 achieves `0.6875` accuracy (`0.5469` Macro F1) on internal ISIC 2019 test data, but drops substantially in Macro F1 (`0.3584–0.3881`) when evaluated externally on Fitzpatrick17k clinical images.
* **Subgroup Uncertainty:** Skin group **V–VI** (N = 74) exhibits wide per-seed 95% confidence intervals (e.g., `0.5135–0.7432` accuracy in Seed 2) due to severe underrepresentation compared to groups I–II and III–IV.
### ISIC 2019 Balanced Accuracy & Per-Class Recall (Mean ± SD across 3 Seeds)

* **Balanced Accuracy (Mean ± SD):** `0.6179 ± 0.0066`
* **Melanoma (`MEL`) Recall (Highlighted):** **`0.6227 ± 0.0089`** (Seed 0: `0.6176`, Seed 1: `0.6330`, Seed 2: `0.6176`)

| Diagnostic Class | Recall (Mean ± SD) |
| :--- | :---: |
| **AK** (Actinic Keratosis) | `0.4828 ± 0.0807` |
| **BCC** (Basal Cell Carcinoma) | `0.6850 ± 0.0000` |
| **BKL** (Benign Keratosis-like Lesions) | `0.5481 ± 0.0321` |
| **DF** (Dermatofibroma) | `0.5432 ± 0.0855` |
| **MEL (Melanoma — Highlighted)** | **`0.6227 ± 0.0089`** |
| **NV** (Melanocytic Nevus) | `0.7747 ± 0.0235` |
| **SCC** (Squamous Cell Carcinoma) | `0.4065 ± 0.0493` |
| **VASC** (Vascular Lesions) | `0.8800 ± 0.0000` |

> **Confusion Matrix:** The 3-seed averaged test confusion matrix is saved at `results/FINAL_ISIC2019_3Seed_Confusion_Matrix.png`.
---

## 3. Repository Structure

```text
├── notebooks/
│   ├── 01_isic2019_audit.ipynb                  # ISIC 2019 metadata, class distribution & duplicate audit
│   ├── 02_fitzpatrick17k_audit.ipynb            # Fitzpatrick17k label mapping & skin-tone distribution audit
│   ├── 03_centralised_resnet18_baseline.ipynb   # Centralised ResNet-18 training pipeline
│   └── 04_evaluation_metrics_95ci.ipynb         # Multi-seed bootstrap 95% CI & subgroup evaluation
├── results/
│   ├── FINAL_ISIC2019_3Seed_All.csv             # Per-seed ISIC 2019 metrics & 95% CIs (Seeds 0, 1, 2)
│   ├── FINAL_ISIC2019_3Seed_Summary.csv         # Aggregated ISIC 2019 Mean ± SD summary
│   ├── FINAL_Fitzpatrick17k_3Seed_All.csv       # Per-seed Fitzpatrick17k subgroup metrics & 95% CIs
│   ├── FINAL_Fitzpatrick17k_3Seed_Summary.csv   # Aggregated Fitzpatrick17k Mean ± SD summary
│   ├── fitzpatrick17k_external_predictions.csv  # Sample external predictions
│   └── resnet18_training_history.csv            # Training & validation loss/accuracy curves
└── README.md
```
