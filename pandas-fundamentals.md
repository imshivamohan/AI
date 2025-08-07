
## 1. Pandas Series

Pandas Series is a one-dimensional labeled array that can hold any data type.

### Creating Series

```python
import pandas as pd                     # Import pandas with standard alias

# Creating Series from different data sources
# From a list
list_data = [10, 20, 30, 40, 50]       # Python list
series_from_list = pd.Series(list_data) # Create Series from list
print("Series from list:")
print(series_from_list)                # Displays with default index 0,1,2,3,4
print(f"Data type: {series_from_list.dtype}")  # int64

# From a list with custom index
cities = ['New York', 'London', 'Tokyo', 'Paris']  # Custom index labels
populations = [8.4, 9.0, 13.5, 2.1]    # Population data in millions
pop_series = pd.Series(populations, index=cities)  # Create Series with custom index
print("\nSeries with custom index:")
print(pop_series)                       # Now uses city names as index

# From a dictionary
student_grades = {                      # Dictionary with key-value pairs
    'Math': 85,
    'Science': 92,
    'English': 78,
    'History': 89
}
grades_series = pd.Series(student_grades)  # Create Series from dictionary
print("\nSeries from dictionary:")
print(grades_series)                    # Keys become index, values become data

# From NumPy array
np_array = np.array([100, 200, 300, 400])  # NumPy array
series_from_numpy = pd.Series(np_array, index=['A', 'B', 'C', 'D'])
print("\nSeries from NumPy array:")
print(series_from_numpy)
```

### Series Operations and Methods

```python
# Working with Series data
prices = pd.Series([25.50, 31.20, 28.75, 35.90, 29.40],  # Stock prices
                   index=['Mon', 'Tue', 'Wed', 'Thu', 'Fri'])  # Day labels
print("Stock prices:")
print(prices)

# Accessing Series elements
print(f"\nTuesday price: {prices['Tue']}")        # Access by label: 31.20
print(f"First price: {prices[0]}")                # Access by position: 25.50
print(f"Last price: {prices.iloc[-1]}")           # iloc for position-based access: 29.40

# Slicing Series
print(f"\nFirst 3 days: \n{prices[:3]}")          # First 3 elements
print(f"\nMid-week prices: \n{prices['Tue':'Thu']}") # Slice by labels (inclusive)

# Series arithmetic operations
print(f"\nPrices + 5: \n{prices + 5}")            # Add 5 to each price
print(f"\nPrices * 1.1 (10% increase): \n{prices * 1.1}")  # 10% price increase

# Series statistics
print(f"\nPrice statistics:")
print(f"Mean price: ${prices.mean():.2f}")        # Average price
print(f"Max price: ${prices.max():.2f}")          # Highest price
print(f"Min price: ${prices.min():.2f}")          # Lowest price
print(f"Standard deviation: ${prices.std():.2f}") # Price volatility

# Series boolean operations
high_prices = prices > 30                          # Boolean Series for prices > 30
print(f"\nHigh prices (>30): \n{high_prices}")    # Boolean mask
print(f"Days with high prices: \n{prices[high_prices]}")  # Filter using boolean mask

# Series methods
print(f"\nUnique values: {prices.nunique()}")     # Number of unique values
print(f"Value counts: \n{prices.value_counts()}")  # Count occurrences (usually for categorical data)
print(f"Is null: \n{prices.isnull()}")            # Check for missing values
print(f"Series info:")
print(prices.describe())                           # Statistical summary
```

---

## 2. Pandas DataFrames

DataFrame is a 2D labeled data structure with columns that can be of different types.

### Creating DataFrames

```python
# Creating DataFrames from different data sources
# From a dictionary of lists
employee_data = {                       # Dictionary where each key becomes a column
    'Name': ['Alice', 'Bob', 'Charlie', 'Diana', 'Eve'],
    'Age': [25, 30, 35, 28, 32],
    'City': ['New York', 'London', 'Tokyo', 'Paris', 'Sydney'],
    'Salary': [50000, 60000, 70000, 55000, 65000],
    'Experience': [2, 5, 8, 3, 6]
}

df = pd.DataFrame(employee_data)        # Create DataFrame from dictionary
print("DataFrame from dictionary:")
print(df)                               # Display the DataFrame
print(f"\nDataFrame shape: {df.shape}")  # (rows, columns): (5, 5)
print(f"Column names: {list(df.columns)}")  # List of column names
print(f"Index: {list(df.index)}")      # Row index (0, 1, 2, 3, 4)

# From a list of dictionaries
records = [                             # List where each dict is a row
    {'Name': 'Frank', 'Age': 27, 'City': 'Berlin'},
    {'Name': 'Grace', 'Age': 31, 'City': 'Madrid'},
    {'Name': 'Henry', 'Age': 29, 'City': 'Rome'}
]
df_records = pd.DataFrame(records)      # Create DataFrame from records
print("\nDataFrame from list of dictionaries:")
print(df_records)

# From NumPy arrays
np_data = np.random.randint(1, 100, size=(4, 3))  # Random 4x3 integer matrix
columns = ['Score_1', 'Score_2', 'Score_3']       # Column names
index = ['Student_A', 'Student_B', 'Student_C', 'Student_D']  # Row names
df_numpy = pd.DataFrame(np_data, columns=columns, index=index)
print("\nDataFrame from NumPy array:")
print(df_numpy)

# Creating empty DataFrame with structure
empty_df = pd.DataFrame(columns=['ID', 'Product', 'Price', 'Quantity'])
print(f"\nEmpty DataFrame structure:\n{empty_df}")
print(f"Empty DataFrame info: {empty_df.shape}")  # (0, 4) - 0 rows, 4 columns
```

### DataFrame Indexing and Selection

```python
# Working with the employee DataFrame
print("Original DataFrame:")
print(df)

# Selecting single column (returns Series)
names = df['Name']                      # Select 'Name' column
print(f"\nNames (Series):\n{names}")
print(f"Type: {type(names)}")          # <class 'pandas.core.series.Series'>

# Selecting multiple columns (returns DataFrame)
subset = df[['Name', 'Age', 'Salary']] # Select multiple columns
print(f"\nSubset (DataFrame):\n{subset}")
print(f"Type: {type(subset)}")         # <class 'pandas.core.frame.DataFrame'>

# Row selection using index
first_row = df.iloc[0]                  # Select first row by position
print(f"\nFirst row (Series):\n{first_row}")

first_three_rows = df.iloc[:3]          # Select first 3 rows
print(f"\nFirst 3 rows:\n{first_three_rows}")

# Row selection using labels (if custom index exists)
df_custom_index = df.set_index('Name')  # Set 'Name' as index
print(f"\nDataFrame with Name as index:\n{df_custom_index}")

alice_data = df_custom_index.loc['Alice']  # Select row by label
print(f"\nAlice's data:\n{alice_data}")

# Selecting specific cells
age_of_bob = df_custom_index.loc['Bob', 'Age']  # Specific cell by label
print(f"\nBob's age: {age_of_bob}")

salary_of_first = df.iloc[0, 3]         # Cell by position (row 0, column 3)
print(f"First person's salary: {salary_of_first}")

# Boolean indexing (filtering rows)
high_salary = df[df['Salary'] > 60000]  # Rows where Salary > 60000
print(f"\nHigh salary employees:\n{high_salary}")

experienced = df[df['Experience'] >= 5] # Rows where Experience >= 5
print(f"\nExperienced employees:\n{experienced}")

# Multiple conditions
young_high_earners = df[(df['Age'] < 30) & (df['Salary'] > 50000)]  # AND condition
print(f"\nYoung high earners:\n{young_high_earners}")

london_or_tokyo = df[df['City'].isin(['London', 'Tokyo'])]  # OR condition using isin
print(f"\nEmployees in London or Tokyo:\n{london_or_tokyo}")
```

### DataFrame Information and Statistics

```python
# Getting information about the DataFrame
print("DataFrame Information:")
print(f"Shape: {df.shape}")            # (5, 5) - 5 rows, 5 columns
print(f"Size: {df.size}")              # 25 - total number of elements
print(f"Columns: {list(df.columns)}")  # Column names
print(f"Data types:\n{df.dtypes}")     # Data type of each column
print(f"Memory usage:\n{df.memory_usage()}")  # Memory used by each column

# Descriptive statistics
print(f"\nDescriptive statistics:\n{df.describe()}")  # Summary stats for numeric columns

# For all columns including non-numeric
print(f"\nGeneral description:\n{df.describe(include='all')}")

# Individual column statistics
print(f"\nAge statistics:")
print(f"Mean age: {df['Age'].mean():.1f}")     # Average age
print(f"Median age: {df['Age'].median()}")     # Middle value
print(f"Age range: {df['Age'].max() - df['Age'].min()}")  # Range

print(f"\nSalary statistics:")
print(f"Total salary cost: ${df['Salary'].sum():,}")      # Sum with thousand separators
print(f"Average salary: ${df['Salary'].mean():,.0f}")     # Mean salary
print(f"Salary std dev: ${df['Salary'].std():,.0f}")      # Standard deviation

# Value counts for categorical data
print(f"\nCity distribution:\n{df['City'].value_counts()}")  # Count of each city
print(f"\nUnique cities: {df['City'].nunique()}")           # Number of unique cities
print(f"Unique city list: {df['City'].unique().tolist()}")  # List of unique cities

# Missing value analysis
print(f"\nMissing values per column:\n{df.isnull().sum()}")  # Count null values
print(f"Total missing values: {df.isnull().sum().sum()}")    # Total nulls in DataFrame
print(f"Complete rows: {df.dropna().shape[0]}")             # Rows without any nulls
```

---

## 3. Data Manipulation with Pandas

### Adding and Modifying Data

```python
# Working with a copy of the original DataFrame
df_work = df.copy()                     # Create a copy to avoid modifying original
print("Original DataFrame:")
print(df_work)

# Adding new columns
df_work['Bonus'] = df_work['Salary'] * 0.1  # 10% bonus based on salary
print(f"\nAfter adding Bonus column:\n{df_work}")

# Adding column with conditional logic
df_work['Seniority'] = df_work['Experience'].apply(
    lambda x: 'Senior' if x >= 5 else 'Junior'  # Apply function to each value
)
print(f"\nAfter adding Seniority column:\n{df_work}")

# Adding column based on multiple conditions
def categorize_employee(row):           # Function that takes entire row
    if row['Age'] < 30 and row['Experience'] < 3:
        return 'New Graduate'
    elif row['Age'] >= 30 and row['Experience'] >= 5:
        return 'Experienced Professional'
    else:
        return 'Mid-Level'

df_work['Category'] = df_work.apply(categorize_employee, axis=1)  # Apply to each row
print(f"\nAfter adding Category column:\n{df_work}")

# Modifying existing data
df_work['Salary'] = df_work['Salary'] * 1.05  # 5% salary increase for everyone
print(f"\nAfter 5% salary increase:\n{df_work[['Name', 'Salary']]}")

# Modifying specific values
df_work.loc[df_work['Name'] == 'Alice', 'City'] = 'Boston'  # Change Alice's city
print(f"\nAfter changing Alice's city:\n{df_work[['Name', 'City']]}")

# Renaming columns
df_work = df_work.rename(columns={'Experience': 'Years_Experience'})  # Rename column
print(f"\nAfter renaming column:\n{df_work.columns.tolist()}")
```

### Sorting and Filtering

```python
# Sorting operations
print("Sorting operations:")

# Sort by single column
df_sorted_age = df.sort_values('Age')   # Sort by age (ascending by default)
print(f"\nSorted by Age (ascending):\n{df_sorted_age[['Name', 'Age']]}")

# Sort by single column (descending)
df_sorted_salary_desc = df.sort_values('Salary', ascending=False)  # Descending order
print(f"\nSorted by Salary (descending):\n{df_sorted_salary_desc[['Name', 'Salary']]}")

# Sort by multiple columns
df_sorted_multi = df.sort_values(['City', 'Age'])  # First by city, then by age within city
print(f"\nSorted by City then Age:\n{df_sorted_multi[['Name', 'City', 'Age']]}")

# Advanced filtering
print(f"\n\nAdvanced Filtering:")

# String operations on columns
df_filtered = df[df['Name'].str.startswith('A')]  # Names starting with 'A'
print(f"\nNames starting with 'A':\n{df_filtered[['Name']]}")

df_long_names = df[df['Name'].str.len() > 5]     # Names longer than 5 characters
print(f"\nLong names (>5 chars):\n{df_long_names[['Name']]}")

# Numeric filtering with query method
high_performers = df.query('Salary > 55000 and Experience >= 3')  # Query string syntax
print(f"\nHigh performers (Salary>55k & Experience>=3):\n{high_performers[['Name', 'Salary', 'Experience']]}")

# Filter using isin for multiple values
target_cities = ['New York', 'London', 'Paris']
city_filter = df[df['City'].isin(target_cities)]  # Multiple city selection
print(f"\nEmployees in target cities:\n{city_filter[['Name', 'City']]}")
```

### Grouping and Aggregation

```python
# Create a more diverse dataset for grouping examples
extended_data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'Diana', 'Eve', 'Frank', 'Grace', 'Henry'],
    'Department': ['IT', 'HR', 'IT', 'Finance', 'HR', 'IT', 'Finance', 'HR'],
    'Age': [25, 30, 35, 28, 32, 27, 31, 29],
    'Salary': [50000, 45000, 70000, 55000, 48000, 60000, 58000, 47000],
    'Experience': [2, 5, 8, 3, 6, 4, 7, 5]
}

df_extended = pd.DataFrame(extended_data)
print("Extended DataFrame for grouping:")
print(df_extended)

# Basic grouping
print(f"\n\nGrouping Operations:")

# Group by single column
dept_groups = df_extended.groupby('Department')  # Group by department
print(f"\nAverage salary by department:")
print(dept_groups['Salary'].mean())             # Mean salary per department

print(f"\nEmployee count by department:")
print(dept_groups.size())                       # Count employees per department

# Multiple aggregations at once
print(f"\nMultiple aggregations by department:")
dept_stats = dept_groups['Salary'].agg(['mean', 'max', 'min', 'count'])
print(dept_stats)

# Group by multiple columns
age_dept_groups = df_extended.groupby(['Department', pd.cut(df_extended['Age'], bins=[0, 30, 40], labels=['Young', 'Older'])])
print(f"\nGrouped by Department and Age Category:")
print(age_dept_groups.size())                   # Count in each group

# Custom aggregation functions
def salary_range(x):                            # Custom function for aggregation
    return x.max() - x.min()

print(f"\nCustom aggregation (salary range by department):")
print(dept_groups['Salary'].agg(salary_range))

# Using transform (keeps original DataFrame shape)
df_extended['Dept_Avg_Salary'] = dept_groups['Salary'].transform('mean')  # Add group mean as new column
print(f"\nDataFrame with department average salary added:")
print(df_extended[['Name', 'Department', 'Salary', 'Dept_Avg_Salary']])

# Filter groups based on group properties
large_depts = dept_groups.filter(lambda x: len(x) >= 3)  # Keep only departments with 3+ employees
print(f"\nEmployees in large departments (3+ people):")
print(large_depts[['Name', 'Department']])
```

### Data Loading and Saving

```python
# Simulating data loading and saving (conceptual examples)
print("Data Loading and Saving Concepts:")

# Reading CSV files (conceptual - file would need to exist)
print("\n1. Reading CSV files:")
print("df = pd.read_csv('data.csv')                    # Basic CSV reading")
print("df = pd.read_csv('data.csv', index_col=0)       # Use first column as index")
print("df = pd.read_csv('data.csv', usecols=['Name', 'Age'])  # Read specific columns")
print("df = pd.read_csv('data.csv', nrows=100)         # Read first 100 rows only")
print("df = pd.read_csv('data.csv', skiprows=1)        # Skip first row")
print("df = pd.read_csv('data.csv', na_values=['N/A', 'NULL'])  # Custom missing value indicators")

# Saving data (conceptual)
print("\n2. Saving DataFrames:")
print("df.to_csv('output.csv', index=False)           # Save to CSV without row indices")
print("df.to_excel('output.xlsx', sheet_name='Data')  # Save to Excel")
print("df.to_json('output.json')                      # Save to JSON format")
print("df.to_html('output.html')                      # Save to HTML table")

# Actually demonstrate saving to string (for illustration)
csv_string = df.to_csv(index=False)                   # Convert to CSV string
print(f"\n3. DataFrame as CSV string (first 200 chars):")
print(csv_string[:200] + "...")

json_string = df.to_json(indent=2)                    # Convert to JSON string
print(f"\n4. DataFrame as JSON string:")
print(json_string)

# Creating sample data for different scenarios
print(f"\n5. Common data creation patterns:")

# Time series data
dates = pd.date_range('2024-01-01', periods=5, freq='D')  # 5 consecutive days
time_series_data = {
    'Date': dates,
    'Temperature': [20, 22, 19, 25, 23],
    'Humidity': [65, 70, 68, 60, 72]
}
df_timeseries = pd.DataFrame(time_series_data)
print("Time series DataFrame:")
print(df_timeseries)

# Missing data handling
data_with_nulls = {
    'A': [1, 2, None, 4, 5],
    'B': [1, None, 3, None, 5],
    'C': [1, 2, 3, 4, None]
}
df_nulls = pd.DataFrame(data_with_nulls)
print(f"\nDataFrame with missing values:")
print(df_nulls)
print(f"After dropping rows with any null:\n{df_nulls.dropna()}")
print(f"After filling nulls with 0:\n{df_nulls.fillna(0)}")
print(f"After forward fill:\n{df_nulls.fillna(method='ffill')}")  # Fill with previous valid value
```

---

## Summary

This guide covered the essential Pandas operations:

### Pandas Key Concepts:
1. **Series**: 1D labeled arrays with index-based operations
2. **DataFrames**: 2D labeled data structures with rows and columns
3. **Data Selection**: Column/row selection, boolean filtering, `.loc[]` and `.iloc[]`
4. **Data Manipulation**: Adding columns, sorting, grouping, aggregation
5. **Data I/O**: Reading from and writing to various file formats

These libraries form the foundation of data science in Python, providing efficient tools for numerical computing (NumPy) and data manipulation/analysis (Pandas). They work seamlessly together and with other scientific Python libraries.
