ISIC 2019 & Fitzpatrick17k Data Audit and Centralised ResNet-18 Baseline

This repository contains the data audit, deduplication manifests, centralised ResNet-18 baseline training, and external evaluation pipeline on the Fitzpatrick17k dataset.

Repository Structure

• manifests/: Contains cleaned dataset manifests, duplicate groupings, and leakage-free train/validation/test split files.
• notebooks/:
	• 01_isic2019_audit.ipynb: Duplicate detection, grouping, and leakage-free split correction for ISIC 2019.
	• 02_fitzpatrick17k_audit.ipynb: Label crosswalk mapping and cross-dataset overlap checking between ISIC 2019 and Fitzpatrick17k.
	• 03_centralised_resnet18_baseline.ipynb: Centralised ResNet-18 model training on ISIC 2019 and external out-of-distribution evaluation on Fitzpatrick17k.
• results/:
	• resnet18_training_history.csv: Epoch-by-epoch training and validation loss and accuracy logs.
	• fitzpatrick17k_external_predictions.csv: External evaluation predictions and probabilities across skin tone groups.

How to Run

1. Open the notebooks inside notebooks/ sequentially (01 → 02 → 03) in Google Colab or Jupyter.
2. Ensure Google Drive or local dataset paths are properly mounted before running the cells.
3. Outputs and evaluation reports are saved automatically to the results/ directory.
