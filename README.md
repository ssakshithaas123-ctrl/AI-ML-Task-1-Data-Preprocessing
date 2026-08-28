# AI & ML Internship – Task 1: Data Cleaning & Preprocessing

 Objective

The objective of this task is to learn how to clean and preprocess raw data so that it can be used for Machine Learning.

Data preprocessing is an important step in Machine Learning because real-world datasets may contain missing values, categorical data, different numerical ranges, and outliers.

---

##  Dataset Used

For this task, the **Titanic Dataset** was used.
NOTE: I HAVE  RUN THE CODE IN THE KAGGLE NOTEBOOK .SO I DIRECTLY ADD THE DATASET AS INPUT FROM THE KAGGLE DATASET.

The dataset contains information about passengers, including features such as:

- Passenger ID
- Survival status
- Passenger class
- Gender
- Age
- Number of siblings/spouses
- Number of parents/children
- Fare
- Cabin information
- Embarkation port

---

## Tools and Libraries Used

The following technologies and libraries were used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Purpose of Each Library

| Library | Purpose |
|---|---|
| Pandas | Loading and manipulating the dataset |
| NumPy | Performing numerical operations |
| Matplotlib | Creating data visualizations |
| Seaborn | Creating statistical visualizations such as boxplots |
| Scikit-learn | Performing normalization and standardization |

---

#  Data Preprocessing Steps

## 1. Importing the Dataset

The Titanic dataset was added as an input in a Kaggle Notebook and loaded using Pandas.

The dataset was stored in a Pandas DataFrame for further analysis and preprocessing.

---

## 2. Handling Missing Values

Missing values were identified and handled in the dataset.

### Age Column

Missing values in the `Age` column were replaced using the **median** value.

Median was used because it is less affected by extreme values compared to the mean.

### Embarked Column

Missing values in the `Embarked` column were replaced using the **mode**, which represents the most frequently occurring value.

### Cabin Column

The `Cabin` column contained a large number of missing values. Therefore, the column was removed from the dataset.

---

## 3. Encoding Categorical Features

Machine Learning algorithms require numerical input. Therefore, categorical values were converted into numerical values.

### Sex Column

The `Sex` column was encoded as:

- Male → 0
- Female → 1

The categorical information was converted into numerical features so that it could be used for Machine Learning.

---

## 4. Removing Unnecessary Columns

Columns such as `Name` and `Ticket` were removed because they contain identifier or text-based information and were not used in this basic preprocessing task.

---

## 5. Outlier Detection

Outliers were visualized using **boxplots**.

Boxplots were created using Matplotlib and Seaborn to identify unusually high or low values.

The `Fare` column was selected for outlier analysis.

---

## 6. Outlier Removal Using IQR

The Interquartile Range (IQR) method was used to identify outliers.

The formula used was:

**IQR = Q3 - Q1**

Where:

- Q1 represents the 25th percentile.
- Q3 represents the 75th percentile.

The lower and upper boundaries were calculated using:

**Lower Bound = Q1 - 1.5 × IQR**

**Upper Bound = Q3 + 1.5 × IQR**

Values outside these boundaries were treated as outliers and removed from the dataset.

---

## 7. Feature Scaling

Feature scaling was performed on numerical features such as:

- Age
- Fare

Two feature scaling techniques were demonstrated.

### Normalization

Normalization scales numerical values to a range between 0 and 1.

The `MinMaxScaler` from Scikit-learn was used for normalization.

### Standardization

Standardization transforms data so that it has approximately:

- Mean = 0
- Standard Deviation = 1

The `StandardScaler` from Scikit-learn was used for standardization.

The standardized dataset was selected as the final processed dataset.

---

#  Final Output

The final dataset was successfully cleaned and preprocessed.

The following operations were completed:

- Missing values were handled.
- The Cabin column was removed.
- Categorical features were converted into numerical features.
- Outliers were identified using boxplots.
- Outliers were removed using the IQR method.
- Numerical features were normalized.
- Numerical features were standardized.
- The final cleaned dataset was saved as a CSV file.

The final dataset is now ready for further Machine Learning analysis and model development.


---

# Key Concepts Learned

Through this task, the following Machine Learning preprocessing concepts were learned:

- Data Cleaning
- Missing Value Handling
- Mean, Median, and Mode
- Categorical Data
- Encoding
- Outlier Detection
- Boxplots
- Interquartile Range (IQR)
- Normalization
- Standardization
- Feature Scaling

---

# 🎯Conclusion

Data preprocessing is an essential step before building a Machine Learning model. Raw data may contain missing values, categorical features, outliers, and different numerical ranges.

In this task, the Titanic dataset was successfully cleaned and transformed into a structured format suitable for Machine Learning. This task provided practical experience in handling real-world data and understanding the importance of preprocessing in improving data quality for Machine Learning applications.
