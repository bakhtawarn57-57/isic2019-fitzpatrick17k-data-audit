# Four-Client FedAvg Pre-Run Note

- **Scope & schedule**: Four-client Federated Averaging (`FedAvg`) baseline using ResNet-18 across genuine seeds `0`, `1`, and `2`, trained for `10` communication rounds with `1` local epoch per round (preceded by a `1`-round smoke test).
- **Non-IID label-skew expectation**: Partitioning ISIC 2019 across four clients introduces heterogeneous class proportions (especially for lower-prevalence classes such as `DF`, `VASC`, and `SCC` relative to `NV`). Under weighted sample-count aggregation, client updates can drift toward local majority classes, slowing minority-class recall convergence and increasing cross-seed variance compared with centralized training.
- **Aggregation & logging protocol**: Each round aggregates client state dicts weighted strictly by each client's local training sample count (`n_k / sum_j n_j`), logs per-round validation loss/metrics, and saves seed-specific checkpoints (`fedavg_resnet18_seed{0,1,2}.pt`) plus prediction CSVs without overwriting centralized baseline artifacts.
- **Leakage & split control**: All client partitions exclude the reconciled 66 mixed-diagnosis/orphan ISIC 2019 records documented in `manifests/mixed_diagnosis_22_clusters.csv` (`25,327 - 66 = 25,261` retained training pool), and external evaluation uses the deduplicated `N = 2,216` Fitzpatrick17k set (`BOOTSTRAP_SEED = 42`, `N_BOOT = 2000`).
-
