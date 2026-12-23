# Project Proposal: Titanic Survival Prediction

## Research Question
Can we accurately predict whether a passenger survived the Titanic disaster using demographic and ticket features (age, sex, class, fare) with a classification model (e.g., Naive Bayes / Logistic Regression)?

## Dataset
- **Source:** Kaggle / Seaborn built-in dataset (`titanic`)
- **Link:** https://www.kaggle.com/competitions/titanic/data
- **Description:** Contains passenger details including survival status, ticket class, sex, age, siblings/spouses aboard, parents/children aboard, and fare.

## Existing Work (Two-Source Scan)
1. **Kaggle Titanic Getting Started Benchmarks:** Standard baseline notebooks demonstrate that simple gender- and class-based classification models achieve ~76–78% accuracy, highlighting `Sex` and `Pclass` as the strongest predictors.
2. **Scikit-learn Classification Examples:** Official scikit-learn tutorials show that preprocessing missing numerical values (`Age`) and encoding categorical variables (`Sex`, `Embarked`) improves model stability across classifiers like Logistic Regression and Naive Bayes.
