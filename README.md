# 🐍 Python Programming Winter Internship

### Yuva Intern | Weekly Practical Assignments

Welcome to my Python Programming Winter Internship repository! This repository contains the programs, practical assignments and learning activities completed during my internship at **Yuva Intern**.

Throughout this internship, I am learning Python programming through hands-on exercises, developing small applications and improving my logical thinking and problem-solving skills.

---

## 👩‍💻 About Me

| Details | Information |
|---|---|
| Name | G. Akshitha Reddy |
| Internship | Python Programming Winter Internship |
| Platform | Yuva Intern |
| Programming Language | Python 3 |
| Development Environment | Google Colab |
| Code Repository | GitHub |

---

## 🎯 Internship Objectives

- Understand Python programming fundamentals.
- Learn variables, data types and operators.
- Practise conditional statements and loops.
- Work with lists and dictionaries.
- Understand functions and reusable code.
- Develop interactive Python applications.
- Improve logical thinking and problem-solving skills.

---

# 📚 Week 1 – Python Basics

### Topics Covered
- Variables and Data Types
- User Input and Type Conversion
- Arithmetic Operators
- Conditional Statements
- If-Else and If-Elif-Else
- Basic Error Handling

### Objective 1: Variables, Data Types and If-Else Statements

**Description:** Created a program to accept the user's name and age, display different variable types and check voting eligibility.

**Concepts Used:** Variables, `input()`, `int()`, `float()`, `str`, `bool` and `if-else`.

### Objective 2: Simple Arithmetic Calculator

**Description:** Developed a calculator that accepts two numbers and an operator to perform arithmetic operations.

**Features:**
- Addition, subtraction, multiplication and division.
- Division-by-zero handling.
- Invalid operator handling.

**Concepts Used:** User Input, Arithmetic Operators and If-Elif-Else Statements.

**Sample Output:**

```text
Enter the first number: 6
Enter the second number: 8
Enter an operator: +
Result: 14.0
```

### Objective 3: Student Marks and Grade Calculator

**Description:** Created a program that accepts marks in five subjects and calculates the total, percentage and grade.

**Features:**
- Calculates total marks out of 500.
- Calculates percentage.
- Assigns grades based on performance.

**Grading Criteria:**

| Percentage | Grade |
|---|---|
| 90 and above | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| Below 60 | Fail |

**Concepts Used:** Lists, `append()`, `sum()`, For Loop and Conditional Statements.

---

# 🔁 Week 2 – Loops and Lists

### Topics Covered
- For Loops and While Loops
- Python Lists
- List Methods
- `range()` Function
- Random Module
- Iteration and Repetition
- Conditional Statements

### Objective 1: Multiplication Table Using For Loop

**Description:** Developed a program that accepts a number and generates its multiplication table from 1 to 10.

**Concepts Used:** For Loop, `range()`, User Input and Arithmetic Operations.

**Sample Output:**

```text
Enter a number: 5

5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
...
5 x 10 = 50
```

### Objective 2: Student Marks Management Using Lists

**Description:** Created a program to store the names and marks of ten students and analyse their academic performance.

**Features:**
- Identifies the highest scorer.
- Identifies the lowest scorer.
- Calculates the class average.
- Counts students scoring above average.

**Python Functions Used:** `append()`, `max()`, `min()`, `sum()`, `len()` and `index()`.

**Sample Test Data:**

| Student | Marks |
|---|---:|
| Rahul | 85 |
| Priya | 95 |
| Akash | 70 |
| Sneha | 90 |
| Ravi | 60 |
| Anjali | 80 |
| Kiran | 75 |
| Meena | 88 |
| Arjun | 65 |
| Divya | 92 |

**Output Summary:**

```text
Topper: Priya
Highest Marks: 95

Lowest Scorer: Ravi
Lowest Marks: 60

Class Average: 80.0
Students above average: 4
```

### Objective 3: Guess the Number Game Using While Loop

**Description:** Developed an interactive guessing game where the computer generates a random number between 1 and 100.

**Features:**
- Generates a random number.
- Provides Too High or Too Low hints.
- Counts the number of attempts.
- Ends when the correct number is guessed.

**Concepts Used:** `random.randint()`, While Loop, If-Elif-Else, Attempt Counter and `break`.

---

# 🧩 Week 3 – Functions and Dictionaries

### Topics Covered
- Python Functions
- Function Definition and Calling
- Parameters and Arguments
- Return Statement
- Dictionaries and Key-Value Pairs
- Dictionary Operations
- String Methods
- Menu-Driven Programs
- Word Frequency Counting

### Objective 1: Understanding Functions and Dictionaries

**Description:** Learned how functions organise reusable code and how dictionaries store information using key-value pairs.

**Function Example:**

```python
def greet(name):
    return "Hello " + name

print(greet("Akshitha"))
```

**Output:** `Hello Akshitha`

**Dictionary Example:**

```python
student = {"name": "Akshitha", "course": "CSE"}
print(student["name"])
```

**Output:** `Akshitha`

### Objective 2: Phone Book Application Using Dictionary and Functions

**Description:** Developed a menu-driven phone book application to manage contact details using a Python dictionary.

**Features:**
- Add a new contact.
- Search for an existing contact.
- Update a phone number.
- Delete a contact.
- Repeat the menu until Exit is selected.

**Functions Implemented:**

| Function | Purpose |
|---|---|
| `add_contact()` | Adds a contact |
| `search_contact()` | Searches for a contact |
| `update_contact()` | Updates a phone number |
| `delete_contact()` | Deletes a contact |

**Concepts Used:** Functions, Dictionaries, `while True`, `if-elif-else`, `lower()`, `strip()`, `in` and `break`.

### Objective 3: Sentence Analyzer Using Functions and Dictionaries

**Description:** Created a function that accepts a sentence and returns the total number of words, the longest word and the frequency of each word.

**Sample Input:**

```text
Python is easy and Python is powerful
```

**Output:**

```text
Total words: 7
Longest word: powerful

Word frequency:
{'python': 2, 'is': 2, 'easy': 1,
 'and': 1, 'powerful': 1}
```

**Concepts Used:** Functions, Dictionaries, `split()`, `lower()`, `len()`, `max()` and For Loop.

**Learning Observation:** Understood how dictionaries can count repeated words and how string methods help process sentence data.

---

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Google Colab | Writing and executing programs |
| Jupyter Notebook | Organising practical exercises |
| GitHub | Code storage and version control |

---

## 📂 Repository Structure

```text
python-basics/
│
├── README.md
│
├── Week1_Python_Basics.ipynb
├── Week_2_Loops_and_Lists.ipynb
├── Week3_Functions_and_Dictionaries.ipynb
│
├── WEEK 1 – PYTHON BASICS.docx
├── Week 2 - Python Programming.docx
└── Week 3 - Functions and Dictionaries.docx
```

*The repository contains weekly Python notebooks and internship reports.*

---

## ▶️ How to Run the Programs

1. Clone or download this repository.
2. Open the required `.ipynb` notebook in Google Colab.
3. Run the code cells individually or use Run All.
4. Enter the required inputs.
5. Observe the output and test different cases.

**Google Colab:** https://colab.research.google.com/

---

## 📖 Learning Outcomes

Through these weekly assignments, I gained practical experience in:

- Python fundamentals, variables and data types.
- Operators and conditional statements.
- Loops and list operations.
- Functions, parameters and return values.
- Dictionaries and key-value operations.
- String processing and word frequency counting.
- Developing interactive applications.
- Testing and debugging Python programs.
- Using Google Colab and GitHub for practical work.

---

## 🔗 Useful Resources

- [Python Official Documentation](https://docs.python.org/3/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Google Colab](https://colab.research.google.com/)
- [GitHub Documentation](https://docs.github.com/)

---

## 👩‍💻 Author

**G. Akshitha Reddy**

Python Programming Winter Internship  
Yuva Intern

---

⭐ Thank you for visiting my repository!

This repository documents my learning journey, weekly assignments and practical progress in Python programming.
