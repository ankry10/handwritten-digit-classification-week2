# Handwritten Digit Classification — Week 2

## Project Overview

This project extends my Week 1 handwritten digit classifier by comparing multiple machine learning algorithms, evaluating feature scaling, analyzing classification errors, and training a model on the MNIST dataset.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

## Models Evaluated

- Logistic Regression
- K-Nearest Neighbours
- Support Vector Classifier
- Random Forest Classifier

## Model Evaluation

All four models were evaluated using 5-fold cross-validation on the training dataset.

- Best model: SVC
- Best cross-validation accuracy: 98.61
- Final test accuracy: 98.61
- Feature scaling improved performance: No
- Most frequently confused digits: 5,6,7,8,9

## MNIST Dataset

- Original dataset size: 70,000 images
- Image dimensions: 28 × 28 pixels
- Features: 784
- Training subset: 10,000 images
- Testing samples: 10,000
- MNIST test accuracy: 96.35

## Model Persistence

The trained MNIST classifier was saved using Joblib as `digit_model.joblib` and tested after loading it in a fresh notebook.

## Key Learning Outcomes

- Comparing machine learning models using cross-validation
- Applying feature scaling through pipelines
- Evaluating classifiers using confusion matrices
- Analyzing incorrect predictions
- Working with the MNIST dataset
- Saving and loading trained machine learning models

## Notebook Link

https://colab.research.google.com/drive/1zDVnM9hcjD6INICNogQmIXzeMB29SL0N?usp=sharing
