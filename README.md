# Task 13 - Model Optimization

## Objective
The objective of this task is to optimize a machine learning model using:
- GridSearchCV
- RandomizedSearchCV
- Cross Validation
---

## Tools Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
---

## Dataset
-A synthetic classification dataset was generated using Scikit-learn.

---
## Outcome
-<img width="1918" height="1005" alt="task13" src="https://github.com/user-attachments/assets/89154b9b-e7da-4d8b-9dd0-1fcf177b718d" />

## Steps Performed
1. Generated dataset using `make_classification`
2. Split dataset into training and testing sets
3. Trained RandomForestClassifier
4. Applied GridSearchCV
5. Applied RandomizedSearchCV
6. Evaluated model performance
7. Performed Cross Validation
---

## Best Parameters
Example:
```python
{'max_depth': 10, 'n_estimators': 100}
