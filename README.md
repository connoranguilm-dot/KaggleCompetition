
# Boulder Bettors - Binary Classification

STAT 4610: Statistical Learning (Fall 2026)  
University of Colorado Boulder

**Authors:** Connor Anguilm and Taketo Horigome

## 1. Project Overview

This project was developed for the STAT 4610 final Kaggle competition. The goal was to build a binary classification model that maximizes the F1 score while maintaining strong generalization performance.

We applied statistical learning methods covered in class, including Random Forest, gradient boosting, cross-validation, and bootstrapping.

Throughout the competition, we improved our models through hyperparameter tuning, feature engineering, and classification threshold optimization. We also evaluated uncertainty in our final model's predictive performance using bootstrap confidence intervals.

## 2. Dataset

The competition dataset contains 10 anonymized predictors and a binary response variable.

| Description | Value |
|---|---:|
| Training observations | 15,000 |
| Test observations | 10,000 |
| Original predictors | 10 |
| Class 0 | 72.18% |
| Class 1 | 27.82% |
| Missing predictor values | 0 |
| Evaluation metric | F1 Score |

Since the dataset is imbalanced, classification accuracy alone can be misleading. Therefore, we focused on the F1 score, which considers both precision and recall.

## 3. Methodology

### Random Forest

We first developed a Random Forest model as our baseline.

- 500 decision trees
- 3 randomly selected predictors at each split
- Bootstrap aggregation
- Feature importance analysis

Random Forest was selected because it can capture nonlinear relationships and interactions while reducing variance compared to a single decision tree.

### Gradient Boosting (XGBoost)

We then implemented gradient-boosted decision trees using the XGBoost package in R.

- Stratified data splitting
- Hyperparameter tuning
- Learning rate optimization
- Early stopping
- Classification threshold optimization

Unlike Random Forest, boosting builds trees sequentially, where each new tree attempts to improve the previous model.

### XGBoost with 10-Fold Cross-Validation

To improve our model selection process, we used stratified 10-fold cross-validation.

Approximately 85% of the labeled data was used for model development, while the remaining 15% was reserved for final validation.

We evaluated 12 model configurations by comparing different tree depths, learning rates, and feature sets.

The classification threshold was selected using out-of-fold predictions to maximize the F1 score.

### Feature Engineering

We compared the original 10 predictors with an expanded set of 40 features.

| Feature Set | Number of Features | CV F1 |
|---|---:|---:|
| Original | 10 | 0.68631 |
| Engineered | 40 | 0.68029 |

The original features achieved a higher cross-validation F1 score among the configurations we evaluated. Therefore, we selected the original 10 predictors for our final model.

## 4. Final Model

The following configuration was selected based on cross-validation performance.

| Hyperparameter | Selected Value |
|---|---:|
| Feature set | Original |
| Number of predictors | 10 |
| Maximum tree depth | 6 |
| Learning rate | 0.03 |
| Boosting rounds | 104 |
| Classification threshold | 0.34 |
| Cross-validation folds | 10 |

## 5. Results

### Model Performance

| Evaluation Metric | Score |
|---|---:|
| Cross-Validation F1 | 0.68631 |
| Holdout Validation F1 | 0.69851 |
| Validation Accuracy | 82.04% |
| Validation Precision | 65.45% |
| Validation Recall | 74.88% |
| Kaggle Public F1 | 0.71626 |
| Kaggle Private F1 | 0.69759 |

### Confusion Matrix

The final model was evaluated on 2,249 holdout validation observations.

| Actual / Predicted | Class 0 | Class 1 |
|---|---:|---:|
| Class 0 | 1,377 | 247 |
| Class 1 | 157 | 468 |

The model correctly identified 468 out of 625 positive observations. The optimized classification threshold helped us balance precision and recall.

## 6. Bootstrap Analysis

To evaluate uncertainty in our validation F1 score, we applied the bootstrap method.

We resampled the validation observations with replacement 5,000 times while keeping the trained model and classification threshold unchanged.

| Statistic | Result |
|---|---:|
| Bootstrap replications | 5,000 |
| Observed F1 | 0.69851 |
| Bootstrap mean F1 | 0.69831 |
| Bootstrap standard error | 0.01428 |
| 95% confidence interval | [0.66968, 0.72591] |

The bootstrap mean was close to the observed F1 score, suggesting limited estimated bootstrap bias.

However, this confidence interval measures sampling uncertainty in validation performance rather than uncertainty from the entire model training and selection process.

## 7. Key Findings

- Tree-based models can capture nonlinear relationships and feature interactions without requiring a specific functional form.
- Stratified cross-validation reduced our dependence on a single training and validation split.
- Classification threshold optimization helped balance precision and recall.
- Additional engineered features did not necessarily improve predictive performance.
- The local validation F1 and private Kaggle F1 were very similar, providing encouraging evidence of generalization.
- Bootstrap analysis allowed us to quantify uncertainty rather than relying only on a single performance estimate.

## 8. Limitations

Although our final model achieved useful predictive performance, several limitations remain.

- The predictors are anonymized, limiting real-world interpretation.
- Independence and representativeness of observations cannot be fully verified.
- Repeated public leaderboard evaluation may introduce selection bias.
- The bootstrap confidence interval does not capture uncertainty from retraining or hyperparameter selection.
- Feature importance does not establish causal relationships.

## 9. Repository Structure

| File | Description |
|---|---|
| `KaggleBaseline.Rmd` | Baseline Random Forest model |
| `STAT4610_Project.Rmd` | Initial XGBoost model |
| `Project_final.Rmd` | Final XGBoost model with cross-validation and bootstrap analysis |

## 10. Reproducing the Analysis

### Requirements

- R
- RStudio (recommended)
- randomForest
- xgboost
- ggplot2
- rmarkdown

Install the required R packages:

```r
install.packages(c("randomForest","xgboost", "ggplot2","rmarkdown"))
```

### Instructions

1. Clone this repository.
2. Obtain the original competition datasets.
3. Place `train.csv` and `test.csv` in the working directory.
4. Open the R Markdown files in RStudio.
5. Run the notebooks in the following order:
   - `KaggleBaseline.Rmd`
   - `STAT4610_Project.Rmd`
   - `Project_final.Rmd`
6. Run all sections of the final notebook to reproduce model evaluation, bootstrap analysis, and submission predictions.

Results may vary slightly depending on the R environment and package versions.

## 11. Technologies

- R
- R Markdown
- Random Forest
- XGBoost
- ggplot2
- LaTeX
- Kaggle


## Authors

Connor Anguilm  
Taketo Horigome

University of Colorado Boulder  
STAT 4610 - Fall 2026

