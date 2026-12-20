# ML_Task1
# Breast Cancer Classification – Machine Learning Baseline

## Project Overview

This project builds a simple machine learning classification model using the Breast Cancer Wisconsin Diagnostic dataset.

The objective is to prepare a public dataset, establish a trivial baseline, train a simple machine learning model, and evaluate its accuracy on unseen test data.

## Dataset Information

- Dataset: Breast Cancer Wisconsin Diagnostic
- Source: Scikit-learn public dataset (UCI Machine Learning Repository)
- Total Records: 569
- Total Features: 30
- Target Classes: Malignant and Benign
- Problem Type: Binary Classification

## Methodology

1. Loaded the public dataset.
2. Split the data into 80% training and 20% testing.
3. Used stratified sampling to maintain class distribution.
4. Created a Dummy Classifier as the baseline.
5. Trained a Logistic Regression model.
6. Used StandardScaler for feature standardization within a pipeline.
7. Evaluated performance using test accuracy.
8. Compared the machine learning model against the baseline.

## Model Performance

| Model | Accuracy |
|---|---:|
| Dummy Baseline | 63.16% |
| Logistic Regression | 98.25% |

The Logistic Regression model successfully outperformed the trivial baseline on the held-out test dataset.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## How to Run

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd breast-cancer-baseline
```

### 3. Install dependencies

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open and execute

Open `breast_cancer_baseline.ipynb` and run all cells sequentially.

## Reproducibility

The train-test split uses random_state=42 and stratified sampling to ensure reproducible results.

The test dataset is kept separate from model training and preprocessing.

## Conclusion

A Logistic Regression model was successfully developed and evaluated against a trivial baseline. The model achieved 98.25% test accuracy compared to the baseline accuracy of 63.16%.

This project demonstrates a basic and reproducible machine learning workflow.

**Note:** This is an educational machine learning project and is not intended for medical diagnosis.
