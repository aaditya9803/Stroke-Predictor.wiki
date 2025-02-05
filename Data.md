#



## Data Source

The Stroke Prediction Dataset was accessed from following source:

https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset


## Variables 

### Feature variables

1) id: unique identifier
2) gender: "Male", "Female" or "Other"
3) age: age of the patient
4) hypertension: 0 if the patient doesn't have hypertension, 1 if the patient has hypertension
5) heart_disease: 0 if the patient doesn't have any heart diseases, 1 if the patient has a heart disease
6) ever_married: "No" or "Yes"
7) work_type: "children", "Govt_jov", "Never_worked", "Private" or "Self-employed"
8) Residence_type: "Rural" or "Urban"
9) avg_glucose_level: average glucose level in blood
10) bmi: body mass index
11) smoking_status: "formerly smoked", "never smoked", "smokes" or "Unknown"*


### Target Variables

1) stroke: 1 if the patient had a stroke or 0 if not



## Transformation

### Null Values

`df['bmi'].isnull().sum()`

There were 201 Null values in the bmi column


`df['bmi'].fillna(df['bmi'].mean(), inplace=True)`

These Null values were then replaced by the mean(28.89) of the column



### Labeling

Columns that had Non-Numerical values were labeled as follow:

Column: gender
-   Female -> 0
-   Male -> 1
-   Other -> 2

Column: ever_married
-   No -> 0
-   Yes -> 1

Column: work_type
-   Govt_job -> 0
-   Never_worked -> 1
-   Private -> 2
-   Self-employed -> 3
-   children -> 4

Column: Residence_type
-   Rural -> 0
-   Urban -> 1

Column: smoking_status
-   Unknown -> 0
-   formerly smoked -> 1
-   never smoked -> 2
-   smokes -> 3


### Oversampling/Undersampling

There is class imbalance in the dataframe:

- stroke == 0 is 4861

- stroke == 1 is 249

```
over = SMOTE(sampling_strategy = 1)
under = RandomUnderSampler(sampling_strategy = 0.1)
steps = [('under', under),('over', over)]
pipeline = Pipeline(steps=steps)
X, y = pipeline.fit_resample(X, y)
```

So, the stroke negative class was halved using RandomUnderSampler() and stroke positive class was Doubled using SMOTE()

When the dataframe is balanced, it looks as follows

- stroke == 0 is 2490

- stroke == 1 is 2490


## Fake Data

### Fake Data Generator

```
a = []
b = []
for i in range(1000):
    a.append(random.choice(original_dataframe['column_a']))
    b.append(random.choice(original_dataframe['column_a']))
fake_data = {
    "column_a": a,
    "column_b": b,
}
df_fakedata = pd.DataFrame(fake_data)
```

Approach: Values from the original dataframe was picked randomly to generate a dataframe with fake data


