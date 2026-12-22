# Python Assignment 2: Data Structures & Conditional Statements

## 📌 Project Overview

This project focuses on practicing Python fundamentals, including Lists, Dictionaries, Sets, Operators, and Conditional Statements.

The assignment covers creating and modifying data structures, accessing elements, performing mathematical and set operations, and using conditional statements to categorize performance based on user input.

These concepts provide a strong foundation for learning Python and applying it to real-world data analysis.

## 🎯 Objectives

- Understand list creation, modification, and accessing elements.
- Perform different list operations using built-in methods.
- Create and manipulate dictionaries.
- Understand set properties and perform set operations.
- Apply Python operators and conditional statements.
- Develop logical thinking and problem-solving skills.

## 🛠️ Tools & Technologies

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Concepts:** Lists, Dictionaries, Sets, Operators, If-Else Statements

## 📚 Assignment Tasks

### 1. Lists – Creation, Modification and Access

#### List Creation
- Create an `age_list` containing five integer values.
- Create a `name_list` containing five student names.

#### List Operations and Modifications

Perform the following operations:

| Operation | Method Used | Description |
|---|---|---|
| Append | `append()` | Add `"Yazhini"` to the name list |
| Insert | `insert()` | Insert age `30` at index 2 |
| Remove | `remove()` | Remove `"Yazhini"` from the name list |
| Pop | `pop()` | Remove the last element from the age list |
| Extend | `extend()` | Add multiple ages to the age list |
| Sort | `sort()` | Sort ages in descending order |
| Maximum | `max()` | Find the highest age |
| Minimum | `min()` | Find the lowest age |
| Sum | `sum()` | Calculate the total of all ages |

#### Accessing List Elements

- Access the first element of `name_list`.
- Access the last element of `name_list`.
- Extract elements from index 2 to index 4.
- Display the name list in reverse order.

**Python Concepts Used:**
- List indexing and slicing
- List modification
- Built-in list methods
- Mathematical functions

### 2. Dictionaries – Creation, Modification and Access

Create a dictionary named `student_marks` containing five students and their marks (between 0 and 100).

Perform the following operations:

| Operation | Method Used | Description |
|---|---|---|
| Access | Dictionary Key | Retrieve a specific student's mark |
| Add | Key-value assignment | Add `"Janani"` with a mark of 80 |
| Update | Key-value assignment | Update an existing student's mark to 82 |
| Display Keys | `keys()` | Print all student names |
| Display Values | `values()` | Print all student marks |
| Display Items | `items()` | Print all student names with their marks |

**Python Concepts Used:**
- Dictionary creation
- Key-value pairs
- Accessing dictionary elements
- Adding and updating values
- Dictionary built-in methods

### 3. Sets – Operations

#### Set Creation

Create a set using the following values:

```python
my_set = {'a', 'e', 'i', 'o', 'u', 'a', 'a', 'i'}
```

**Observation:**

- Sets automatically remove duplicate elements.
- Each unique element appears only once.
- Sets are unordered collections, so the output order is not guaranteed.

#### Set Modification

Attempt to modify an element using:

```python
my_set[4] = 's'
```

**Observation:**

- This operation raises a `TypeError`.
- Sets do not support indexing because they are unordered.
- Individual elements cannot be accessed or modified using an index.

#### Union and Intersection

Create two sets:

```python
set1 = {1, 3, 5, 7, 9}
set2 = {2, 3, 5, 8, 10}
```

Perform the following operations:

| Operation | Method | Description |
|---|---|---|
| Union | `union()` or `\|` | Combines all unique elements from both sets |
| Intersection | `intersection()` or `&` | Returns the common elements in both sets |

**Python Concepts Used:**
- Set creation
- Duplicate removal
- Set properties
- Union operation
- Intersection operation

### 4. Operators and Conditional Statements (IF, ELIF, ELSE)

#### Performance Category Program

Develop a Python program that accepts a score from the user between 0 and 10 (inclusive).

Categorize the performance based on the following conditions:

| Score Range | Performance Category |
|---|---|
| Greater than 7 | Above Average |
| 4 to 7 (inclusive) | Average |
| Less than 4 | Below Average |

**Program Requirements:**

- Accept a score from the user.
- Check the score using `if`, `elif`, and `else`.
- Display the corresponding performance category.
- Display an encouraging message based on the category.
- Handle invalid scores outside the range of 0 to 10.

**Example Messages:**

- **Above Average:** Excellent performance! Keep up the good work.
- **Average:** Good effort! Continue practicing to improve.
- **Below Average:** Consistent practice will help improve your performance.

**Python Concepts Used:**
- User input
- Comparison operators
- Conditional statements
- Logical thinking
- Input validation

## 📂 Repository Structure

```text
Python-Assignment-2/
│
├── Python_Assignment_2.ipynb
└── README.md
```

## 📖 Key Learning Outcomes

Through this assignment, I practiced:

- Creating and modifying Python lists.
- Using list methods and built-in functions.
- Managing student information using dictionaries.
- Understanding set properties and removing duplicates.
- Performing union and intersection operations.
- Applying conditional statements to solve problems.
- Using comparison operators and validating user input.

## 🚀 Conclusion

This assignment helped me improve my understanding of Python data structures and conditional statements. Practicing these concepts has strengthened my programming fundamentals and prepared me to work with more complex data manipulation and analysis tasks.

## 👨‍💻 About Me

I am an **Aspiring Data Analyst** currently developing my technical skills through practical assignments and projects.

### Skills I am Developing
- Python
- SQL & MySQL
- Microsoft Excel
- Power BI

I believe in continuous learning and improving my technical knowledge by building practical projects and maintaining a GitHub portfolio.
