# Perceptron and Binary Classification

An experimental comparison of perceptron variants and conventional machine-learning models on the included diabetes classification dataset.

## Experiments

- Standard perceptron.
- Sigmoid output with binary cross-entropy.
- Perceptron with a weighted loss.
- Comparisons with other classifiers, including logistic regression, random forests, SVM and XGBoost.
- Five-fold evaluation using accuracy, precision, recall and F1.

## Repository contents

- [PreprocessFinal.ipynb](PreprocessFinal.ipynb): dataset conversion and KNN-based imputation.
- [codeFinal.ipynb](codeFinal.ipynb): classification experiments and evaluation.
- [diabetes_scale.txt](diabetes_scale.txt): original input data.
- [Imputed_Csv_File.csv](Imputed_Csv_File.csv): prepared dataset.

## Reproduce the experiments

Open the preprocessing and modeling notebooks in Jupyter with Python, NumPy, pandas, scikit-learn and XGBoost installed. Adjust local file paths if needed and review dataset preprocessing within each evaluation fold before interpreting results.

This is academic machine-learning work, not a medical diagnostic tool.
