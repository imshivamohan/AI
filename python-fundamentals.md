# Python Programming Fundamentals

This guide provides comprehensive examples for the core Python programming concepts with detailed inline comments.

## 1. Variables and Data Types

Variables are symbolic names that store data values. Python has several built-in data types.

```python
# Basic variable assignment with different data types
age = 25                    # Store an integer value in variable 'age'
name = "Alice"              # Store a string in variable 'name'
print(f"{name} is {age} years old")  # Print formatted string with variable values

height = 5.9                # Float (decimal number)
is_student = True           # Boolean value (True or False)
print(height, is_student)   # Print multiple variables

# Check data types using type() function
print(type(age))            # <class 'int'>
print(type(name))           # <class 'str'>
print(type(height))         # <class 'float'>
print(type(is_student))     # <class 'bool'>

# Complex data types
numbers_list = [1, 2, 3, 4, 5]          # List - ordered, mutable collection
coordinates = (10.5, 20.3)              # Tuple - ordered, immutable collection
student_info = {"name": "Bob", "age": 22} # Dictionary - key-value pairs
unique_numbers = {1, 2, 3, 4}           # Set - unordered, unique elements
score = None                             # NoneType - represents absence of value
```

## 2. Operators

Operators are special symbols that perform operations on variables and values.

### Arithmetic Operators

```python
# Arithmetic operators perform mathematical operations
a = 10                      # First operand
b = 3                       # Second operand

print(a + b)                # Addition: 10 + 3 = 13
print(a - b)                # Subtraction: 10 - 3 = 7
print(a * b)                # Multiplication: 10 * 3 = 30
print(a / b)                # Division: 10 / 3 = 3.333... (float result)
print(a // b)               # Floor Division: 10 // 3 = 3 (integer result)
print(a % b)                # Modulus: 10 % 3 = 1 (remainder)
print(a ** b)               # Exponent: 10^3 = 1000 (power operation)
```

### Comparison Operators

```python
# Comparison operators compare two values and return True/False
x, y = 5, 8                 # Multiple assignment in one line

print(x == y)               # Equal to: 5 == 8 = False
print(x != y)               # Not equal to: 5 != 8 = True
print(x > y)                # Greater than: 5 > 8 = False
print(x < y)                # Less than: 5 < 8 = True
print(x >= y)               # Greater than or equal: 5 >= 8 = False
print(x <= y)               # Less than or equal: 5 <= 8 = True
```

### Logical Operators

```python
# Logical operators combine boolean expressions
p, q = True, False          # Boolean variables for testing

print(p and q)              # Logical AND: True and False = False
print(p or q)               # Logical OR: True or False = True
print(not p)                # Logical NOT: not True = False
```

### Assignment Operators

```python
# Assignment operators assign values to variables with operations
num = 10                    # Basic assignment
print(f"Initial: {num}")    # Display initial value

num += 5                    # Same as: num = num + 5
print(f"After +=: {num}")   # 10 + 5 = 15

num -= 3                    # Same as: num = num - 3
print(f"After -=: {num}")   # 15 - 3 = 12

num *= 2                    # Same as: num = num * 2
print(f"After *=: {num}")   # 12 * 2 = 24

num //= 4                   # Same as: num = num // 4
print(f"After //=: {num}")  # 24 // 4 = 6
```

## 3. Control Flow

Control flow statements determine the execution order of code based on conditions.

### Conditional Statements (if-elif-else)

```python
# if-elif-else allows different code paths based on conditions
score = 85                  # Test score variable

if score >= 90:             # First condition: check if score is 90 or above
    print("Grade: A")       # Execute if condition is True
elif score >= 80:           # Second condition: check if score is 80-89
    print("Grade: B")       # Execute if first is False and this is True
elif score >= 70:           # Third condition: check if score is 70-79
    print("Grade: C")       # Execute if previous conditions are False
else:                       # Default case: all conditions are False
    print("Grade: F")       # Execute when no condition matches
```

### For Loops

```python
# for loops iterate over sequences (lists, strings, ranges)
fruits = ["apple", "banana", "cherry"]  # List to iterate over
print("Iterating through list:")
for fruit in fruits:        # Loop through each item in the list
    print(f"- {fruit}")     # Print each fruit with a dash

# Using range() function for numerical loops
print("Using range:")
for i in range(3):          # Loop from 0 to 2 (3 iterations)
    print(f"Number: {i}")   # Print current number

print("Using range with start/stop:")
for i in range(2, 5):       # Loop from 2 to 4 (start=2, stop=5)
    print(f"Value: {i}")    # Print values 2, 3, 4
```

### While Loops

```python
# while loops continue executing as long as condition is True
count = 0                   # Initialize counter variable
while count < 3:            # Continue while condition is True
    print(f"Count is: {count}")  # Print current count
    count += 1              # Increment counter (IMPORTANT: prevents infinite loop)
```

### Break and Continue

```python
# break and continue control loop execution
for i in range(5):          # Loop from 0 to 4
    if i == 2:              # Check if current number is 2
        continue            # Skip rest of this iteration, go to next
    if i == 4:              # Check if current number is 4
        break               # Exit the loop completely
    print(f"Processing: {i}")  # This prints for i = 0, 1, 3
```

## 4. Functions

Functions are reusable blocks of code that perform specific tasks.

### Basic Function Definition

```python
# Function definition using def keyword
def greet():                # Function with no parameters
    print("Hello, World!")  # Function body (indented)

greet()                     # Call the function to execute it
```

### Functions with Parameters

```python
# Function that accepts input parameters
def add_numbers(x, y):      # Function with two parameters
    result = x + y          # Perform calculation
    return result           # Return the computed value

# Call function with arguments and store result
answer = add_numbers(5, 3)  # Pass 5 and 3 as arguments
print(f"5 + 3 = {answer}")  # Print the returned result
```

### Default Parameters

```python
# Functions can have default parameter values
def introduce(name, age=18): # age has default value of 18
    return f"Hi, I'm {name} and I'm {age} years old"

# Call with one argument (uses default age)
print(introduce("Alice"))   # Uses default age=18

# Call with two arguments (overrides default)
print(introduce("Bob", 25)) # Uses provided age=25
```

### Multiple Return Values

```python
# Functions can return multiple values as a tuple
def get_name_age():         # Function returning multiple values
    return "Charlie", 30    # Returns tuple of (name, age)

# Unpack returned values into separate variables
name, age = get_name_age()  # Tuple unpacking
print(f"Name: {name}, Age: {age}")  # Use the unpacked values
```

### Variable Arguments

```python
# Functions can accept variable number of arguments using *args
def calculate_sum(*numbers): # *args collects all arguments into a tuple
    total = 0               # Initialize sum variable
    for num in numbers:     # Iterate through all passed arguments
        total += num        # Add each number to total
    return total            # Return final sum

# Call with different numbers of arguments
print(calculate_sum(1, 2, 3))        # Sum of 3 numbers = 6
print(calculate_sum(1, 2, 3, 4, 5))  # Sum of 5 numbers = 15
```

### Lambda Functions

```python
# Lambda functions are anonymous (unnamed) functions for simple operations
square = lambda x: x ** 2   # Create lambda function that squares a number
print(square(4))            # Call lambda function: 4^2 = 16

# Lambda with multiple parameters
multiply = lambda a, b: a * b  # Lambda function for multiplication
print(multiply(3, 7))       # Call lambda: 3 * 7 = 21
```

## 5. Lists

Lists are ordered, mutable collections that can store multiple items.

### Creating and Accessing Lists

```python
# Different ways to create lists
empty_list = []             # Create empty list
numbers = [1, 2, 3, 4, 5]   # Create list with integers
mixed_list = [1, "hello", 3.14, True]  # List with different data types

# Accessing list elements using indexing
fruits = ["apple", "banana", "cherry", "date"]
print(fruits[0])            # First item: index 0 = "apple"
print(fruits[-1])           # Last item: negative index = "date"
print(fruits[1])            # Second item: index 1 = "banana"
```

### List Slicing

```python
# Slicing extracts portions of lists using [start:stop:step]
fruits = ["apple", "banana", "cherry", "date"]

print(fruits[0:2])          # Items from index 0 to 1 (2 excluded)
print(fruits[-2:])          # Last 2 items using negative indexing
print(fruits[:-1])          # All items except the last one
print(fruits[::2])          # Every second item (step = 2)
```

### Adding Elements to Lists

```python
# Different methods to add elements to lists
shopping = ["milk", "bread"]  # Initial list
print(f"Original: {shopping}")

shopping.append("eggs")     # Add single item at the end
print(f"After append: {shopping}")

shopping.insert(1, "butter")  # Insert item at specific position (index 1)
print(f"After insert: {shopping}")

shopping.extend(["cheese", "meat"])  # Add multiple items at once
print(f"After extend: {shopping}")
```

### Removing Elements from Lists

```python
# Different methods to remove elements from lists
colors = ["red", "green", "blue", "green", "yellow"]
print(f"Original: {colors}")

colors.remove("green")      # Remove first occurrence of "green"
print(f"After remove: {colors}")

removed_color = colors.pop()  # Remove and return last item
print(f"After pop: {colors}")
print(f"Popped item: {removed_color}")

colors.pop(0)               # Remove item at specific index (0)
print(f"After pop(0): {colors}")
```

### List Methods

```python
# Useful list methods for manipulation and information
nums = [3, 1, 4, 1, 5]      # Sample list with duplicate values
print(f"Original: {nums}")

print(len(nums))            # Get number of items in list
print(nums.count(1))        # Count occurrences of value 1
print(nums.index(4))        # Get index of first occurrence of 4

nums.sort()                 # Sort list in ascending order (in-place)
print(f"After sort: {nums}")

nums.reverse()              # Reverse the order of items (in-place)
print(f"After reverse: {nums}")
```

## 6. Dictionaries

Dictionaries are unordered collections of key-value pairs.

### Creating and Accessing Dictionaries

```python
# Creating dictionaries with key-value pairs
empty_dict = {}             # Create empty dictionary
student = {                 # Create dictionary with initial data
    "name": "Alice",        # String key with string value
    "age": 20,              # String key with integer value
    "major": "Computer Science"  # String key with string value
}

# Accessing dictionary values
print(student["name"])      # Direct access using key (raises KeyError if not found)
print(student.get("age"))   # Safe access using get() method
print(student.get("grade", "N/A"))  # get() with default value if key not found
```

### Adding and Updating Dictionary Values

```python
# Adding new key-value pairs and updating existing ones
student["grade"] = "A"      # Add new key-value pair
student["age"] = 21         # Update existing value
print(f"After updates: {student}")
```

### Dictionary Methods

```python
# Essential dictionary methods for accessing data
grades = {"math": 95, "science": 88, "english": 92}
print(f"Grades: {grades}")

print(list(grades.keys()))    # Get all keys as a list
print(list(grades.values()))  # Get all values as a list
print(list(grades.items()))   # Get all key-value pairs as list of tuples
```

### Iterating Through Dictionaries

```python
# Different ways to loop through dictionary data
grades = {"math": 95, "science": 88, "english": 92}

# Iterate through key-value pairs
print("Subject and grades:")
for subject, grade in grades.items():  # Unpack key-value pairs
    print(f"  {subject}: {grade}")

# Iterate through keys only
print("Just subjects:")
for subject in grades.keys():   # Loop through keys
    print(f"  - {subject}")

# Note: You can also iterate through values using grades.values()
```

### Removing Items from Dictionaries

```python
# Methods to remove items from dictionaries
inventory = {"apples": 50, "bananas": 30, "oranges": 25}
print(f"Original: {inventory}")

# Remove specific key and return its value
removed_value = inventory.pop("bananas")
print(f"After pop: {inventory}")
print(f"Removed value: {removed_value}")

# Remove and return last inserted key-value pair
last_item = inventory.popitem()
print(f"After popitem: {inventory}")
print(f"Last item: {last_item}")  # Returns tuple (key, value)
```

### Dictionary Comprehension

```python
# Create dictionaries using comprehension (compact syntax)
numbers = [1, 2, 3, 4, 5]
# Create dictionary where key=number, value=square of number
squares = {num: num**2 for num in numbers}
print(f"Squares: {squares}")  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### Nested Dictionaries

```python
# Dictionaries can contain other dictionaries as values
school = {
    "students": {            # Nested dictionary for students
        "alice": {"age": 20, "grade": "A"},
        "bob": {"age": 19, "grade": "B"}
    },
    "teachers": ["Mr. Smith", "Ms. Johnson"]  # List as dictionary value
}

# Access nested dictionary values using multiple keys
print(school["students"]["alice"]["grade"])  # Access Alice's grade
print(school["teachers"])    # Access teachers list
```

---

## Summary

These examples demonstrate the fundamental building blocks of Python programming:

1. **Variables and Data Types**: Store and work with different kinds of data
2. **Operators**: Perform calculations, comparisons, and logical operations
3. **Control Flow**: Make decisions and repeat actions with conditions and loops
4. **Functions**: Create reusable code blocks for specific tasks
5. **Lists**: Store and manipulate ordered collections of items
6. **Dictionaries**: Store and access data using key-value relationships

Each concept builds upon the others, forming the foundation for more advanced Python programming techniques.
