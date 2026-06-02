# Student Depression Analysis and Mental Health Risk Assessment

## Project Overview

This project aims to analyze student depression and identify the factors that contribute to mental health challenges among students. The dataset contains demographic, academic, lifestyle, and psychological information that can help understand depression patterns and support data-driven decision-making for educational institutions and mental health professionals.

---

## Business Problem

Student depression is a growing concern worldwide due to academic pressure, financial stress, lifestyle habits, and mental health issues. Educational institutions need to identify the key factors influencing depression so that effective support systems and intervention programs can be developed.

---

## Project Objectives

- Analyze factors affecting student depression.
- Study the impact of academic pressure on mental health.
- Examine the relationship between sleep duration and depression.
- Understand the influence of financial stress on students.
- Investigate the effect of family history of mental illness.
- Generate insights to support student well-being initiatives.

---

## Domain

**Mental Health Analytics / Education Analytics**

---

## Dataset Information

### Dataset Name
Student Depression Dataset

### Dataset Size
- Rows: 27,901
- Columns: 18

### Target Variable
**Depression**
- 1 = Depressed
- 0 = Not Depressed

---

## Dataset Features

| Feature | Description |
|----------|-------------|
| id | Unique Student ID |
| Gender | Gender of Student |
| Age | Student Age |
| City | City of Residence |
| Profession | Occupation |
| Academic Pressure | Academic Pressure Level |
| Work Pressure | Work Pressure Level |
| CGPA | Academic Performance Score |
| Study Satisfaction | Satisfaction with Studies |
| Job Satisfaction | Satisfaction with Job |
| Sleep Duration | Average Sleeping Hours |
| Dietary Habits | Food Habits |
| Degree | Educational Qualification |
| Have you ever had suicidal thoughts? | Yes/No |
| Work/Study Hours | Daily Study or Work Hours |
| Financial Stress | Financial Stress Level |
| Family History of Mental Illness | Yes/No |
| Depression | Target Variable |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

# Stage 1: Import Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

# Stage 2: Load Dataset

```python
df = pd.read_excel("Student Depression Dataset.xlsx")
```

### Display First Five Records

```python
df.head()
```

### Check Dataset Shape

```python
df.shape
```

### Dataset Information

```python
df.info()
```

---

# Stage 3: Data Cleaning and Preprocessing

### Check Missing Values

```python
df.isnull().sum()
```

### Check Duplicate Records

```python
df.duplicated().sum()
```

### Remove Duplicates

```python
df.drop_duplicates(inplace=True)
```

### Verify Data Types

```python
df.dtypes
```

---

# Stage 4: Exploratory Data Analysis (EDA)

## Univariate Analysis

### Gender Distribution

```python
plt.figure(figsize=(6,4))
sns.countplot(x='Gender', data=df)
plt.title("Gender Distribution")
plt.show()
```

### Age Distribution

```python
plt.figure(figsize=(8,5))
sns.histplot(df['Age'], bins=20)
plt.title("Age Distribution")
plt.show()
```

### Depression Distribution

```python
sns.countplot(x='Depression', data=df)
plt.title("Depression Distribution")
plt.show()
```

### Sleep Duration Distribution

```python
sns.countplot(x='Sleep Duration', data=df)
plt.xticks(rotation=45)
plt.show()
```

---

## Bivariate Analysis

### Academic Pressure vs Depression

```python
sns.boxplot(x='Depression',
            y='Academic Pressure',
            data=df)
plt.show()
```

### Financial Stress vs Depression

```python
sns.boxplot(x='Depression',
            y='Financial Stress',
            data=df)
plt.show()
```

### CGPA vs Depression

```python
sns.boxplot(x='Depression',
            y='CGPA',
            data=df)
plt.show()
```

### Sleep Duration vs Depression

```python
sns.countplot(x='Sleep Duration',
              hue='Depression',
              data=df)
plt.xticks(rotation=45)
plt.show()
```

---

## Multivariate Analysis

### Correlation Heatmap

```python
plt.figure(figsize=(10,6))

corr = df.select_dtypes(include=np.number).corr()

sns.heatmap(corr,
            annot=True,
            cmap='coolwarm')

plt.title("Correlation Heatmap")
plt.show()
```

### Pair Plot

```python
sns.pairplot(df[['Age',
                 'CGPA',
                 'Academic Pressure',
                 'Financial Stress',
                 'Depression']])

plt.show()
```

---

# Key Insights

- Students with high academic pressure are more likely to experience depression.
- Poor sleep duration is associated with higher depression levels.
- Financial stress significantly impacts mental health.
- Family history of mental illness may increase depression risk.
- Students reporting suicidal thoughts show higher depression prevalence.

---

# Expected Outcome

- Identify major risk factors affecting student depression.
- Provide actionable insights for educational institutions.
- Support mental health awareness and intervention programs.
- Improve student well-being through data-driven recommendations.

---

# Conclusion

This project analyzes student depression using demographic, academic, and lifestyle factors. The findings can help educators, counselors, and policymakers understand mental health challenges and develop strategies to improve student well-being and academic success.

---

## Author

**Mugesh Kumar M**

### Project Title
Student Depression Analysis and Mental Health Risk Assessment
