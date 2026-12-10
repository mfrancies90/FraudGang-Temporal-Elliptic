# Fraud gang injection attacks on periodically retrained Bitcoin fraud detectors

Code for the paper on fraud gang injection attacks against graph neural network (GNN) fraud detectors on the temporal Elliptic Bitcoin transaction graph. The study adapts the multi-target graph injection attack MonTi to Elliptic and evaluates it:

* once, against fixed detectors (GCN, GraphSAGE, GAT, CARE-GNN, PC-GNN);
* under periodic retraining, where injected transactions persist and provisional (model-assigned) labels can turn evasion into training-time poisoning;
* against a label-free feature-consistency edge pruning defense, including an adaptive attacker that knows the pruning threshold.

Everything is in one Google Colab notebook, `FraudGang_Temporal_Elliptic.ipynb`, which runs on a free T4 GPU.

## How to run

1. Open the notebook in Google Colab.
2. Runtime → Change runtime type → **T4 GPU** and **Runtime version 2026.01** (Python 3.12) → Save.
3. Run the cells from top to bottom. Stage 0a installs PyTorch 2.4 and the DGL 2.4 GPU build; Stage 0b mounts Google Drive and holds all settings.
4. Every stage saves its results to `MyDrive/FraudGangTemporal` and skips finished work, so after a disconnect, rerun Stage 0a, Stage 0b and the helpers cell, then continue from the stage you were on.

| Stage | Content |
|---|---|
| 0 | Installation, Drive, configuration, MonTi code |
| 1 | Elliptic data and temporal split (train 1–30, validation 31–34, deployment 35–49) |
| 2 | Sanity check: reproduce MonTi on YelpChi |
| 3 | Clean detectors: GCN, GraphSAGE, GAT, CARE-GNN, PC-GNN (3 seeds) |
| 4 | Fraud gangs and attack budgets |
| 5 | MonTi training on Elliptic and the one-time attack (with a random-injection baseline) |
| 6 | Attack under periodic retraining (confirmed vs provisional labels) |
| 7 | Defense: label-free feature-consistency edge pruning |
| 8 | Adaptive attacker that knows the pruning threshold |
| 9 | Ablation (optional, not reported in the paper) |
| 10 | Tables (CSV and LaTeX) and figures |

Approximate run times on one T4 GPU: clean detectors about 2 h, defended detectors about 2 h, MonTi training about 6 min, temporal runs about 30 min, adaptive attacker about 20 min.

## Data and third-party code

* **Elliptic** (Weber et al., 2019) is used in the DGL format shared by the MonTi authors; Stage 1 downloads it from the Google Drive folder linked in the MonTi README and keeps a copy in your Drive.
* **MonTi** (Choi, Kim and Whang, AAAI 2025) is cloned from its official repository, https://github.com/bdi-lab/MonTi. Two compatibility fixes are applied at runtime without changing the attack: the victim model is called with its own forward signature, and the CARE-GNN and PC-GNN implementations are made device-agnostic.

Please cite the original works when using the data or MonTi.

## Main settings

| Component | Setting |
|---|---|
| Gangs and budgets | max gang size 10, node budget ratio 0.1, edge budget ratio 1.0 |
| Temporal loop | retraining every 3 steps, attack until step 40, audit delay 2 rounds, 5 fine-tuning epochs |
| Defense | prune edges below the 5th percentile of clean training-edge feature cosine |
| Adaptive attacker | feature blending toward neighbours, margin 0.02, step 0.05 |

## Citation

The citation will be added after publication.

## License

The code in this repository is released under the MIT License. MonTi, the Elliptic dataset and the other datasets keep their original licenses.
