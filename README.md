# Python Libraries and Data Analysis Practice

This repository contains practical exercises and implementations using Python and its popular libraries for numerical computing, data manipulation, statistical analysis, and data visualisation.

The main focus is understanding how different Python libraries work, their important functions, and how they are used to process and analyse data.

# Libraries Used

## 1. NumPy – Numerical Computing

NumPy (Numerical Python) is a fundamental Python library used for numerical calculations and scientific computing. It provides powerful tools for working with arrays, matrices, and multidimensional numerical data.

Unlike ordinary Python lists, NumPy arrays support efficient mathematical operations on large collections of values.

### Main Features

- Creates and manages one-dimensional and multidimensional arrays.
- Performs mathematical and arithmetic operations.
- Supports matrix and vector calculations.
- Provides statistical functions.
- Allows array indexing, slicing, and reshaping.
- Supports filtering and manipulation of numerical data.
- Performs calculations efficiently without requiring explicit loops for every element.

### Important Functions

| Function | Description |
|---|---|
| `np.array()` | Creates a NumPy array. |
| `np.arange()` | Generates values within a specified range. |
| `np.zeros()` | Creates an array filled with zeros. |
| `np.ones()` | Creates an array filled with ones. |
| `np.reshape()` | Changes the dimensions of an array. |
| `np.mean()` | Calculates the average of values. |
| `np.median()` | Finds the middle value. |
| `np.max()` | Returns the maximum value. |
| `np.min()` | Returns the minimum value. |
| `np.sum()` | Calculates the sum of array elements. |
| `np.std()` | Calculates standard deviation. |
| `np.sort()` | Sorts array elements. |
| `np.unique()` | Returns unique elements. |

### Practical Applications

NumPy is useful in scientific calculations, machine learning, statistical analysis, mathematical operations, image processing, and working with numerical datasets.

For example, it can calculate average student marks, identify the highest score, perform matrix calculations, and filter numerical values according to specific conditions.

---

## 2. Pandas – Data Manipulation and Analysis

Pandas is a Python library used for data manipulation, organisation, cleaning, and analysis. It makes working with structured information easier by providing powerful data structures.

It is especially useful when dealing with CSV files, Excel data, tables, and datasets.

### Main Data Structures

**Series:** A one-dimensional labelled data structure that stores values with corresponding indexes.

**DataFrame:** A two-dimensional data structure organised into rows and columns, similar to an Excel spreadsheet or database table.

### Main Features

- Loads data from CSV and other supported file formats.
- Organises information into rows and columns.
- Selects and filters specific records.
- Identifies missing and duplicate values.
- Calculates statistical summaries.
- Groups data according to categories.
- Sorts and modifies datasets.
- Supports data cleaning and preprocessing.

### Important Functions

| Function | Description |
|---|---|
| `pd.Series()` | Creates a Pandas Series. |
| `pd.DataFrame()` | Creates a DataFrame. |
| `pd.read_csv()` | Reads data from a CSV file. |
| `df.to_csv()` | Saves a DataFrame as a CSV file. |
| `df.head()` | Displays the first five rows by default. |
| `df.tail()` | Displays the last five rows by default. |
| `df.info()` | Provides information about columns and data types. |
| `df.describe()` | Generates descriptive statistical summaries. |
| `df.shape` | Returns the number of rows and columns. |
| `df.columns` | Displays column names. |
| `df.dtypes` | Shows the data type of each column. |
| `df.isnull()` | Identifies missing values. |
| `df.dropna()` | Removes missing-value rows or columns. |
| `df.fillna()` | Replaces missing values. |
| `df.drop_duplicates()` | Removes duplicate records. |
| `df.sort_values()` | Sorts data using selected columns. |
| `df.groupby()` | Groups records for further analysis. |
| `df.value_counts()` | Counts the frequency of unique values. |
| `df.mean()` | Calculates the mean. |
| `df.median()` | Calculates the median. |
| `df.mode()` | Finds the most frequently occurring value. |

### Practical Applications

Pandas is commonly used in data science, business analytics, financial analysis, data cleaning, and machine learning preprocessing.

For example, a student-performance dataset can be loaded, inspected, cleaned, filtered, and analysed to calculate average marks and compare academic performance.

---

## 3. Matplotlib – Data Visualisation

Matplotlib is a Python library used to create graphs, charts, and other visual representations of data.

It helps convert numerical information into understandable visual formats, making it easier to identify patterns, trends, and differences.

The `pyplot` module provides a simple interface for creating different types of visualisations.

### Main Features

- Creates different types of charts and graphs.
- Displays comparisons between different categories.
- Represents numerical distributions.
- Customises chart titles, labels, and legends.
- Controls figure size and layout.
- Supports multiple graphs within a single figure.
- Works with NumPy arrays and Pandas DataFrames.

### Important Functions

| Function | Description |
|---|---|
| `plt.figure()` | Creates a new figure. |
| `plt.plot()` | Creates a line graph. |
| `plt.bar()` | Creates a bar chart. |
| `plt.hist()` | Creates a histogram. |
| `plt.scatter()` | Creates a scatter plot. |
| `plt.pie()` | Creates a pie chart. |
| `plt.subplots()` | Creates multiple plotting areas. |
| `plt.title()` | Adds a chart title. |
| `plt.xlabel()` | Labels the X-axis. |
| `plt.ylabel()` | Labels the Y-axis. |
| `plt.legend()` | Displays the chart legend. |
| `plt.grid()` | Adds grid lines. |
| `plt.xticks()` | Controls X-axis tick positions and labels. |
| `plt.tight_layout()` | Adjusts spacing between plot elements. |
| `plt.show()` | Displays the visualisation. |

### Different Types of Charts

- **Line Chart:** Shows changes and trends over time or across ordered values.
- **Bar Chart:** Compares values between different categories.
- **Histogram:** Displays the frequency distribution of numerical data.
- **Scatter Plot:** Shows the relationship between two numerical variables.
- **Pie Chart:** Represents proportions of a whole.

### Practical Applications

Matplotlib is used in scientific research, business reporting, statistical analysis, financial visualisation, and exploratory data analysis.

For example, it can display student marks, compare attendance, represent sales figures, and show the relationship between study hours and academic results.

---

## 4. Seaborn – Statistical Data Visualisation

Seaborn is a Python library built on top of Matplotlib. It is designed to create attractive and informative statistical visualisations with relatively simple code.

It works particularly well with Pandas DataFrames and provides specialised functions for understanding statistical relationships and distributions.

### Main Features

- Creates statistical graphs and visualisations.
- Displays relationships between numerical variables.
- Visualises correlations using heatmaps.
- Identifies distributions and possible outliers.
- Supports different colour palettes and visual themes.
- Creates multiple pairwise comparisons.
- Simplifies statistical data exploration.

### Important Functions

| Function | Description |
|---|---|
| `sns.set_theme()` | Applies a visual theme. |
| `sns.histplot()` | Displays numerical data distribution. |
| `sns.boxplot()` | Shows data distribution, quartiles, and potential outliers. |
| `sns.heatmap()` | Displays matrix values using colours. |
| `sns.pairplot()` | Creates pairwise visual comparisons between variables. |
| `sns.scatterplot()` | Creates a statistical scatter plot. |
| `sns.barplot()` | Displays categorical data with an estimated statistical value. |
| `sns.lineplot()` | Creates a statistical line graph. |
| `sns.countplot()` | Displays the frequency of categorical observations. |
| `sns.regplot()` | Displays a scatter plot with a fitted regression line. |

### Important Concepts

**Heatmap:** A heatmap represents numerical values through different colours. It is especially useful for visualising correlation matrices and identifying relationships between numerical variables.

**Pairplot:** A pairplot creates multiple graphs to compare numerical variables with one another. It helps identify patterns, distributions, and possible relationships within a dataset.

**Boxplot:** A boxplot summarises a numerical distribution using the median, quartiles, and potential outliers.

**Correlation:** Correlation measures the strength and direction of a statistical relationship between variables. It does not, by itself, prove that one variable causes another.

### Practical Applications

Seaborn is useful in exploratory data analysis, statistical research, machine learning, business intelligence, and identifying relationships between different variables.

---

# How These Libraries Work Together

NumPy, Pandas, Matplotlib, and Seaborn are frequently used together in data science and machine learning projects.

Each library performs a different role:

| Library | Main Responsibility |
|---|---|
| NumPy | Numerical calculations and array operations. |
| Pandas | Data organisation, manipulation, and cleaning. |
| Matplotlib | Creating and customising graphs. |
| Seaborn | Statistical visualisation and relationship analysis. |

### Typical Data Analysis Workflow

1. **Data Collection:** Obtain information from a CSV file or another data source.
2. **Data Inspection:** Use Pandas to understand the dataset's structure.
3. **Data Cleaning:** Identify and handle missing or duplicate values.
4. **Numerical Processing:** Use NumPy for mathematical and numerical operations.
5. **Exploratory Analysis:** Calculate descriptive statistics and investigate the data.
6. **Visualisation:** Use Matplotlib and Seaborn to create graphs and statistical plots.
7. **Interpretation:** Examine the results and identify meaningful patterns.

# Other Practical Topics

In addition to the four main libraries, this repository includes introductory Python programming exercises covering:

- Variables and data types.
- Operators and expressions.
- Conditional statements.
- Loops and iterations.
- Strings and collections.
- Lists, tuples, dictionaries, and sets.
- Functions and lambda expressions.
- Exception handling.
- File handling and basic input/output operations.
- Exploratory Data Analysis (EDA).
- Heatmaps and pairplots.

These exercises provide practical experience with Python programming and the application of data analysis libraries.

# Conclusion

This repository brings together Python programming exercises and practical applications of essential data analysis libraries. It demonstrates how numerical computing, data manipulation, statistical analysis, and visualisation contribute to understanding and working with datasets.

The purpose is to develop practical programming skills and build a foundation for further learning in Data Science, Artificial Intelligence, and Machine Learning.
