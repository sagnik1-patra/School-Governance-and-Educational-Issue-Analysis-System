# AI-Based School Governance and Educational Issue Analysis System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Enabled-green)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-TensorFlow-orange)
![AIS](https://img.shields.io/badge/Optimisation-AIS-purple)
![PSO](https://img.shields.io/badge/Optimisation-PSO-red)
![Domain](https://img.shields.io/badge/Domain-Educational%20Analytics-yellow)
![Status](https://img.shields.io/badge/Status-Research%20Prototype-brightgreen)

## 1. Project Overview

The **AI-Based School Governance and Educational Issue Analysis System** is an intelligent educational analytics framework designed to analyse state-wise school governance records, identify educational challenges, classify educational issue priorities, and support data-driven educational planning.

The system uses machine learning, deep learning, Artificial Immune System (AIS), and Particle Swarm Optimisation (PSO) to analyse issues discussed during Village Education Committee (VEC) and School Management Committee (SMC) meetings.

The framework examines educational factors such as infrastructure, teacher shortages, student absenteeism, financial issues, community participation, availability of books, and student achievement-related matters.

By combining predictive intelligence with nature-inspired optimisation algorithms, the project investigates how feature selection and hyperparameter optimisation can influence educational issue classification performance.

---

## 2. Project Objectives

- Analyse state-wise school governance records.
- Identify major educational challenges.
- Examine relationships between educational indicators.
- Develop an Educational Issue Index.
- Classify educational issue priority levels.
- Implement multiple machine learning algorithms.
- Develop an Artificial Neural Network.
- Implement Artificial Immune System optimisation.
- Implement Particle Swarm Optimisation.
- Perform intelligent feature selection.
- Optimise Random Forest hyperparameters.
- Compare baseline, AIS, and PSO performance.
- Generate automated analytical reports.
- Support data-driven educational decision-making.
- Visualise educational patterns and model performance.

---

## 3. Problem Statement

Educational institutions across different states and union territories face challenges related to infrastructure, financial resources, teacher availability, student participation, and academic achievement.

Traditional educational governance analysis often relies on manual examination of statistical records, making it difficult to identify relationships between educational indicators and systematically assess reported challenges.

This project proposes an AI-based analytical framework that transforms educational governance records into structured information, derives educational issue priority categories, and evaluates machine learning models for predicting those categories.

Nature-inspired optimisation algorithms are incorporated to investigate suitable feature subsets and model configurations.

---

## 4. Dataset Description

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset Name | School Governance and Educational Meeting Issues |
| File Name | 6_3_meetings_issues.xls |
| File Format | Microsoft Excel (.xls) |
| Domain | Education and School Governance |
| Geographic Coverage | States and Union Territories represented in the dataset |
| Data Type | Structured Tabular Data |
| Analysis Type | Educational Issue Analysis |
| Machine Learning Task | Multiclass or Binary Classification |
| Optimisation Techniques | AIS and PSO |

### Educational Indicators

| Feature | Description |
|---|---|
| States/UT | State or Union Territory name |
| Community Participation | Community participation-related matters |
| Availability of Books | Issues concerning educational learning materials |
| Student Absenteeism | Matters related to student absence |
| Financial Issues | Financial and funding-related matters |
| Infrastructure Matters | School infrastructure-related issues |
| Teacher Shortage/Absenteeism | Teacher availability and attendance-related issues |
| Student Achievement | Matters concerning student academic achievement |

### Target Variable

The system constructs an Educational Issue Index using selected educational indicators.

Based on the distribution of the index, observations are assigned educational issue priority categories.

| Class | Priority | Description |
|---|---|---|
| 0 | Low | Relatively lower derived issue index |
| 1 | Medium | Moderate derived issue index |
| 2 | High | Relatively higher derived issue index |

Depending on the available observations and class distribution, the implementation may adapt to binary classification.

These categories are computationally derived labels rather than independently verified assessments of educational quality.

---

## 5. Key Features

### Intelligent Educational Analytics

- Automated educational dataset processing.
- State-wise educational issue analysis.
- Educational indicator correlation analysis.
- Educational Issue Index generation.
- Educational priority classification.
- State-level analytical reporting.

### Machine Learning

- Random Forest Classification.
- Decision Tree Classification.
- Extra Trees Classification.
- Gradient Boosting Classification.
- Support Vector Machine.
- Logistic Regression.
- K-Nearest Neighbours.
- Artificial Neural Network.

### Artificial Immune System

- Antibody population initialisation.
- Affinity-based evaluation.
- Clonal selection.
- Somatic hypermutation.
- Affinity maturation.
- Feature selection.
- Hyperparameter optimisation.

### Particle Swarm Optimisation

- Particle population initialisation.
- Personal best position tracking.
- Global best position tracking.
- Adaptive inertia weight.
- Velocity and position updates.
- Intelligent feature selection.
- Random Forest parameter optimisation.

### Automated Reporting

- Accuracy graphs.
- Correlation heatmaps.
- Algorithm comparison graphs.
- Prediction graphs.
- Confusion matrices.
- Feature importance graphs.
- Optimisation convergence graphs.
- CSV-based analytical reports.
- JSON and YAML configurations.
- Trained model export.

---

## 6. System Architecture

```mermaid
flowchart TD

    A[Educational Governance Dataset] --> B[Data Collection]

    B --> C[Data Preprocessing]

    C --> D[Missing Value Handling]

    D --> E[Feature Engineering]

    E --> F[Educational Issue Index]

    F --> G[Priority Classification]

    G --> H[Training and Testing Split]

    H --> I[Baseline Machine Learning]

    H --> J[Artificial Immune System]

    H --> K[Particle Swarm Optimisation]

    J --> L[AIS Feature Selection]

    K --> M[PSO Feature Selection]

    L --> N[AIS Optimised Models]

    M --> O[PSO Optimised Models]

    I --> P[Performance Evaluation]

    N --> P

    O --> P

    P --> Q[Results and Predictions]

    Q --> R[Graphs and Visualisations]

    Q --> S[Model Export]

    S --> T[H5 PKL JSON YAML]
```

---

## 7. Project Workflow

```text
Educational Governance Dataset
              |
              v
       Data Collection
              |
              v
      Data Preprocessing
              |
              v
       Data Cleaning
              |
              v
      Feature Engineering
              |
              v
     Educational Issue Index
              |
              v
     Priority Classification
              |
              v
      Train-Test Splitting
              |
      +-------+-------+
      |       |       |
      v       v       v
   Baseline  AIS     PSO
      |       |       |
      |    Feature  Feature
      |   Selection Selection
      |       |       |
      +-------+-------+
              |
              v
       Model Training
              |
              v
      Model Evaluation
              |
              v
    Results and Predictions
              |
              v
     Graphs and Reports
              |
              v
       Model Deployment
```

---

## 8. Data Preprocessing

The preprocessing pipeline prepares the educational dataset for machine learning.

### Preprocessing Operations

1. Load the original Excel dataset.
2. Detect relevant worksheet headers.
3. Remove empty rows and columns.
4. Standardise column names.
5. Convert numerical values into suitable data types.
6. Identify educational indicators.
7. Remove duplicate observations.
8. Exclude identifiable aggregate and non-data records.
9. Handle missing values.
10. Construct state-level observations.
11. Generate the Educational Issue Index.
12. Assign educational priority labels.
13. Split observations into training and testing sets.
14. Apply feature scaling.
15. Prepare data for machine learning and optimisation.

### Standardisation

StandardScaler is used to standardise numerical input features.

```math
z = \frac{x-\mu}{\sigma}
```

Where:

- x = Original feature value
- μ = Training feature mean
- σ = Training feature standard deviation
- z = Standardised feature value

### Min-Max Normalisation

Selected target indicators are normalised using:

```math
x' = \frac{x-x_{\min}}{x_{\max}-x_{\min}}
```

The normalisation parameters are obtained from training observations.

---

## 9. Educational Issue Index

The Educational Issue Index (EII) is a derived analytical indicator used to summarise selected educational meeting issues.

```math
EII_i = \frac{100}{m}\sum_{j=1}^{m}z_{ij}
```

Where:

- EIIᵢ = Educational Issue Index for observation i
- m = Number of selected target indicators
- zᵢⱼ = Normalised value of indicator j

The resulting index is represented on a scale from 0 to 100.

### Priority Classification

```text
Educational Issue Index
          |
          v
 Training-Based Thresholds
          |
   +------+------+ 
   |      |      |
   v      v      v
  Low   Medium  High
```

The priority categories are derived using training-based thresholds.

A higher index represents a higher combined value of the selected reported issue indicators. It does not necessarily indicate poorer educational outcomes.

---

## 10. Machine Learning Algorithms

### 10.1 Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to generate classification predictions.

Advantages:

- Supports nonlinear relationships.
- Provides feature importance scores.
- Handles multiple numerical indicators.
- Reduces dependence on a single decision tree.

### 10.2 Decision Tree Classifier

Decision Tree creates hierarchical decision rules based on educational input features.

Advantages:

- Interpretable classification structure.
- Simple decision-making rules.
- Supports nonlinear classification.

### 10.3 Extra Trees Classifier

Extra Trees uses multiple randomised decision trees to investigate diverse decision boundaries.

Advantages:

- Randomised feature splitting.
- Ensemble-based classification.
- Feature importance estimation.

### 10.4 Gradient Boosting Classifier

Gradient Boosting sequentially combines weak learners to improve predictive performance.

Advantages:

- Models complex feature relationships.
- Supports iterative error reduction.
- Provides flexible classification.

### 10.5 Support Vector Machine

Support Vector Machine identifies decision boundaries that separate educational priority categories.

Advantages:

- Suitable for relatively small datasets.
- Supports nonlinear kernels.
- Effective in multidimensional feature spaces.

### 10.6 Logistic Regression

Logistic Regression estimates class probabilities using a statistical classification model.

Advantages:

- Computationally efficient.
- Interpretable baseline algorithm.
- Supports multiclass classification.

### 10.7 K-Nearest Neighbours

KNN classifies observations based on similarities with neighbouring training observations.

Advantages:

- Simple classification approach.
- Non-parametric learning.
- Supports similarity-based analysis.

---

## 11. Artificial Neural Network

The Artificial Neural Network learns relationships between educational input indicators and derived priority categories.

### ANN Architecture

```text
Input Layer
     |
     v
Dense Layer - 32 Neurons
Activation: ReLU
     |
     v
Dropout Layer
     |
     v
Dense Layer - 16 Neurons
Activation: ReLU
     |
     v
Dropout Layer
     |
     v
Dense Layer - 8 Neurons
Activation: ReLU
     |
     v
Output Layer
Activation: Softmax
     |
     v
Educational Priority Prediction
```

### ANN Configuration

| Parameter | Configuration |
|---|---|
| Framework | TensorFlow/Keras |
| Hidden Layer 1 | 32 Neurons |
| Hidden Layer 2 | 16 Neurons |
| Hidden Layer 3 | 8 Neurons |
| Hidden Activation | ReLU |
| Output Activation | Softmax |
| Optimiser | Adam |
| Learning Rate | 0.001 |
| Loss Function | Sparse Categorical Crossentropy |
| Epochs | 100 |
| Batch Size | Adaptive, up to 4 |
| Evaluation Metric | Accuracy |
| Model Format | H5 |

### ReLU Activation

```math
ReLU(x)=\max(0,x)
```

### Softmax Activation

```math
P(y=i)=\frac{e^{z_i}}{\sum_{j=1}^{C}e^{z_j}}
```

Where C represents the number of output classes.

### Cross-Entropy Loss

```math
L=-\frac{1}{N}\sum_{i=1}^{N}\sum_{j=1}^{C}y_{ij}\log(\hat{y}_{ij})
```

The ANN is included as an experimental deep learning component. Its performance may be limited by the small number of state-level observations.

---

## 12. Artificial Immune System Optimisation

Artificial Immune System (AIS) is a nature-inspired computational optimisation technique based on mechanisms of the biological immune system.

The project implements the Clonal Selection Algorithm (CLONALG) to optimise feature subsets and Random Forest hyperparameters.

### AIS Workflow

```mermaid
flowchart TD

    A[Initialise Antibody Population] --> B[Evaluate Antibody Affinity]

    B --> C[Select High-Affinity Antibodies]

    C --> D[Generate Clones]

    D --> E[Somatic Hypermutation]

    E --> F[Evaluate Mutated Antibodies]

    F --> G[Affinity Maturation]

    G --> H[Population Diversity Maintenance]

    H --> I{Maximum Generations Reached?}

    I -->|No| B

    I -->|Yes| J[Best Antibody]

    J --> K[Optimal Feature Subset]

    J --> L[Optimised Random Forest Parameters]

    K --> M[Model Training]

    L --> M

    M --> N[Evaluation and Results]
```

### AIS Fitness Function

```math
F(A)=F1_{CV}(A)-\lambda\frac{N_s}{N_t}
```

Where:

- A = Candidate antibody
- F1CV = Cross-validation macro F1 score
- λ = Feature selection penalty
- Ns = Number of selected features
- Nt = Total available features

### AIS Configuration

| Parameter | Value |
|---|---:|
| Population Size | 15 |
| Generations | 20 |
| Elite Antibodies | 5 |
| Base Clones per Elite | 3 |
| Base Mutation Rate | 0.15 |
| Feature Penalty | 0.02 |
| Random Replacements | 3 |
| Random Seed | 42 |

### AIS Optimisation Targets

- Educational feature selection.
- Random Forest number of estimators.
- Maximum tree depth.
- Minimum samples split.
- Minimum samples leaf.
- Cross-validation macro F1.
- Feature subset compactness.

### AIS Advantages

- Explores alternative feature combinations.
- Supports adaptive mutation.
- Maintains population diversity.
- Investigates suitable model parameters.
- Penalises unnecessarily large feature subsets.

---

## 13. Particle Swarm Optimisation

Particle Swarm Optimisation (PSO) is a population-based optimisation algorithm inspired by the collective movement of bird flocks and fish schools.

Each particle represents a candidate combination of educational features and Random Forest hyperparameters.

### PSO Workflow

```mermaid
flowchart TD

    A[Initialise Particle Swarm] --> B[Initialise Positions and Velocities]

    B --> C[Evaluate Particle Fitness]

    C --> D[Update Personal Best]

    D --> E[Update Global Best]

    E --> F[Update Inertia Weight]

    F --> G[Update Particle Velocity]

    G --> H[Update Particle Position]

    H --> I{Maximum Iterations Reached?}

    I -->|No| C

    I -->|Yes| J[Global Best Particle]

    J --> K[Selected Educational Features]

    J --> L[Optimised Hyperparameters]

    K --> M[Model Training]

    L --> M

    M --> N[Evaluation and Predictions]
```

### Velocity Update Equation

```math
v_i^{t+1}=wv_i^t+c_1r_1(p_i-x_i^t)+c_2r_2(g-x_i^t)
```

### Position Update Equation

```math
x_i^{t+1}=x_i^t+v_i^{t+1}
```

Where:

- v = Particle velocity
- x = Particle position
- w = Inertia weight
- c₁ = Cognitive coefficient
- c₂ = Social coefficient
- r₁ and r₂ = Random values
- p = Personal best position
- g = Global best position
- t = Current iteration

### Adaptive Inertia Weight

```math
w(t)=w_{\max}-\frac{(w_{\max}-w_{\min})t}{T-1}
```

### PSO Fitness Function

```math
F(P)=F1_{CV}(P)-\lambda\frac{N_s}{N_t}
```

### PSO Configuration

| Parameter | Value |
|---|---:|
| Swarm Size | 20 |
| Iterations | 30 |
| Maximum Inertia Weight | 0.9 |
| Minimum Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.5 |
| Social Coefficient | 1.5 |
| Maximum Velocity | 0.25 |
| Feature Penalty | 0.02 |
| Random Seed | 42 |

### PSO Advantages

- Population-based search.
- Personal and global best tracking.
- Adaptive exploration and exploitation.
- Feature subset optimisation.
- Hyperparameter optimisation.
- Convergence monitoring.

---

## 14. Model Evaluation Metrics

The system evaluates classification models using multiple performance metrics.

### Accuracy

```math
Accuracy=\frac{Correct\ Predictions}{Total\ Predictions}
```

### Precision

```math
Precision=\frac{TP}{TP+FP}
```

### Recall

```math
Recall=\frac{TP}{TP+FN}
```

### F1 Score

```math
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
```

### Macro F1 Score

```math
MacroF1=\frac{1}{C}\sum_{i=1}^{C}F1_i
```

Where:

- TP = True Positive
- FP = False Positive
- FN = False Negative
- TN = True Negative
- C = Number of classes

Macro-averaged precision, recall, and F1 give equal importance to each class.

### Confusion Matrix

A confusion matrix compares actual derived educational priority labels with predicted labels.

It helps identify:

- Correct classifications.
- Incorrect classifications.
- Class-specific prediction errors.
- Misclassification patterns.

---

## 15. Results and Visualisation

The system generates graphical representations of model performance and educational issue patterns.

### Model Accuracy Visualisation

<p align="center">
  <img src="accuracy_graph.png" alt="School Governance and Educational Issue Classification Accuracy Graph" width="900">
</p>

<p align="center">
  <b>Figure 1: Accuracy Comparison of Machine Learning and Deep Learning Models</b>
</p>

The accuracy graph presents the measured classification accuracy of the evaluated algorithms on the testing dataset.

It provides a visual comparison of baseline model performance and helps examine the effectiveness of different classification techniques.

Actual numerical results are generated during model execution and stored in the corresponding CSV files.

### Available Visualisations

| Visualisation | Output File |
|---|---|
| Baseline Accuracy | accuracy_graph.png |
| Correlation Heatmap | heatmap.png |
| Algorithm Comparison | comparison_graph.png |
| Results Graph | results_graph.png |
| Prediction Graph | prediction_graph.png |
| AIS Accuracy | ais_accuracy_graph.png |
| AIS Correlation Heatmap | ais_heatmap.png |
| AIS Comparison | ais_comparison_graph.png |
| AIS Convergence | ais_convergence_graph.png |
| AIS Prediction Graph | ais_prediction_graph.png |
| AIS Feature Importance | ais_feature_importance.png |
| PSO Accuracy | pso_accuracy_graph.png |
| PSO Correlation Heatmap | pso_heatmap.png |
| PSO Comparison | pso_comparison_graph.png |
| PSO Convergence | pso_convergence_graph.png |
| PSO Prediction Graph | pso_prediction_graph.png |
| PSO Feature Importance | pso_feature_importance.png |
| PSO Inertia Graph | pso_inertia_graph.png |
| Combined Comparison | pso_baseline_ais_comparison_graph.png |

---

## 16. Baseline vs AIS vs PSO

| Parameter | Baseline ML | AIS | PSO |
|---|---|---|---|
| Machine Learning | Yes | Yes | Yes |
| Deep Learning | Yes | Yes | Yes |
| Feature Selection | Initial Features | Clonal Selection | Swarm-Based Selection |
| Hyperparameter Optimisation | Predefined | Yes | Yes |
| Population-Based Search | No | Yes | Yes |
| Adaptive Mutation | No | Yes | No |
| Velocity Updates | No | No | Yes |
| Personal Best Tracking | No | No | Yes |
| Global Best Tracking | No | Best Antibody | Best Particle |
| Convergence Analysis | No | Yes | Yes |
| Feature Penalty | No | Yes | Yes |
| Model Export | Yes | Yes | Yes |
| Automated Reports | Yes | Yes | Yes |
| Output Prefix | None | ais_ | pso_ |

AIS and PSO are evaluated using the same baseline training and testing split when compatible saved configurations are available.

Optimisation does not guarantee an improvement in held-out test accuracy.

---

## 17. Technologies Used

### Programming Language

- Python

### Machine Learning

- Scikit-learn
- TensorFlow
- Keras

### Data Processing

- Pandas
- NumPy
- XLRD
- OpenPyXL

### Data Visualisation

- Matplotlib
- Seaborn

### Model Serialisation

- Joblib
- Pickle-compatible model packages
- HDF5
- H5Py

### Configuration Management

- JSON
- YAML
- PyYAML

### Development Environment

- Jupyter Notebook
- Visual Studio Code
- Anaconda
- Git
- GitHub

---

## 18. Project Directory Structure

```text
School-Governance-and-Educational-Issue-Analysis-System/
│
├── 6_3_meetings_issues.xls
│
├── README.md
│
├── model.h5
├── model.pkl
├── config.yaml
├── config.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── results.csv
├── results_graph.png
├── predictions.csv
├── prediction_graph.png
│
├── ais_model.h5
├── ais_model.pkl
├── ais_config.yaml
├── ais_config.json
│
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_results.csv
├── ais_results_graph.png
├── ais_predictions.csv
├── ais_prediction_graph.png
├── ais_convergence_graph.png
├── ais_confusion_matrix.png
├── ais_feature_importance.png
├── ais_selected_features.csv
├── ais_training_accuracy.png
├── ais_training_loss.png
├── ais_state_priority_graph.png
├── ais_optimization_history.csv
├── ais_prediction_status_graph.png
├── ais_classification_report.txt
├── ais_baseline_comparison.csv
├── ais_baseline_comparison_graph.png
│
├── pso_model.h5
├── pso_model.pkl
├── pso_config.yaml
├── pso_config.json
│
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results.csv
├── pso_results_graph.png
├── pso_predictions.csv
├── pso_prediction_graph.png
├── pso_convergence_graph.png
├── pso_confusion_matrix.png
├── pso_ann_confusion_matrix.png
├── pso_inertia_graph.png
├── pso_feature_selection_graph.png
├── pso_feature_importance.png
├── pso_feature_importance.csv
├── pso_selected_features.csv
├── pso_training_accuracy.png
├── pso_training_loss.png
├── pso_training_history.csv
├── pso_state_priority_graph.png
├── pso_state_priority_results.csv
├── pso_optimization_history.csv
├── pso_prediction_status_graph.png
├── pso_classification_report.txt
├── pso_baseline_ais_comparison.csv
└── pso_baseline_ais_comparison_graph.png
```

The directory represents the expected generated outputs. Some comparison files are conditional on the availability of compatible baseline and AIS results.

---

## 19. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/School-Governance-and-Educational-Issue-Analysis-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd School-Governance-and-Educational-Issue-Analysis-System
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn joblib h5py pyyaml xlrd openpyxl jupyter
```

Alternatively, install dependencies directly from Jupyter Notebook:

```python
%pip install pandas numpy scikit-learn tensorflow matplotlib seaborn joblib h5py pyyaml xlrd openpyxl
```

### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 20. Project Execution

### Step 1: Configure the Dataset Path

```python
from pathlib import Path

BASE_DIR = Path(
    r"C:\Users\sagni\Downloads\School Governance and Educational Issue Analysis System"
)

DATASET_PATH = BASE_DIR / "6_3_meetings_issues.xls"
```

Update the directory according to your local environment.

### Step 2: Execute Baseline Training

Run the baseline machine learning and ANN training implementation.

Expected model files:

```text
model.h5
model.pkl
config.yaml
config.json
```

### Step 3: Generate Baseline Visualisations

Execute the results and visualisation implementation.

Expected outputs:

```text
accuracy_graph.png
heatmap.png
comparison_graph.png
results.csv
results_graph.png
predictions.csv
prediction_graph.png
```

### Step 4: Execute AIS Optimisation

Run the Artificial Immune System implementation.

The system loads the original dataset and baseline model configuration before performing AIS-based optimisation.

All generated AIS files use the prefix:

```text
ais_
```

### Step 5: Execute PSO Optimisation

Run the Particle Swarm Optimisation implementation.

The system performs swarm-based feature selection and Random Forest hyperparameter optimisation.

All generated PSO files use the prefix:

```text
pso_
```

### Step 6: Compare Results

Compare the generated evaluation reports:

```text
results.csv
ais_results.csv
pso_results.csv
```

The PSO implementation can additionally generate a combined comparison when compatible baseline and AIS results are available.

---

## 21. Loading Saved Models

### Load Baseline Machine Learning Model

```python
import joblib

package = joblib.load("model.pkl")

model = package["model"]

print("Model loaded successfully")
print("Required features:", package["feature_columns"])
```

### Load AIS Model

```python
import joblib

ais_package = joblib.load("ais_model.pkl")

ais_model = ais_package["model"]

print("AIS model loaded successfully")
print("Selected features:", ais_package["feature_columns"])
```

### Load PSO Model

```python
import joblib

pso_package = joblib.load("pso_model.pkl")

pso_model = pso_package["model"]

print("PSO model loaded successfully")
print("Selected features:", pso_package["feature_columns"])
```

Only load PKL files from trusted sources.

### Load Deep Learning Models

```python
from tensorflow.keras.models import load_model

baseline_ann = load_model("model.h5", compile=False)

ais_ann = load_model("ais_model.h5", compile=False)

pso_ann = load_model("pso_model.h5", compile=False)

print("All ANN models loaded successfully")
```

### Load JSON Configuration

```python
import json

with open("config.json", "r", encoding="utf-8") as file:
    config = json.load(file)

print(config)
```

### Load YAML Configuration

```python
import yaml

with open("config.yaml", "r", encoding="utf-8") as file:
    config = yaml.safe_load(file)

print(config)
```

---

## 22. Making Predictions

The following example demonstrates how to generate a prediction using an existing educational dataset row containing the required input features.

```python
import joblib

package = joblib.load("pso_model.pkl")

model = package["model"]

feature_columns = package["feature_columns"]

class_mapping = package["class_mapping"]

def predict_educational_priority(input_data):

    missing_columns = [
        col for col in feature_columns
        if col not in input_data.columns
    ]

    if missing_columns:
        raise ValueError(
            f"Missing input features: {missing_columns}"
        )

    features = input_data[feature_columns]

    prediction = model.predict(features)

    labels = [
        class_mapping[int(value)]
        for value in prediction
    ]

    return labels
```

The input must contain the same feature names and measurement units used during training.

### ANN Prediction

```python
import numpy as np
import joblib

from tensorflow.keras.models import load_model

package = joblib.load("pso_model.pkl")

ann_model = load_model(
    "pso_model.h5",
    compile=False
)

preprocessor = package["ann_preprocessor"]

feature_columns = package["feature_columns"]

class_mapping = package["class_mapping"]

def predict_using_ann(input_data):

    features = input_data[feature_columns]

    processed_data = preprocessor.transform(features)

    probabilities = ann_model.predict(
        processed_data,
        verbose=0
    )

    predictions = np.argmax(
        probabilities,
        axis=1
    )

    return [
        class_mapping[int(value)]
        for value in predictions
    ]
```

---

## 23. Results CSV Structure

The generated results CSV files contain model evaluation metrics.

| Column | Description |
|---|---|
| Model | Machine learning algorithm name |
| Accuracy | Classification accuracy |
| Precision | Macro-averaged precision |
| Recall | Macro-averaged recall |
| F1 Score | Macro-averaged F1 score |
| CV F1 Score | Training cross-validation F1 score, when available |

### Load and Display Results

```python
import pandas as pd

baseline_results = pd.read_csv("results.csv")

ais_results = pd.read_csv("ais_results.csv")

pso_results = pd.read_csv("pso_results.csv")

print("BASELINE RESULTS")
print(baseline_results)

print("\nAIS RESULTS")
print(ais_results)

print("\nPSO RESULTS")
print(pso_results)
```

---

## 24. Prediction CSV Structure

The generated prediction reports contain actual and predicted educational priority categories.

| Column | Description |
|---|---|
| State | State or Union Territory |
| Educational_Issue_Index | Derived educational issue score |
| Actual_Class | Actual derived class identifier |
| Predicted_Class | Model-predicted class identifier |
| Actual_Priority | Actual derived priority category |
| Predicted_Priority | Predicted priority category |
| ANN_Predicted_Class | ANN-predicted class identifier |
| ANN_Predicted_Priority | ANN-predicted priority category |
| Prediction_Status | Correct or Incorrect |
| Selected_Model | Primary classification model |

Additional model-specific predictions and estimated probabilities may be included.

---

## 25. Feature Importance Analysis

The Random Forest model generates feature importance values to investigate the contribution of selected educational indicators to classification decisions.

```math
Importance_j=\frac{\Delta I_j}{\sum_{k=1}^{m}\Delta I_k}
```

Where:

- ΔIⱼ = Total weighted impurity reduction attributed to feature j
- m = Number of input features

Feature importance analysis can help investigate:

- Influential educational indicators.
- Relationships between input features and predictions.
- AIS-selected educational features.
- PSO-selected educational features.
- Potentially redundant input variables.

Feature importance indicates predictive contribution rather than causation.

---

## 26. Optimisation Convergence Analysis

AIS and PSO generate optimisation history files that record fitness values across generations or iterations.

### AIS Convergence Data

```text
ais_optimization_history.csv
ais_convergence_graph.png
```

### PSO Convergence Data

```text
pso_optimization_history.csv
pso_convergence_graph.png
pso_inertia_graph.png
```

Convergence analysis helps examine:

- Best fitness progression.
- Average population fitness.
- Selected feature count.
- Cross-validation F1 progression.
- Optimisation stability.
- Swarm or antibody search behaviour.

---

## 27. Applications

The proposed system can be explored for applications in:

- Educational data analytics.
- School governance monitoring.
- School Management Committee analysis.
- Village Education Committee analysis.
- Educational issue prioritisation.
- Teacher availability analysis.
- Student absenteeism analysis.
- Educational infrastructure analysis.
- Educational resource planning.
- Community participation analysis.
- Academic research.
- Educational policy research.
- Decision-support system development.
- Nature-inspired optimisation research.

---

## 28. Advantages

- Automated educational data processing.
- Multiple machine learning algorithms.
- Experimental deep learning integration.
- Nature-inspired feature selection.
- Hyperparameter optimisation.
- Reproducible model configurations.
- State-wise analytical reporting.
- Automated graph generation.
- Structured prediction reports.
- Exportable trained models.
- Comparative optimisation analysis.
- Extensible research architecture.

---

## 29. Limitations

- The dataset contains a limited number of state-level observations.
- Small testing sets can produce unstable accuracy estimates.
- Educational priority labels are derived from selected indicators.
- The labels are not independently validated educational outcomes.
- Reported meeting issues may reflect reporting practices as well as underlying challenges.
- Feature importance does not establish causal relationships.
- ANN models may overfit small datasets.
- Repeated optimisation using the same cross-validation folds may produce optimistic fitness estimates.
- AIS and PSO do not guarantee improved test performance.
- Estimated prediction probabilities are not necessarily calibrated.
- The dataset does not establish future educational trends without suitable historical observations.
- Reliable policy decisions require additional data and domain expert validation.

---

## 30. Future Enhancements

The system can be extended through:

- Integration with larger educational datasets.
- Multi-year educational governance analysis.
- District-level educational issue classification.
- School-level educational monitoring.
- Educational time-series forecasting.
- Explainable AI using SHAP and LIME.
- XGBoost and LightGBM integration.
- Genetic Algorithm optimisation.
- Ant Colony Optimisation.
- Grey Wolf Optimisation.
- Hybrid AIS-PSO optimisation.
- Multi-objective optimisation.
- Nested cross-validation.
- Probability calibration.
- Interactive Streamlit dashboards.
- Flask or FastAPI integration.
- REST API-based prediction services.
- Cloud-based educational analytics.
- Geographic Information System integration.
- Automated educational recommendation systems.

---

## 31. Research Contributions

The project investigates the following research directions:

1. AI-based analysis of school governance meeting issues.

2. Construction of a derived Educational Issue Index.

3. Educational priority classification using multiple machine learning algorithms.

4. Experimental integration of Artificial Neural Networks.

5. AIS-based educational feature selection.

6. PSO-based educational feature selection.

7. Nature-inspired Random Forest hyperparameter optimisation.

8. Comparative analysis of baseline and optimised models.

9. Automated generation of analytical reports and visualisations.

10. Reproducible model and configuration export.

---

## 32. Research Methodology

The experimental methodology follows a structured analytical process.

```text
Problem Identification
          |
          v
Dataset Collection
          |
          v
Exploratory Data Analysis
          |
          v
Data Preprocessing
          |
          v
Feature Engineering
          |
          v
Baseline Model Development
          |
          v
AIS-Based Optimisation
          |
          v
PSO-Based Optimisation
          |
          v
Comparative Evaluation
          |
          v
Results and Interpretation
          |
          v
Research Documentation
```

The methodology is intended to investigate the effectiveness of machine learning and nature-inspired optimisation for educational governance analytics.

---

## 33. Reproducibility

The project uses controlled experimental settings wherever supported.

| Parameter | Value |
|---|---|
| Random Seed | 42 |
| Feature Scaling | StandardScaler |
| Missing Value Handling | Median Imputation |
| Optimisation Metric | Macro F1 |
| Cross-Validation | Adaptive Stratified K-Fold |
| Feature Penalty | 0.02 |
| ANN Epochs | 100 |
| AIS Generations | 20 |
| PSO Iterations | 30 |
| Graph Resolution | 300 DPI |

Baseline, AIS, and PSO comparisons should use identical data preparation, target definitions, and held-out testing observations.

Exact results may vary depending on library versions, hardware, dataset cleaning, and model execution settings.

---

## 34. Ethical Considerations

This project is intended for educational analytics and research purposes.

The system should not be used as the sole basis for:

- Ranking educational institutions.
- Evaluating individual teachers.
- Evaluating individual students.
- Allocating or withdrawing educational funding.
- Making high-impact administrative decisions.

Educational governance involves complex social, economic, and institutional factors that cannot be fully represented by a small set of numerical indicators.

Human oversight, independent validation, and contextual interpretation are essential.

---

## 35. References

1. Breiman, L. (2001). Random Forests. Machine Learning, 45, 5–32.

2. Kennedy, J., and Eberhart, R. (1995). Particle Swarm Optimization. Proceedings of the IEEE International Conference on Neural Networks.

3. De Castro, L. N., and Von Zuben, F. J. (2002). Learning and Optimization Using the Clonal Selection Principle. IEEE Transactions on Evolutionary Computation, 6(3), 239–251.

4. Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 2825–2830.

5. Kingma, D. P., and Ba, J. (2015). Adam: A Method for Stochastic Optimization. International Conference on Learning Representations.

6. TensorFlow Documentation:
   https://www.tensorflow.org/

7. Scikit-learn Documentation:
   https://scikit-learn.org/

8. Pandas Documentation:
   https://pandas.pydata.org/

9. NumPy Documentation:
   https://numpy.org/

10. Matplotlib Documentation:
    https://matplotlib.org/

11. Seaborn Documentation:
    https://seaborn.pydata.org/

---

## 36. Author

### Sagnik Patra

**Assistant Professor**

Department of Computer Science and Engineering

KIET Group of Institutions

Ghaziabad, Delhi NCR, Uttar Pradesh, India

### Research Interests

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Data Science
- Educational Analytics
- Artificial Immune Systems
- Particle Swarm Optimisation
- Nature-Inspired Computing
- Predictive Intelligence
- Intelligent Decision Support Systems

---

## 37. Conclusion

The AI-Based School Governance and Educational Issue Analysis System presents an integrated framework for analysing educational governance records using machine learning, deep learning, and nature-inspired optimisation algorithms.

The framework processes educational indicators, constructs a derived Educational Issue Index, and investigates the classification of educational priority categories through multiple predictive models.

Artificial Immune System and Particle Swarm Optimisation extend the baseline framework by introducing intelligent feature selection and Random Forest hyperparameter optimisation.

The system generates trained models, configuration files, evaluation reports, prediction records, and graphical visualisations to support reproducible educational analytics research.

Although further validation using larger and independently labelled datasets is necessary, the project provides an extensible foundation for AI-driven educational governance analysis.

---

## 38. Acknowledgements

Acknowledgement is extended to the educational data providers, open-source software communities, researchers, and developers whose resources and contributions support the development of this project.

---

## 39. Licence

This project is intended for academic, educational, and research purposes.

A formal software licence should be added by the repository owner before redistribution or commercial use.

The original dataset remains subject to its respective ownership and usage conditions.

---

## 40. Project Status

- [x] Dataset preprocessing implementation
- [x] Educational Issue Index implementation
- [x] Baseline machine learning implementation
- [x] Artificial Neural Network implementation
- [x] Artificial Immune System implementation
- [x] Particle Swarm Optimisation implementation
- [x] Feature selection implementation
- [x] Hyperparameter optimisation implementation
- [x] Model export implementation
- [x] Results generation implementation
- [x] Prediction generation implementation
- [x] Graph generation implementation
- [x] JSON and YAML configuration implementation
- [x] Comparative analysis implementation
- [ ] Independent experimental validation
- [ ] Interactive dashboard deployment
- [ ] REST API integration
- [ ] Real-time educational monitoring
- [ ] Large-scale dataset integration

---

<p align="center">
  <b>AI-Based School Governance and Educational Issue Analysis System</b>
</p>

<p align="center">
  Artificial Intelligence | Machine Learning | Deep Learning
</p>

<p align="center">
  Artificial Immune System | Particle Swarm Optimisation
</p>

<p align="center">
  Developed by Sagnik Patra
</p>

<p align="center">
  Empowering Educational Analytics Through Artificial Intelligence
</p>

---

⭐ If you find this project useful, consider starring the repository.
