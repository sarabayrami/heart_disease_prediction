# Heart Disease Prediction

## Overview
This project uses Machine Learning classification to predict heart disease target classes based on patient health-related features.

A Decision Tree Classifier is used to train the model and evaluate its performance.

## Dataset
- Number of records: 303
- Total columns: 14
- Input features: 13
- Target variable: `target`

The dataset includes features such as:
- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol
- Maximum heart rate
- Exercise-induced angina
- Oldpeak
- Slope
- Number of major vessels
- Thalassemia

## Data Exploration
- Dataset inspection using Pandas
- Checking missing values
- Correlation analysis
- Correlation heatmap visualization using Seaborn

## Machine Learning Model
- Decision Tree Classifier

## Model Evaluation
The model was evaluated using:
- Accuracy Score
- Precision
- Recall
- F1-score
- Confusion Matrix

## Results
The Decision Tree Classifier achieved an accuracy of approximately **70.49%** on the test dataset.

## Technologies Used
- Python
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
heart-disease-prediction/
│
├── README.md
├── heart_disease_prediction.ipynb
└── heart.csv
```

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Place `heart.csv` in the project directory.
4. Open the notebook and run all cells.

```bash
pip install pandas seaborn matplotlib scikit-learn jupyter
```

**Note:** This project is for educational purposes only and is not intended for medical diagnosis.

---

## Author

**Sara Bayrami**
