# Lab 08 – Open Ended Lab: Machine Learning

## Project Overview
This repository contains the practical implementation and theoretical study of **Machine Learning concepts using Python**. The purpose of this lab is to understand fundamental machine learning algorithms, implement classification and regression models, and evaluate their performance using real datasets.

All practical tasks were implemented using **Python in Visual Studio Code (VS Code)** on Windows.

## Objectives
- Understand the basic concepts of Machine Learning and Deep Learning.
- Learn the difference between supervised and unsupervised learning.
- Understand classification and regression techniques.
- Implement K-Nearest Neighbors (KNN) and Support Vector Machine (SVM).
- Work with the Iris dataset.
- Compare different K values in KNN.
- Understand Euclidean and Manhattan distance metrics.
- Explore the importance of feature scaling.
- Evaluate machine learning models using accuracy, classification reports, and confusion matrices.

## Technologies and Tools Used
- Python
- Visual Studio Code
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Project Structure

```text
Lab-08-Machine-Learning/
│
├── README.md
├── example_knn_iris.py
├── practice1_fruit.py
├── practice2_student.py
├── task1_svm.py
├── task2_iris.py
├── task3_k_values.py
├── task4_regression.py
├── task5_distance_scaling.py
│
└── Screenshots/
```

## Theoretical Concepts

The theoretical section covers the following topics:

1. Difference between Supervised and Unsupervised Learning.
2. Difference between Classification and Regression.
3. Difference between Machine Learning and Deep Learning.
4. Difference between Keras and TensorFlow.

## Practical Tasks

### Task 01 – Support Vector Machine (SVM)
Implemented an SVM classification model to classify data into different categories. The model uses feature scaling and evaluates its performance using classification metrics.

### Task 02 – Iris Dataset Classification Using KNN
Loaded the Iris dataset and applied the K-Nearest Neighbors algorithm with K=3. The dataset was divided into training and testing sets using an 80/20 split. StandardScaler was used for feature scaling.

### Task 03 – Comparison of Different K Values
Compared KNN model performance using K values of 1, 3, 5, and 7. Accuracy was calculated for each value, and a graph was generated to visualize the comparison.

### Task 04 – KNN Regression
Implemented KNN regression using house size and price data. The model was trained using K=3 and K=5 to predict house prices and compare their results.

### Task 05 – Distance Metrics and Feature Scaling
Compared Euclidean and Manhattan distance metrics using the Iris dataset. Both scaled and unscaled data were tested to understand the effect of feature scaling on KNN performance.

## Solved Examples and Practice Tasks

Additional exercises were implemented to strengthen understanding of KNN:

- **KNN Iris Example:** Applied KNN classification to the Iris dataset.
- **Practice 01 – Fruit Classification:** Used fruit weight and texture as input features to predict fruit categories.
- **Practice 02 – Student Result Prediction:** Used study hours and attendance to predict student results.

## How to Run This Project

### Step 1 – Install Python
Install Python on your Windows computer.

### Step 2 – Install Required Libraries

Open the VS Code terminal and execute:

```bash
python -m pip install numpy pandas scikit-learn matplotlib
```

### Step 3 – Open the Project
Open the `Lab-08-Machine-Learning` folder in Visual Studio Code.

### Step 4 – Run a Python File

For example:

```bash
python task1_svm.py
```

Replace the filename with the Python file you want to execute.

## Results and Learning Outcomes

Through this lab, I gained practical experience in:

- Building machine learning classification models.
- Implementing regression algorithms.
- Loading and preparing datasets.
- Training and testing machine learning models.
- Applying feature scaling.
- Comparing distance metrics and K values.
- Evaluating model performance.
- Working with Python libraries in Visual Studio Code.

## Screenshots

Screenshots of the practical implementations and program outputs are included in the `Screenshots` folder as evidence of the completed work.

## Conclusion

This Open Ended Lab provided practical knowledge of fundamental Machine Learning techniques using Python. By implementing SVM, KNN classification, KNN regression, and different distance metrics, I developed a better understanding of how machine learning algorithms process data and make predictions.

The lab also improved my programming, problem-solving, and practical implementation skills using Visual Studio Code.

---

**Project:** Lab 08 – Open Ended Lab  
**Subject:** Machine Learning  
**Programming Language:** Python  
**Development Environment:** Visual Studio Code  
**Platform:** Windows  
**Repository:** Lab-08-Machine-Learning
