# Dimensionality Reduction using PCA

## Overview

This project demonstrates **Dimensionality Reduction using Principal Component Analysis (PCA)** on a high-dimensional dataset. The goal is to reduce the number of features while preserving the most important information in the data.

The project uses the **Digits dataset** and reduces the original 64-dimensional feature space into 2 principal components for easier visualization and analysis.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

## Dataset

The project uses the **Digits dataset** from Scikit-learn which contains images of handwritten digits.

Dataset details:

* Total samples: 1797
* Image size: 8 × 8 pixels
* Features per image: 64
* Classes: Digits 0–9

## Project Workflow

1. Load the dataset
2. Standardize the data
3. Apply PCA for dimensionality reduction
4. Reduce features from 64 dimensions to 2 principal components
5. Visualize the reduced data using a scatter plot

## Visualization

The PCA result is visualized using a 2D scatter plot where each color represents a different digit class.

Output file generated:
pca_visualization.png

## How to Run the Project

Install required libraries

pip install numpy pandas matplotlib scikit-learn

Run the program

python main.py

## Learning Outcomes

* Understanding dimensionality reduction
* Implementing PCA using Scikit-learn
* Data visualization using Matplotlib
* Feature reduction for machine learning

## Author

Divya
