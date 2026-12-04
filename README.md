import numpy as np
import pandas as pd
import seaborn as sns
from sklearn import linear_model
import sklearn.metrics as sm
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
print("Welcome to diabets Prediction")
df =pd.read_csv('diabetes.csv')
print("Enter your details:")

Pregnancies = int(input("Pregnancies "))
Glucose = int(input("Glucose "))
BloodPressure = int(input("BloodPressure "))
SkinThickness = int(input("SkinThickness "))
Insulin = int(input("Insulin "))
BMI = float(input("BMI "))
DiabetesPedigreeFunction = float(input("DiabetesPedigreeFunction "))
Age = int(input("Age "))
user_input = pd.DataFrame([{
    'Pregnancies': Pregnancies,
    'Glucose ': Glucose ,
    'BloodPressure': BloodPressure,
    'SkinThickness': SkinThickness,
    'Insulin': Insulin,
    'BMI': BMI,
    'DiabetesPedigreeFunction': DiabetesPedigreeFunction,
    'Age': Age,
}])
prediction = model.predict(user_input)
probability = model.predict_proba(user_input)
print("--------------------------------")
x= df.drop("Outcome",axis=1)
y=df.Outcome
x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)
model=linear_model.LogisticRegression()
model.fit(x_train,y_train)
out=model.predict(x_test)
er=y_test-out
or a in er:
   if (a==0):
    print("you have diabets")
   else:
     print("you dont have diabets")    
     