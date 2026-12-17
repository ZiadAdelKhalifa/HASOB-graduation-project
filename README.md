# Heart Disease Stage Prediction — End-to-End ML & Flask Web App

An end-to-end **Medical Machine Learning & Deep Learning** graduation project (Hsoub Academy) that analyzes the **UCI Heart Disease dataset**, balances multi-class disease stages (0–4), trains a **TensorFlow/Keras Neural Network** achieving **87.74% test accuracy**, and serves real-time predictions through a **Flask** web application.

---

## System Architecture

```mermaid
flowchart LR
    CSV[(UCI Heart Disease CSV - 920 rows)] --> EDA[EDA & Imputation<br/>Median / Mode - Data Analysis.ipynb]
    EDA --> BAL[Class Balancing<br/>RandomOverSampler - imblearn]
    BAL --> PREP[Preprocessing Pipeline<br/>LabelEncoder + OneHotEncoder + StandardScaler]
    PREP --> NN[Keras Sequential Neural Network<br/>80 Epochs, Categorical Cross-Entropy]
    NN --> ART[(Saved Artifacts<br/>.keras Model + .pkl Encoders/Scaler)]
    ART --> API[Flask Web App - app.py<br/>GET / & POST /predict]
    API --> UI[HTML Prediction Form - templates/index.html]
```

---

## Key Features & Verified Results

- **Smart Missing-Value Imputation (`Data Analysis.ipynb`)**: Preserves all 920 patient records using median/mode imputation instead of dropping incomplete rows (which would shrink the dataset to 299 rows).
- **Multi-Class Imbalance Handling (`Model.ipynb`)**: Applies `imblearn.over_sampling.RandomOverSampler` across all 5 heart disease severity stages (`Stage 0` through `Stage 4`).
- **Verified Evaluation Metrics (80 Epochs, Batch Size 32)**:
  - **Test Accuracy:** `87.74%`
  - **Precision:** `87.91%`
  - **Recall:** `87.74%`
- **Production-Style Model Serialization & Flask API (`app.py`)**: Persists the trained Keras model (`heart_disease_model.keras`) and preprocessing artifacts (`joblib` `.pkl` files) and exposes a web UI + JSON prediction endpoint (`POST /predict`).

### Application Preview

![Heart Disease Prediction UI](0.PNG)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Deep Learning & ML** | TensorFlow / Keras (`Sequential`, `Dense`, `Dropout`), `scikit-learn`, `imbalanced-learn` (`RandomOverSampler`), `joblib` |
| **Data & EDA** | `pandas`, `numpy`, `matplotlib`, `seaborn` |
| **Web Deployment** | Flask, HTML/CSS (`templates/index.html`) |

---

## Project Structure

```text
HASOB-graduation-project/
├── app.py                               # Flask web server (GET / & POST /predict)
├── templates/index.html                 # Patient input form UI
├── Data Analysis.ipynb                  # Comprehensive EDA, missing-value imputation & feature plots
├── Model.ipynb                          # Class balancing, Keras NN training, confusion matrix & export
├── heart_disease_uci.csv                # UCI Heart Disease dataset
├── heart_disease_model.keras            # Trained 5-class neural network model
├── heart_disease_encoder.pkl            # Saved LabelEncoder
├── heart_disease_OneHotEncoder.pkl      # Saved ColumnTransformer / OneHotEncoder
├── heart_disease_standard_scaler.pkl    # Saved StandardScaler
├── requirements.txt                     # Python dependencies
└── README.md
```

---

## Quickstart

```bash
git clone https://github.com/ZiadAdelKhalifa/HASOB-graduation-project.git
cd HASOB-graduation-project
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# macOS / Linux:        source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser, fill in the 13 patient clinical parameters, and submit to receive the predicted heart disease stage and class probabilities.

> **Disclaimer:** Built for academic and educational purposes only; not intended for clinical medical diagnosis.
