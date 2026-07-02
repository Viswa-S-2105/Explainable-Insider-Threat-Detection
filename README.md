# Explainable Insider Threat Detection using IDS-Driven User Behavior Analytics and Attention-Based Deep Learning

## 📌 Overview

Insider threats are among the most challenging cybersecurity problems because attackers often use legitimate user credentials, making malicious activities appear normal. This project proposes an explainable AI-based framework that combines Intrusion Detection System (IDS) signals, User Behavior Analytics (UBA), and an attention-based deep learning model to accurately detect compromised insider activities.

To improve transparency and analyst trust, the system integrates SHAP and LIME to explain model predictions, enabling security analysts to understand why a user activity is classified as suspicious.

---

## ✨ Features

- IDS-driven user behavior analytics
- Behavioral feature engineering
- Attention-based Deep Neural Network (DenseAttnDNN)
- Explainable AI using SHAP
- Explainable AI using LIME
- Detection of compromised insider activities
- Human-readable prediction explanations
- Performance comparison with existing approaches

---

## 🛠️ Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- SHAP
- LIME

---

## 📂 Dataset

This project uses the **NSL-KDD** dataset.

Contents included in this repository:

- kdd_train.csv
- kdd_test.csv

---

## 🏗️ Project Workflow

1. Data Preparation
2. Data Preprocessing
3. Behavioral Feature Engineering
4. Attention-Based Deep Learning
5. Insider Threat Detection
6. Explainable AI using SHAP
7. Explainable AI using LIME
8. Performance Evaluation

---

## 📁 Repository Structure

```
Explainable-Insider-Threat-Detection
│
├── datasets/
├── images/
├── notebooks/
├── report/
├── models/
├── src/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/YourUsername/Explainable-Insider-Threat-Detection.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

Open:

```
notebooks/CIP_Project_Code.ipynb
```

using Jupyter Notebook or Google Colab.

---

## 📊 Results

The proposed framework demonstrates effective insider threat detection using attention-based deep learning while providing interpretable predictions through SHAP and LIME explanations.

Performance evaluation includes:

- Accuracy
- Precision
- Recall
- F1-Score
- False Positive Rate
- Feature Importance Analysis

---

## 🔮 Future Improvements

- Real-time enterprise deployment
- Integration with SIEM platforms
- Advanced transformer-based models
- Continuous online learning
- Cloud deployment

---

## 👨‍💻 Authors

- Gokul K
- Jeffin Solomon Asir J S
- Dhanush T
- Viswa S

---

## 📄 License

This project is licensed under the MIT License.