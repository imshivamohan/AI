# NumPy and Pandas Fundamentals

This guide provides comprehensive examples for NumPy and Pandas with detailed inline comments, building on the Python fundamentals.

## Table of Contents
1. [NumPy Arrays](#numpy-arrays)
2. [NumPy Operations](#numpy-operations)
3. [Pandas Series](#pandas-series)
4. [Pandas DataFrames](#pandas-dataframes)
5. [Data Manipulation with Pandas](#data-manipulation-with-pandas)

---

## 1. NumPy Arrays

NumPy (Numerical Python) is the foundation of scientific computing in Python, providing support for large multi-dimensional arrays and mathematical functions.

### Creating NumPy Arrays

```python
import numpy as np                    # Import NumPy with standard alias

# Creating arrays from Python lists
arr_1d = np.array([1, 2, 3, 4, 5])   # Create 1D array from list
print(f"1D array: {arr_1d}")         # Print the array
print(f"Shape: {arr_1d.shape}")      # Shape: (5,) - 5 elements in 1 dimension
print(f"Data type: {arr_1d.dtype}")  # Data type: int64 (or int32 on some systems)

# Creating 2D arrays
arr_2d = np.array([[1, 2, 3],        # Create 2D array (matrix) from nested lists
                   [4, 5, 6]])        # 2 rows, 3 columns
print(f"2D array:\n{arr_2d}")        # Print 2D array
print(f"Shape: {arr_2d.shape}")      # Shape: (2, 3) - 2 rows, 3 columns
print(f"Dimensions: {arr_2d.ndim}")  # Number of dimensions: 2

# Creating 3D arrays
arr_3d = np.array([[[1, 2], [3, 4]], # Create 3D array from nested lists
                   [[5, 6], [7, 8]]]) # 2x2x2 array
print(f"3D array:\n{arr_3d}")        # Print 3D array
print(f"Shape: {arr_3d.shape}")      # Shape: (2, 2, 2)
```

### Array Creation Functions

```python
# Creating arrays filled with zeros
zeros_array = np.zeros(5)             # Create 1D array of 5 zeros
print(f"Zeros array: {zeros_array}")  # [0. 0. 0. 0. 0.]

zeros_2d = np.zeros((3, 4))           # Create 2D array: 3 rows, 4 columns of zeros
print(f"2D zeros:\n{zeros_2d}")      # 3x4 matrix filled with zeros

# Creating arrays filled with ones
ones_array = np.ones(4)               # Create 1D array of 4 ones
print(f"Ones array: {ones_array}")   # [1. 1. 1. 1.]

ones_2d = np.ones((2, 3))             # Create 2D array: 2 rows, 3 columns of ones
print(f"2D ones:\n{ones_2d}")        # 2x3 matrix filled with ones

# Creating arrays with specific values
full_array = np.full(5, 7)            # Create array of 5 elements, all filled with 7
print(f"Full array: {full_array}")   # [7 7 7 7 7]

# Creating arrays with ranges
arange_array = np.arange(0, 10, 2)    # Create array from 0 to 9 with step 2
print(f"Arange: {arange_array}")     # [0 2 4 6 8]

linspace_array = np.linspace(0, 1, 5) # Create 5 evenly spaced numbers from 0 to 1
print(f"Linspace: {linspace_array}") # [0.   0.25 0.5  0.75 1.  ]

# Creating identity matrix
identity = np.eye(3)                  # Create 3x3 identity matrix
print(f"Identity matrix:\n{identity}") # 3x3 matrix with 1s on diagonal, 0s elsewhere

# Creating random arrays
random_array = np.random.rand(3)      # 3 random numbers between 0 and 1
print(f"Random array: {random_array}")

random_int = np.random.randint(1, 10, size=5) # 5 random integers between 1-9
print(f"Random integers: {random_int}")
```

### Array Indexing and Slicing

```python
# 1D array indexing
arr = np.array([10, 20, 30, 40, 50])  # Create sample 1D array
print(f"Array: {arr}")                # [10 20 30 40 50]

print(f"First element: {arr[0]}")     # Index 0: 10
print(f"Last element: {arr[-1]}")     # Negative index: 50
print(f"Third element: {arr[2]}")     # Index 2: 30

# 1D array slicing
print(f"First 3 elements: {arr[:3]}")    # Slice from start to index 2: [10 20 30]
print(f"Last 2 elements: {arr[-2:]}")    # Slice last 2 elements: [40 50]
print(f"Middle elements: {arr[1:4]}")    # Slice from index 1 to 3: [20 30 40]
print(f"Every other element: {arr[::2]}") # Step by 2: [10 30 50]

# 2D array indexing
arr_2d = np.array([[1, 2, 3, 4],      # Create 2D array for demonstration
                   [5, 6, 7, 8],      # 3 rows, 4 columns
                   [9, 10, 11, 12]])
print(f"2D array:\n{arr_2d}")

print(f"Element at [1,2]: {arr_2d[1, 2]}")  # Row 1, column 2: 7
print(f"First row: {arr_2d[0, :]}")         # All columns of row 0: [1 2 3 4]
print(f"First column: {arr_2d[:, 0]}")      # All rows of column 0: [1 5 9]
print(f"Subarray:\n{arr_2d[1:3, 1:3]}")    # Rows 1-2, columns 1-2

# Boolean indexing
arr = np.array([1, 5, 3, 8, 2, 7])    # Sample array for boolean indexing
mask = arr > 4                         # Create boolean mask: [False True False True False True]
print(f"Original array: {arr}")       # [1 5 3 8 2 7]
print(f"Boolean mask: {mask}")        # [False True False True False True]
print(f"Elements > 4: {arr[mask]}")   # Use mask to filter: [5 8 7]
print(f"Elements > 4 (direct): {arr[arr > 4]}") # Direct boolean indexing: [5 8 7]
```

### Array Shapes and Reshaping

```python
# Understanding array shapes
arr_1d = np.arange(12)                 # Create 1D array with 12 elements: [0,1,2,...,11]
print(f"Original 1D array: {arr_1d}") # [0 1 2 3 4 5 6 7 8 9 10 11]
print(f"Shape: {arr_1d.shape}")       # Shape: (12,)
print(f"Size (total elements): {arr_1d.size}") # Total elements: 12

# Reshape to 2D
arr_2d = arr_1d.reshape(3, 4)          # Reshape to 3 rows, 4 columns
print(f"Reshaped to 2D (3x4):\n{arr_2d}")
print(f"New shape: {arr_2d.shape}")   # Shape: (3, 4)

# Reshape to 3D  
arr_3d = arr_1d.reshape(2, 2, 3)       # Reshape to 2x2x3 (2 matrices of 2x3)
print(f"Reshaped to 3D (2x2x3):\n{arr_3d}")
print(f"New shape: {arr_3d.shape}")   # Shape: (2, 2, 3)

# Automatic dimension calculation
arr_auto = arr_1d.reshape(4, -1)       # -1 means "calculate this dimension"
print(f"Auto reshape (4x?):\n{arr_auto}") # NumPy calculates: 4x3
print(f"Auto shape: {arr_auto.shape}") # Shape: (4, 3)

# Flattening arrays
arr_flat = arr_2d.flatten()            # Convert any dimensional array to 1D
print(f"Flattened array: {arr_flat}") # Back to 1D: [0 1 2 3 4 5 6 7 8 9 10 11]

# Transpose (swap rows and columns)
arr_transposed = arr_2d.T              # Transpose: swap rows and columns
print(f"Original (3x4):\n{arr_2d}")
print(f"Transposed (4x3):\n{arr_transposed}")
print(f"Transposed shape: {arr_transposed.shape}") # Shape: (4, 3)
```

---

## 2. NumPy Operations

NumPy provides efficient mathematical operations on arrays.

### Arithmetic Operations

```python
# Element-wise operations on arrays
arr1 = np.array([1, 2, 3, 4])         # First array
arr2 = np.array([5, 6, 7, 8])         # Second array
print(f"Array 1: {arr1}")             # [1 2 3 4]
print(f"Array 2: {arr2}")             # [5 6 7 8]

# Basic arithmetic operations (element-wise)
print(f"Addition: {arr1 + arr2}")      # [6  8 10 12]
print(f"Subtraction: {arr1 - arr2}")   # [-4 -4 -4 -4]
print(f"Multiplication: {arr1 * arr2}") # [5 12 21 32]
print(f"Division: {arr2 / arr1}")      # [5.   3.   2.33 2.  ]
print(f"Power: {arr1 ** 2}")           # [1  4  9 16]
print(f"Modulus: {arr2 % arr1}")       # [0 0 1 0]

# Using NumPy functions (same results as operators)
print(f"np.add: {np.add(arr1, arr2)}")       # Same as arr1 + arr2
print(f"np.multiply: {np.multiply(arr1, arr2)}") # Same as arr1 * arr2
print(f"np.power: {np.power(arr1, 2)}")      # Same as arr1 ** 2

# Operations with scalars (broadcasting)
print(f"Add scalar: {arr1 + 10}")      # [11 12 13 14] - adds 10 to each element
print(f"Multiply scalar: {arr1 * 3}")  # [3  6  9 12] - multiplies each element by 3
print(f"Divide scalar: {arr1 / 2}")    # [0.5 1.  1.5 2. ] - divides each element by 2
```

### Mathematical Functions

```python
# Mathematical functions on arrays
arr = np.array([1, 4, 9, 16, 25])      # Sample array
print(f"Original array: {arr}")       # [1  4  9 16 25]

# Basic math functions
print(f"Square root: {np.sqrt(arr)}")  # [1. 2. 3. 4. 5.]
print(f"Absolute value: {np.abs([-1, -2, 3, -4])}")  # [1 2 3 4]
print(f"Exponential: {np.exp([0, 1, 2])}")    # [1.    2.72  7.39] (e^x)
print(f"Natural log: {np.log([1, 2.72, 7.39])}")  # [0.   1.   2.] (ln(x))

# Trigonometric functions (input in radians)
angles = np.array([0, np.pi/4, np.pi/2, np.pi])  # Common angles
print(f"Angles: {angles}")             # [0.   0.79 1.57 3.14]
print(f"Sine: {np.sin(angles)}")       # [0.   0.71 1.   0.]
print(f"Cosine: {np.cos(angles)}")     # [1.    0.71  0.  -1.]
print(f"Tangent: {np.tan(angles[:3])}")# [0.   1.   inf] (avoid tan(π))

# Rounding functions
decimal_arr = np.array([1.234, 2.567, 3.891])
print(f"Original: {decimal_arr}")      # [1.234 2.567 3.891]
print(f"Round: {np.round(decimal_arr, 2)}")    # [1.23 2.57 3.89] - 2 decimal places
print(f"Floor: {np.floor(decimal_arr)}")       # [1. 2. 3.] - round down
print(f"Ceiling: {np.ceil(decimal_arr)}")      # [2. 3. 4.] - round up
```

### Statistical Operations

```python
# Statistical functions on arrays
data = np.array([10, 15, 20, 25, 30, 35, 40])  # Sample data
print(f"Data: {data}")                 # [10 15 20 25 30 35 40]

# Basic statistics
print(f"Sum: {np.sum(data)}")          # 175 - sum of all elements
print(f"Mean: {np.mean(data)}")        # 25.0 - average value
print(f"Median: {np.median(data)}")    # 25.0 - middle value
print(f"Standard deviation: {np.std(data)}")    # 10.0 - measure of spread
print(f"Variance: {np.var(data)}")     # 100.0 - square of std deviation

# Min and max operations
print(f"Minimum: {np.min(data)}")      # 10 - smallest value
print(f"Maximum: {np.max(data)}")      # 40 - largest value
print(f"Range: {np.max(data) - np.min(data)}") # 30 - difference between max and min
print(f"Min index: {np.argmin(data)}") # 0 - index of minimum value
print(f"Max index: {np.argmax(data)}") # 6 - index of maximum value

# 2D array statistics
matrix = np.array([[1, 2, 3],          # 2D array for axis operations
                   [4, 5, 6],          # 2 rows, 3 columns
                   [7, 8, 9]])
print(f"Matrix:\n{matrix}")

# Statistics along different axes
print(f"Sum all elements: {np.sum(matrix)}")       # 45 - sum of all elements
print(f"Sum along rows (axis=0): {np.sum(matrix, axis=0)}")  # [12 15 18] - column sums
print(f"Sum along columns (axis=1): {np.sum(matrix, axis=1)}")# [6 15 24] - row sums
print(f"Mean along rows: {np.mean(matrix, axis=0)}")         # [4. 5. 6.] - column means
print(f"Mean along columns: {np.mean(matrix, axis=1)}")      # [2. 5. 8.] - row means
```

### Array Comparison and Logic

```python
# Comparison operations
arr1 = np.array([1, 5, 3, 8, 2])       # First array
arr2 = np.array([2, 4, 3, 6, 4])       # Second array
print(f"Array 1: {arr1}")              # [1 5 3 8 2]
print(f"Array 2: {arr2}")              # [2 4 3 6 4]

# Element-wise comparisons (return boolean arrays)
print(f"arr1 == arr2: {arr1 == arr2}") # [False False True False False]
print(f"arr1 > arr2: {arr1 > arr2}")   # [False True False True False]
print(f"arr1 < arr2: {arr1 < arr2}")   # [True False False False True]

# Logical operations
bool_arr1 = np.array([True, False, True, False])   # Boolean array 1
bool_arr2 = np.array([True, True, False, False])   # Boolean array 2
print(f"Boolean array 1: {bool_arr1}")  # [True False True False]
print(f"Boolean array 2: {bool_arr2}")  # [True True False False]

print(f"Logical AND: {np.logical_and(bool_arr1, bool_arr2)}")  # [True False False False]
print(f"Logical OR: {np.logical_or(bool_arr1, bool_arr2)}")    # [True True True False]
print(f"Logical NOT: {np.logical_not(bool_arr1)}")             # [False True False True]

# Conditional operations
arr = np.array([-2, -1, 0, 1, 2])      # Sample array with negative/positive values
print(f"Original: {arr}")              # [-2 -1  0  1  2]

# np.where: element-wise conditional selection
result = np.where(arr >= 0, arr, 0)     # If >= 0 keep value, else set to 0
print(f"Replace negatives with 0: {result}")  # [0 0 0 1 2]

positive_negative = np.where(arr > 0, 'pos', 'neg')  # Classify as positive/negative
print(f"Pos/Neg classification: {positive_negative}") # ['neg' 'neg' 'neg' 'pos' 'pos']
```

---
## Summary

This guide covered the essential NumPy operations:

### NumPy Key Concepts:
1. **Array Creation**: `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`
2. **Array Operations**: Element-wise arithmetic, mathematical functions, statistical operations
3. **Indexing/Slicing**: Boolean indexing, fancy indexing, multi-dimensional slicing
4. **Reshaping**: `reshape()`, `flatten()`, `transpose()`

