#  Machine Learning Projects

A collection of hands-on Machine Learning projects using Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn. This repository explores data analysis, feature engineering, dimensionality reduction, model evaluation, and predictive modeling using healthcare and insurance datasets.

## 📌 Projects Overview

###  1. Heart Disease Analysis & Prediction

A Machine Learning project that analyzes health-related data to classify the likelihood of heart disease.

**Key work performed:**
- Exploratory Data Analysis (EDA)
- Data preprocessing and feature engineering
- Feature scaling and feature selection
- Dimensionality reduction using Principal Component Analysis (PCA)
- Logistic Regression and Random Forest classification
- Cross-validation and hyperparameter tuning using GridSearchCV
- Model evaluation using accuracy, precision, recall, F1-score, and confusion matrix
- Saving the trained model using Joblib

**Best Model:** Tuned Logistic Regression

**Test Accuracy:** 90.76%

###  2. Medical Insurance Cost Analysis

A data analysis and Machine Learning project focused on understanding medical insurance charges and the factors associated with them.

**Key work performed:**
- Loading and understanding the insurance dataset
- Exploratory Data Analysis
- Data cleaning and preprocessing
- Analyzing relationships between features and insurance charges
- Visualizing data distributions and patterns
- Exploring feature engineering and predictive modeling

The notebook can be extended with additional regression models and performance comparisons.

## 📂 Repository Structure

```text
ML/
│
├── heart.csv
├── heart.ipynb
├── heart_disease_model.pkl
│
├── insurance.csv
├── insurance.ipynb
│
└── README.md
```

| File | Description |
|---|---|
| `heart.csv` | Dataset used for heart disease analysis |
| `heart.ipynb` | Heart disease analysis, feature engineering, model training, and evaluation |
| `heart_disease_model.pkl` | Saved, tuned Logistic Regression pipeline |
| `insurance.csv` | Medical insurance dataset |
| `insurance.ipynb` | Insurance data analysis and Machine Learning exploration |
| `README.md` | Project documentation |

## 📊 Heart Disease Model Performance

The following results were obtained from the heart disease classification experiments.

| Model / Experiment | Test Accuracy |
|---|---:|
| Logistic Regression without PCA | 90.76% |
| Logistic Regression with PCA | 89.13% |
| Random Forest without PCA | 89.13% |
| Random Forest with PCA | 84.78% |
| Logistic Regression with selected top 10 features | 85.33% |
| Tuned Logistic Regression | **90.76%** |

### Tuned Model Evaluation

- **Accuracy:** 90.76%
- **Precision (class 1):** 0.93
- **Recall (class 1):** 0.90
- **F1-score (class 1):** 0.92
- **Cross-validation mean accuracy:** 87.69% in the earlier five-fold experiment

The tuned model used GridSearchCV to evaluate different values of the regularization parameter `C` and solver options.

**Best hyperparameters:**
```python
{
    "model__C": 10,
    "model__solver": "lbfgs"
}
```

These results are specific to the dataset, preprocessing, train-test split, and evaluation procedure used in the notebook. They do not establish clinical reliability.

## 🛠️ Technologies Used

- **Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Model Persistence:** Joblib
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git and GitHub

## ⚙️ Getting Started

### 1. Clone the Repository

Open your terminal or PowerShell and run:

```bash
git clone https://github.com/Sammed3012/ML.git
cd ML
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use Command Prompt and run:

```cmd
.venv\Scripts\activate.bat
```

### 3. Install the Required Libraries

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter joblib
```

### 4. Launch Jupyter Notebook

```bash
python -m notebook
```

Open either `heart.ipynb` or `insurance.ipynb` in Jupyter Notebook and run the cells in order.

**Important:** Keep the CSV datasets in the same directory as their respective notebooks unless the file paths in the code are changed.

## 💾 Loading the Saved Heart Disease Model

The trained model is saved as `heart_disease_model.pkl`.

You can load it using Joblib:

```python
import joblib

model = joblib.load("heart_disease_model.pkl")

print("Heart disease model loaded successfully!")
```

For predictions, supply input data with the exact feature names and structure expected by the saved pipeline:

```python
# Example structure only.
# Replace the placeholder values with valid input
# matching the model's expected features.

# predictions = model.predict(input_data)
```

The pipeline should receive the same input features and preprocessing format used during training.

**Security note:** Only load `.pkl` files from sources you trust, because loading a malicious pickle file can execute harmful code.

## 🎯 Learning Objectives

Through these projects, I am developing practical skills in:

- Understanding and preparing real-world datasets
- Performing Exploratory Data Analysis
- Creating meaningful features
- Selecting relevant features and reducing dimensionality
- Training and comparing Machine Learning models
- Evaluating classification performance
- Applying cross-validation and hyperparameter tuning
- Saving trained models for future use

## 🚀 Future Improvements

- Add a complete regression model comparison for insurance cost prediction.
- Improve feature importance analysis and model interpretability.
- Add reusable training and evaluation scripts.
- Build an interactive Streamlit application for model demonstrations.
- Document additional experiments and results as the projects evolve.

## ⚠️ Disclaimer

These projects are for educational and portfolio purposes only. The heart disease model is an experimental Machine Learning model and is **not a substitute for professional medical advice, diagnosis, or treatment**. Its predictions should not be used to make healthcare decisions.

## 👨‍💻 Author

**Sammed Sanjay Chougule**

BE Computer Engineering — Data Science

Interested in Data Analytics, Python, SQL, Power BI, and Machine Learning.

- **GitHub:** [Sammed3012](https://github.com/Sammed3012)
- **Repository:** [Machine Learning Projects](https://github.com/Sammed3012/ML)

---

If you find this repository useful, consider giving it a star!
