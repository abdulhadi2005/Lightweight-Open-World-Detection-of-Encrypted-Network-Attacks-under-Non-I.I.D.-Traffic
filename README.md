# Lightweight Open-World Detection of Encrypted Network Attacks under Non-I.I.D. Traffic

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25040303.svg)](https://doi.org/10.5281/zenodo.25040303)
[![License: CC BY 4.0](https://img.shields.io/badge/Paper%20license-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Python](https://img.shields.io/badge/Python-3.13-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.11-orange)
![Dataset](https://img.shields.io/badge/Dataset-CIC--IDS2017-green)

Code, results and paper for a **41,024-parameter encoder** that classifies encrypted-traffic flows, **rejects unknown attack families**, and does so on a CPU in **0.016 ms per flow**, evaluated both on randomly split traffic and on **later-in-time traffic**.

> **Course project** – CS-3001 Computer Networks (Research Project), FAST School of Computing, National University of Computer and Emerging Sciences (FAST-NUCES), Islamabad, Pakistan.

---

## Table of contents

1. [Publication](#1-publication)
2. [Abstract](#2-abstract)
3. [Key results](#3-key-results)
4. [Repository structure](#4-repository-structure)
5. [Method overview](#5-method-overview)
6. [Dataset and experimental design](#6-dataset-and-experimental-design)
7. [Reproducing the experiments](#7-reproducing-the-experiments)
8. [Using the saved outputs](#8-using-the-saved-outputs)
9. [Building the paper from source](#9-building-the-paper-from-source)
10. [Hyper-parameters and environment](#10-hyper-parameters-and-environment)
11. [Limitations](#11-limitations)
12. [Declarations](#12-declarations)
13. [How to cite](#13-how-to-cite)
14. [Authors and contact](#14-authors-and-contact)
15. [License](#15-license)
16. [Acknowledgements](#16-acknowledgements)

---

## 1. Publication

| | |
|---|---|
| **Title** | Lightweight Open-World Detection of Encrypted Network Attacks under Non-I.I.D. Traffic |
| **Manuscript title (PDF)** | A Lightweight Prototype-Based Flow Encoder for Open-World Detection of Encrypted Network Attacks under Temporal Shift |
| **Type** | Preprint (open access) |
| **Published** | 10 December 2026, version v1 |
| **Venue** | Zenodo |
| **DOI** | [10.5281/zenodo.25040303](https://doi.org/10.5281/zenodo.25040303) |
| **Record** | <https://zenodo.org/records/25040303> |
| **Paper license** | [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) |
| **Code repository** | <https://github.com/abdulhadi2005/Lightweight-Open-World-Detection-of-Encrypted-Network-Attacks-under-Non-I.I.D.-Traffic> |
| **Video link** | <https://www.youtube.com/watch?v=_e9EpMALkGg> |
| **Language** | English |

**Keywords:** encrypted traffic classification · open-set recognition · intrusion detection · graph neural networks · prototype learning · distribution shift

The paper source (LaTeX, Springer Nature `sn-jnl` template) and the compiled PDF are in [`paper/`](paper/). The same PDF is archived on Zenodo under the DOI above.

---

## 2. Abstract

Encrypted traffic hides payloads, so intrusion detection must classify flows from metadata such as packet sizes, directions, and timing. Most learned detectors assign every flow to a known class, are tested on randomly split data, and need more computation than a CPU-only gateway provides. No reviewed study tests a small model that both classifies known traffic and rejects unknown attack families on later traffic while reporting accuracy and cost together.

This work proposes a 41,024-parameter encoder that combines a two-layer GraphSAGE over packet graphs with a multilayer perceptron over 33 flow statistics. The encoder is trained with distance-based cross-entropy and a prototype loss, and flows whose Mahalanobis distance to every known class exceeds a validation-calibrated threshold are rejected as unknown.

On CIC-IDS2017, averaged over four hidden-family groups and five seeds, the model reaches an AUROC of **0.885** for unknown-attack detection. This is 0.209 higher than a re-implemented FG-SAT-style graph model and statistically indistinguishable from Random Forest, Deep SVDD and k-nearest neighbours, while the model is about **145 times smaller** than the Random Forest and needs **0.016 ms per flow** on a CPU. When the test traffic comes from later in time, its AUROC falls to 0.789 and its false-alarm rate rises from 5.2% to 18.9%, and every baseline degrades similarly. A causal adaptive threshold lowers false alarms to 14.6% but also lowers unknown recall from 0.46 to 0.32. The results show that open-set detection can run at very low cost, and that **temporal shift is the main remaining limitation**.

---

## 3. Key results

All numbers are means over 20 runs (4 unknown-family groups × 5 seeds); the full tables with standard deviations are in [`phase3_outputs/tables/`](phase3_outputs/tables/).
**S2** = random open-set split, **S3** = time-ordered open-set split (same classes, same hidden families, only the ordering differs).

### Unknown-attack detection

| Method | S2 AUROC | S2 TPR@5%FPR | S3 AUROC | S3 TPR@5%FPR |
|---|:---:|:---:|:---:|:---:|
| **Proposed (prototype + Mahalanobis)** | 0.885 | 0.571 | 0.789 | 0.051 |
| Same encoder + softmax (MSP) | 0.817 | 0.155 | 0.728 | 0.189 |
| FG-SAT-style GraphSAT (re-implemented) | 0.676 | 0.232 | 0.655 | 0.141 |
| Deep SVDD (OC-MAL-style) | 0.888 | 0.659 | 0.823 | 0.131 |
| k-NN on flow statistics (CBR-style) | 0.896 | 0.819 | 0.820 | 0.011 |
| Random Forest (MSP) | 0.887 | 0.543 | 0.807 | 0.115 |

### Computational cost (CPU, 2 threads)

| Method | Parameters | Model size | Latency / flow (batch 256) |
|---|---:|---:|---:|
| **Proposed** | 41,024 | 0.17 MB | **0.016 ms** |
| FG-SAT-style GraphSAT | 13,899 | 0.06 MB | 0.018 ms |
| Deep SVDD | 39,488 | 0.15 MB | 0.018 ms |
| Random Forest | 165,078 tree nodes | 24.0 MB | 0.031 ms |
| k-NN (CBR-style) | 990,000 stored values | 3.8 MB | 0.074 ms |

### Ablations (S2 AUROC, full model = 0.892)

| Variant | AUROC | Δ vs full |
|---|:---:|:---:|
| w/o prototype loss | 0.865 | −0.027 (p = 0.042) |
| w/o timing feature | 0.889 | −0.003 (n.s.) |
| w/o flow statistics (graph only) | 0.728 | −0.164 (p = 0.012) |
| w/o packet graph (flow statistics only) | 0.879 | −0.013 (n.s.) |

### Main findings

- The proposed model detects unknown attacks **as well as the strongest baselines** (AUROC 0.885 vs 0.887–0.896; differences not significant) at a fraction of their cost, and beats the FG-SAT-style graph model by **+0.209 AUROC** (+30.9% relative).
- With the prototype head, unknown recall at a fixed false-alarm rate is about **3.7× higher** than with a softmax head on the same encoder (TPR@5%FPR 0.571 vs 0.155).
- **Time is the hardest part.** On later traffic every method loses 0.065–0.096 AUROC (FG-SAT-style: −0.022); the proposed model's false-alarm rate rises from 0.052 to 0.189.
- A label-free, causal adaptive threshold cuts false alarms (0.189 → 0.146) but **also cuts unknown recall** (0.463 → 0.322): it trades one error for the other.
- The flow statistics carry most of the performance. Because the packet sequences are *simulated* from those same statistics (see [Limitations](#11-limitations)), the graph branch and timing feature add little here.

The method does **not** outperform Random Forest, Deep SVDD or k-NN in AUROC, and trails Deep SVDD and k-NN on the time-ordered split; its advantage is low cost together with classification *and* rejection in one model.

---

## 4. Repository structure

```
.
├── README.md                    ← this file
├── notebook.ipynb               ← complete experiment pipeline (data → models → tables → figures)
├── architecture.png             ← diagram of the proposed method
├── Report.docx                  ← Phase 3 implementation / evaluation report
│
├── outputs/                     ← everything produced by one full run of the notebook
│   ├── tables/                  ← result tables (CSV/JSON), all_runs.csv, split_assignment.csv.gz
│   ├── figures/                 ← all figures (PNG)
│   ├── runs/                    ← one JSON per training run (361 files, incl. training history)
│   ├── arrays/                  ← per-flow predictions/scores for selected runs (.npz)
│   └── models/                  ← trained models used for the cost measurements
│
├── paper/                       ← the research paper
│   ├── main.tex                 ← LaTeX source
│   ├── main.pdf                 ← compiled paper (13 pages, A4)
│   ├── refs.bib                 ← bibliography
│   ├── sn-jnl.cls               ← Springer Nature journal class
│   ├── sn-mathphys-num.bst      ← Springer Nature numeric bibliography style
│   └── fig/                     ← figures used by main.tex (copies of the figures)
│
└── poster_and_standee/
    ├── Poster_A3.pdf            ← research poster (A3)
    └── Standee_2.5x5ft.pdf      ← research standee (2.5 × 5 ft)
```

### Notable files in `outputs/tables/`

| File | Content |
|---|---|
| `main_results.csv` | Main comparison of all methods on S2 and S3 (mean ± std) |
| `s1_closed_set.csv`, `s1_per_class_f1.csv` | Closed-set results (S1) |
| `ablations.csv` | Ablation study with Δ and Wilcoxon p-values |
| `significance_proposed_vs_baselines.csv` | Paired significance tests against every baseline |
| `rq2_shift.csv`, `far_by_day.csv`, `rq2_adaptive_threshold.csv` | Effect of temporal shift and the adaptive threshold |
| `cost.csv` / `cost.json` | Parameters, model size, latency, activation memory |
| `packet_limit.csv` | Effect of the packet limit (N = 20 vs 50) |
| `per_group_auroc.csv`, `per_group_tpr_at_5fpr.csv` | Results per unknown-family group |
| `literature_comparison.csv` | Comparison with the base papers |
| `split_summary.csv`, `split_assignment.csv.gz` | Exact train/val/test assignment of every flow |
| `dataset_info.json`, `class_by_day.csv` | Dataset statistics after cleaning |
| `run_config.json` | Full configuration, seeds, hash and software versions of the run |
| `all_runs.csv` | One row per run (361 runs) |

### Figures in `outputs/figures/`

`main_results`, `roc_curves`, `per_group_auroc`, `ablations`, `rq2_shift`, `rq2_time_bins`, `cost`, `packet_limit`, `packet_count_distribution`, `dataset_class_by_day`, `s1_confusion_proposed`, `s1_per_class_f1`, `training_curve`, `tsne_s2`.

---

## 5. Method overview

![Architecture of the proposed method](architecture.png)

1. **Packet graph.** Each flow is turned into a graph of up to **N = 20** packets (N = 50 is also tested). Node features include packet size, direction and inter-packet gap (the *timing feature*).
2. **Two branches, one embedding.**
   - a **2-layer GraphSAGE** over the packet graph;
   - a **2-layer MLP** over **33 flow statistics** (durations, packet/byte counts, length and inter-arrival-time statistics, TCP flag counts, rates, …).

   The branches are fused into a **64-d embedding**. The complete model has **41,024 trainable parameters**.
3. **Training objective.** Distance-based cross-entropy to learnable class prototypes, plus a **prototype loss** (weight 0.05) that pulls each embedding towards its class prototype.
4. **Open-set rejection.** Class means and one shared Ledoit–Wolf covariance are fitted on training embeddings. A flow is labelled **UNKNOWN** when its **Mahalanobis distance to every known class exceeds that class's threshold**. Thresholds are the 95th percentile of the *validation* scores of each class, so no test data is used for calibration.
5. **Optional adaptive threshold (RQ2).** A causal, label-free update of the thresholds over time-ordered chunks, used to study whether threshold adaptation can offset temporal shift.

### Baselines (all re-implemented under the same splits and threshold rule)

| Baseline | Inspired by | Scoring |
|---|---|---|
| Same encoder + softmax head | – | Maximum softmax probability (MSP) |
| FG-SAT-style GraphSAT | FG-SAT | MSP |
| Deep SVDD | OC-MAL | Distance to hypersphere centre (one-class, no classifier) |
| k-NN on flow statistics | CBR | Distance to k-th neighbour (k = 10) |
| Random Forest (100 trees) | – | MSP |

### Changes after Phase 2 feedback

- Packet sequences are **simulated from flow statistics**, because CIC-IDS2017 flow CSVs contain no packets and the full captures (~50 GB) exceeded the available resources.
- Each class is split **by time within the class** instead of by capture day, because every attack family occurs on a single day.
- A k-NN baseline and a same-encoder softmax baseline were added, and **five seeds** were used instead of three.

---

## 6. Dataset and experimental design

**Dataset:** CIC-IDS2017 *GeneratedLabelledFlows* (the version with a `Timestamp` column), Canadian Institute for Cybersecurity – <https://www.unb.ca/cic/datasets/ids-2017.html>.
The dataset is **not included** in this repository; download the eight CSV files from the link above.

### Preprocessing

- Removed 2,867 rows with missing or infinite values and 250,022 exact duplicate flows.
- Dropped classes with fewer than 100 flows: Heartbleed (11), SQL injection (21), Infiltration (36).
- Capped benign traffic at 20,000 flows and every attack class at 5,000 flows (fixed-seed random sampling) → **58,506 flows in 12 classes**.
- IP addresses, ports, protocol numbers and TCP initial-window sizes are **excluded** from the features, so a model cannot simply recognise the attacking host.
- Each class is split **60 % train / 15 % validation / 25 % test**. The split is fixed and shared by all methods and seeds.

### Experimental settings

| Setting | Description |
|---|---|
| **S1** | Closed set: all 12 classes known (35,103 train / 8,776 val / 14,627 test) |
| **S2** | Open set, random split: one group of attack families is hidden during training |
| **S3** | Open set, time-ordered split: same classes, hidden families and proportions as S2, but test flows come from later in time, so S2 vs S3 isolates the effect of time |

### Hidden-family groups (fixed before any experiment)

| Group | Hidden classes | Unknown test flows |
|---|---|---:|
| G1 – reconnaissance | PortScan | 481 |
| G2 – slow denial of service | DoS Slowloris, DoS Slowhttptest | 2,500 |
| G3 – brute force | FTP-Patator, SSH-Patator | 2,039 |
| G4 – bot and web attacks | Bot, WebAttack XSS | 500 |

### Metrics

AUROC and TPR@5 %FPR (threshold-free unknown detection), average precision, unknown recall and false-alarm rate (FAR = share of *known* flows rejected) at the calibrated thresholds, closed-set accuracy/macro-F1, open-set macro-F1 (K known classes + UNKNOWN), and cost (parameters, size, CPU latency, activation memory). Methods are compared with the **Wilcoxon signed-rank test** on runs paired by group and seed (n = 20; n = 12 for ablations).

---

## 7. Reproducing the experiments

The whole pipeline lives in **`notebook.ipynb`**. It loads and cleans CIC-IDS2017, builds S1/S2/S3, simulates a packet graph per flow, trains the proposed model and five baselines, runs the four ablations and the packet-limit test, measures CPU cost, runs the significance tests, and writes every table and figure.

### On Kaggle (the setup used for the paper)

1. Create a Kaggle notebook and upload `notebook.ipynb`.
2. Attach the eight **GeneratedLabelledFlows** CSV files of CIC-IDS2017 as input data.
3. Select a **GPU** (the paper used one NVIDIA Tesla T4).
4. Run all cells. The notebook finds the CSVs anywhere under `/kaggle/input`.

A complete run (**361 training runs**) takes about **45 minutes**.
Set `QUICK = True` in the first code cell for a short version of the whole pipeline (about 5 minutes) – handy to check that everything works.

Results are written to `/kaggle/working/phase3/` (`tables/`, `figures/`, `runs/`) and packed into `outputs.zip`; the contents of that archive are what you find in [`outputs/`](outputs/) here.

### Running elsewhere

The notebook is written for Kaggle paths (`/kaggle/input`, `/kaggle/working`). To run it locally or on another platform, point the data-loading and output-directory settings in the first cells to your own folders and keep the CIC-IDS2017 CSVs in one directory.

### Requirements

Python 3 (3.13 used), PyTorch (2.11 used), scikit-learn, SciPy, pandas, NumPy, matplotlib, and `python-docx` (only for the draft-report cell, which the notebook installs itself). The Kaggle Python image already contains everything except `python-docx`.

### Reproducibility details

- Splitting, sampling and graph simulation use **seed 0**.
- Model seeds: **42, 123, 2025, 2026, 3407** (the first three are used for ablations and N = 50).
- **Thresholds are set on validation data only; no hyper-parameter was tuned on test data.**
- `run_config.json` stores the full configuration, its hash (`5d9d4395b4`), and the software/hardware versions of the reported run.
- `split_assignment.csv.gz` gives the exact train/val/test assignment of every flow, so the splits can be reproduced without re-running the sampling.

> Small numerical differences are possible across different GPUs, drivers and library versions.

---

## 8. Using the saved outputs

### Per-flow predictions

```python
import numpy as np

d = np.load("phase3_outputs/arrays/S2_G1_recon_proposed_N20.npz")
print(d.files)   # y, is_unk, pred, score, accept, t, emb, emb_y, emb_unk
# y: true labels · is_unk: unknown-family flag · pred: predicted class
# score: Mahalanobis/novelty score · accept: accepted as known · t: time order
# emb / emb_y / emb_unk: 3,000 sampled 64-d embeddings (used for the t-SNE figure)
```

File names follow `{setting}_{group}_{method}_N{packets}.npz` (arrays are saved for the first group and the first seed).

### Results tables

```python
import pandas as pd
runs = pd.read_csv("outputs/tables/all_runs.csv")   # one row per run
main = pd.read_csv("outputs/tables/main_results.csv")
```

### Trained models

`phase3_outputs/models/` contains `proposed.pt`, `msp.pt`, `fgsat.pt`, `svdd.pt` and `rf.pkl`. These are the models from the *first group, first seed, S2* run, saved for the cost measurements. The `.pt` files are dictionaries holding the weights (`state`) and, for the proposed model, the Mahalanobis whitening matrix (`L`), class means (`mw`), thresholds (`thr`), class count (`K`) and flow-feature dimension (`fd`); rebuild the network with the classes defined in the notebook and call `load_state_dict`.

> ⚠️ **Security note:** `rf.pkl` is a Python pickle and `torch.load` also unpickles. Only load these files from a source you trust, i.e. this repository.

---

## 9. Building the paper from source

```bash
cd paper
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

The paper uses the Springer Nature template (`\documentclass[pdflatex,sn-mathphys-num,iicol]{sn-jnl}`) with `sn-jnl.cls` and `sn-mathphys-num.bst`, both included. A standard TeX Live / MiKTeX installation is sufficient. Figures are loaded from `paper/fig/`.

---

## 10. Hyper-parameters and environment

| Item | Value |
|---|---|
| Optimizer | AdamW, learning rate 2×10⁻³, weight decay 10⁻⁴ |
| LR schedule | ReduceLROnPlateau on validation macro-F1 (factor 0.5, patience 3) |
| Batch size / epochs | 512 / up to 40, early stopping on validation macro-F1 (patience 6) |
| Gradient clipping | 5 |
| Hidden / embedding size | 64 / 64 |
| Dropout | 0.1 |
| Prototype-loss weight | 0.05 |
| Class weighting | Inverse square-root class frequency |
| Packet limit N | 20 (primary), 50 (sensitivity test) |
| Rejection coverage | 95 % of validation scores per class |
| Random Forest | 100 trees, balanced sub-sample class weights |
| k-NN | k = 10, up to 30,000 reference flows |
| Adaptive threshold | chunk 256, window 1000, guard 1.5, quantile 0.95, α = 0.2, scale range [0.75, 1.5], min. 50 observations |
| Seeds | 42, 123, 2025, 2026, 3407 (split/sampling/graph: 0) |
| Hardware | 1 × NVIDIA Tesla T4 (training); 2-thread Kaggle CPU (cost measurement) |
| Software | Python 3.13, PyTorch 2.11, scikit-learn |
| Total | 361 runs, ≈ 42–45 min |

---

## 11. Limitations

- **Simulated packet sequences.** CIC-IDS2017 provides flow records, not packets, so the packet graphs are simulated from flow statistics. The graph branch therefore carries little information that the statistics branch does not already have, and the *packet graph* and *timing* ablations cannot show whether real packet order and timing would help.
- **Temporal shift is unsolved.** On time-ordered traffic AUROC drops and false alarms rise for **all** methods; the adaptive threshold only trades false alarms for missed attacks.
- **No clear AUROC win over strong classical baselines** (Random Forest, Deep SVDD, k-NN). The contribution is the combination of low cost, classification and rejection.
- **Comparison with published base papers is indicative only**: they use other datasets, mostly random splits, other metrics, real packets and other hardware. FG-SAT is a *style* re-implementation on our data, not the original code.
- **Single dataset**, single (synthetic-attack) benchmark with five working days; VPN, Tor and other datasets are not tested.
- Class caps and de-duplication change class balance relative to the original dataset.

Future work: use real packet sequences from the CIC-IDS2017 captures, test VPN/Tor traffic and other datasets, combine drift detection with limited relabelling, and turn confirmed clusters of rejected flows into new prototypes.

---

## 12. Declarations

- **Funding:** This research received no external funding.
- **Conflict of interest:** The authors declare no conflict of interest.
- **Data availability:** CIC-IDS2017 is publicly available from the Canadian Institute for Cybersecurity (<https://www.unb.ca/cic/datasets/ids-2017.html>). The split of every flow in every setting is in [`outputs/tables/split_assignment.csv.gz`](phase3_outputs/tables/).
- **Code availability:** The complete experiment notebook, all result tables, all figures and the per-run results are in this repository.
- **Use of AI-assisted tools:** The authors used Claude (Anthropic), an AI assistant, to help develop and debug the experiment code, to analyse the results and to draft and edit the text of the paper. The authors designed the study, ran all experiments, checked every result, table, figure and reference against the experiment outputs, and take full responsibility for the content.
- **Author contribution:** Both authors contributed equally to all parts of the work.

---

## 13. How to cite

If you use this work, please cite the paper:

> Hadi, A., & Hannan, A. (2026). *Lightweight Open-World Detection of Encrypted Network Attacks under Non-I.I.D. Traffic* (Version v1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25040303

```bibtex
@misc{hadi2026openworld,
  author    = {Hadi, Abdul and Hannan, Abdul},
  title     = {Lightweight Open-World Detection of Encrypted Network Attacks under Non-I.I.D. Traffic},
  year      = {2026},
  month     = dec,
  publisher = {Zenodo},
  version   = {v1},
  doi       = {10.5281/zenodo.25040303},
  url       = {https://doi.org/10.5281/zenodo.25040303},
  note      = {Preprint}
}
```

Please also cite the dataset: I. Sharafaldin, A. H. Lashkari and A. A. Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization," *ICISSP*, 2018.

---

## 14. Authors and contact

| Author | Roll no. | Email |
|---|---|---|
| **Abdul Hadi** (corresponding author) | 24i-2599 | i242599@nu.edu.pk |
| **Abdul Hannan** | 24i-2056 | i242056@nu.edu.pk |

FAST School of Computing, National University of Computer and Emerging Sciences (FAST-NUCES), Islamabad, Pakistan · Section AI-5A.

Questions, bug reports and suggestions are welcome – please open a GitHub issue or email the corresponding author.

---

## 15. License

- **Paper:** released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) – you may share and adapt it with appropriate credit.
- **Dataset:** CIC-IDS2017 is **not** redistributed here and remains under the terms set by the Canadian Institute for Cybersecurity.

---

## 16. Acknowledgements

The authors thank the **Canadian Institute for Cybersecurity** for making the CIC-IDS2017 dataset publicly available, and Kaggle for the GPU resources used to run the experiments.
