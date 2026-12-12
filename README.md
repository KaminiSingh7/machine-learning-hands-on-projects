# Machine Learning Hands-On Projects

Hands-on machine learning practice in Python, covering **supervised and unsupervised learning**. Each algorithm is built step by step in Jupyter Notebook / Kaggle on real datasets, following a project-based course.

## Roadmap

| # | Topic | Status |
|---|-------|--------|
| 1 | Supervised Learning: Linear Regression | Done |
| 2 | Supervised Learning: Classification Algorithms | Coming soon |
| 3 | Model Tuning (cross-validation, hyperparameters) | Coming soon |
| 4 | Ensemble Learning (Bagging, Boosting, Random Forest) | Coming soon |
| 5 | Unsupervised Learning (Clustering, Dimensionality Reduction) | Coming soon |

## Datasets

| File | Description | Used for |
|------|-------------|----------|
| `insurance.csv` | Medical insurance costs with age, BMI, smoker status, region, etc. | Regression |
| `heart.csv` | Heart disease patient data with clinical features | Classification |

## Repository Structure

```
machine-learning-hands-on-projects/
├── data/
│   ├── insurance.csv
│   └── heart.csv
├── notebooks/
│   ├── linear_regression.ipynb
│   ├── linear_regression_model.ipynb
│   ├── insurance.ipynb
│   └── heart.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

> If you keep all files in one folder instead, update this tree to match.

## Tech Stack

- Python 3
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook / Kaggle

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/KaminiSingh7/machine-learning-hands-on-projects.git
cd machine-learning-hands-on-projects

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```

## What's Covered So Far

**Linear Regression**
- Data loading and exploration (EDA)
- Cleaning and encoding categorical features
- Train/test split
- Model training and prediction
- Evaluation with MAE, MSE, RMSE and R² score

More sections will be added here as each topic is completed.

## Learning Source

Built while following hands-on coding tutorials (Tutorialspoint-style project walkthroughs), then extended with my own experiments on Kaggle.

## Author

**Kamini Singh**
[GitHub](https://github.com/KaminiSingh7)

---

If you find this useful, consider giving it a star.
