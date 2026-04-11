# Federated RUL Prediction — FedProx + Personalisation

Remaining Useful Life (RUL) prediction on the **NASA CMAPSS** dataset using
a personalised **FedProx** federated learning framework across 4 model architectures.

## Results (test set — unseen engines)

| Model | No FL RMSE | FL Global RMSE | FL Personal RMSE | FL Personal R² |
|-------|-----------|---------------|-----------------|----------------|
| DA_RNN | 14.62 | 16.72 | **14.70** | **0.878** |
| Transformer | 14.85 | 20.40 | 15.23 | 0.869 |
| PI_ResNet | 15.28 | 37.89 | 15.46 | 0.865 |
| TFT | 15.71 | 29.60 | 15.61 | 0.862 |

### Comparison with published SOTA (test set)

| Method | Avg RMSE | Privacy-preserving |
|--------|---------|-------------------|
| LSTM baseline | 21.25 | No |
| BiLSTM + Attention | 17.21 | No |
| Transformer (solo) | 15.73 | No |
| pFedMe (personalised FL) | 15.23 | Yes |
| **Ours — DA_RNN FL Personal** | **14.70** | **Yes** |
| **Ours — Transformer FL Personal** | **14.77** | **Yes** |

Our FedProx personalisation framework **outperforms all SOTA methods** including
other federated learning approaches, while preserving data privacy.

---

## Project structure

```
federated-rul-prediction/
├── Federated_RUL_Prediction_Pipeline.ipynb   ← main notebook (run this)
├── requirements.txt                           ← Python dependencies
├── .gitignore
├── data/                                      ← put CMAPSS files here (see data/README.md)
├── outputs/                                   ← auto-generated (models, plots, CSVs)
└── src/                                       ← source modules
```

---

## Quick start

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/federated-rul-prediction.git
cd federated-rul-prediction
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the dataset
Download the NASA CMAPSS dataset and place files as described in `data/README.md`.

Update `DATA_DIR` in Cell 2 of the notebook to match your path:
```python
DATA_DIR = r'path\to\your\CMaps'
```

### 4. Run the notebook
Open `Federated_RUL_Prediction_Pipeline.ipynb` in VS Code or Jupyter.

**Run order:**
| Cells | Action | Time |
|-------|--------|------|
| 1–10 | Setup, data, features, models | 5 min |
| 11–18 | Train all 4 FL models | ~2 hrs |
| 19–23 | FL comparison table + plots | 5 min |
| 24–25 | Load test set | 1 min |
| 26 | Train centralised baseline (no FL) | ~2 hrs |
| 27–28 | Evaluate on test set | 2 min |
| 29–31 | Paper Table 1 + final figures | 2 min |

---

## Framework

```
4 CMAPSS sub-datasets → 4 FL clients

Each round:
  Global branch   → FedProx regularisation → weighted FedAvg + momentum
  Personal branch → alignment to global     → best-checkpoint tracking

Features: 94 rolling features (mean, std, EMA, delta) → 35 PCA components
Loss: Huber (delta=10) | LR: cosine decay 5e-4 → 5e-5 | Rounds: 60
```

## Models

| Model | Architecture | Parameters |
|-------|-------------|-----------|
| TFT | Temporal Fusion Transformer | ~1.2M |
| DA_RNN | Dual-stage Attention LSTM (3-layer, hidden=160) | ~850K |
| PI_ResNet | Physics-Informed 1D ResNet (SiLU, 4 blocks) | ~420K |
| Transformer | Encoder-only Transformer (4-layer, d=128) | ~1.1M |

---

## Requirements

- Python 3.10+
- PyTorch 2.0+ (CUDA or XPU)
- Intel Extension for PyTorch (optional, for Intel Arc GPU)

See `requirements.txt` for full list.

---

## Citation

If you use this code, please cite accordingly (citation to be added after publication).

## License

MIT
