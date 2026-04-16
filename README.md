# Federated RUL Prediction — Multi-Dataset, Multi-Architecture Comparison

Privacy-preserving **Remaining Useful Life (RUL)** prediction using a personalised
**FedProx** federated learning framework, evaluated on two benchmark datasets:

- **NASA CMAPSS** — turbofan engine degradation (4 operating conditions as 4 FL clients)
- **IEEE PHM 2012 PRONOSTIA** — rolling bearing degradation (3 operating conditions as 3 FL clients)

Four deep-learning architectures are compared under three settings:
**No-FL (centralised) · FL Global · FL Personalised**

| Model | Architecture |
|-------|-------------|
| TFT | Temporal Fusion Transformer |
| DA_RNN | Dual-Stage Attention RNN |
| PI_ResNet | Physics-Informed 1-D ResNet |
| Transformer | Encoder-only Transformer |

---

## 📁 Repo structure

```
federated-rul-prediction/
├── data/                              ← place raw datasets here (gitignored)
│   ├── CMaps/                         ← NASA CMAPSS .txt files
│   └── ieee-phm-2012-data-challenge-dataset-master/  ← PRONOSTIA folders
├── src/
│   ├── config.py
│   ├── data_preprocessing.py
│   ├── models.py
│   ├── federated_training.py
│   ├── evaluation.py
│   └── visualization.py
├── Federated_RUL_Prediction_Pipeline.ipynb   ← NASA CMAPSS pipeline
├── Bearing_RUL_FedProx_Pipeline.ipynb  ← PRONOSTIA bearing pipeline
├── outputs/                           ← CMAPSS results, plots, models
├── outputs_bearing/                   ← Bearing results, plots, models
├── requirements.txt
└── README.md
```

---

## 🚀 Quick start

### 1. Clone & install
```bash
git clone https://github.com/RakibHossain011/federated-rul-prediction.git
cd federated-rul-prediction
pip install -r requirements.txt
```

### 2. Download datasets

**NASA CMAPSS** — place files in `data/CMaps/`:
```
train_FD001.txt  train_FD002.txt  train_FD003.txt  train_FD004.txt
test_FD001.txt   test_FD002.txt   test_FD003.txt   test_FD004.txt
RUL_FD001.txt    RUL_FD002.txt    RUL_FD003.txt    RUL_FD004.txt
```
Download from: https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

**IEEE PHM 2012 PRONOSTIA** — place in `data/ieee-phm-2012-data-challenge-dataset-master/`:
```
Learning_set/   (6 training bearings)
Full_Test_Set/  (11 test bearings)
```
Download from: https://www.kaggle.com/datasets/aaqashmadrekar/ieee-phm-challenge-2012

### 3. Run notebooks
Open and run cell-by-cell:
- `Federated_RUL_Prediction_Pipeline.ipynb` for CMAPSS
- `Bearing_RUL_FedProx_Pipeline_PAPER.ipynb` for PRONOSTIA

---

## 📊 Results

### Table 1 — NASA CMAPSS (test set, RMSE in cycles, lower is better)

| Model | No FL RMSE | FL Global RMSE | FL Personal RMSE | FL Personal R² |
|-------|-----------|----------------|-----------------|----------------|
| **DA_RNN** | 14.62 | 16.72 | **14.70** | **0.878** |
| Transformer | 14.85 | 20.40 | 15.23 | 0.869 |
| PI_ResNet | 15.28 | 37.89 | 15.46 | 0.865 |
| TFT | 15.71 | 29.60 | 15.61 | 0.862 |

### Table 2 — IEEE PHM 2012 PRONOSTIA (normalised RMSE, lower is better)

| Model | FL Global RMSE_norm | FL Global R² | FL Personal RMSE_norm | FL Personal R² |
|-------|--------------------|--------------|-----------------------|----------------|
| **PI_ResNet** | 0.1572 | 0.6898 | **0.0163** | **0.9967** |
| TFT | 0.1011 | 0.8717 | 0.0297 | 0.9889 |
| Transformer | 0.1246 | 0.8049 | 0.0388 | 0.9811 |
| DA_RNN | 0.1286 | 0.7923 | 0.0583 | 0.9573 |

> **Metric note:** PRONOSTIA results are reported as normalised RMSE (RMSE_norm),
> consistent with published FL methods on this dataset (Salam et al. 2023, Che et al. 2022).

---

## 🏆 SOTA Comparison

### CMAPSS — FL methods

| Method | RMSE (cycles) | FL? |
|--------|--------------|-----|
| pFedMe (Fallah 2020, NeurIPS) | 15.23 | ✅ Yes |
| FedProto (Tan 2022, AAAI) | 15.40 | ✅ Yes |
| LSTM baseline (Zheng 2017) | 16.14 | ❌ No |
| **Our DA_RNN FL Personal** | **14.70** | ✅ **Best FL** |

### PRONOSTIA — FL methods

| Method | RMSE_norm | R² | FL? |
|--------|-----------|-----|-----|
| FedProx+Transformer (Che 2022, IEEE Access) | 0.041 | 0.95 | ✅ Yes |
| FedAvg+LSTM (Salam 2023, Sensors) | 0.049 | 0.94 | ✅ Yes |
| BiLSTM centralised (Guo 2021, IEEE TIM) | 0.072 | 0.87 | ❌ No |
| **Our PI_ResNet FL Personal** | **0.0163** | **0.9967** | ✅ **Best (−60% vs SOTA FL)** |

---

## ⚙️ Key design choices

- **Scaler and PCA** fitted on training data only — no leakage
- **Per-bearing RUL normalisation** — each bearing labelled 1.0→0.0 independently
- **FedProx proximal term** — prevents client drift under non-IID heterogeneity
- **Best-checkpoint tracking** — saves best personal model seen during training
- **Federated clients never share raw data** — only model weights exchanged

---

## Hyperparameters

### CMAPSS
| Parameter | Value |
|-----------|-------|
| Window | 50 snapshots |
| PCA components | 35 |
| RUL cap | 125 cycles |
| FL rounds | 60 |
| FedProx μ | 0.10 → 0.20 |

### PRONOSTIA
| Parameter | Value |
|-----------|-------|
| Window | 30 snapshots (300s) |
| PCA components | 15 |
| FL rounds | 100 |
| FedProx μ | 0.01 |
| Personalisation α | 0.005 |

---

## Citation

If you use this code, please cite accordingly.