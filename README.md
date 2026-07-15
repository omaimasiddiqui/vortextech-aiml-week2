# Passenger Survival Prediction using Machine Learning

## Objective

The objective of this project is to build a complete binary classification pipeline using Scikit-Learn. The model predicts whether a passenger survived the Titanic disaster based on demographic and travel features.

---

## Problem Statement

During shipwrecks, survival is often influenced by factors like age, gender, and ticket class. This project applies machine learning classification algorithms to historic data to mathematically model these survival probabilities.

---

## Dataset

- **Source:** Seaborn/Kaggle Titanic Dataset (Cleaned)
- **Target Variable:** `survived`
  - `0` = Did Not Survive
  - `1` = Survived
- **Features:**
  - Passenger Class (`pclass`)
  - Sex (`sex`)
  - Age (`age`)
  - Number of Siblings/Spouses Aboard (`sibsp`)
  - Number of Parents/Children Aboard (`parch`)
  - Fare (`fare`)
  - Port of Embarkation (`embarked`)

---

## Machine Learning Models Used

### 1. Logistic Regression
A fundamental linear model used for binary classification.

### 2. Decision Tree Classifier
A non-linear classification model that learns decision rules by splitting data based on feature thresholds.

---

## Technologies Used

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## Project Structure

```text
.
├── .gitignore
├── requirements.txt
├── README.md
└── notebooks/
    └── binary_classification_pipeline.ipynb
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/omaimasiddiqui/vortextech-aiml-week2.git
```

### 2. Navigate into the project directory

```bash
cd vortextech-aiml-week2
```

### 3. Install the required dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

Launch Jupyter Notebook and run the notebook sequentially:

```bash
jupyter notebook notebooks/binary_classification_pipeline.ipynb
```

Execute each cell in order to perform:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Model training
- Model evaluation
- Visualization

---

## Results

The **Logistic Regression** model proved to be the strongest baseline model, effectively capturing the relationship between passenger demographics and survival.

### Model Performance

| Metric | Logistic Regression | Decision Tree |
|---------|--------------------:|--------------:|
| Accuracy | 0.8166 | 0.7928 |
| Precision | 0.8035 | 0.7857 |
| Recall | 0.7031 | 0.6875 |
| F1 Score | 0.7500 | 0.7333 |

---

## Visualizations

The notebook includes several visualizations to improve model interpretability:

- **Confusion Matrix Heatmaps**
  - Visualize True Positives, True Negatives, False Positives, and False Negatives.

- **Feature Importance Plot**
  - Highlights the most influential features of the Decision Tree model, particularly:
    - `sex_male`
    - `pclass`

- **ROC Curve & AUC Score**
  - Compares the classification performance of Logistic Regression and Decision Tree models.

---

## Future Improvements

- Implement ensemble learning models such as:
  - Random Forest
  - XGBoost
- Perform systematic hyperparameter tuning using **GridSearchCV**.
- Apply additional feature engineering techniques, such as extracting information from:
  - Passenger names
  - Cabin numbers
- Experiment with advanced classification algorithms to further improve predictive performance.

---

## Author

**Omaima Siddiqui**

Machine Learning Intern | Computer Science Undergraduate

---