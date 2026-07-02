# CarVal AI — Car Value Predictor

An ML-powered used car resale price estimator with a glassmorphism dark UI.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-3.x-black?style=flat-square&logo=flask)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8-orange?style=flat-square&logo=scikit-learn)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker)

---

## Features

- **Gradient Boosting Regressor** — trained on synthetic market data (R² ≈ 0.98, MAE ≈ 0.61 Lakhs)
- **Dual currency** — INR (Lakhs) and USD modes with live conversion (1 USD = 84 INR)
- **Dual distance** — km and miles input with automatic conversion before prediction
- **Glassmorphism UI** — black & crystal-white theme, animated orbs, frosted glass inputs
- **Glowing unit badges** — `Lakhs`, `Years`, `km` badges pulse inside each input field
- **Animated result** — price counter animates up on prediction with a confidence range bar

---

## Tech Stack

| Layer | Technology |
|---|---|
| ML Model | scikit-learn · GradientBoostingRegressor |
| Backend | Python · Flask |
| Data | pandas · numpy (synthetic dataset) |
| Frontend | Vanilla HTML · CSS · JavaScript |
| Container | Docker |

---

## Project Structure

```
car-value-predictor/
├── models/              # Saved ML pipeline (.pkl) — auto-generated
├── src/
│   └── train.py         # Synthetic data generation & model training
├── static/
│   ├── css/style.css    # Glassmorphism dark theme
│   └── js/app.js        # Unit conversion + async prediction logic
├── templates/
│   └── index.html       # Main UI
├── app.py               # Flask REST API server
├── Dockerfile           # Container definition
└── requirements.txt     # Python dependencies
```

---

## Local Setup

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/car-value-predictor.git
cd car-value-predictor

# 2. Install dependencies
pip install -r requirements.txt

# 3. Train the model  (creates models/model.pkl)
python src/train.py

# 4. Start the Flask dev server
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

---

## Docker

```bash
# Build image (trains model inside the container)
docker build -t carval-ai .

# Run container
docker run -p 5000:5000 carval-ai
```

Then open **http://localhost:5000**.

---

## How the Model Works

| Input Feature | Description |
|---|---|
| Ex-Showroom Price | Original dealer price (Lakhs INR) |
| Car Age | Years since manufacture |
| Distance Driven | km (or miles — auto-converted) |
| Previous Owners | 0 = first owner … 3+ = fourth+ |
| Fuel Type | Petrol / Diesel / CNG / Electric |
| Seller Type | Dealer / Individual |
| Transmission | Manual / Automatic |

A **Gradient Boosting Regressor** (400 estimators, learning rate 0.08) is trained on
8,000 synthetic records generated from real-world Indian used-car market dynamics.

### Unit Conversion
- **Miles → km:** `km = miles × 1.60934`
- **USD → Lakhs INR:** `lakhs = (USD × 84) / 100,000`
- **Result Lakhs → USD:** `USD = lakhs × 100,000 / 84`

---

## License

MIT — feel free to use, modify, and distribute.
