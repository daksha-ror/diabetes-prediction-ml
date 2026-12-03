# diabetes-prediction-ml

A beginner ML project that predicts whether a patient has diabetes
from medical measurements, using Python, Pandas, Matplotlib and scikit-learn.

## Dataset
Pima Indians Diabetes Database (diabetes.csv) , https://www.kaggle.com/datasets/saurabh00007/diabetescsv , 768 records with 8 features :
Pregnancies ,	Glucose ,	BloodPressure ,	SkinThickness ,	Insulin ,	BMI ,	DiabetesPedigreeFunction and	Age.

## What I did
- Explored the data and Standardized it
- split it into training and test sets (80%,20%)
- Trained a Support Vector Machine (SVM) classifier with a linear kernel and evaluated it on the test set

## Results
Test accuracy: 77%

## How to run
Open DiabetesPredictionProject.ipynb in Google Colab, upload diabetes.csv
to the Colab session, and run all cells.

## What I would try next
- Compare other models (e.g. Random Forest)
- Check precision and recall, not only accuracy
- Use cross-validation

## Note
This is a learning project and not a medical tool.
