# Iris Flower Classifier – First Machine Learning Model

## Project Overview

This project is part of the **VirtualWorks AI & Machine Learning Internship**.

The objective is to build and evaluate machine learning classification models using the Iris Flower dataset. Three models are compared: a Baseline Classifier, K-Nearest Neighbors (KNN), and Decision Tree.

## Dataset

- **Dataset:** Iris Flower Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Samples:** 150
- **Features:** 4
- **Classes:** 3
  - Setosa
  - Versicolor
  - Virginica

### Features

1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Loaded the Iris dataset using `sklearn.datasets.load_iris`.
2. Explored the dataset using shape, species counts, and summary statistics.
3. Visualized flower features using a scatter plot.
4. Split the dataset into 80% training and 20% testing data.
5. Built a baseline classification model.
6. Trained a K-Nearest Neighbors (KNN) model.
7. Trained a Decision Tree classifier.
8. Evaluated models using accuracy scores.
9. Compared model performance using confusion matrices.

## Model Performance

| Model | Test Accuracy |
|---|---|
| Baseline Classifier | Add your result |
| K-Nearest Neighbors | Add your result |
| Decision Tree | Add your result |

*Note: Replace the placeholders with the actual accuracy values obtained by running the notebook.*

## Confusion Matrix

Confusion matrices were generated for both KNN and Decision Tree models to evaluate their classification performance across the three Iris species.

## Conclusion

The Iris Flower Classification project demonstrates how machine learning models can classify flowers based on their physical measurements.

The baseline model provides a reference for evaluating classification performance. KNN and Decision Tree models are compared using test accuracy and confusion matrices.

The model with the highest test accuracy is selected as the preferred classifier.

## How to Run

1. Open the project notebook in Google Colab.
2. Click **Runtime → Run all**.
3. Wait for all cells to execute successfully.
4. Review the model accuracy and confusion matrices.

## Project Files

- `Iris_Flower_Classifier.ipynb` – Complete machine learning implementation.
- `README.md` – Project documentation.

## Author

VirtualWorks AI & Machine Learning Internship

**Project:** Task 1 – Iris Flower Classifier
