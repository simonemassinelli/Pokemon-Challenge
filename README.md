# Pokémon Battle Winner Prediction

## About the Project
This repository contains the code for a University project developed for a Kaggle competition. 
**Goal:** Build a binary classification model to predict the winner of a Pokémon battle using a dataset composed of battle evolutions, focusing strictly on the first 30 turns of combat.

## Dataset
- **Source:** Provided by the course professor.
- **Description:** Time-series and tabular data capturing the state of the battle up to turn 30. Features (contained in dictionaries) include HP left, status conditions,..., turn-by-turn combat evolution.

## Methodology & Modeling
Our final approach relies on a robust **Stacking Ensemble** architecture, utilizing different feature views (Timeline and Combat) to maximize predictive power.

* **Base Layer (Level 0):** A diverse set of base models was trained. Depending on the model, they were fed either the Timeline feature view or the Combat feature view. The algorithms evaluated include:
    * Ridge Regression
    * Quadratic Discriminant Analysis (QDA)
    * Support Vector Classifier (SVC)
    * Logistic Regression
    * Tree-based ensembles: Hist Gradient Boosting, Random Forest, and Extra Trees.
* **Meta-Model (Level 1):** The predictions from the Level 0 models were fed into a **Logistic Regression** meta-model to output the final binary prediction.

*Note: While dozens of different models and configurations were tested during the competition, this repository contains only the code for our **3 final Kaggle submissions**, representing our most successful architectures.*

## Results
- **Best Model:** Stacking Ensemble Model
- **Performance:** ~82.5% Accuracy

## Authors
- Simone Massinelli
- Massimo Caloro
- Mykhailo Leyko
