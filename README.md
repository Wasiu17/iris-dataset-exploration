# Iris Dataset Exploration and Inspection

## Project Overview

This project focuses on setting up a Python environment for data analysis and machine learning using Jupyter Notebook and Scikit-learn.

The Iris Flower Dataset was used to practise loading and exploring a dataset, understanding its structure, checking data types, identifying missing values, and understanding the target variable.

This project is part of my ForeignHire AI learning tasks.

## Objectives

The main objectives of this project are to:

- Set up Python and Jupyter Notebook.
- Install and use essential data science libraries.
- Load a dataset using Scikit-learn.
- Inspect the dataset's shape and column names.
- Examine the data types of each column.
- Identify missing values.
- Understand and identify the target variable.

## Dataset Description

The project uses the **Iris Flower Dataset**, a popular dataset in machine learning.

It contains 150 flower samples from three Iris species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

The dataset contains five columns:

| Column | Description |
|---|---|
| sepal length (cm) | Length of the sepal |
| sepal width (cm) | Width of the sepal |
| petal length (cm) | Length of the petal |
| petal width (cm) | Width of the petal |
| target | Numerical representation of the flower species |

The target variable is `target`, which represents the three flower species.

## Tools and Technologies

The following tools and libraries were used:

- Python – Programming language.
- Jupyter Notebook – Interactive coding environment.
- Pandas – Data manipulation and analysis.
- NumPy – Numerical operations.
- Scikit-learn – Machine learning dataset and utilities.

## Installation and Setup

### 1. Install Python

Download and install Python from:

https://www.python.org/downloads/

### 2. Install the required libraries

Open your terminal or command prompt and run:

```bash
pip install jupyter pandas numpy scikit-learn matplotlib seaborn
```

### 3. Launch Jupyter Notebook

Run:

```bash
jupyter notebook
```

Create a new Python notebook.

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/Wasiu17/iris-dataset-exploration.git
```

2. Navigate into the project folder:

```bash
cd iris-dataset-exploration
```

3. Install the required libraries.

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `iris_dataset_exploration.ipynb`.

6. Run the notebook cells from top to bottom.

## Dataset Inspection

The following Pandas functions were used to inspect the dataset:

| Function | Purpose |
|---|---|
| `df.head()` | Displays the first five rows |
| `df.shape` | Shows the number of rows and columns |
| `df.columns` | Displays column names |
| `df.dtypes` | Shows the data types |
| `df.info()` | Provides a summary of the dataset |
| `df.isnull().sum()` | Checks for missing values |
| `df['target'].value_counts()` | Displays the distribution of target classes |

## Key Findings

After inspecting the Iris dataset:

- The dataset contains 150 rows and 5 columns.
- Four columns contain flower measurements.
- One column represents the target variable.
- The measurement columns contain numerical data.
- The target column contains numerical class labels.
- The original Iris dataset has no missing values.

## Conclusion

This project provided practical experience in setting up a Python environment and performing basic dataset exploration using Pandas and Scikit-learn.

I learned how to load a dataset, examine its structure, identify data types, check for missing values, and understand the target variable.

These steps are important in preparing data for future machine learning projects.

## Project Structure

```text
iris-dataset-exploration/
│
├── iris_dataset_exploration.ipynb
├── README.md
└── requirements.txt
```

