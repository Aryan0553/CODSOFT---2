# Titanic Survival Prediction Using Decision Tree

## Project Overview

This project uses Machine Learning to predict whether a passenger survived the Titanic disaster or not. A Decision Tree Classifier is trained using passenger information such as age, passenger class, fare, siblings/spouses aboard, and parents/children aboard.

The goal is to build a classification model that can predict survival based on passenger details.

---

## Dataset Information

The dataset contains information about Titanic passengers, including:

- PassengerId – Unique passenger identifier
- Survived – Target variable (0 = Did Not Survive, 1 = Survived)
- Pclass – Passenger class (1st, 2nd, 3rd)
- Name – Passenger name
- Sex – Gender of passenger
- Age – Passenger age
- SibSp – Number of siblings/spouses aboard
- Parch – Number of parents/children aboard
- Ticket – Ticket number
- Fare – Ticket fare
- Cabin – Cabin number
- Embarked – Port of embarkation

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Data Preprocessing

The following preprocessing steps were performed:

### Handling Missing Values

- Missing values in the Age column were replaced using the median age.
- Missing values in the Fare column were replaced using the median fare.

### Encoding Categorical Data

- The Sex column was converted into numerical values using Label Encoding.

---

## Feature Selection

The following features were used for training:

- Pclass
- Age
- SibSp
- Parch
- Fare

Target Variable:

- Survived

---

## Model Building

A Decision Tree Classifier was used to train the model.

### Train-Test Split

- Training Data: 80%
- Testing Data: 20%

### Model Parameters

- Algorithm: Decision Tree Classifier
- Random State: 42

---

## Model Evaluation

The model was evaluated using:

- Accuracy Score
- Classification Report
  - Precision
  - Recall
  - F1-Score

### Result

Accuracy Achieved:

```text
63.13%
```

Classification Report Summary:

| Class | Precision | Recall | F1-Score |
|---------|-----------|---------|----------|
| 0 (Not Survived) | 0.67 | 0.73 | 0.70 |
| 1 (Survived) | 0.56 | 0.49 | 0.52 |

---

## Prediction on New Passenger

The model can also predict survival for a new passenger by providing:

```python
[Pclass, Age, SibSp, Parch, Fare]
```

Example:

```python
new_passenger = [[1, 0, 25, 9, 100]]
prediction = model.predict(new_passenger)
```

Output:

```text
Passenger Survived
```

or

```text
Passenger Did Not Survive
```

---

## Project Workflow

1. Import Libraries
2. Load Dataset
3. Explore Data
4. Handle Missing Values
5. Encode Categorical Features
6. Select Features and Target
7. Split Dataset
8. Train Decision Tree Model
9. Evaluate Model Performance
10. Predict New Passenger Survival

---

## Conclusion

This project demonstrates the complete Machine Learning workflow using the Titanic dataset. A Decision Tree Classifier was trained to predict passenger survival based on selected features. The project covers data preprocessing, feature selection, model training, evaluation, and prediction.

---

## Author

Aryan Nigam

Machine Learning Internship Project
