# Task 6: K-Nearest Neighbors (KNN) Classification

## Objective
To understand and implement the K-Nearest Neighbors (KNN) algorithm for classifying Iris flowers.

## Dataset
Iris Dataset

The dataset contains flower measurements such as:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
- Species

## Tools and Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Steps Performed
1. Loaded the Iris dataset.
2. Checked the dataset columns.
3. Checked for missing values.
4. Separated input features and target output.
5. Split the data into training and testing sets.
6. Scaled the feature values using StandardScaler.
7. Created and trained a KNN classifier.
8. Predicted flower species.
9. Evaluated the model using accuracy.
10. Tested different values of K.
11. Evaluated the model using a confusion matrix.
12. Visualized the confusion matrix.
13. Visualized KNN decision boundaries.

## Result
The KNN model with K = 3 achieved an accuracy of 1.0 (100%) on the test data used in this task.

The confusion matrix showed:
- 10 correct predictions for the first flower class.
- 9 correct predictions for the second flower class.
- 11 correct predictions for the third flower class.
- No incorrect predictions in this test split.

## Conclusion
KNN successfully classified the Iris flower species in the test set. The task demonstrated feature scaling, K selection, model evaluation, confusion matrix analysis, and decision boundary visualization.