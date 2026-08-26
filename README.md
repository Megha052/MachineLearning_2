# Machine Learning Model Optimization: Regression & Logistic Regression

## 📌 Project Overview

This project explores several core Machine Learning concepts through two major parts:

1. **Predicting Pitchfork music review scores using regression models**
2. **Implementing and optimizing Logistic Regression using Gradient Descent and Newton-Raphson**

The project focuses on practical implementation of machine learning workflows, including feature engineering, categorical feature encoding, feature scaling, regularization, cross-validation, hyperparameter selection, model evaluation, and optimization algorithms.

---

# 🎯 Project Objectives

The main objectives of this project were to:

- Build and evaluate Linear Regression models
- Investigate the impact of different feature subsets
- Perform categorical feature encoding
- Scale continuous features
- Apply L1 regularization using Lasso Regression
- Select hyperparameters using cross-validation
- Interpret model coefficients
- Compare Decision Tree, Ridge, and KNN regression models
- Perform manual k-fold cross-validation
- Evaluate models using RMSE
- Implement Logistic Regression from scratch
- Implement the Logistic Loss function
- Implement the Logistic Gradient
- Optimize Logistic Regression using Gradient Descent
- Implement the Logistic Hessian
- Explore Newton-Raphson optimization

---

# 📊 Part 1 — Predicting Pitchfork Review Scores

## Dataset

The first part of the project uses a dataset of music reviews from **Pitchfork**, combined with music-related features obtained from Spotify.

The task is formulated as a **regression problem**, where the objective is to predict the numerical review score assigned to an album.

The dataset contains both categorical and continuous variables.

### Categorical Features

- Artist
- Review Author
- Record Label
- Genre

### Continuous Features

- Release Year
- Danceability
- Energy
- Key
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Liveness
- Valence
- Tempo

### Target Variable

```text
score
