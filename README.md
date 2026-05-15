# Firewall Action Classification — DobraPaul

A machine-learning project that predicts the action taken by a network firewall (`allow`, `deny`, `drop`, `reset-both`) for a given network session, based on traffic-level features such as port numbers, byte counts, and packet counts.

---

## Dataset

| Property | Value |
|---|---|
| **Source** | [UCI ML Repository — Internet Firewall Data](https://archive.ics.uci.edu/dataset/542/internet+firewall+data) |
| **License** | CC BY 4.0 |
| **Origin** | Internet traffic logs from a university firewall |
| **Instances** | 65,532 |
| **Features** | 11 numeric input features |
| **Missing values** | None |

### Target Variable: `Action`

| Class | Meaning | Share |
|---|---|---|
| `allow` | Connection permitted | ~65.5% |
| `drop` | Packet silently discarded | ~20.4% |
| `deny` | Connection explicitly rejected | ~14.1% |
| `reset-both` | Connection reset on both sides | ~0.09% |

The dataset is imbalanced; `reset-both` accounts for only 54 samples.

### Input Features

| Feature | Description |
|---|---|
| `Source Port` | Port used by the originating host (0–65535) |
| `Destination Port` | Port on the target host (0–65535) |
| `NAT Source Port` | Source port after NAT translation |
| `NAT Destination Port` | Destination port after NAT translation |
| `Bytes` | Total bytes transferred (both directions) |
| `Bytes Sent` | Bytes sent from source to destination |
| `Bytes Received` | Bytes received by the source |
| `Packets` | Total packets exchanged in the session |
| `Elapsed Time (sec)` | Session duration in seconds |
| `pkts_sent` | Packets sent by the source |
| `pkts_received` | Packets received by the source |

---

## Project Structure

The notebook is organised into the following sections:

1. **Dataset Description** — feature definitions, class meanings, and dataset statistics.
2. **Data Loading** — loading the CSV, inspecting shapes, checking class distribution and missing values.
3. **Exploratory Data Analysis (EDA)** — class distribution visualisation and statistical summaries.
4. **Preprocessing & Feature Selection** — label encoding of the target, train/test split (stratified, 80/20), and feature selection to remove redundant or correlated inputs.
5. **Modelling** — training and evaluating three classifiers:
   - Decision Tree
   - Support Vector Machine (SVM)
   - Random Forest
6. **Hyperparameter Tuning** — `GridSearchCV` with 5-fold cross-validation for each model.
7. **Feature Engineering** — five domain-informed features are derived and evaluated against the best-performing model.
8. **Conclusions** — summary of results and key findings.

---

## Models & Results

All models are evaluated using **weighted F1-score** to account for class imbalance. The train/test split is stratified (80/20).

| Model | F1 Train | F1 Test |
|---|---|---|
| Decision Tree (baseline) | 0.9998 | 0.9982 |
| Decision Tree (tuned) | — | — |
| SVM (baseline, 10k subsample) | — | 0.9802 |
| SVM (tuned) | 0.9946 | 0.9922 |
| Random Forest (tuned) | — | **0.9983** |
| Random Forest + Engineered Features | — | **0.9983** |

> The SVM was trained on a 10,000-sample stratified subsample due to computational cost.

---

## Feature Engineering

Five new features were derived from domain knowledge about network traffic:

| Feature | Rationale |
|---|---|
| `bytes_per_packet` | Average packet size; large values suggest bulk data transfer (likely `allow`) |
| `byte_ratio` | Traffic asymmetry; very high/low ratios indicate one-way flows typical of blocked sessions |
| `packet_ratio` | Packet-level asymmetry; blocked sessions often have packets sent but none received |
| `is_well_known_port` | Ports below 1024 are assigned to standard protocols and more likely to be allowed |
| `bytes_per_sec` | Throughput; near-zero is typical of blocked or reset connections |

Feature engineering did not improve the already near-perfect F1 score, confirming the raw features already encode nearly all discriminative signal.

---

## Key Findings

- **Random Forest** is the best overall model, outperforming the single Decision Tree and SVM thanks to its ensemble nature (variance reduction via bagging).
- **SVM** achieves strong performance but struggles with the rare `reset-both` class and is computationally expensive at full scale.
- **`reset-both`** is the hardest class to predict across all models due to its extreme rarity (54 samples total).
- **Stratified splitting** and **weighted F1** were essential choices given the class imbalance.
- Engineered features (`bytes_per_packet`, `byte_ratio`) added interpretability and network-domain grounding, even without measurable gains on this already high-performing dataset.

---

## Requirements

```
Python 3.8+
pandas
numpy
matplotlib
scikit-learn
```

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn
```

---

## Usage

1. Download the dataset from the [UCI repository](https://archive.ics.uci.edu/dataset/542/internet+firewall+data) and place the CSV in the same directory as the notebook.
2. Open `DobraPaul.ipynb` in Jupyter or any compatible environment.
3. Run all cells in order.

---

## Author

**Paul Dobra**