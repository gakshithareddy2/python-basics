# 🐍 Python Programming Winter Internship

## Yuva Intern | Weekly Practical Assignments

Welcome to my Python Programming Winter Internship repository! This repository contains the Python programs, practical exercises and learning activities completed during my internship at **Yuva Intern**.

The main purpose of this repository is to document my learning journey in Python programming, practise fundamental programming concepts and develop problem-solving skills through hands-on exercises.

---

## 👩‍💻 About Me

**Name:** G. Akshitha Reddy  
**Internship:** Python Programming Winter Internship  
**Platform:** Yuva Intern  
**Programming Language:** Python 3  
**Development Environment:** Google Colab  

---

## 🎯 Internship Objectives

The main objectives of this internship are:

- Understand Python programming fundamentals.
- Learn variables, data types and user input.
- Apply conditional statements and loops.
- Understand and work with Python lists.
- Perform arithmetic operations using Python.
- Develop simple interactive programs.
- Improve logical thinking and problem-solving skills.
- Gain practical experience by implementing Python programs.

---

# 📚 Week 1 – Python Basics

### Topics Covered

- Variables and Data Types
- User Input
- Integer, Float, String and Boolean
- If-Else Statements
- Conditional Statements
- Arithmetic Operators
- Basic Error Handling

### Objective 1: Variables, Data Types and If-Else Statements

**Description:**

This program demonstrates how variables are used to store information and how Python supports different data types.

It accepts the user's name and age and uses an if-else statement to check voting eligibility.

**Concepts Used:**

- Variables
- `input()`
- `int()`
- `str`
- `float`
- `bool`
- `if-else`

**Sample Output:**

```text
Enter your name: Akshitha
Enter your age: 20

Name: Akshitha
Age: 20
Percentage: 85.5
Is Student: True
You are eligible to vote.
```

### Objective 2: Simple Arithmetic Calculator

**Description:**

A calculator program that accepts two numbers and an arithmetic operator from the user and performs the selected operation.

**Features:**

- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)
- Division-by-zero error handling
- Invalid operator handling

**Concepts Used:**

- User Input
- Float Data Type
- Arithmetic Operators
- If-Elif-Else Statements
- Conditional Statements

**Sample Output:**

```text
Enter the first number: 6
Enter the second number: 8
Enter an operator (+, -, *, /): +
Result: 14.0
```

**Error Handling Example:**

```text
Enter the first number: 10
Enter the second number: 0
Enter an operator (+, -, *, /): /
Error: Cannot divide by zero.
```

### Objective 3: Student Marks and Grade Calculator

**Description:**

This program accepts marks in five subjects and calculates the total marks, percentage and grade.

**Features:**

- Accepts marks in five subjects.
- Calculates total marks out of 500.
- Calculates the percentage.
- Assigns a grade using conditional statements.

**Grading Criteria:**

| Percentage | Grade |
|---|---|
| 90 and above | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| Below 60 | Fail |

**Sample Output:**

```text
Total Marks: 440.0 / 500
Percentage: 88.0 %
Grade: B
```

**Concepts Used:**

- Lists
- For Loop
- `append()`
- `sum()`
- Arithmetic Operations
- If-Elif-Else Statements

---

# 🔁 Week 2 – Loops and Lists

### Topics Covered

- For Loops
- While Loops
- Python Lists
- List Methods
- Range Function
- Random Module
- Conditional Statements
- Iteration and Repetition

### Objective 1: Multiplication Table Using For Loop

**Description:**

This program accepts a number from the user and generates its multiplication table from 1 to 10 using a for loop.

**Concepts Used:**

- User Input
- Integer Conversion
- For Loop
- `range()`
- Multiplication Operator

**Sample Output:**

```text
Enter a number: 5

5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

### Objective 2: Student Marks Management Using Lists

**Description:**

This program stores the names and marks of ten students in separate Python lists and calculates their academic performance.

**Features:**

- Stores ten student names and marks.
- Identifies the topper.
- Identifies the lowest scorer.
- Calculates the class average.
- Counts students scoring above average.

**Python Functions Used:**

- `append()`
- `max()`
- `min()`
- `sum()`
- `len()`
- `index()`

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

**Expected Output Summary:**

```text
Topper: Priya
Highest Marks: 95

Lowest Scorer: Ravi
Lowest Marks: 60

Class Average: 80.0
Students above average: 5
```

### Objective 3: Guess the Number Game Using While Loop

**Description:**

A simple interactive number-guessing game in which the computer generates a random number between 1 and 100.

The player repeatedly enters guesses until the correct number is identified.

**Features:**

- Generates a random number.
- Accepts guesses from the player.
- Displays "Too high" when the guess is greater than the secret number.
- Displays "Too low" when the guess is smaller.
- Counts the total number of attempts.
- Ends when the correct number is guessed.

**Concepts Used:**

- `random` Module
- `random.randint()`
- While Loop
- If-Elif-Else Statements
- Attempt Counter
- `break`

**Sample Output:**

```text
Welcome to Guess the Number Game!
Guess a number between 1 and 100.

Enter your guess: 70
Too high! Try again.

Enter your guess: 30
Too low! Try again.

Enter your guess: 50
Congratulations! You guessed the number!
Total attempts: 3
```

*Note: The secret number and number of attempts will vary each time the game is executed.*

---

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Google Colab | Writing and executing Python programs |
| GitHub | Code storage and version control |
| Jupyter Notebook | Organising practical exercises |

---

## ▶️ How to Run the Programs

1. Clone or download this GitHub repository.
2. Open the `.ipynb` notebook files using Google Colab.
3. Run each code cell individually.
4. Enter the required input values.
5. Observe and verify the outputs.

**Google Colab:** https://colab.research.google.com/

---

## 📂 Repository Structure

```text
python-basics/
│
├── README.md
│
├── Week1_Python_Basics.ipynb
│
├── Week_2_Loops_and_Lists.ipynb
│
├── WEEK 1 – PYTHON BASICS.docx
│
└── Week 2 - Python Programming.docx
```

*The repository contains the weekly notebooks and internship reports. File names may vary slightly from the names shown above.*

---

## 📖 Learning Outcomes

Through these practical assignments, I gained experience in:

- Understanding Python syntax and programming fundamentals.
- Working with variables and different data types.
- Accepting and processing user input.
- Applying conditional statements for decision-making.
- Performing mathematical operations.
- Using for and while loops.
- Storing and managing information using lists.
- Applying built-in Python functions.
- Developing interactive programs.
- Identifying and handling basic programming errors.
- Executing programs and checking their outputs using Google Colab.
- Maintaining and organising programming work using GitHub.

---

## 🔗 Useful Resources

- [Official Python Documentation](https://docs.python.org/3/)
- [Python Tutorial – Introduction](https://docs.python.org/3/tutorial/introduction.html)
- [Google Colab](https://colab.research.google.com/)
- [GitHub Documentation](https://docs.github.com/)

---

## 👩‍💻 Author

**G. Akshitha Reddy**

Python Programming Winter Internship  
Yuva Intern

---

⭐ Thank you for visiting my repository!

This repository represents my learning progress and practical experience in Python programming during my internship.
