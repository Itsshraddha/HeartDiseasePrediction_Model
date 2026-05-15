<div align="center">

<!-- Animated Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Heart%20Disease%20Risk%20Predictor&fontSize=42&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=AI-Powered%20Clinical%20Intelligence%20System&descSize=18&descAlignY=58" width="100%"/>

<!-- Badges Row 1 -->
<p>
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Model-KNN-ee0979?style=for-the-badge&logo=keras&logoColor=white"/>
</p>

<!-- Badges Row 2 -->
<p>
  <img src="https://img.shields.io/badge/Status-Active-00c851?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-ff6a00?style=for-the-badge"/>
</p>

<br/>

> **⚕️ An AI-powered web application that predicts heart disease risk using a K-Nearest Neighbors classifier trained on clinical patient data — wrapped in a beautiful glassmorphism UI.**

<br/>

</div>

---

## 🫀 Live Demo

<div align="center">

| Input Patient Data | Click Analyze | View Risk Result |
|:--:|:--:|:--:|
| ⚙️ Clinical parameters | 🔍 AI inference | ⚠️ HIGH / ✅ LOW |

> *Demo GIF can be placed here after recording a screen capture*

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Model Architecture](#-model-architecture)
- [Input Features](#-input-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [Dataset](#-dataset)
- [Results](#-results)
- [Contributing](#-contributing)
- [Disclaimer](#-disclaimer)

---

## 🧠 Overview

**Heart Disease Risk Predictor** is a clinical decision-support tool that uses machine learning to assess a patient's risk of heart disease based on 11 key physiological and clinical features.

The model was trained on the **UCI Heart Disease Dataset** (combined Cleveland, Hungarian, Switzerland, and VA Long Beach datasets), with feature engineering, one-hot encoding, and standard scaling applied before fitting a **K-Nearest Neighbors (KNN)** classifier.

The Streamlit UI provides:
- 🎛️ Real-time slider/selectbox inputs for 11 clinical features
- 🔮 Instant AI prediction with visual risk indication
- 💎 Glassmorphism-styled dark/light responsive interface

---

## ✨ Features

```
✅  Intuitive clinical parameter input via sliders and dropdowns
✅  One-hot encoded categorical variables (Sex, ChestPainType, ECG, etc.)
✅  StandardScaler normalization before inference
✅  KNN-based binary classification (Heart Disease: Yes / No)
✅  Glassmorphism UI with animated risk indicators
✅  Progress bar confidence visualization
✅  Pulsing HIGH RISK animation for urgent results
✅  Fully deployable via Streamlit Community Cloud
```

---

## 🏗️ Model Architecture

```
Raw Clinical Inputs (11 features)
         │
         ▼
┌─────────────────────────────────┐
│     Feature Engineering         │
│  One-Hot Encoding (Categoricals) │
│  Align columns to training schema│
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│       Standard Scaler           │
│  Zero mean, unit variance        │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│    KNN Classifier (k=?)         │
│  Euclidean distance voting      │
└────────────────┬────────────────┘
                 │
                 ▼
      Binary Output: 0 or 1
   ✅ Low Risk | ⚠️ High Risk
```

---

## 📊 Input Features

| Feature | Type | Description | Range |
|---|---|---|---|
| `Age` | Numeric | Patient age in years | 18 – 100 |
| `Sex` | Categorical | Biological sex | M / F |
| `ChestPainType` | Categorical | Type of chest pain | ATA / NAP / TA / ASY |
| `RestingBP` | Numeric | Resting blood pressure (mm Hg) | 80 – 200 |
| `Cholesterol` | Numeric | Serum cholesterol (mg/dL) | 100 – 600 |
| `FastingBS` | Binary | Fasting blood sugar > 120 mg/dL | 0 / 1 |
| `RestingECG` | Categorical | Resting ECG results | Normal / ST / LVH |
| `MaxHR` | Numeric | Maximum heart rate achieved | 60 – 220 |
| `ExerciseAngina` | Categorical | Exercise-induced angina | Y / N |
| `Oldpeak` | Numeric | ST depression (exercise vs rest) | 0.0 – 6.0 |
| `ST_Slope` | Categorical | Slope of peak exercise ST segment | Up / Flat / Down |

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|---|---|
| **Frontend / UI** | Streamlit + Custom CSS (Glassmorphism) |
| **ML Framework** | scikit-learn |
| **Classifier** | K-Nearest Neighbors (KNN) |
| **Preprocessing** | StandardScaler + One-Hot Encoding |
| **Data Handling** | pandas |
| **Model Serialization** | joblib |
| **Language** | Python 3.9+ |

</div>

---

## 📁 Project Structure

```
heart-risk-predictor/
│
├── main.py                  # Streamlit app — UI & prediction logic
├── KNN_model.pkl            # Trained KNN model (joblib)
├── scaler.pkl               # Fitted StandardScaler (joblib)
├── columns.pkl              # Expected feature column names (joblib)
│
├── notebooks/
│   └── model_training.ipynb # Data exploration, training, evaluation
│
├── data/
│   └── heart.csv            # Raw dataset (UCI Heart Disease)
│
├── requirements.txt         # Python dependencies
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/heart-risk-predictor.git
cd heart-risk-predictor
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

**`requirements.txt`:**
```
streamlit>=1.28.0
pandas>=2.0.0
scikit-learn>=1.3.0
joblib>=1.3.0
```

### 4. Ensure model files are present

```
KNN_model.pkl   ✅
scaler.pkl      ✅
columns.pkl     ✅
```

> These are generated by your training notebook. Make sure to run `model_training.ipynb` first if they don't exist.

---

## 🚀 Usage

### Run locally

```bash
streamlit run main.py
```

Then open **`http://localhost:8501`** in your browser.

### Deploy to Streamlit Cloud

1. Push the repo to GitHub (include `.pkl` files)
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect your GitHub repo
4. Set **Main file path** → `main.py`
5. Click **Deploy** 🎉

---

## 🔬 How It Works

```
1. User fills in 11 clinical parameters via the Streamlit sidebar controls.

2. A raw dictionary is built mapping features like 'Sex_M', 'ChestPainType_ATA', etc.
   (one-hot encoding is applied manually in the app).

3. The input is converted to a DataFrame, missing columns are filled with 0,
   and columns are reordered to match training schema (columns.pkl).

4. StandardScaler normalizes the features using the fitted scaler (scaler.pkl).

5. KNN model (KNN_model.pkl) predicts 0 (Low Risk) or 1 (High Risk).

6. Result is displayed with animated CSS styling:
   - ⚠️ HIGH RISK — pulsing red animation + 90% progress bar
   - ✅ LOW RISK  — green glow + 40% progress bar
```

---

## 📈 Dataset

This model uses the **[Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)** by fedesoriano on Kaggle.

- **918 patient records**
- **11 input features + 1 target (HeartDisease)**
- Combines 5 heart disease datasets from the UCI ML Repository

---

## 🏆 Results

> *Update this section with actual evaluation metrics from your notebook.*

| Metric | Score |
|---|---|
| **Accuracy** | ~85–90% *(update with actual)* |
| **Precision** | — |
| **Recall** | — |
| **F1 Score** | — |
| **AUC-ROC** | — |

```python
# Evaluation snippet from training notebook
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

---

## 🤝 Contributing

Contributions are welcome! Here's how:

```bash
# 1. Fork the project
# 2. Create your feature branch
git checkout -b feature/add-shap-explainability

# 3. Commit your changes
git commit -m "feat: add SHAP feature importance visualization"

# 4. Push to the branch
git push origin feature/add-shap-explainability

# 5. Open a Pull Request
```

**Suggested improvements:**
- [ ] Add SHAP / LIME explainability for individual predictions
- [ ] Experiment with Random Forest, XGBoost, or ensemble models
- [ ] Add patient history tracking
- [ ] Export PDF medical report
- [ ] Add model confidence score / probability output

---

## ⚠️ Disclaimer

> **This tool is strictly for educational and research purposes.**
> It is **not** a substitute for professional medical diagnosis or clinical advice.
> Always consult a qualified healthcare provider for any medical concerns.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

**Made with Python**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
