# EEG-Based Emotion Classification

A college project that classifies emotional states from EEG brainwave data, explored in the context of depression detection. It trains and compares two scikit-learn models: Random Forest and Decision Tree.

## Pipeline
1. Load the EEG feature dataset
2. Check for missing values
3. Encode the labels
4. Split into training (60%) and test (40%) sets
5. Train Random Forest and Decision Tree classifiers
6. Compare accuracy, classification reports and confusion matrices

## Dataset
Statistical features extracted from EEG recordings of two people (1 male, 1 female), with positive, neutral and negative states. A Muse headband recorded the TP9, AF7, AF8 and TP10 positions.

The dataset is not included. Place it in the project folder as `Data.csv`, with the target column named `label`.

## Run
```
pip install -r requirements.txt
python main.py
```

## Results
From one run on 2,132 rows (1,279 training, 853 test). Scores vary slightly between runs.

| Model | Test accuracy |
|---|---|
| Random Forest | 98.5% |
| Decision Tree | 96.8% |

## Screenshots
![Accuracy comparison](screenshots/comparison.png)
![Random Forest confusion matrix](screenshots/random_forest_matrix.png)
![Decision Tree confusion matrix](screenshots/decision_tree_matrix.png)

## Limitations
- This is an academic exercise, not a diagnostic tool.
- The data comes from two people and contains emotion labels, not clinical depression diagnoses.
- Rows are split randomly, so the same recording can appear in training and testing. Accuracy on new people is likely to be lower.
