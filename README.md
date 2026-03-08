Diabetes Prediction using SVM
Description:
This project implements a Diabetes Prediction System using Machine Learning. It utilizes the Pima Indians Diabetes Dataset to train a Support Vector Machine (SVM) classifier. The model analyzes medical diagnostic measurements to predict whether a patient is likely to have diabetes or not.

The project includes:

Exploratory Data Analysis (EDA).
Data Preprocessing (Feature Scaling).
Model Training and Evaluation.
Prediction on new input data.

 Tech Stack
Language: Python 3.x
Data Manipulation: Pandas, NumPy
Machine Learning: Scikit-learn (SVM, StandardScaler, Metrics)
Environment: Google Colab / Jupyter Notebook / Local Python

 Dataset
The project uses the Pima Indians Diabetes Dataset.

Source: UCI Machine Learning Repository.
Columns:
Pregnancies
Glucose
BloodPressure
SkinThickness
Insulin
BMI
DiabetesPedigreeFunction
Age
Outcome (Target: 0 = No Diabetes, 1 = Diabetes)
 Installation & Setup:
1. Prerequisites
Ensure you have Python installed along with the necessary libraries.

2. Install Dependencies
You can install the required packages using pip:
pip install numpy pandas scikit-learn

4. Dataset Setup
Place the diabetes.csv file in the same directory as your script.

Note: If running on Google Colab, upload the file to the file explorer or mount Google Drive.
'IMPORTANT: File Path: The code expects the file at /content/diabetes.csv (Colab default) or the local path where the script is run.'

 Usage
Running the Code
Save the code provided in a file named diabetes_prediction.py (or a .ipynb notebook).
Ensure diabetes.csv is in the working directory.

Run the script:
python diabetes_prediction.py
Input Data for Prediction
The script includes a hardcoded example for prediction. You can modify the input_data variable to test different patient profiles.

Current Input Example:
input_data = (5, 166, 72, 19, 175, 25.8, 0.587, 51)
5 Pregnancies
166 Glucose
72 BloodPressure
19 SkinThickness
175 Insulin
25.8 BMI
0.587 DiabetesPedigreeFunction
51 Age

 Workflow Overview:
Data Loading: Reads the CSV file into a Pandas DataFrame.
EDA: Inspects data shape, statistical measures, and class distribution.
Preprocessing:
Separates features (X) and target (Y).
Applies StandardScaler to normalize the data.
Splitting: Splits data into Training (80%) and Testing (20%) sets using stratification.
Model Training: Trains an SVM classifier with a linear kernel.
Evaluation: Calculates accuracy on both training and testing datasets.
Prediction: Predicts the outcome for a specific input instance.

 Expected Output:
Upon running the script, you will see:

Dataset statistics (rows, columns, mean values).
Class distribution (number of diabetic vs. non-diabetic patients).
Training Accuracy: Performance on the data the model learned from.
Test Accuracy: Performance on unseen data.
Prediction Result: A message stating "The person is diabetic" or "The person is not diabetic".

 Disclaimer:
This project is for educational purposes only. The predictions made by this model are not a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition.


