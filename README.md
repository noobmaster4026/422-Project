# 🎓 Student Dropout Predictor

A multi-class classification system that predicts a student's academic outcome — **Graduate, Enrolled, or Dropout** — based on 24 demographic and academic features. Three models were compared, with **Logistic Regression achieving the best AUC of 0.78**.

---

## 📌 Problem Statement

Student dropout is a major challenge for educational institutions. Early identification of at-risk students allows for timely intervention. This project builds a classification model to predict whether a student will graduate, remain enrolled, or drop out — using data available at the time of enrollment.

---

## 📊 Dataset

- **Type:** Academic Success Dataset
- **Records:** 4,424 students
- **Features:** 24 quantitative attributes (demographic, academic, socioeconomic)
- **Target Classes:**
  - `0` — Dropout
  - `1` — Enrolled
  - `2` — Graduate
- **Problem Type:** Multi-class Classification

### Sample Features
- Marital status, Age at enrollment, Nationality
- Previous qualification & grade, Admission grade
- Mother's & Father's qualification and occupation
- Scholarship holder, Debtor, Tuition fees up to date
- Unemployment rate, Inflation rate, GDP

---

## ⚙️ Project Pipeline

```
Raw Data → EDA → Null Handling → Encoding → Train/Test Split → Model Training → Evaluation
```

### Data Preprocessing Steps
- Identified and handled null values across all 24 features (ranging from ~414–483 missing values per column)
- Replaced null values with **median** of each respective column
- Removed two empty unnamed columns (`Unnamed: 25`, `Unnamed: 26`)
- Label encoded the target column (Dropout=0, Enrolled=1, Graduate=2)
- Addressed class imbalance in the dataset

---

## 🤖 Models Used

| Model | Description |
|---|---|
| KNN | Distance-based classifier |
| Logistic Regression | Probabilistic linear classifier |
| Neural Network | Feed-forward network |

**Train/Test Split:** 70% training — 30% testing (random split)

---

## 📈 Results

| Model | AUC Score |
|---|---|
| KNN | 0.73 |
| **Logistic Regression** | **0.78** |
| Neural Network | 0.72 |

**Logistic Regression achieved the highest AUC**, making it the best model for identifying graduates. KNN offered the most balanced precision and recall across all three classes.

### Key Observations
- **Logistic Regression** — best overall AUC (0.78), strongest at identifying graduates
- **KNN** — most balanced performance across Dropout, Enrolled, and Graduate classes
- **Neural Network** — underperformed likely due to overfitting or insufficient training data

---

## 🔑 Key Findings

- Class imbalance was the biggest challenge — the dataset had unequal representation across the three outcome classes
- Model simplicity (Logistic Regression) outperformed the Neural Network, highlighting that **data quality matters more than model complexity**
- Feature selection and proper hyperparameter tuning were critical for improving results

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** scikit-learn, pandas, NumPy, matplotlib, seaborn

---

## 📁 Project Structure

```
student-dropout-predictor/
│
├── data/
│   └── academic_success.csv
├── notebooks/
│   └── dropout_prediction.ipynb
├── results/
│   ├── confusion_matrices.png
│   ├── roc_curves.png
│   └── model_accuracy_comparison.png
└── README.md
```

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/yourusername/student-dropout-predictor.git
cd student-dropout-predictor

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook notebooks/dropout_prediction.ipynb
```

---

## 💡 Real-World Application

This model can help universities:
- Flag at-risk students early in the semester
- Allocate academic support resources more efficiently
- Understand which demographic or financial factors most strongly predict dropout

---

## 🔮 Future Improvements

- Apply SMOTE or other oversampling techniques to handle class imbalance
- Try ensemble methods (Random Forest, XGBoost) for better performance
- Build a simple web interface where advisors can input student data and get a prediction
