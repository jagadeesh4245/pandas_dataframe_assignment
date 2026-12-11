# Student Performance Analysis using Pandas

This repository contains the complete solution for creating a Pandas DataFrame and performing basic data exploration, filtering, and statistical analysis on student performance records.

## Tasks Implemented

### 1. Import Pandas & Create DataFrame
```python
import pandas as pd

data = {
    'Student_ID': [1001, 1002, 1003, 1004, 1005, 1006, 1007, 1008, 1009, 1010],
    'Name': ['Rahul', 'Priya', 'Arjun', 'Sneha', 'Kiran', 'Divya', 'Rohit', 'Anjali', 'Varun', 'Pooja'],
    'Department': ['CSE', 'IT', 'ECE', 'CSE', 'MECH', 'IT', 'CSE', 'ECE', 'MECH', 'IT'],
    'Age': [21, 22, 20, 21, 23, 20, 22, 21, 23, 20],
    'Marks': [85, 92, 67, 78, 55, 88, 45, 95, 72, 81],
    'Attendance': [90, 95, 80, 85, 70, 92, 65, 98, 75, 88]
}

df = pd.DataFrame(data)
print(df)
```

### 2. Inspect Rows, Dimensions, Schema & Statistics
```python
# Display first 5 rows
df.head()

# Display last 5 rows
df.tail()

# Display first 3 rows
df.head(3)

# Display last 2 rows
df.tail(2)

# Find total number of rows and columns
df.shape

# Display all column names
df.columns

# Display DataFrame info
df.info()

# Generate statistical summary
df.describe()
```

### 3. Column Selection, Filtering & Aggregations
```python
# Display only Name and Marks columns
df[['Name', 'Marks']]

# Display students who scored more than 80 marks
df[df['Marks'] > 80]

# Find average marks of all students
df['Marks'].mean()

# Find maximum and minimum marks
df['Marks'].max()
df['Marks'].min()
```

### 4. Bonus Tasks
```python
# Students belonging to CSE department
df[df['Department'] == 'CSE']

# Sort students based on marks in descending order
df.sort_values(by='Marks', ascending=False)

# Student who scored the highest marks
df[df['Marks'] == df['Marks'].max()]

# Count of students in each department
df['Department'].value_counts()
```
