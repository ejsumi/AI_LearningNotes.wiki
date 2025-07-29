## Overview

- open source library for Data Analysis and Data manipulatiion
- built on top of NumPy and integrates well with other libraries like Matplotlib, Seaborn, Scikit-learn

2 primary data structures
- Series - 1 D array
- DataFrames - 2 D array hetrogeneous table like excel, sql, with rows amd columns.

## Key Features
- **Easy Handling of Missing Data** - - With functions like .fillna(), .dropna(), and more.

- **Data Alignment and Indexing** allows for label-based and position-based data selection and slicing.
 
- **Data Filtering and Transformation** - using conditions, and transformation using apply(), map(), etc.

- **Merging and Joining** - Similar to SQL joins via merge(), join(), and concat() functions.

- **GroupBy Functionality** - Split data into groups, apply operations, and combine results.

- **Time Series Support** - Built-in support for date and time operations.

- **Read/Write from Multiple File Formats** - Supports CSV, Excel, JSON, SQL, and more.


## Quick Reference

### Load a CSV File

```python
df = pd.read_csv('data.csv')
```

### Dropping a Column

```python
df = df.drop('column_name', axis=1)
```

###  Filling Missing Values 

- with Median

```python
df['col'] = df['col'].fillna(df['col'].median())
```

### Filling Missing Values with Mode

```python
df['col'] = df['col'].fillna(df['col'].mode()[0])
```


## 6. Combining Two Columns into One

```python
df['combined'] = df['col1'].astype(str) + '_' + df['col2'].astype(str)
```


## 7. Converting to Numeric (with errors turned to NaN)

```python
df['col'] = pd.to_numeric(df['col'], errors='coerce')
```


## 8. Filtering Rows Based on Condition

```python
filtered_df = df[df['col'] > 10]
```


## 9. One-Hot Encoding Categorical Features

```python
df = pd.get_dummies(df, columns=['category_column'])
```


## 10. Label Encoding

```python
df['encoded'] = df['category_column'].astype('category').cat.codes
```


## 11. Rename Columns

```python
df = df.rename(columns={'old_name': 'new_name'})
```


## 12. Groupby and Aggregate

```python
grouped = df.groupby('category')['col'].mean()
```


## 13. Sorting DataFrame

```python
df = df.sort_values(by='col', ascending=False)
```


## 14. Reset Index

```python
df = df.reset_index(drop=True)
```


## 15. Selecting Multiple Columns

```python
selected = df[['col1', 'col2', 'col3']]
```


