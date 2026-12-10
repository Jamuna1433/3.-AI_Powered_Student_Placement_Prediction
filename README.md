# 3.-AI_Powered_Student_Placement_Prediction
AI-Powered Student Placement Prediction using Python and H2O AutoML
# AI-Powered Student Placement Prediction

## Project Overview

The AI-Powered Student Placement Prediction project uses Machine Learning and H2O AutoML to analyze student academic and performance data and predict student placement outcomes.

The project focuses on data preprocessing, Exploratory Data Analysis (EDA), data visualization, automated machine learning, and model evaluation.

## Objectives

- Analyze student academic and performance data.
- Perform data cleaning and preprocessing.
- Identify patterns and relationships in student data.
- Predict student placement outcomes using Machine Learning.
- Evaluate model performance using classification metrics.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- H2O AutoML
- Google Colab

## Project Structure

```text
AI_Powered_Student_Placement_Prediction/
│
├── placement_prediction.ipynb
│
├── data/
│   └── student_placement.csv
│
├── models/
│   └── trained_model/
│
├── results/
│   ├── placement_distribution.png
│   ├── cgpa_analysis.png
│   ├── correlation.png
│   ├── confusion_matrix.png
│   ├── automl_leaderboard.csv
│   └── evaluation_report.txt
│
├── README.md
│
└── requirements.txt
```

## Project Workflow

1. Dataset collection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Data visualization
5. Feature selection and preparation
6. Training and testing data split
7. H2O AutoML model training
8. Student placement prediction
9. Model performance evaluation
10. Saving the trained model and results

## Data Visualization

The project generates the following visualizations:

- Placement Distribution
- CGPA Analysis
- Correlation Heatmap
- Confusion Matrix

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Classification Report
- Confusion Matrix

Actual evaluation results are available in `results/evaluation_report.txt`.

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project folder.
3. Open `placement_prediction.ipynb` using Google Colab or Jupyter Notebook.
4. Upload the student placement dataset if required.
5. Run the notebook cells in order.
6. View the generated graphs, predictions, and evaluation results.

## Project Outputs

- Trained H2O AutoML model
- Student placement predictions
- AutoML leaderboard
- Data visualization graphs
- Model evaluation report
