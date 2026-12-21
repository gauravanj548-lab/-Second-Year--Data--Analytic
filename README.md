# Student Data Analysis
import pandas as pd

data = {
    'Name': ['Gaurav', 'Rahul', 'Aman', 'Rohit'],
    'Marks': [85, 78, 90, 75],
    'Attendance': [90, 85, 95, 80]
}

df = pd.DataFrame(data)

print("Student Data:")
print(df)

print("\nAverage Marks:")
print(df['Marks'].mean())

print("\nTop Student:")
print(df.loc[df['Marks'].idxmax()])

