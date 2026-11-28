# Breast Cancer Prediction using Machine Learning

A machine learning classification project that predicts whether a breast tumor is **malignant or benign** using diagnostic features. The project uses Python and Logistic Regression to build a binary classification model.

# Project Overview

Breast cancer is one of the most common forms of cancer worldwide. Early diagnosis plays an important role in improving treatment outcomes.

This project explores how machine learning can be used to classify breast tumors based on features extracted from digitized images of fine needle aspirates (FNA) of breast masses.

The model predicts one of two classes:
- Malignant (M): Cancerous tumor
- Benign (B): Non-cancerous tumor

# Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

# Dataset

The project uses the Breast Cancer Wisconsin Diagnostic Dataset, which contains measurements computed from digitized images of breast mass samples.

The dataset includes features such as:
- Mean radius
- Mean texture
- Mean perimeter
- Mean area
- Mean smoothness
- Mean compactness
- Mean concavity
- Mean symmetry

These measurements are used as input features for the classification model.

# Machine Learning Workflow

1. Data Loading: Importing the dataset and required Python libraries.
2. Data Exploration: Understanding the dataset, feature distributions, and target classes.
3. Data Preprocessing: Preparing the features and target variable for model training.
4. Train-Test Split: Dividing the dataset into training and testing subsets.
5. Model Training: Training a Logistic Regression classifier.
6. Prediction: Using the trained model to predict tumor classifications.
7. Model Evaluation: Evaluating predictions using classification metrics.

# Model

Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification. It estimates the probability of a sample belonging to a particular class.

The model is trained to distinguish between malignant and benign tumors using the diagnostic features provided in the dataset.

# Model Performance

The Logistic Regression model was evaluated on the test dataset using the following classification metrics:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 98.25% |
| Precision | 97.62% |
| Recall | 97.62% |
| F1 Score | 97.62% |

# Understanding the Results

- Accuracy (98.25%):** The model correctly classified approximately 98.25% of the test samples.
- Precision (97.62%):** Approximately 97.62% of the samples predicted as positive were actually positive.
- Recall (97.62%):** The model identified approximately 97.62% of the actual positive samples.
- F1 Score (97.62%):** The harmonic mean of precision and recall, indicating a balance between the two metrics.

These results indicate strong classification performance on the test dataset.


# Project Structure

breast-cancer-prediction/
│
├── breast_cancer_prediction.ipynb
├── README.md
└── .gitignore

# How to Run the Project

1. Clone the repository:

git clone https://github.com/rudragour112233-dev/breast-cancer-prediction.git

2. Navigate to the project directory:

cd breast-cancer-prediction

3. Create and activate a virtual environment (optional but recommended):

python3 -m venv .venv
source .venv/bin/activate

4. Install the required libraries:

pip install numpy pandas matplotlib seaborn scikit-learn jupyter

5. Launch Jupyter Notebook:

jupyter notebook

6. Open `breast_cancer_prediction.ipynb` and run the cells.

# Future Improvements

- Experiment with additional classification algorithms such as Random Forest and Support Vector Machines.
- Perform hyperparameter tuning.
- Evaluate the model using cross-validation.
- Compare models using ROC-AUC, precision, recall, and F1-score.
- Develop a simple web application for interactive predictions.


# Author
Rudra Gour

GitHub: [@rudragour112233-dev](https://github.com/rudragour112233-dev)
