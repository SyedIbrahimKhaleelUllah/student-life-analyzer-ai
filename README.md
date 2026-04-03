# student-life-analyzer-ai
import pandas as pd
import numpy as np
from sklearn.linear_model import LinearRegression

# Create dataset
data = {
    "StudyHours": [1,2,3,4,5,6,7,8,2,3,5,6,7,8,4],
    "SleepHours": [5,6,6,7,7,8,8,9,5,6,7,8,7,9,6],
    "PhoneUsage": [5,4,4,3,3,2,2,1,5,4,3,2,2,1,4],
    "Attendance": [60,65,70,75,80,85,90,95,60,70,80,85,90,95,75],
    "Marks": [30,40,50,60,65,70,80,90,35,45,68,72,85,92,60]
}

df = pd.DataFrame(data)

# Features & target
X = df[["StudyHours", "SleepHours", "PhoneUsage", "Attendance"]]
y = df["Marks"]

# Train model
model = LinearRegression()
model.fit(X, y)

# Take user input
print("Enter student details:")

study = float(input("Study Hours: "))
sleep = float(input("Sleep Hours: "))
phone = float(input("Phone Usage (hours): "))
attendance = float(input("Attendance (%): "))

# Prediction
prediction = model.predict([[study, sleep, phone, attendance]])
marks = prediction[0]

print("\n🎯 Predicted Marks:", round(marks, 2))

# Smart Suggestions
print("\n💡 Suggestions:")

if study < 4:
    print("- Increase study hours 📚")

if sleep < 6:
    print("- Get more sleep 😴")

if phone > 3:
    print("- Reduce phone usage 📱")

if attendance < 75:
    print("- Improve attendance 🏫")

if study >= 6 and sleep >= 7 and phone <= 2 and attendance >= 85:
    print("- Excellent lifestyle! Keep it up 🔥")
