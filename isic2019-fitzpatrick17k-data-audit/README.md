ISIC 2019 & Fitzpatrick17k Data Audit, Split Protocol, and Centralised ResNet-18 Baseline

This repository contains the data audit, deduplication manifests, collection-level federated client definitions, centralised ResNet-18 baseline training, and external skin-tone fairness evaluation on the Fitzpatrick17k dataset.

Dataset Versions & Sources

• ISIC 2019 (Training & Internal Evaluation):
	• Source: Kaggle ISIC 2019 Challenge Dataset (andrewmvd/isic-2019 / official ISIC 2019 release, 25,331 images across 8 diagnostic classes).
	• Download / Audit Date: November–December 2026.
• Fitzpatrick17k (External Out-of-Distribution Evaluation):
	• Source: Hugging Face Mirror (Layered-Labs/Fitzpatrick17k, 16,577 images), verified against the original release MD5 hashes (md5hash column).
	• Download / Audit Date: November–December 2026.

Methodological Justifications & Assumptions

1. Duplicate Grouping & Leakage-Free Split Protocol:
	• Exact duplicates (MD5) and near-duplicates (perceptual hash with strict Hamming distance threshold and visual verification) are grouped into connected components so that no lesion or duplicate cluster spans across train, val, or test splits, nor across multiple federated clients.
2. Collection-Level Federated Client Assumptions:
	• Client 1 (BCN20000): Inferred from ISIC_ prefix metadata and 1024 × 1024 resolution.
	• Client 2 (HAM10000): Inferred from metadata and 600 × 450 resolution.
	• Client 3 (MSK and legacy ISIC archive images, inferred): The 1,258 _downsampled images lack lesion_id metadata; their institutional origin is inferred rather than documented.
	• Client 4 (Legacy ISIC archive, source unverified): The 826 unassigned legacy images lack lesion_id and verified provenance, exhibiting natural label skew (predominantly MEL and NV).
3. Diagnosis Crosswalk & External Binary Endpoint:
	• Non-corresponding diagnoses (Kaposi sarcoma, Epidermal nevus, Becker nevus) are excluded from the ISIC-to-Fitzpatrick17k crosswalk.
	• External evaluation uses a binary clinical endpoint (Malignant/Premalignant vs. Benign Neoplastic) evaluated across grouped Fitzpatrick skin types (I–II, III–IV, and V–VI) with 95% confidence intervals.
4. Differential Privacy (DP) Unit:
	• Example-level DP protects individual images; however, because a single lesion can have multiple dermoscopic images, example-level DP provides weaker protection at the lesion/patient level unless contributions are bounded per lesion.

Repository Structure & Run Order

Run the notebooks sequentially from a clean session in the following order:
1. notebooks/01_isic2019_audit.ipynb — Image audit, exact/near-duplicate resolution, leakage-free stratified group split, and collection-level client assignment.
2. notebooks/02_fitzpatrick17k_audit.ipynb — Fitzpatrick17k MD5 verification, ITA analysis, corrected diagnosis crosswalk, and cross-dataset overlap check.
3. notebooks/03_centralised_resnet18_baseline.ipynb — Multi-seed (3 seeds) centralised ResNet-18 training on ISIC 2019 and external fairness evaluation on Fitzpatrick17k.
• manifests/: Cleaned dataset manifests and split assignments.
• results/: Multi-seed training logs, test confusion matrices, and external skin-tone evaluation tables.
