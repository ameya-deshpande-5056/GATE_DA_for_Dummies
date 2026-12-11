# Programming, Data Structures and Algorithms (GATE DA)

> **Syllabus Scope & Guide Structure**
> - **Official GATE DA Syllabus Topics Covered:** Programming in Python; Basic Data Structures (Stacks, Queues, Linked Lists, Trees, Hash Tables); Search Algorithms (Linear Search, Binary Search); Basic Sorting Algorithms (Selection Sort, Bubble Sort, Insertion Sort); Divide and Conquer (Merge Sort, Quick Sort); Introduction to Graph Theory; Basic Graph Algorithms (Traversals and Shortest Path).
> - **Supporting Prerequisite Knowledge:** Fundamentals of how computers execute programs, asymptotic notation, recurrence relations, and memory references.
> - **Additional Enrichment Material:** Doubly linked lists, open addressing variations, and detailed Python object-model internals (`id()`, mutability) that frequently appear in GATE output-prediction questions.

---

## Table of Contents

1. [Python Programming Fundamentals](#1-python-programming-fundamentals)
   - [1.1 What Programming Is & Python Syntax](#11-what-programming-is--python-syntax)
   - [1.2 Variables, Data Types, and Input/Output](#12-variables-data-types-and-inputoutput)
   - [1.3 Operators and Expressions](#13-operators-and-expressions)
   - [1.4 Conditional Statements and Loops](#14-conditional-statements-and-loops)
   - [1.5 Functions and Recursion](#15-functions-and-recursion)
   - [1.6 Core Collections: Lists, Tuples, Sets, Dictionaries, and Comprehensions](#16-core-collections-lists-tuples-sets-dictionaries-and-comprehensions)
   - [1.7 Basic Exception Handling](#17-basic-exception-handling)
   - [1.8 Mutable vs. Immutable Objects, References, and Object Identity](#18-mutable-vs-immutable-objects-references-and-object-identity)
   - [1.9 Practice Questions (Q1–Q12)](#19-practice-questions-q1q12)
2. [Complexity Analysis](#2-complexity-analysis)
   - [2.1 What an Algorithm Is & Why Efficiency Matters](#21-what-an-algorithm-is--why-efficiency-matters)
   - [2.2 Time and Space Complexity; Best, Average, and Worst Cases](#22-time-and-space-complexity-best-average-and-worst-cases)
   - [2.3 Asymptotic Notations: Big-O, Big-Omega, Big-Theta](#23-asymptotic-notations-big-o-big-omega-big-theta)
   - [2.4 Growth Rates and Visual Comparison](#24-growth-rates-and-visual-comparison)
   - [2.5 Analyzing Loops and Recursive Functions](#25-analyzing-loops-and-recursive-functions)
   - [2.6 Practice Questions (Q13–Q21)](#26-practice-questions-q13q21)
3. [Basic Data Structures](#3-basic-data-structures)
   - [3.1 Stacks (LIFO)](#31-stacks-lifo)
   - [3.2 Queues and Circular Queues (FIFO)](#32-queues-and-circular-queues-fifo)
   - [3.3 Linked Lists (Singly and Doubly)](#33-linked-lists-singly-and-doubly)
   - [3.4 Trees and Binary Search Trees (BST)](#34-trees-and-binary-search-trees-bst)
   - [3.5 Hash Tables](#35-hash-tables)
   - [3.6 Practice Questions (Q22–Q35)](#36-practice-questions-q22q35)
4. [Searching Algorithms](#4-searching-algorithms)
   - [4.1 Linear Search](#41-linear-search)
   - [4.2 Binary Search (Iterative and Recursive)](#42-binary-search-iterative-and-recursive)
   - [4.3 Comparison of Searching Algorithms](#43-comparison-of-searching-algorithms)
   - [4.4 Practice Questions (Q36–Q42)](#44-practice-questions-q36q42)
5. [Sorting Algorithms](#5-sorting-algorithms)
   - [5.1 Selection Sort](#51-selection-sort)
   - [5.2 Bubble Sort](#52-bubble-sort)
   - [5.3 Insertion Sort](#53-insertion-sort)
   - [5.4 Divide and Conquer Paradigm](#54-divide-and-conquer-paradigm)
   - [5.5 Merge Sort](#55-merge-sort)
   - [5.6 Quick Sort](#56-quick-sort)
   - [5.7 Master Comparison Table of Sorting Algorithms](#57-master-comparison-table-of-sorting-algorithms)
   - [5.8 Practice Questions (Q43–Q52)](#58-practice-questions-q43q52)
6. [Introduction to Graph Theory](#6-introduction-to-graph-theory)
   - [6.1 Graphs, Vertices, Edges, and Types of Graphs](#61-graphs-vertices-edges-and-types-of-graphs)
   - [6.2 Degree, Paths, Cycles, Connectivity, and Trees as Graphs](#62-degree-paths-cycles-connectivity-and-trees-as-graphs)
   - [6.3 Graph Representations: Adjacency Matrix vs. Adjacency List](#63-graph-representations-adjacency-matrix-vs-adjacency-list)
   - [6.4 Practice Questions (Q53–Q58)](#64-practice-questions-q53q58)
7. [Graph Algorithms](#7-graph-algorithms)
   - [7.1 Breadth-First Search (BFS)](#71-breadth-first-search-bfs)
   - [7.2 Depth-First Search (DFS)](#72-depth-first-search-dfs)
   - [7.3 Shortest Path in Unweighted Graphs](#73-shortest-path-in-unweighted-graphs)
   - [7.4 Dijkstra's Algorithm](#74-dijkstras-algorithm)
   - [7.5 Practice Questions (Q59–Q65)](#75-practice-questions-q59q65)
8. [Answer Key and Detailed Solutions (Q1–Q65)](#8-answer-key-and-detailed-solutions-q1q65)
9. [References](#9-references)

---

## 1. Python Programming Fundamentals

### 1.1 What Programming Is & Python Syntax

#### A. Introduction
**Programming** is the process of writing precise, step-by-step instructions that a computer can execute to solve a problem. Computers cannot guess what you mean; they follow instructions literally, one line at a time, in a deterministic order.

**Python** is a high-level, interpreted programming language designed for readability. Unlike lower-level languages (such as C or C++), Python uses English-like keywords and indentation rather than curly braces `{}` and semicolons `;`, making it ideal for beginners and for rapid data science and AI development. In GATE DA, Python is the official programming language used in code-tracing and output-prediction questions.

#### B. Prerequisites
No prior coding experience is required. You only need basic familiarity with arithmetic ($+$, $-$, $\times$, $\div$) and logical thinking ("if this happens, do X; otherwise, do Y").

#### C. Intuitive Explanation
Think of a **program** as a cooking recipe:
- **Ingredients** are your **data** (numbers, text, lists of items).
- **Instructions** ("chop onions", "boil for 5 minutes", "if sauce is too thick, add water") are your **statements**, **loops**, and **conditionals**.
- **The Chef** is the **Python Interpreter**, which reads your recipe from top to bottom and performs each action.

#### D. Formal Explanation
A Python program consists of **statements** executed sequentially by the Python interpreter. Key syntactic rules include:
1. **Indentation:** Python uses whitespace (conventionally **4 spaces**) at the beginning of a line to define blocks of code (inside `if`, `for`, `while`, `def`, `class`). Incorrect indentation raises an `IndentationError`.
2. **Comments:** Any text following `#` on a line is ignored by Python and serves as human-readable documentation.
3. **Case Sensitivity:** `Age`, `age`, and `AGE` are three completely different identifiers.
4. **Line Termination:** Statements end at the newline; semicolons are not required.

```python
# This is a comment. Python ignores this line.
print("Hello, GATE DA!")  # Displays text on the screen
```

---

### 1.2 Variables, Data Types, and Input/Output

#### A. Introduction
Programs need a way to store information in memory, label it so we can refer to it later, and interact with the user. **Variables** provide named labels for data, **data types** tell Python what kind of data is stored (number, text, truth value), and **Input/Output (I/O)** lets a program receive data and display results.

#### B. Intuitive Explanation
Imagine labeled storage boxes in a warehouse:
- The **label** on the box is the **variable name** (e.g., `score`).
- What is **inside** the box is the **value** (e.g., `95`).
- The **type** of item determines what you can do with it: you can add two numbers, but you cannot divide the word `"apple"` by `2`.

#### C. Core Built-in Data Types in Python
Python is **dynamically typed**: you do not declare a variable's type before using it; Python infers the type from the value assigned.

| Data Type | Python Keyword | Description | Examples |
| :--- | :--- | :--- | :--- |
| **Integer** | `int` | Whole numbers (positive, negative, or zero) with arbitrary precision | `0`, `42`, `-15`, `10**20` |
| **Floating-Point** | `float` | Numbers with a decimal point or scientific notation | `3.14`, `-0.001`, `2.5e3` ($2500.0$) |
| **String** | `str` | Sequence of characters enclosed in `'...'` or `"..."` | `"GATE"`, `'AI'`, `""` (empty string) |
| **Boolean** | `bool` | Logical truth values | `True`, `False` |
| **NoneType** | `NoneType` | Represents the absence of a value | `None` |

#### D. Important Details on `int`, `float`, `str`, and `bool`
1. **Integers (`int`) and Floats (`float`):**
   - Dividing two integers with `/` **always** produces a `float` in Python 3 (e.g., `6 / 2` evaluates to `3.0`).
   - Floor division `//` rounds **down** toward negative infinity (e.g., `7 // 2 == 3`, and `-7 // 2 == -4`!).
   - Floating-point numbers are stored in binary (IEEE 754), which can cause tiny precision artifacts: `0.1 + 0.2 == 0.30000000000000004` (`False` when compared to `0.3` with `==`).
2. **Strings (`str`):**
   - Strings are **indexed** starting at `0` from the left, and `-1` from the right.
   - **Slicing** `s[start:stop:step]` extracts characters from index `start` up to (but **not including**) `stop`.
   - Strings are **immutable** (cannot be modified in place).
3. **Booleans (`bool`):**
   - `True` behaves like `1` and `False` behaves like `0` in arithmetic (`True + True == 2`).
   - **Truthiness:** In conditional checks, `0`, `0.0`, `""`, `[]`, `{}`, `set()`, and `None` are considered **Falsy** (`bool(x)` is `False`). Almost everything else is **Truthy**.

#### E. Input and Output (`input()` and `print()`)
- `print(*objects, sep=' ', end='\n')` outputs values to the screen.
- `input(prompt)` reads a line of text from the user and **always returns a `str`**. To read a number, you must explicitly convert (type-cast) it using `int()` or `float()`.

```python
# Variables and Data Types
student_name = "Aarav"       # str
marks = 88                   # int
percentage = 88.5            # float
passed = True                # bool

print(type(student_name), type(marks), type(percentage), type(passed))
# Output: <class 'str'> <class 'int'> <class 'float'> <class 'bool'>

# String indexing and slicing
word = "PYTHON"
print(word[0], word[-1])     # P N
print(word[1:4])             # YTH (indices 1, 2, 3)
print(word[::-1])            # NOHTYP (reversed string)

# Input and Type Casting (non-interactive simulation)
raw_input = "25"             # Imagine user typed 25 via input()
age = int(raw_input)         # Convert str to int
print(f"{student_name} is {age} years old.")  # f-string formatting
```

#### F. Common Mistakes
- **Forgetting `int()`/`float()` on `input()`:** `"5" + "3"` gives `"53"` (string concatenation), not `8`.
- **Off-by-one in slicing:** `s[0:3]` has length `3` (indices `0, 1, 2`), not `4`.
- **Negative floor division trap:** `-5 // 2` is `-3` (not `-2`), because floor division rounds toward $-\infty$.

---

### 1.3 Operators and Expressions

An **operator** is a symbol that performs an operation on one or more values (**operands**).

#### A. Arithmetic Operators
| Operator | Name | Example | Result | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `+` | Addition | `5 + 2` | `7` | Also concatenates strings/lists |
| `-` | Subtraction | `5 - 2` | `3` | |
| `*` | Multiplication | `5 * 2` | `10` | Also repeats strings/lists (`"a" * 3 == "aaa"`) |
| `/` | True Division | `5 / 2` | `2.5` | Always returns `float` |
| `//` | Floor Division | `5 // 2` | `2` | Rounds toward $-\infty$ |
| `%` | Modulo (Remainder) | `5 % 2` | `1` | Sign matches the **divisor** in Python (`-5 % 3 == 1`) |
| `**` | Exponentiation | `2 ** 3` | `8` | Right-associative: `2 ** 3 ** 2 == 2 ** 9 == 512` |

#### B. Comparison (Relational) and Logical Operators
- **Comparison:** `==` (equal), `!=` (not equal), `<`, `<=`, `>`, `>=`. Return `bool`. Python allows **chained comparisons**: `1 < x < 10` means `(1 < x) and (x < 10)`.
- **Logical:** `and`, `or`, `not`.
  - **Short-circuit evaluation:** In `A and B`, if `A` is Falsy, `B` is **never evaluated** and `A` is returned. In `A or B`, if `A` is Truthy, `B` is **never evaluated** and `A` is returned.
- **Membership & Identity:** `in`, `not in` (check if element exists in a sequence); `is`, `is not` (check if two variables point to the **exact same object** in memory).

#### C. Operator Precedence (Highest to Lowest)
1. Parentheses `()`
2. Exponentiation `**` (right-to-left)
3. Unary `+x`, `-x`
4. `*`, `/`, `//`, `%` (left-to-right)
5. `+`, `-` (left-to-right)
6. Comparisons (`<`, `<=`, `>`, `>=`, `==`, `!=`, `in`, `is`)
7. `not`
8. `and`
9. `or`

```python
# Precedence and Short-circuiting examples
print(2 ** 3 ** 2)          # 512 (not 64!)
print(-5 % 3)               # 1   (since -5 = (-2)*3 + 1)
print(1 < 5 < 10)           # True

x = 0
# Safe guard using short-circuit 'and': (10 / x) is never evaluated!
if x != 0 and (10 / x) > 1:
    print("Greater")
else:
    print("Safe exit without ZeroDivisionError")
```

---

### 1.4 Conditional Statements and Loops

#### A. Conditional Statements (`if`, `elif`, `else`)
Conditionals allow a program to make decisions and execute different blocks of code depending on whether a condition is `True` or `False`.

```python
score = 78

if score >= 90:
    grade = "A"
elif score >= 75:
    grade = "B"
elif score >= 60:
    grade = "C"
else:
    grade = "D"

print("Grade:", grade)  # Output: Grade: B
```
- Only the **first** branch whose condition is `True` executes; the rest are skipped.
- **Ternary (Conditional) Expression:** `result = "Pass" if score >= 40 else "Fail"`.

#### B. Loops (`for` and `while`)
Loops repeat a block of code multiple times.
1. **`for` loop:** Iterates over each element of a sequence (like a `list`, `str`, or `range()`).
   - `range(start, stop, step)`: Generates integers from `start` (default `0`) up to `stop - 1`, stepping by `step` (default `1`).
2. **`while` loop:** Repeats as long as a condition remains `True`. If the condition never becomes `False`, it creates an **infinite loop**.
3. **Loop Control Statements:**
   - `break`: Immediately exits the innermost loop.
   - `continue`: Skips the rest of the current iteration and jumps to the next iteration.
   - `else` on a loop (a classic Python trap!): A loop's `else:` block executes **only if the loop finished normally without hitting `break`**.

```python
# Sum of even numbers from 2 to 10 using for and range
total = 0
for num in range(2, 11, 2):
    total += num
print("Sum of evens:", total)  # 30

# Searching with for-else
nums = [3, 7, 11, 15]
target = 10
for n in nums:
    if n == target:
        print("Found!")
        break
else:
    print("Not found!")  # Executes because break was never triggered
```

---

### 1.5 Functions and Recursion

#### A. Functions
A **function** is a reusable, named block of code that performs a specific task. Functions help break large programs into smaller, modular, testable pieces and avoid repeating code.

- **Definition:** `def func_name(param1, param2=default_val):`
- **Parameters vs. Arguments:** Parameters are the variable names in the function definition; arguments are the actual values passed when calling the function.
- **`return` statement:** Sends a value back to the caller and immediately terminates the function. If no `return` is executed, Python returns `None`.
- **Scope (LEGB Rule):** Variables created inside a function are **local** to that function and do not affect variables with the same name outside, unless `global` is explicitly used.

```python
def rectangle_area(length, width=1):
    """Return the area of a rectangle. Width defaults to 1."""
    return length * width

print(rectangle_area(5, 3))  # 15
print(rectangle_area(5))     # 5 (uses default width=1)
```

#### B. Recursion
**Recursion** is a technique where a function calls **itself** to solve smaller instances of the same problem.

Every valid recursive function must have two parts:
1. **Base Case:** A condition where the problem is small enough to answer directly without another recursive call. Without a base case, recursion runs forever until Python raises `RecursionError` (default limit: ~1000 frames).
2. **Recursive Case:** Reduces the problem toward the base case and calls the function on the smaller input.

**How Recursion Works Under the Hood (Call Stack):**
Each function call creates a **stack frame** in memory holding its local variables and return address. When `factorial(3)` runs:
```
factorial(3) calls factorial(2)
  factorial(2) calls factorial(1)
    factorial(1) hits base case -> returns 1
  factorial(2) computes 2 * 1 -> returns 2
factorial(3) computes 3 * 2 -> returns 6
```

```python
def factorial(n):
    if n <= 1:          # Base case
        return 1
    return n * factorial(n - 1)  # Recursive case

print("5! =", factorial(5))  # 120
```

> **GATE Trap (Default Mutable Arguments):**
> Never use a mutable object like `[]` or `{}` as a default parameter value: `def add_item(x, lst=[]):`. Python evaluates default arguments **once** when the `def` statement is executed, not on every call! Every call that omits `lst` will share and mutate the *exact same list*. Use `lst=None` and create `lst = []` inside the function instead.

---

### 1.6 Core Collections: Lists, Tuples, Sets, Dictionaries, and Comprehensions

Python provides four foundational built-in collection types.

| Collection | Syntax | Ordered? | Mutable? | Duplicates Allowed? | Lookup Speed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **List** | `[1, 2, 3]` | Yes | **Yes** | Yes | $O(n)$ search, $O(1)$ by index |
| **Tuple** | `(1, 2, 3)` | Yes | **No** | Yes | $O(n)$ search, $O(1)$ by index |
| **Set** | `{1, 2, 3}` | No | **Yes** | **No** | $O(1)$ average |
| **Dictionary** | `{"a": 1}` | Yes (insertion order) | **Yes** | Keys: **No**, Values: Yes | $O(1)$ average by key |

#### A. Lists
Dynamic arrays that can hold mixed types, grow/shrink, and be modified in place.
- Key methods: `.append(x)` (adds to end, $O(1)$ amortized), `.pop()` (removes last, $O(1)$), `.pop(i)` (removes at index $i$, $O(n)$), `.insert(i, x)` ($O(n)$), `.sort()` (sorts in place, returns `None`).

#### B. Tuples
Immutable sequences. Once created, elements cannot be added, removed, or replaced.
- **Single-element tuple trap:** `(5)` is just the integer `5`. You **must** include a trailing comma: `(5,)`.
- Useful for fixed records (coordinates `(x, y)`) and as dictionary keys (since tuples of immutables are hashable).

#### C. Sets
Unordered collections of **unique, hashable** elements, backed by a hash table.
- Empty set: Must use `set()`, because `{}` creates an empty **dictionary**!
- Supports mathematical set operations: union (`|`), intersection (`&`), difference (`-`), symmetric difference (`^`).

#### D. Dictionaries
Key-value mappings backed by a hash table. Keys must be **immutable/hashable** (`int`, `str`, `tuple` of immutables).
- Safe access: `d.get(key, default)` returns `default` instead of crashing with `KeyError` if `key` is missing.

#### E. List Comprehensions
A concise, readable way to construct lists from existing iterables:
`[expression for item in iterable if condition]`

```python
# Lists
nums = [10, 20, 30]
nums.append(40)
print("List:", nums)              # [10, 20, 30, 40]

# Tuples
point = (3, 4)
single = (42,)                    # Trailing comma required!
print("Tuple:", point, type(single))

# Sets
a = {1, 2, 3, 3}                  # Duplicate 3 is removed -> {1, 2, 3}
b = {3, 4, 5}
print("Union:", a | b, "Intersection:", a & b)

# Dictionaries
grades = {"Alice": 90, "Bob": 82}
grades["Charlie"] = 95
print("Bob's grade:", grades.get("Bob"), "Dave:", grades.get("Dave", "N/A"))

# List Comprehension: squares of even numbers from 0 to 9
even_squares = [x ** 2 for x in range(10) if x % 2 == 0]
print("Even squares:", even_squares)  # [0, 4, 16, 36, 64]
```

---

### 1.7 Basic Exception Handling

An **exception** is a runtime error that interrupts normal program execution (e.g., `ZeroDivisionError`, `ValueError`, `IndexError`, `KeyError`, `TypeError`). **Exception handling** lets your program catch errors gracefully instead of crashing.

```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        return "Error: Cannot divide by zero."
    except TypeError:
        return "Error: Inputs must be numbers."
    else:
        # Runs ONLY if no exception occurred in try
        return f"Result is {result}"
    finally:
        # Runs ALWAYS (even if there was a return or an exception!)
        print("Division attempt completed.")

print(safe_divide(10, 2))
print(safe_divide(10, 0))
```
- `try`: Code that might raise an exception.
- `except`: Handles specific exception types.
- `else`: Runs if `try` succeeded without raising an exception.
- `finally`: Cleanup code that **always** executes before leaving the `try-except` block.

---

### 1.8 Mutable vs. Immutable Objects, References, and Object Identity

This is one of the most heavily tested Python topics in competitive exams.

#### A. Everything in Python is an Object
In Python, a variable is **not** a box holding a value—it is a **name tag (reference)** pointing to an object in memory.
- `id(obj)` returns the unique integer identifier (memory address in CPython) of the object.
- `a == b` checks **value equality** (do they have the same contents?).
- `a is b` checks **object identity** (do `a` and `b` point to the **exact same object** in memory, i.e., `id(a) == id(b)`?).

#### B. Immutable vs. Mutable Objects
- **Immutable objects** (`int`, `float`, `str`, `tuple`, `bool`, `None`): Their content **cannot** be changed after creation. Reassigning `x = x + 1` creates a *new* integer object and moves the tag `x` to it.
- **Mutable objects** (`list`, `dict`, `set`, custom objects): Their content **can** be changed in place without changing their `id()`.

```
Aliasing with Lists (Mutable):
  a = [1, 2, 3]
  b = a           -->  a ---+
                            +--> [1, 2, 3]  (same object!)
                       b ---+
  b.append(4)     -->  Both a and b now see [1, 2, 3, 4]!

Rebinding vs. Mutating:
  b = [9, 9]      -->  b now points to a NEW list; a is still [1, 2, 3, 4].
```

```python
# Immutable example
x = 10
y = x
x = x + 5
print("x:", x, "y:", y)   # x: 15, y: 10 (y is unaffected)

# Mutable aliasing example
list1 = [1, 2, 3]
list2 = list1             # Aliasing: both refer to the SAME list
list3 = list1.copy()      # Shallow copy: creates a NEW list object

list2.append(4)
print("list1:", list1)    # [1, 2, 3, 4] -> modified via list2!
print("list1 is list2:", list1 is list2)  # True
print("list1 is list3:", list1 is list3)  # False
print("list1 == list3:", list1 == list3)  # False (list3 is still [1, 2, 3])
```

> **Shallow Copy vs. Deep Copy:**
> `list1.copy()` (or `list1[:]`) creates a **shallow copy**: a new outer list, but nested mutable elements (like a list inside a list: `[[1, 2], [3, 4]]`) are still shared references! To duplicate nested structures completely, Python's `copy.deepcopy()` is needed.

---

### 1.9 Practice Questions (Q1–Q12)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q1 (Level 1 — Basic):** What is the output of `print(-11 // 3, -11 % 3)` in Python 3?
- **Q2 (Level 1 — Basic):** Which of the following creates an empty set in Python: (A) `{}` (B) `set()` (C) `()` (D) `[]`?
- **Q3 (Level 2 — Output Prediction):**
  ```python
  s = "ALGORITHM"
  print(s[1:7:2])
  ```
- **Q4 (Level 2 — Output Prediction):**
  ```python
  a = [1, 2, 3]
  b = a
  b += [4]
  c = a[:]
  c.append(5)
  print(a, b, c)
  ```
- **Q5 (Level 2 — Loop `else`):**
  ```python
  for i in range(4):
      if i == 5:
          break
  else:
      print("Done")
  ```
  What does this print, and why?
- **Q6 (Level 3 — GATE-style Default Mutable Argument):**
  ```python
  def f(x, lst=[]):
      lst.append(x)
      return lst

  print(f(1))
  print(f(2))
  print(f(3, []))
  print(f(4))
  ```
- **Q7 (Level 3 — GATE-style Short-Circuit & Truthiness):**
  What is the output of:
  ```python
  print(0 or "AI" and [] or 42)
  ```
- **Q8 (Level 3 — GATE-style Shallow Copy):**
  ```python
  a = [[1, 2], [3, 4]]
  b = a.copy()
  b[0][1] = 99
  b[1] = [7, 8]
  print(a)
  ```
- **Q9 (Level 3 — GATE-style Exception Handling):**
  ```python
  def test():
      try:
          return 1
      finally:
          return 2
  print(test())
  ```
- **Q10 (Level 3 — GATE-style Recursion):**
  What does `mystery(4)` return?
  ```python
  def mystery(n):
      if n <= 0:
          return 0
      return n + mystery(n - 2)
  ```
- **Q11 (Level 4 — Challenging Scope & Closures):**
  ```python
  x = 10
  def outer():
      x = 20
      def inner():
          nonlocal x
          x += 5
      inner()
      return x
  print(outer(), x)
  ```
- **Q12 (Level 4 — Challenging Comprehension & Dict):**
  ```python
  d = {x: x % 3 for x in range(1, 6)}
  res = [k for k, v in d.items() if v == 1]
  print(res)
  ```

---

## 2. Complexity Analysis

### 2.1 What an Algorithm Is & Why Efficiency Matters

#### A. Introduction
An **algorithm** is a finite, unambiguous, step-by-step procedure that takes some **input**, performs computation, and produces a desired **output** in a finite amount of time.

Why not just measure how many seconds a program takes using a stopwatch? Because wall-clock time depends on your CPU speed, programming language, background apps, and compiler optimizations. Instead, computer scientists measure **algorithmic complexity**: how the number of basic operations (and memory used) grows as the **input size** $n$ grows.

#### B. Intuitive Explanation
Suppose you need to deliver a 1 TB file across a city:
- **Option A (Internet upload):** Takes 2 hours for 1 TB, 4 hours for 2 TB, 20 hours for 10 TB (grows linearly with size).
- **Option B (Driving a USB drive across town):** Always takes 30 minutes whether the drive holds 1 GB or 10 TB (constant time with respect to data size!).

For tiny files (1 MB), Option A is faster. For huge data ($n \to \infty$), Option B wins decisively. Complexity analysis studies this **scaling behavior** as $n$ becomes large.

---

### 2.2 Time and Space Complexity; Best, Average, and Worst Cases

- **Time Complexity:** A function $T(n)$ counting the number of elementary operations (comparisons, assignments, arithmetic) an algorithm performs on an input of size $n$.
- **Space Complexity:** The total memory (including input storage and **auxiliary space**—extra temporary memory such as recursion stack frames or helper arrays) required by the algorithm as a function of $n$.

Because performance can vary even for the same input size $n$, we analyze three cases:
1. **Best-Case Complexity:** Minimum operations over all inputs of size $n$ (e.g., finding the target at index `0` in linear search: $1$ comparison). Rarely useful alone.
2. **Average-Case Complexity:** Expected operations over a probability distribution of all inputs of size $n$ (e.g., target is equally likely to be at any position: $\approx n/2$ comparisons).
3. **Worst-Case Complexity:** Maximum operations over **any** input of size $n$ (e.g., target is not in the array: $n$ comparisons). **This is the standard guarantee** used in GATE and real-world engineering.

---

### 2.3 Asymptotic Notations: Big-O, Big-Omega, Big-Theta

Asymptotic notations describe the limiting behavior of a function $f(n)$ as $n \to \infty$, ignoring constant factors and lower-order terms.

#### A. Formal Definitions
Let $f(n)$ and $g(n)$ be positive functions for sufficiently large $n$:

1. **Big-O Notation ($O$) — Asymptotic Upper Bound ("at most"):**
   $$f(n) = O(g(n)) \iff \exists\, c > 0,\ n_0 \ge 1 \text{ such that } 0 \le f(n) \le c \cdot g(n) \quad \forall\, n \ge n_0$$
   - *Meaning:* $f(n)$ grows **no faster than** $g(n)$ up to a constant factor.
   - *Example:* $3n^2 + 10n + 5 = O(n^2)$ (choose $c = 4, n_0 = 11$, since $3n^2 + 10n + 5 \le 4n^2$ for $n \ge 11$). Note that $3n^2 = O(n^3)$ is also technically true, though $O(n^2)$ is the *tight* upper bound.

2. **Big-Omega Notation ($\Omega$) — Asymptotic Lower Bound ("at least"):**
   $$f(n) = \Omega(g(n)) \iff \exists\, c > 0,\ n_0 \ge 1 \text{ such that } 0 \le c \cdot g(n) \le f(n) \quad \forall\, n \ge n_0$$
   - *Meaning:* $f(n)$ grows **at least as fast as** $g(n)$.
   - *Example:* $3n^2 + 10n = \Omega(n^2)$ (and also $\Omega(n)$).

3. **Big-Theta Notation ($\Theta$) — Asymptotic Tight Bound ("exact order"):**
   $$f(n) = \Theta(g(n)) \iff \exists\, c_1, c_2 > 0,\ n_0 \ge 1 \text{ such that } c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n) \quad \forall\, n \ge n_0$$
   - *Equivalently:* $f(n) = \Theta(g(n))$ if and only if $f(n) = O(g(n))$ **and** $f(n) = \Omega(g(n))$.

> **Common Misconception:** Beginners often think "Big-O = Worst Case, Big-Omega = Best Case, Big-Theta = Average Case." **This is false!**
> Big-O, $\Omega$, and $\Theta$ are mathematical bounds that can be applied to *any* case. For example, Insertion Sort's **best-case** time is $\Theta(n)$ (and $O(n), \Omega(n)$), while its **worst-case** time is $\Theta(n^2)$ (and $O(n^2), \Omega(n^2)$).

---

### 2.4 Growth Rates and Visual Comparison

From fastest (best) to slowest (worst) for large $n$:

$$O(1) < O(\log n) < O(\sqrt{n}) < O(n) < O(n \log n) < O(n^2) < O(n^3) < O(2^n) < O(n!)$$

| Complexity | Name | $n = 10$ | $n = 100$ | $n = 1{,}000$ | Typical Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $O(1)$ | Constant | $1$ | $1$ | $1$ | Array index lookup `arr[i]` |
| $O(\log n)$ | Logarithmic | $\approx 3$ | $\approx 7$ | $\approx 10$ | Binary search |
| $O(n)$ | Linear | $10$ | $100$ | $1{,}000$ | Linear search, single loop |
| $O(n \log n)$ | Linearithmic | $\approx 33$ | $\approx 664$ | $\approx 9{,}966$ | Merge sort, Quick sort (avg) |
| $O(n^2)$ | Quadratic | $100$ | $10{,}000$ | $1{,}000{,}000$ | Nested loops, Bubble sort |
| $O(2^n)$ | Exponential | $1{,}024$ | $1.27 \times 10^{30}$ | $> 10^{300}$ | Naive recursive Fibonacci |

```
Operations
  ^
  |  2^n  |      /
  |       |     /     n^2
  |       |    /     /
  |       |   /    /     n log n
  |       |  /   /     /
  |       | /  /    /      n
  |       |/ /   /      /
  |       | /  /    /       log n
  |       |/_________________ 1
  +---------------------------------> n
```

**Important Logarithm Fact:** In Big-O notation, the base of the logarithm does not matter because $\log_a n = \frac{\log_b n}{\log_b a}$, and $\frac{1}{\log_b a}$ is just a constant! Thus $O(\log_2 n) = O(\log_{10} n) = O(\ln n) = O(\log n)$.

---

### 2.5 Analyzing Loops and Recursive Functions

#### A. Loop Analysis Rules
1. **Sequential statements:** Add complexities and take the dominant term: $O(n) + O(n^2) = O(n^2)$.
2. **Single loop:** Count iterations.
   - `i` increments by $+1$ from $1$ to $n$: $\Theta(n)$.
   - `i` multiplies by $2$ (`i *= 2`) from $1$ to $n$: takes $k$ steps where $2^k \ge n \implies k = \lceil \log_2 n \rceil \implies \Theta(\log n)$.
3. **Nested independent loops:** Multiply iteration counts.
4. **Dependent nested loops:** Sum the inner loop iterations!
   ```python
   # Inner loop runs 1 + 2 + ... + n = n(n+1)/2 times -> Theta(n^2)
   for i in range(n):
       for j in range(i + 1):
           pass
   ```
   ```python
   # Tricky GATE pattern: outer doubles, inner runs i times!
   # Iterations = 1 + 2 + 4 + 8 + ... + n = 2n - 1 -> Theta(n), NOT Theta(n log n)!
   i = 1
   while i <= n:
       for j in range(i):
           pass
       i *= 2
   ```

#### B. Recursive Function Analysis (Recurrence Relations & Master Theorem)
A **recurrence relation** expresses $T(n)$ in terms of $T$ on smaller inputs.
Common recurrences in GATE DA:
1. $T(n) = T(n-1) + c \implies \Theta(n)$ (e.g., factorial, linear recursion).
2. $T(n) = T(n-1) + n \implies \Theta(n^2)$ (e.g., Selection/Insertion sort recursively).
3. $T(n) = T(n/2) + c \implies \Theta(\log n)$ (e.g., Binary Search).
4. $T(n) = 2T(n/2) + cn \implies \Theta(n \log n)$ (e.g., Merge Sort).
5. $T(n) = T(n-1) + T(n-2) + c \implies \Theta(\phi^n) \approx O(2^n)$ where $\phi \approx 1.618$ (naive Fibonacci).

**Master Theorem (Simplified for GATE):**
For $T(n) = a\,T(n/b) + \Theta(n^d)$ where $a \ge 1, b > 1, d \ge 0$:
- **Case 1:** If $a > b^d$, then $T(n) = \Theta(n^{\log_b a})$.
- **Case 2:** If $a = b^d$, then $T(n) = \Theta(n^d \log n)$.
- **Case 3:** If $a < b^d$, then $T(n) = \Theta(n^d)$.

*Worked Example:* For Merge Sort, $T(n) = 2T(n/2) + \Theta(n)$. Here $a = 2, b = 2, d = 1$. Since $a = 2 = 2^1 = b^d$ (Case 2), $T(n) = \Theta(n \log n)$.

---

### 2.6 Practice Questions (Q13–Q21)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q13 (Level 1 — Basic):** Arrange the following functions in increasing order of asymptotic growth rate: $n \log n,\ 2^n,\ n^2,\ \log n,\ n^{1.5}$.
- **Q14 (Level 1 — Basic):** What is the time complexity of the following Python snippet?
  ```python
  count = 0
  i = n
  while i > 0:
      count += 1
      i //= 3
  ```
- **Q15 (Level 2 — Loop Analysis):** Find the tightest Big-Theta time complexity of:
  ```python
  for i in range(1, n + 1):
      j = i
      while j <= n:
          j += i
  ```
- **Q16 (Level 2 — Space Complexity):** What is the **auxiliary space complexity** of a recursive function `fact(n)` that computes $n!$ using `return n * fact(n - 1)`?
- **Q17 (Level 3 — GATE-style Recurrence):** Solve $T(n) = 4T(n/2) + n$ using the Master Theorem.
- **Q18 (Level 3 — GATE-style Asymptotic Bounds):** Which of the following is/are TRUE?
  (A) $n^2 = O(n^3)$  (B) $n^3 = \Omega(n^2)$  (C) $2^{n+1} = \Theta(2^n)$  (D) $2^{2n} = O(2^n)$
- **Q19 (Level 3 — GATE-style Tricky Loop):** Determine the time complexity of:
  ```python
  i = 1
  while i * i <= n:
      print(i)
      i += 1
  ```
- **Q20 (Level 3 — GATE-style Nested Logarithmic):** What is the time complexity?
  ```python
  i = 1
  while i <= n:
      j = 1
      while j <= n:
          j *= 2
      i *= 2
  ```
- **Q21 (Level 4 — Challenging):** Solve the recurrence $T(n) = 2T(\sqrt{n}) + \log n$ (hint: substitute $n = 2^m$).

---

## 3. Basic Data Structures

A **data structure** is a systematic way of organizing, storing, and managing data in memory so that operations (insertion, deletion, lookup, traversal) can be performed efficiently.

### 3.1 Stacks (LIFO)

#### A. Introduction & Intuition
A **Stack** is a linear data structure that follows the **LIFO (Last-In, First-Out)** principle: the last item placed on top is the first item removed.
- **Real-world analogy:** A stack of dinner plates. You always put a new plate on top and take the top plate off first.
- **Where used:** Function call stack (recursion), Undo/Redo in text editors, browser Back button, expression evaluation (postfix/infix), balanced parentheses checking.

#### B. Core Operations & Complexity
- `push(x)`: Add element `x` to the top of the stack. — $O(1)$
- `pop()`: Remove and return the top element (error if empty: **Stack Underflow**). — $O(1)$
- `peek()` / `top()`: Return the top element without removing it. — $O(1)$
- `is_empty()`: Check if the stack has zero elements. — $O(1)$

```
  push(30)        pop() -> returns 30
  +----+          +----+
  | 30 | <- top   | 20 | <- top
  +----+          +----+
  | 20 |          | 10 |
  +----+          +----+
  | 10 |
  +----+
```

#### C. Python Implementation (From Scratch)
```python
class Stack:
    def __init__(self):
        self._items = []

    def push(self, item):
        self._items.append(item)       # O(1) amortized

    def pop(self):
        if self.is_empty():
            raise IndexError("Stack Underflow: pop from empty stack")
        return self._items.pop()       # O(1)

    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self._items[-1]         # O(1)

    def is_empty(self):
        return len(self._items) == 0

    def size(self):
        return len(self._items)

# Worked Example: Balanced Parentheses Checker
def is_balanced(expr):
    st = Stack()
    pairs = {')': '(', ']': '[', '}': '{'}
    for ch in expr:
        if ch in "([{":
            st.push(ch)
        elif ch in ")]}":
            if st.is_empty() or st.pop() != pairs[ch]:
                return False
    return st.is_empty()

print(is_balanced("{[()]}"))  # True
print(is_balanced("{[(])}"))  # False
```

---

### 3.2 Queues and Circular Queues (FIFO)

#### A. Introduction & Intuition
A **Queue** is a linear data structure following the **FIFO (First-In, First-Out)** principle: the element that arrives first is served first.
- **Real-world analogy:** A ticket counter line. People join at the **rear** (back) and leave from the **front**.
- **Where used:** CPU task scheduling, printer spoolers, keyboard buffers, Breadth-First Search (BFS).

#### B. Core Operations
- `enqueue(x)`: Insert `x` at the **rear**.
- `dequeue()`: Remove and return the element from the **front**.
- `front()` / `peek()`: Inspect the front element.

#### C. Why Circular Queues?
If you implement a fixed-size array queue with `front` and `rear` indices that only move forward (`rear += 1`, `front += 1`), eventually `rear` reaches the end of the array even though `dequeue()` freed empty slots at the beginning! A **Circular Queue** wraps indices around using modulo arithmetic:
$$\text{next\_index} = (\text{index} + 1) \bmod \text{capacity}$$

```
Circular Queue (capacity = 5):
  Indices:  [ 0 ] [ 1 ] [ 2 ] [ 3 ] [ 4 ]
  Values:   [40 ] [   ] [10 ] [20 ] [30 ]
             ^           ^
            rear       front
  Next enqueue wraps rear from 4 -> (4 + 1) % 5 = 0!
```

#### D. Python Implementation of a Circular Queue (From Scratch)
```python
class CircularQueue:
    def __init__(self, capacity):
        self.capacity = capacity
        self.data = [None] * capacity
        self.front = 0
        self.rear = -1
        self.count = 0

    def is_empty(self):
        return self.count == 0

    def is_full(self):
        return self.count == self.capacity

    def enqueue(self, item):
        if self.is_full():
            raise OverflowError("Queue Overflow: queue is full")
        self.rear = (self.rear + 1) % self.capacity
        self.data[self.rear] = item
        self.count += 1

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue Underflow: queue is empty")
        item = self.data[self.front]
        self.data[self.front] = None
        self.front = (self.front + 1) % self.capacity
        self.count -= 1
        return item

q = CircularQueue(3)
q.enqueue(10)
q.enqueue(20)
q.enqueue(30)
print("Dequeued:", q.dequeue())  # 10
q.enqueue(40)                    # Wraps around to index 0!
print("Front item:", q.data[q.front], "Queue array:", q.data)
```
> **Note on Python `list.pop(0)`:** Calling `list.pop(0)` on a regular Python list takes $O(n)$ time because all remaining elements must shift left. A Circular Queue (or linked list with `head` & `tail` pointers) achieves true $O(1)$ `enqueue` and `dequeue`.

---

### 3.3 Linked Lists (Singly and Doubly)

#### A. Introduction & Intuition
An array stores elements in **contiguous** (side-by-side) memory, making insertion/deletion in the middle expensive ($O(n)$ shifting). A **Linked List** stores elements in separate **Nodes** scattered anywhere in memory; each node holds its **data** plus a **pointer/reference** to the next node.

- **Analogy:** A treasure hunt where each clue tells you where to find the next clue.

#### B. Singly Linked List vs. Doubly Linked List
1. **Singly Linked List (SLL):** Each node has `(data, next)`. Can only traverse forward.
   ```
   head -> [10 | *-]---> [20 | *-]---> [30 | None]
   ```
2. **Doubly Linked List (DLL):** Each node has `(prev, data, next)`. Can traverse both forward and backward, and deleting a given node is $O(1)$ if you already have a reference to it.
   ```
   None <- [None | 10 | *-] <===> [*- | 20 | *-] <===> [*- | 30 | None] <- tail
   ```

#### C. Time Complexity of Operations (with `head` pointer only)
| Operation | Array (Python `list`) | Singly Linked List | Doubly Linked List (with `head` & `tail`) |
| :--- | :--- | :--- | :--- |
| Access by index `i` | $O(1)$ | $O(n)$ | $O(n)$ |
| Insert at beginning | $O(n)$ | $O(1)$ | $O(1)$ |
| Insert at end | $O(1)$ amortized | $O(n)$ (or $O(1)$ with `tail`) | $O(1)$ |
| Delete at beginning | $O(n)$ | $O(1)$ | $O(1)$ |
| Search by value | $O(n)$ | $O(n)$ | $O(n)$ |

#### D. Python Implementation (Singly Linked List & Doubly Linked List)
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class SinglyLinkedList:
    def __init__(self):
        self.head = None

    def insert_front(self, data):
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def insert_end(self, data):
        new_node = Node(data)
        if self.head is None:
            self.head = new_node
            return
        curr = self.head
        while curr.next is not None:
            curr = curr.next
        curr.next = new_node

    def delete_value(self, key):
        curr = self.head
        prev = None
        while curr is not None and curr.data != key:
            prev = curr
            curr = curr.next
        if curr is None:
            return False  # Not found
        if prev is None:
            self.head = curr.next  # Deleting head
        else:
            prev.next = curr.next
        return True

    def search(self, key):
        curr = self.head
        pos = 0
        while curr is not None:
            if curr.data == key:
                return pos
            curr = curr.next
            pos += 1
        return -1

    def display(self):
        elems = []
        curr = self.head
        while curr is not None:
            elems.append(str(curr.data))
            curr = curr.next
        print(" -> ".join(elems) + " -> None")

sll = SinglyLinkedList()
sll.insert_end(10)
sll.insert_end(20)
sll.insert_front(5)
sll.display()                  # 5 -> 10 -> 20 -> None
print("Search 20:", sll.search(20))  # 2
sll.delete_value(10)
sll.display()                  # 5 -> 20 -> None
```

```python
class DNode:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

class DoublyLinkedList:
    def __init__(self):
        self.head = None
        self.tail = None

    def insert_end(self, data):
        new_node = DNode(data)
        if self.head is None:
            self.head = self.tail = new_node
        else:
            self.tail.next = new_node
            new_node.prev = self.tail
            self.tail = new_node

    def delete_front(self):
        if self.head is None:
            return None
        val = self.head.data
        self.head = self.head.next
        if self.head is None:
            self.tail = None
        else:
            self.head.prev = None
        return val
```

> **Common Mistake:** When inserting at the front of a linked list, if you set `self.head = new_node` *before* `new_node.next = self.head`, you lose the reference to the rest of the list forever! Always link `new_node.next` first.

---

### 3.4 Trees and Binary Search Trees (BST)

#### A. Tree Terminology
A **Tree** is a hierarchical, non-linear data structure consisting of **nodes** connected by **edges**, with no cycles.
- **Root:** The topmost node (has no parent).
- **Parent / Child:** If an edge connects $u \to v$, $u$ is the parent and $v$ is the child.
- **Leaf (External Node):** A node with **no children**.
- **Internal Node:** A node with at least one child.
- **Depth of a node:** Number of edges from the **root** down to that node (root has depth $0$).
- **Height of a node:** Number of edges on the longest path from that node down to a **leaf** (a leaf has height $0$; an empty tree has height $-1$).
- **Height of a tree:** Height of the root node.

```
          [10]          <-- Root (Depth 0, Height 2)
         /    \
       [5]    [15]      <-- Depth 1 (5 is Height 1, 15 is Leaf Height 0)
      /   \
    [2]   [7]           <-- Leaves (Depth 2, Height 0)
```

#### B. Binary Trees & Binary Search Trees (BST)
- **Binary Tree:** A tree where every node has **at most 2 children** (`left` and `right`).
  - Maximum nodes at level $i$: $2^i$ (root is level $0$).
  - Maximum nodes in a binary tree of height $h$: $2^{h+1} - 1$.
  - Minimum height for $n$ nodes: $\lfloor \log_2 n \rfloor$.
- **Binary Search Tree (BST):** A binary tree satisfying the **BST Property** at every node $x$:
  - All values in $x$'s **left subtree** are **strictly less** than $x.\text{val}$ (assuming distinct keys).
  - All values in $x$'s **right subtree** are **strictly greater** than $x.\text{val}$.

#### C. Tree Traversals
1. **Inorder (Left, Root, Right):** Visits `left`, processes `root`, visits `right`.
   - **Crucial GATE Property:** Inorder traversal of a **BST** always produces keys in **sorted ascending order**!
2. **Preorder (Root, Left, Right):** Processes `root` first, then `left`, then `right`. Useful for copying/serializing a tree.
3. **Postorder (Left, Right, Root):** Visits `left` and `right` before `root`. Useful for deleting a tree or evaluating expression trees.

For the tree above (`10` root, `5` & `15` children, `2` & `7` under `5`):
- **Inorder:** `2, 5, 7, 10, 15` (Sorted!)
- **Preorder:** `10, 5, 2, 7, 15`
- **Postorder:** `2, 7, 5, 15, 10`

#### D. BST Operations & Complexity
- **Search, Insert, Delete:** Follow comparisons down one path from root to leaf.
  - **Balanced BST:** Height $h = O(\log n) \implies$ Search/Insert/Delete take **$O(\log n)$**.
  - **Skewed BST** (e.g., inserting already-sorted keys `1, 2, 3, 4, 5`): Tree degenerates into a linked list of height $n-1 \implies$ Operations degrade to **$O(n)$**!

```python
class TreeNode:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None

def bst_insert(root, key):
    if root is None:
        return TreeNode(key)
    if key < root.key:
        root.left = bst_insert(root.left, key)
    elif key > root.key:
        root.right = bst_insert(root.right, key)
    return root

def bst_search(root, key):
    if root is None or root.key == key:
        return root is not None
    if key < root.key:
        return bst_search(root.left, key)
    return bst_search(root.right, key)

def inorder(root, res):
    if root:
        inorder(root.left, res)
        res.append(root.key)
        inorder(root.right, res)

def preorder(root, res):
    if root:
        res.append(root.key)
        preorder(root.left, res)
        preorder(root.right, res)

def postorder(root, res):
    if root:
        postorder(root.left, res)
        postorder(root.right, res)
        res.append(root.key)

# Build BST from [10, 5, 15, 2, 7]
root = None
for val in [10, 5, 15, 2, 7]:
    root = bst_insert(root, val)

in_res, pre_res, post_res = [], [], []
inorder(root, in_res)
preorder(root, pre_res)
postorder(root, post_res)
print("Inorder:  ", in_res)    # [2, 5, 7, 10, 15]
print("Preorder: ", pre_res)   # [10, 5, 2, 7, 15]
print("Postorder:", post_res)  # [2, 7, 5, 15, 10]
print("Search 7: ", bst_search(root, 7))  # True
```

---

### 3.5 Hash Tables

#### A. Introduction & Intuition
Suppose you want to look up a student's grade by their roll number in $O(1)$ time. Arrays give $O(1)$ lookup by integer index, but roll numbers might be huge (e.g., `20271045`) or strings (`"Alice"`).
A **Hash Table** uses a **hash function** $h(k)$ to map any key $k$ to an array index in $\{0, 1, \dots, m-1\}$, where $m$ is the table size:
$$h(k) = k \bmod m$$

#### B. Collisions & Resolution Strategies
When two different keys $k_1 \ne k_2$ map to the same index ($h(k_1) = h(k_2)$), a **collision** occurs. (By the Pigeonhole Principle, if you have more keys than slots, collisions are guaranteed!)

Two main ways to resolve collisions:
1. **Separate Chaining:** Each slot in the table holds a **linked list** (or dynamic list) of all keys that hash to that slot.
   ```
   Table (m = 5), h(k) = k % 5, keys = [12, 7, 22, 10]:
   [0] -> [10]
   [1] -> None
   [2] -> [12] -> [7] -> [22]   (12%5=2, 7%5=2, 22%5=2)
   [3] -> None
   [4] -> None
   ```
2. **Open Addressing:** All elements are stored directly inside the table array itself. If slot $h(k)$ is occupied, we **probe** for the next empty slot:
   - **Linear Probing:** Check $(h(k) + i) \bmod m$ for $i = 0, 1, 2, \dots$. Simple, but suffers from **primary clustering** (long contiguous runs of occupied slots).
   - **Quadratic Probing:** Check $(h(k) + c_1 i + c_2 i^2) \bmod m$. Reduces primary clustering.
   - **Double Hashing:** Check $(h_1(k) + i \cdot h_2(k)) \bmod m$. Best distribution among open addressing methods.

#### C. Complexity & Load Factor
Let $n$ = number of stored keys, $m$ = table size. The **load factor** is $\alpha = \frac{n}{m}$.
- **Average Case (with a good hash function and $\alpha = O(1)$):** Insert, Search, Delete all take **$O(1)$** expected time!
- **Worst Case (all $n$ keys collide into the same bucket):** Degrades to **$O(n)$**.

```python
class HashTableChaining:
    def __init__(self, size=5):
        self.size = size
        self.table = [[] for _ in range(size)]

    def _hash(self, key):
        return key % self.size

    def insert(self, key, value):
        idx = self._hash(key)
        for pair in self.table[idx]:
            if pair[0] == key:
                pair[1] = value  # Update existing key
                return
        self.table[idx].append([key, value])

    def search(self, key):
        idx = self._hash(key)
        for k, v in self.table[idx]:
            if k == key:
                return v
        return None

ht = HashTableChaining(5)
ht.insert(12, "Alice")
ht.insert(7, "Bob")     # Collides with 12 at index 2
print("Key 7:", ht.search(7), "Table:", ht.table)
```

---

### 3.6 Practice Questions (Q22–Q35)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q22 (Level 1 — Basic):** If the sequence of operations `push(1), push(2), pop(), push(3), push(4), pop(), pop(), push(5)` is performed on an empty stack, what is the sequence of popped values?
- **Q23 (Level 1 — Basic):** In a circular queue of capacity $8$ implemented using an array indexed $0$ to $7$, if `front = 5` and `rear = 2`, how many elements are currently in the queue?
- **Q24 (Level 2 — Stack Application):** Evaluate the postfix expression `6 2 3 + - 3 8 2 / + *` using a stack.
- **Q25 (Level 2 — Linked List):** Given only a pointer to the `head` of a singly linked list of $n$ nodes (no `tail` pointer), what is the worst-case time complexity to (i) insert at the beginning, and (ii) delete the last node?
- **Q26 (Level 2 — Trees):** What is the maximum number of nodes in a binary tree of height $4$ (where a single-node tree has height $0$)?
- **Q27 (Level 3 — GATE-style BST):** Suppose keys `50, 30, 70, 20, 40, 60, 80` are inserted into an initially empty BST in that order. What is the **postorder** traversal of the resulting BST?
- **Q28 (Level 3 — GATE-style BST Search Sequence):** Which of the following sequences CANNOT be the sequence of nodes examined while searching for key `36` in a BST?
  (A) `2, 25, 40, 39, 34, 36`  (B) `92, 22, 91, 24, 89, 36`  (C) `95, 20, 90, 25, 40, 36`  (D) `10, 75, 64, 43, 60, 57, 36`
- **Q29 (Level 3 — GATE-style Tree Reconstruction):** A binary tree has Preorder `A B D E C F` and Inorder `D B E A F C`. What is its Postorder traversal?
- **Q30 (Level 3 — GATE-style Hashing):** Keys `19, 27, 36, 10, 64` are inserted in order into a hash table of size $9$ using $h(k) = k \bmod 9$ and **linear probing**. At which index is `10` stored?
- **Q31 (Level 3 — GATE-style Stack Permutation):** How many elements are in the stack at its peak if input `1, 2, 3, 4` produces output `2, 4, 3, 1`?
- **Q32 (Level 3 — GATE-style Queue using Stacks):** When implementing a queue using two stacks $S_1$ (for enqueue) and $S_2$ (for dequeue), what is the **amortized** time complexity per operation over $n$ operations?
- **Q33 (Level 4 — Challenging Linked List):** Write/trace what happens if you execute `curr.next = curr.next.next` on a singly linked list when `curr` is the second-to-last node.
- **Q34 (Level 4 — Challenging BST):** How many structurally distinct BSTs can be formed with $3$ distinct keys `{1, 2, 3}`? (Hint: Catalan number $C_n = \frac{1}{n+1}\binom{2n}{n}$.)
- **Q35 (Level 4 — Challenging Hashing):** In a hash table using separate chaining with $n$ keys and $m$ slots, if the load factor $\alpha = n/m$ is kept constant at $0.75$, what is the expected time for an unsuccessful search?

---

## 4. Searching Algorithms

Searching is the task of finding whether a **target** value exists in a collection of data, and if so, returning its position (index).

### 4.1 Linear Search

#### A. Intuition & How It Works
**Linear Search** (or Sequential Search) checks each element of a list one by one from index `0` to `n - 1` until it finds the target or reaches the end.
- **Analogy:** Looking for a specific receipt in an unsorted pile of papers—you have no choice but to check them one at a time.
- **Precondition:** None! Works on **unsorted** or sorted lists.

#### B. Python Implementation & Complexity
```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i  # Found at index i
    return -1         # Not found

data = [42, 17, 8, 99, 23]
print("Index of 99:", linear_search(data, 99))  # 3
print("Index of 50:", linear_search(data, 50))  # -1
```
- **Best-Case Time:** $O(1)$ (target is at index `0`).
- **Average-Case Time:** $O(n)$ (on average, checks $n/2$ elements).
- **Worst-Case Time:** $O(n)$ (target is at index `n - 1` or not present).
- **Auxiliary Space:** $O(1)$.

---

### 4.2 Binary Search (Iterative and Recursive)

#### A. Intuition & Preconditions
**Binary Search** works like looking up a word in a physical dictionary: you open to the middle page. If your word comes alphabetically *before* that page, you discard the entire right half; if *after*, you discard the entire left half. Every comparison cuts the remaining search space in **half**!

- **Strict Precondition:** The array **must be sorted** (and support $O(1)$ random access by index, i.e., an array/Python `list`, **not** a linked list!). Running binary search on an unsorted array gives wrong results.

#### B. Step-by-Step Dry Run
Search for `target = 23` in `arr = [5, 11, 16, 23, 38, 45, 72]` ($n = 7$, indices `0..6`):

| Step | `low` | `high` | `mid = low + (high - low) // 2` | `arr[mid]` | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `6` | `3` | `23` | `arr[3] == 23` -> **Return `3`!** |

Now search for `target = 40` in the same array:

| Step | `low` | `high` | `mid` | `arr[mid]` | Comparison | New Range |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `6` | `3` | `23` | `23 < 40` | `low = mid + 1 = 4` |
| 2 | `4` | `6` | `5` | `45` | `45 > 40` | `high = mid - 1 = 4` |
| 3 | `4` | `4` | `4` | `38` | `38 < 40` | `low = mid + 1 = 5` |
| 4 | `5` | `4` | — | — | `low > high` -> **Stop, return `-1`** | — |

#### C. Iterative and Recursive Python Implementations
```python
def binary_search_iterative(arr, target):
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = low + (high - low) // 2   # Avoids integer overflow in fixed-width languages
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1               # Discard left half including mid
        else:
            high = mid - 1              # Discard right half including mid
    return -1

def binary_search_recursive(arr, target, low, high):
    if low > high:                      # Base case: empty search space
        return -1
    mid = low + (high - low) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, high)
    else:
        return binary_search_recursive(arr, target, low, mid - 1)

sorted_data = [5, 11, 16, 23, 38, 45, 72]
print("Iterative 38:", binary_search_iterative(sorted_data, 38))            # 4
print("Recursive 11:", binary_search_recursive(sorted_data, 11, 0, 6))      # 1
print("Recursive 40:", binary_search_recursive(sorted_data, 40, 0, 6))      # -1
```

#### D. Complexity Derivation
After $k$ comparisons, the search space size shrinks from $n$ to $\frac{n}{2^k}$. We stop when $\frac{n}{2^k} < 1 \implies k > \log_2 n$.
- **Recurrence:** $T(n) = T(n/2) + O(1) \implies \Theta(\log n)$.
- **Best-Case Time:** $O(1)$ (target is at the initial `mid`).
- **Average & Worst-Case Time:** $\Theta(\log n)$.
- **Space Complexity:**
  - **Iterative:** $O(1)$ auxiliary space.
  - **Recursive:** $O(\log n)$ auxiliary space due to recursion call stack depth!

---

### 4.3 Comparison of Searching Algorithms

| Feature | Linear Search | Binary Search (Iterative) | Binary Search (Recursive) |
| :--- | :--- | :--- | :--- |
| **Precondition** | None (works on unsorted) | Array must be **sorted** | Array must be **sorted** |
| **Best-Case Time** | $O(1)$ | $O(1)$ | $O(1)$ |
| **Worst-Case Time** | $O(n)$ | $O(\log n)$ | $O(\log n)$ |
| **Auxiliary Space** | $O(1)$ | $O(1)$ | $O(\log n)$ |
| **Works on Linked List?** | Yes ($O(n)$) | No (no $O(1)$ random access) | No (no $O(1)$ random access) |

---

### 4.4 Practice Questions (Q36–Q42)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q36 (Level 1 — Basic):** What is the maximum number of comparisons Binary Search makes on a sorted array of $1{,}024$ elements in the worst case?
- **Q37 (Level 2 — Tracing):** Trace Binary Search on `[2, 6, 12, 18, 24, 30, 36, 42]` for `target = 18`. List the `mid` indices checked in order.
- **Q38 (Level 2 — Conceptual):** Why is Binary Search NOT $O(\log n)$ on a sorted singly linked list?
- **Q39 (Level 3 — GATE-style Off-by-One Bug):** In `binary_search_iterative`, what happens if a student writes `while low < high:` instead of `while low <= high:`? Give a concrete failing input.
- **Q40 (Level 3 — GATE-style):** In an array of $n$ elements, we want to find an element. If the array is unsorted and we only need to search **once**, is it faster to sort first and use Binary Search, or just use Linear Search?
- **Q41 (Level 3 — GATE-style Variant):** Given a sorted array with **duplicates** `[1, 2, 2, 2, 3, 4]`, standard binary search returns *any* index of `2`. How do you modify it to always find the **first** (leftmost) occurrence of `2`?
- **Q42 (Level 4 — Challenging):** A sorted array of distinct integers has been rotated at an unknown pivot, e.g., `[15, 18, 2, 3, 6, 12]`. Can you still find a target in $O(\log n)$ time? Briefly explain the decision rule at `mid`.

---

## 5. Sorting Algorithms

**Sorting** rearranges a sequence of elements into a specific order (usually ascending: $a_0 \le a_1 \le \dots \le a_{n-1}$).

Before diving into the algorithms, remember two key properties:
- **Stability:** A sorting algorithm is **stable** if two elements with **equal keys** preserve their original relative order after sorting. (Matters when sorting records by one field after already sorting by another, e.g., sorting students by grade while keeping alphabetical order for ties.)
- **In-Place:** A sorting algorithm is **in-place** if it uses only $O(1)$ (or $O(\log n)$ stack) extra memory beyond the input array, rather than allocating a full $O(n)$ copy.

---

### 5.1 Selection Sort

1. **Intuition:** Divide the array into a sorted left part (initially empty) and an unsorted right part. Repeatedly **select the smallest** element from the unsorted part and swap it into the next position of the sorted part.
2. **Step-by-Step Example** on `[64, 25, 12, 22, 11]`:
   - Pass 1 (`i=0`): Min in `[64, 25, 12, 22, 11]` is `11` (idx 4). Swap `64` and `11` $\to$ `[11, 25, 12, 22, 64]`
   - Pass 2 (`i=1`): Min in `[25, 12, 22, 64]` is `12` (idx 2). Swap `25` and `12` $\to$ `[11, 12, 25, 22, 64]`
   - Pass 3 (`i=2`): Min in `[25, 22, 64]` is `22` (idx 3). Swap `25` and `22` $\to$ `[11, 12, 22, 25, 64]`
   - Pass 4 (`i=3`): Min in `[25, 64]` is `25` (idx 3). No change $\to$ `[11, 12, 22, 25, 64]`
3. **Pseudocode:**
   ```text
   for i = 0 to n - 2:
       min_idx = i
       for j = i + 1 to n - 1:
           if A[j] < A[min_idx]: min_idx = j
       swap A[i] and A[min_idx]
   ```
4. **Python Implementation:**
   ```python
   def selection_sort(arr):
       n = len(arr)
       for i in range(n - 1):
           min_idx = i
           for j in range(i + 1, n):
               if arr[j] < arr[min_idx]:
                   min_idx = j
           arr[i], arr[min_idx] = arr[min_idx], arr[i]
       return arr

   print("Selection Sort:", selection_sort([64, 25, 12, 22, 11]))
   ```
5. **Dry Run:** Shown in Step 2 above. Total comparisons $= 4 + 3 + 2 + 1 = 10 = \frac{5 \times 4}{2}$.
6. **Time Complexity:** Best = $\Theta(n^2)$, Average = $\Theta(n^2)$, Worst = $\Theta(n^2)$. (Always scans the entire remaining unsorted portion even if already sorted!)
7. **Space Complexity:** $O(1)$ auxiliary.
8. **Stability:** **Not stable** by default (a long-distance swap can jump an equal element over another, e.g., `[2a, 2b, 1]` swaps `2a` with `1` $\to$ `[1, 2b, 2a]`).
9. **In-Place:** **Yes**.
10. **Advantages & Limitations:** Minimizes the number of **swaps** ($O(n)$ swaps total, useful if writing to memory is very expensive); however, always $O(n^2)$ comparisons, so slow for large $n$.

---

### 5.2 Bubble Sort

1. **Intuition:** Repeatedly step through the list, compare adjacent elements, and swap them if they are in the wrong order. Larger elements "bubble up" to the end of the array in each pass.
2. **Step-by-Step Example** on `[5, 1, 4, 2]`:
   - Pass 1: `(5,1)->[1,5,4,2]`, `(5,4)->[1,4,5,2]`, `(5,2)->[1,4,2,5]` (`5` is in place).
   - Pass 2: `(1,4)` ok, `(4,2)->[1,2,4,5]` (`4` is in place).
   - Pass 3: `(1,2)` ok. **No swaps occurred** $\to$ array is sorted, stop early!
3. **Pseudocode:**
   ```text
   for i = 0 to n - 2:
       swapped = false
       for j = 0 to n - 2 - i:
           if A[j] > A[j + 1]:
               swap A[j] and A[j + 1]
               swapped = true
       if not swapped: break
   ```
4. **Python Implementation:**
   ```python
   def bubble_sort(arr):
       n = len(arr)
       for i in range(n - 1):
           swapped = False
           for j in range(n - 1 - i):
               if arr[j] > arr[j + 1]:
                   arr[j], arr[j + 1] = arr[j + 1], arr[j]
                   swapped = True
           if not swapped:
               break
       return arr

   print("Bubble Sort:", bubble_sort([5, 1, 4, 2]))
   ```
5. **Dry Run:** See Step 2. With `swapped` flag, a sorted input `[1, 2, 4, 5]` finishes in 1 pass ($n-1$ comparisons, $0$ swaps).
6. **Time Complexity:** Best = $\Theta(n)$ (with `swapped` flag on already-sorted input), Average = $\Theta(n^2)$, Worst = $\Theta(n^2)$ (reverse-sorted input).
7. **Space Complexity:** $O(1)$ auxiliary.
8. **Stability:** **Stable** (only swaps when `arr[j] > arr[j+1]`, strictly greater).
9. **In-Place:** **Yes**.
10. **Advantages & Limitations:** Easy to understand and detects already-sorted arrays in $O(n)$; however, performs up to $\frac{n(n-1)}{2}$ swaps in the worst case, making it slower in practice than Insertion Sort.

---

### 5.3 Insertion Sort

1. **Intuition:** Just like sorting playing cards in your hand: take one card at a time from the unsorted pile and **insert** it into its correct position among the cards you already hold (shifting larger cards right).
2. **Step-by-Step Example** on `[12, 11, 13, 5, 6]`:
   - `i=1` (`key=11`): `12 > 11` shift `12` right $\to$ `[11, 12, 13, 5, 6]`
   - `i=2` (`key=13`): `12 <= 13` stays $\to$ `[11, 12, 13, 5, 6]`
   - `i=3` (`key=5`): shifts `13, 12, 11` right $\to$ `[5, 11, 12, 13, 6]`
   - `i=4` (`key=6`): shifts `13, 12, 11` right $\to$ `[5, 6, 11, 12, 13]`
3. **Pseudocode:**
   ```text
   for i = 1 to n - 1:
       key = A[i]
       j = i - 1
       while j >= 0 and A[j] > key:
           A[j + 1] = A[j]
           j = j - 1
       A[j + 1] = key
   ```
4. **Python Implementation:**
   ```python
   def insertion_sort(arr):
       for i in range(1, len(arr)):
           key = arr[i]
           j = i - 1
           while j >= 0 and arr[j] > key:
               arr[j + 1] = arr[j]
               j -= 1
           arr[j + 1] = key
       return arr

   print("Insertion Sort:", insertion_sort([12, 11, 13, 5, 6]))
   ```
5. **Dry Run:** Shown in Step 2. Notice how the `while` loop stops immediately when `arr[j] <= key`.
6. **Time Complexity:** Best = $\Theta(n)$ (already sorted), Average = $\Theta(n^2)$, Worst = $\Theta(n^2)$ (reverse sorted). Also $\Theta(n + I)$ where $I$ is the number of **inversions**!
7. **Space Complexity:** $O(1)$ auxiliary.
8. **Stability:** **Stable** (shifts only when `arr[j] > key`).
9. **In-Place:** **Yes**.
10. **Advantages & Limitations:** Fastest simple sort for **small** arrays ($n \le 20$) and **nearly sorted** data; $O(n^2)$ on large random/reverse-sorted arrays.

---

### 5.4 Divide and Conquer Paradigm

Before Merge Sort and Quick Sort, let's understand **Divide and Conquer**, one of the most important algorithm design paradigms:
1. **Divide:** Break the problem into smaller subproblems of the same type.
2. **Conquer:** Solve the subproblems recursively (until they hit a small base case).
3. **Combine:** Merge the solutions of the subproblems to form the solution to the original problem.

---

### 5.5 Merge Sort

1. **Intuition:** Divide the array into two halves, recursively sort each half, and then **merge** the two sorted halves into one sorted array (like zipping two sorted decks of cards together).
2. **Step-by-Step Example** on `[38, 27, 43, 3]`:
   - Divide: `[38, 27]` and `[43, 3]`
   - Divide further: `[38]`, `[27]` and `[43]`, `[3]`
   - Merge `[38]` & `[27]` $\to$ `[27, 38]`
   - Merge `[43]` & `[3]` $\to$ `[3, 43]`
   - Merge `[27, 38]` & `[3, 43]` $\to$ `[3, 27, 38, 43]`
3. **Pseudocode:**
   ```text
   MERGE_SORT(A, left, right):
       if left >= right: return
       mid = (left + right) // 2
       MERGE_SORT(A, left, mid)
       MERGE_SORT(A, mid + 1, right)
       MERGE(A, left, mid, right)
   ```
4. **Python Implementation:**
   ```python
   def merge(left_arr, right_arr):
       merged = []
       i = j = 0
       while i < len(left_arr) and j < len(right_arr):
           if left_arr[i] <= right_arr[j]:  # <= preserves stability!
               merged.append(left_arr[i])
               i += 1
           else:
               merged.append(right_arr[j])
               j += 1
       merged.extend(left_arr[i:])
       merged.extend(right_arr[j:])
       return merged

   def merge_sort(arr):
       if len(arr) <= 1:
           return arr
       mid = len(arr) // 2
       left_sorted = merge_sort(arr[:mid])
       right_sorted = merge_sort(arr[mid:])
       return merge(left_sorted, right_sorted)

   print("Merge Sort:", merge_sort([38, 27, 43, 3, 9, 82, 10]))
   ```
5. **Dry Run (Merging `[27, 38]` and `[3, 43]`):**
   - Compare `27` vs `3` $\to$ take `3`. `merged=[3]`
   - Compare `27` vs `43` $\to$ take `27`. `merged=[3, 27]`
   - Compare `38` vs `43` $\to$ take `38`. `merged=[3, 27, 38]`
   - Left exhausted $\to$ append remaining `[43]` $\to$ `[3, 27, 38, 43]`.
6. **Time Complexity:** $T(n) = 2T(n/2) + \Theta(n) \implies$ Best = Average = Worst = **$\Theta(n \log n)$**.
7. **Space Complexity:** **$O(n)$** auxiliary space (for the temporary merged arrays).
8. **Stability:** **Stable** (when using `<=` for the left half).
9. **In-Place:** **No** (standard array Merge Sort requires $O(n)$ extra space).
10. **Advantages & Limitations:** Guaranteed $\Theta(n \log n)$ even in the worst case and works great on linked lists and external (disk) sorting; limitation is $O(n)$ extra memory on arrays.

---

### 5.6 Quick Sort

1. **Intuition:** Pick an element called the **pivot** (e.g., the last element). Rearrange (**partition**) the array so that all elements $\le \text{pivot}$ are on its left, and all elements $> \text{pivot}$ are on its right. Now the pivot is in its **exact final sorted position**! Recursively sort the left and right sides.
2. **Step-by-Step Example (Lomuto Partition, pivot = last element)** on `[10, 7, 8, 9, 1, 5]`:
   - Pivot = `5`. Partition puts elements $\le 5$ at front: `[1, 5, 8, 9, 10, 7]` (pivot `5` is now at index `1`).
   - Left of `5`: `[1]` (size 1, done).
   - Right of `5`: `[8, 9, 10, 7]` (pivot = `7`) $\to$ `[7, 9, 10, 8]` (pivot `7` at index `2`).
   - Right of `7`: `[9, 10, 8]` (pivot = `8`) $\to$ `[8, 10, 9]`.
   - Right of `8`: `[10, 9]` (pivot = `9`) $\to$ `[9, 10]`. Final: `[1, 5, 7, 8, 9, 10]`.
3. **Pseudocode:**
   ```text
   QUICK_SORT(A, low, high):
       if low < high:
           p = PARTITION(A, low, high)
           QUICK_SORT(A, low, p - 1)
           QUICK_SORT(A, p + 1, high)
   ```
4. **Python Implementation (In-Place Lomuto Partition):**
   ```python
   def partition(arr, low, high):
       pivot = arr[high]
       i = low - 1  # Boundary of elements <= pivot
       for j in range(low, high):
           if arr[j] <= pivot:
               i += 1
               arr[i], arr[j] = arr[j], arr[i]
       arr[i + 1], arr[high] = arr[high], arr[i + 1]
       return i + 1

   def quick_sort(arr, low=0, high=None):
       if high is None:
           high = len(arr) - 1
       if low < high:
           p = partition(arr, low, high)
           quick_sort(arr, low, p - 1)
           quick_sort(arr, p + 1, high)
       return arr

   print("Quick Sort:", quick_sort([10, 7, 8, 9, 1, 5]))
   ```
5. **Dry Run of `partition([10, 7, 8, 9, 1, 5], 0, 5)`:**
   - `pivot = 5`, `i = -1`.
   - `j=0` (`10<=5`? No), `j=1` (`7<=5`? No), `j=2` (`8<=5`? No), `j=3` (`9<=5`? No).
   - `j=4` (`1<=5`? Yes): `i=0`, swap `arr[0]` and `arr[4]` $\to$ `[1, 7, 8, 9, 10, 5]`.
   - End loop: swap `arr[1]` and `arr[5]` $\to$ `[1, 5, 8, 9, 10, 7]`. Return `p = 1`.
6. **Time Complexity:**
   - **Best & Average Case:** Balanced split $T(n) = 2T(n/2) + \Theta(n) \implies \Theta(n \log n)$.
   - **Worst Case:** Unbalanced split (e.g., already sorted or reverse-sorted array when picking first/last element as pivot!): $T(n) = T(n-1) + \Theta(n) \implies \Theta(n^2)$. (Using a **randomized pivot** makes worst-case probability negligible.)
7. **Space Complexity:** $O(\log n)$ auxiliary stack space in average case; $O(n)$ stack space in worst case.
8. **Stability:** **Not stable** (partitioning swaps elements across long distances).
9. **In-Place:** **Yes** (standard Lomuto/Hoare partition does not allocate an $O(n)$ array).
10. **Advantages & Limitations:** Often the fastest in-practice general-purpose sort due to cache locality and low constant factors; limitation is $O(n^2)$ worst case if pivot selection is poor, and instability.

---

### 5.7 Master Comparison Table of Sorting Algorithms

| Algorithm | Best Time | Average Time | Worst Time | Aux Space | Stable? | In-Place? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Selection Sort** | $\Theta(n^2)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | No | Yes |
| **Bubble Sort** | $\Theta(n)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | Yes | Yes |
| **Insertion Sort** | $\Theta(n)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | Yes | Yes |
| **Merge Sort** | $\Theta(n \log n)$ | $\Theta(n \log n)$ | $\Theta(n \log n)$ | $O(n)$ | Yes | No |
| **Quick Sort** | $\Theta(n \log n)$ | $\Theta(n \log n)$ | $\Theta(n^2)$ | $O(\log n)$ avg / $O(n)$ worst | No | Yes |

---

### 5.8 Practice Questions (Q43–Q52)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q43 (Level 1 — Basic):** Which sorting algorithm among Selection, Bubble, Insertion, Merge, and Quick sort has the **same** $\Theta(n^2)$ time complexity in best, average, and worst cases?
- **Q44 (Level 1 — Basic):** How many swaps does Insertion Sort perform on an already-sorted array of size $n$?
- **Q45 (Level 2 — Dry Run):** Show the array state after the **first two passes** of Selection Sort on `[29, 10, 14, 37, 13]`.
- **Q46 (Level 2 — Dry Run):** On `[4, 3, 2, 1]`, how many comparisons and how many shifts does Insertion Sort perform?
- **Q47 (Level 3 — GATE-style Quick Sort):** Suppose Quick Sort uses the **last element** as pivot on an already-sorted array `[1, 2, 3, 4, 5]`. What is the exact number of comparisons made during partitioning across the entire sort?
- **Q48 (Level 3 — GATE-style Stability):** You sort a list of `(name, score)` pairs first alphabetically by `name`, and then by `score`. Which sorting algorithms guarantee that students with the same `score` remain in alphabetical order?
- **Q49 (Level 3 — GATE-style Merge Sort):** In Merge Sort on an array of $16$ elements, how many times is the `merge` function called in total?
- **Q50 (Level 3 — GATE-style Quick Sort):** If Quick Sort partitions an array such that the pivot always splits it in a $9:1$ ratio (i.e., $T(n) = T(9n/10) + T(n/10) + \Theta(n)$), what is the time complexity?
- **Q51 (Level 4 — Challenging Inversions):** What is the maximum number of inversions in an array of $n$ distinct elements, and how does this relate to Bubble Sort's worst-case swaps?
- **Q52 (Level 4 — Challenging):** Why can't any comparison-based sorting algorithm beat $\Omega(n \log n)$ in the worst case?

---

## 6. Introduction to Graph Theory

### 6.1 Graphs, Vertices, Edges, and Types of Graphs

#### A. Introduction & Intuition
Many real-world systems are **networks** of connected entities: road maps (cities connected by highways), social networks (people connected by friendships), the internet (webpages connected by hyperlinks), and neural networks. A **Graph** is the mathematical structure used to model these relationships.

#### B. Formal Definition
A graph $G = (V, E)$ consists of:
- **$V$ (Vertices / Nodes):** A finite set of objects. Let $|V|$ (or $n$) be the number of vertices.
- **$E$ (Edges):** A set of connections (pairs of vertices). Let $|E|$ (or $m$) be the number of edges.

#### C. Types of Graphs
1. **Undirected Graph:** Edges have no direction; $(u, v)$ is the same as $(v, u)$ (e.g., two-way roads, Facebook friendships).
2. **Directed Graph (Digraph):** Edges are ordered pairs $u \to v$ with a direction (e.g., one-way streets, Twitter follows).
3. **Weighted Graph:** Each edge $(u, v)$ has a numerical **weight** or **cost** $w(u, v)$ (e.g., distance in km, travel time).
4. **Unweighted Graph:** All edges are treated equally (equivalent to every edge having weight $1$).

```
Undirected Unweighted:        Directed Weighted:
    (0) --- (1)                   (0) --5--> (1)
     |       |                     ^          |
     |       |                     | 2        | 3
    (3) --- (2)                    |          v
                                  (3) <--1-- (2)
```

---

### 6.2 Degree, Paths, Cycles, Connectivity, and Trees as Graphs

1. **Degree of a Vertex:**
   - **Undirected Graph:** $\deg(v)$ is the number of edges incident to $v$.
     - **Handshaking Lemma:** $\sum_{v \in V} \deg(v) = 2|E|$ (every edge contributes $1$ to each of its two endpoints, so the sum of degrees is always **even**!).
   - **Directed Graph:**
     - **In-degree** $\deg^-(v)$: number of edges coming **into** $v$.
     - **Out-degree** $\deg^+(v)$: number of edges going **out** of $v$.
     - $\sum_{v \in V} \deg^-(v) = \sum_{v \in V} \deg^+(v) = |E|$.
2. **Path:** A sequence of vertices $(v_0, v_1, \dots, v_k)$ such that each $(v_i, v_{i+1}) \in E$. A **simple path** has no repeated vertices.
3. **Cycle:** A path of length $\ge 1$ that starts and ends at the same vertex ($v_0 = v_k$) without repeating edges. A graph with no cycles is **acyclic** (a directed acyclic graph is called a **DAG**).
4. **Connected Graph:** An undirected graph is **connected** if there is a path between every pair of vertices. Otherwise, it breaks into two or more **connected components**.
5. **Trees as Graphs:** A **Tree** is simply a **connected, acyclic undirected graph**.
   - **Key GATE Theorem:** Any tree with $|V|$ vertices has **exact** $|E| = |V| - 1$ edges! Adding even one more edge creates a cycle; removing any edge disconnects the tree.

---

### 6.3 Graph Representations: Adjacency Matrix vs. Adjacency List

How do we store a graph $G = (V, E)$ in Python?

#### A. Adjacency Matrix
A $|V| \times |V|$ 2D grid `M` where `M[u][v] = 1` (or weight $w$) if edge $(u, v)$ exists, and `0` (or $\infty$) otherwise.
- **Space:** $\Theta(|V|^2)$ — wasteful for **sparse** graphs (few edges), great for **dense** graphs.
- **Check if edge $(u, v)$ exists:** $O(1)$.
- **Iterate over all neighbors of $u$:** $O(|V|)$.

#### B. Adjacency List
An array or dictionary mapping each vertex $u$ to a list of its neighbors (or `(neighbor, weight)` pairs).
- **Space:** $\Theta(|V| + |E|)$ — compact and preferred for most real-world (sparse) graphs.
- **Check if edge $(u, v)$ exists:** $O(\deg(u))$.
- **Iterate over all neighbors of $u$:** $O(\deg(u))$.

```python
# Graph with 4 vertices (0, 1, 2, 3) and undirected edges (0,1), (0,3), (1,2), (2,3)

# 1. Adjacency Matrix (4 x 4)
adj_matrix = [
    [0, 1, 0, 1],  # Neighbors of 0: 1, 3
    [1, 0, 1, 0],  # Neighbors of 1: 0, 2
    [0, 1, 0, 1],  # Neighbors of 2: 1, 3
    [1, 0, 1, 0],  # Neighbors of 3: 0, 2
]

# 2. Adjacency List (dictionary of lists)
adj_list = {
    0: [1, 3],
    1: [0, 2],
    2: [1, 3],
    3: [0, 2],
}

# 3. Weighted Directed Adjacency List
weighted_graph = {
    0: [(1, 5)],          # 0 -> 1 with weight 5
    1: [(2, 3)],          # 1 -> 2 with weight 3
    2: [(3, 1)],          # 2 -> 3 with weight 1
    3: [(0, 2)],          # 3 -> 0 with weight 2
}
print("Neighbors of 0:", adj_list[0])
```

---

### 6.4 Practice Questions (Q53–Q58)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q53 (Level 1 — Basic):** An undirected graph has $6$ vertices with degrees $2, 3, 3, 4, 2, 2$. How many edges does it have?
- **Q54 (Level 1 — Basic):** Can an undirected graph have vertices with degrees $3, 3, 3, 2$? Why or why not?
- **Q55 (Level 2 — Trees as Graphs):** A connected undirected graph has $15$ vertices and $14$ edges. Is it guaranteed to be a tree?
- **Q56 (Level 2 — Representation):** For a sparse graph with $|V| = 10{,}000$ vertices and $|E| = 20{,}000$ edges, which representation uses less memory: Adjacency Matrix or Adjacency List?
- **Q57 (Level 3 — GATE-style):** What is the maximum number of edges in a simple undirected graph (no self-loops, no multiple edges) with $n$ vertices?
- **Q58 (Level 4 — Challenging):** A forest (a collection of disjoint trees) has $20$ vertices and $15$ edges. How many connected components (trees) does it have?

---

## 7. Graph Algorithms

Graph traversal means visiting every reachable vertex in a systematic order. Because graphs can contain **cycles**, we **must** maintain a `visited` set (or boolean array) so we never visit the same vertex twice and loop forever!

Consider this small unweighted graph for our BFS and DFS dry runs:
```
      (0)
     /   \
   (1)   (2)
   / \     \
 (3) (4)   (5)
```
Adjacency List: `0:[1,2], 1:[0,3,4], 2:[0,5], 3:[1], 4:[1], 5:[2]`.

---

### 7.1 Breadth-First Search (BFS)

#### A. Intuition & How It Works
**BFS** explores a graph **level by level** (like ripples spreading on water). Starting from `source`, it visits all neighbors at distance $1$, then all neighbors at distance $2$, and so on.
- **Data Structure Used:** A **Queue (FIFO)**.
- **Dry Run from `0`:**
  1. Start: `queue = [0]`, `visited = {0}`.
  2. Pop `0` $\to$ visit `0`. Enqueue unvisited neighbors `1, 2`. `queue = [1, 2]`, `visited = {0, 1, 2}`.
  3. Pop `1` $\to$ visit `1`. Enqueue `3, 4`. `queue = [2, 3, 4]`, `visited = {0, 1, 2, 3, 4}`.
  4. Pop `2` $\to$ visit `2`. Enqueue `5`. `queue = [3, 4, 5]`, `visited = {0, 1, 2, 3, 4, 5}`.
  5. Pop `3`, `4`, `5` (all neighbors already visited).
  - **BFS Order:** `0, 1, 2, 3, 4, 5`.

#### B. Python Implementation (From Scratch)
```python
def bfs(graph, start):
    visited = {start}
    queue = [start]       # Using front_idx pointer avoids O(n) pop(0)
    front_idx = 0
    order = []

    while front_idx < len(queue):
        u = queue[front_idx]
        front_idx += 1
        order.append(u)
        for v in graph[u]:
            if v not in visited:
                visited.add(v)
                queue.append(v)
    return order

g = {0: [1, 2], 1: [0, 3, 4], 2: [0, 5], 3: [1], 4: [1], 5: [2]}
print("BFS from 0:", bfs(g, 0))  # [0, 1, 2, 3, 4, 5]
```
- **Time Complexity:** $O(|V| + |E|)$ with an adjacency list (every vertex is enqueued once, every edge is examined at most twice). With an adjacency matrix, $O(|V|^2)$.
- **Space Complexity:** $O(|V|)$ for `visited` and `queue`.

---

### 7.2 Depth-First Search (DFS)

#### A. Intuition & How It Works
**DFS** explores as **deep** as possible along each branch before **backtracking** (like solving a maze by always taking the first unexplored corridor until you hit a dead end).
- **Data Structure Used:** A **Stack (LIFO)** (either explicitly, or implicitly via **Recursion**).
- **Dry Run (Recursive) from `0`:**
  1. Visit `0` $\to$ recurse on first neighbor `1`.
  2. Visit `1` $\to$ recurse on `3`.
  3. Visit `3` (`0,1` visited, dead end) $\to$ backtrack to `1`.
  4. From `1`, recurse on `4`. Visit `4` (dead end) $\to$ backtrack to `1`, then `0`.
  5. From `0`, recurse on `2` $\to$ visit `2` $\to$ recurse on `5` $\to$ visit `5`.
  - **DFS Order:** `0, 1, 3, 4, 2, 5`.

#### B. Python Implementation (Recursive & Iterative)
```python
def dfs_recursive(graph, u, visited=None, order=None):
    if visited is None:
        visited = set()
        order = []
    visited.add(u)
    order.append(u)
    for v in graph[u]:
        if v not in visited:
            dfs_recursive(graph, v, visited, order)
    return order

def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    order = []
    while stack:
        u = stack.pop()
        if u not in visited:
            visited.add(u)
            order.append(u)
            # Push neighbors in reverse so smallest/first neighbor is popped first
            for v in reversed(graph[u]):
                if v not in visited:
                    stack.append(v)
    return order

print("DFS Recursive:", dfs_recursive(g, 0))  # [0, 1, 3, 4, 2, 5]
print("DFS Iterative:", dfs_iterative(g, 0))  # [0, 1, 3, 4, 2, 5]
```
- **Time Complexity:** $O(|V| + |E|)$ with adjacency list; $O(|V|^2)$ with adjacency matrix.
- **Space Complexity:** $O(|V|)$ for `visited` and recursion/explicit stack.
- **Applications of DFS:** Cycle detection, topological sorting (in DAGs), finding connected components.

---

### 7.3 Shortest Path in Unweighted Graphs

Because **BFS** visits vertices in non-decreasing order of their number of edges from `source`, **BFS automatically finds the shortest path (minimum number of edges) from `source` to every reachable vertex in an unweighted graph!** (DFS does *not* guarantee shortest paths.)

```python
def bfs_shortest_paths(graph, start):
    dist = {start: 0}
    queue = [start]
    front_idx = 0
    while front_idx < len(queue):
        u = queue[front_idx]
        front_idx += 1
        for v in graph[u]:
            if v not in dist:
                dist[v] = dist[u] + 1
                queue.append(v)
    return dist

print("Shortest distances from 0:", bfs_shortest_paths(g, 0))
# {0: 0, 1: 1, 2: 1, 3: 2, 4: 2, 5: 2}
```

---

### 7.4 Dijkstra's Algorithm

#### A. Introduction & Intuition
When edges have **non-negative weights** (e.g., road distances), fewer edges does not always mean shorter total distance! **Dijkstra's Algorithm** finds the shortest-path distances from a single `source` vertex to all other vertices in a weighted graph.
- **Greedy Idea:** Maintain `dist[v]` (best known distance from `source` to `v`, initially $\infty$ except `dist[source] = 0`). Repeatedly pick the **unvisited** vertex `u` with the **smallest** `dist[u]`, mark it finalized (visited), and **relax** all its outgoing edges $(u, v)$:
  $$\text{if } \text{dist}[u] + w(u, v) < \text{dist}[v]: \quad \text{dist}[v] = \text{dist}[u] + w(u, v)$$

#### B. Step-by-Step Dry Run
Consider this directed weighted graph starting from `A`:
- `A -> B (4)`, `A -> C (2)`
- `C -> B (1)`, `C -> D (5)`
- `B -> D (2)`

| Step | Picked Unvisited Min `u` | `dist[A]` | `dist[B]` | `dist[C]` | `dist[D]` | Relaxations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Init | — | `0` | $\infty$ | $\infty$ | $\infty$ | — |
| 1 | `A` (`0`) | **0** | `4` | `2` | $\infty$ | `B: 0+4=4`, `C: 0+2=2` |
| 2 | `C` (`2`) | **0** | `3` | **2** | `7` | `B: 2+1=3 < 4` (updated!), `D: 2+5=7` |
| 3 | `B` (`3`) | **0** | **3** | **2** | `5` | `D: 3+2=5 < 7` (updated!) |
| 4 | `D` (`5`) | **0** | **3** | **2** | **5** | No outgoing edges |

Final shortest distances from `A`: `A: 0, B: 3 (via A->C->B), C: 2, D: 5 (via A->C->B->D)`.

#### C. Python Implementation (From Scratch)
```python
def dijkstra(graph, start):
    dist = {node: float('inf') for node in graph}
    dist[start] = 0
    visited = set()

    for _ in range(len(graph)):
        # Pick unvisited vertex with minimum dist (O(V) scan)
        u = None
        min_d = float('inf')
        for node in graph:
            if node not in visited and dist[node] < min_d:
                min_d = dist[node]
                u = node

        if u is None:
            break  # Remaining vertices are unreachable
        visited.add(u)

        # Relax all neighbors of u
        for v, weight in graph[u]:
            if dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
    return dist

wg = {
    'A': [('B', 4), ('C', 2)],
    'B': [('D', 2)],
    'C': [('B', 1), ('D', 5)],
    'D': []
}
print("Dijkstra from A:", dijkstra(wg, 'A'))
# {'A': 0, 'B': 3, 'C': 2, 'D': 5}
```

#### D. Complexity, Conditions, and Limitations
- **Time Complexity:**
  - Simple array/scan implementation (above): **$O(|V|^2 + |E|) = O(|V|^2)$** (good for dense graphs).
  - Binary Min-Heap (priority queue) implementation: **$O((|V| + |E|) \log |V|)$** (better for sparse graphs).
- **Strict Condition / Limitation:** **All edge weights MUST be non-negative ($w(u, v) \ge 0$)!**
  - *Why?* Dijkstra's greedy step assumes that once a vertex `u` is finalized, no future path through another unvisited vertex can ever be shorter. If negative edge weights exist, a later path could decrease the distance to an already-finalized vertex, causing Dijkstra's algorithm to give the **wrong answer**! (For negative weights, Bellman-Ford is used instead.)

---

### 7.5 Practice Questions (Q59–Q65)

*(Original GATE-style practice questions. Complete solutions are in [Section 8](#8-answer-key-and-detailed-solutions-q1q65).)*

- **Q59 (Level 1 — Basic):** Which data structure is used internally by BFS, and which by DFS?
- **Q60 (Level 2 — Tracing):** Given graph `0:[1, 3], 1:[0, 2], 2:[1, 3], 3:[0, 2]`, list the BFS traversal order starting from vertex `0` (visiting neighbors in listed order).
- **Q61 (Level 2 — Conceptual):** Why does BFS guarantee the shortest path in an unweighted graph, whereas DFS does not?
- **Q62 (Level 3 — GATE-style Dijkstra):** Give a small 3-vertex directed graph with a negative edge weight (no negative cycles) where Dijkstra's algorithm produces an **incorrect** shortest path from `A` to `C`.
- **Q63 (Level 3 — GATE-style Complexity):** What is the time complexity of BFS on a graph with $|V|$ vertices and $|E|$ edges if the graph is represented as an **Adjacency Matrix**?
- **Q64 (Level 3 — GATE-style DFS):** In an undirected graph, how can DFS be used to detect whether the graph contains a cycle?
- **Q65 (Level 4 — Challenging Dijkstra):** Suppose we add a constant $+10$ to **every** edge weight in a graph so that all negative weights become positive, and then run Dijkstra's algorithm. Does this always find the true shortest path? Why or why not?

---

## 8. Answer Key and Detailed Solutions (Q1–Q65)

### Section 1 Solutions (Q1–Q12)

- **Q1:** **`-4 1`**.
  Floor division `//` rounds toward $-\infty$: $-11 / 3 = -3.666\dots$, so `-11 // 3 == -4`. Then `-11 = (-4) * 3 + 1`, so `-11 % 3 == 1`. (In Python, the remainder has the same sign as the divisor `3`.)
- **Q2:** **(B) `set()`**.
  `{}` creates an empty dictionary (`dict`), `()` creates an empty `tuple`, and `[]` creates an empty `list`.
- **Q3:** **`LRT`**.
  `s = "ALGORITHM"` (indices `0:A, 1:L, 2:G, 3:O, 4:R, 5:I, 6:T, 7:H, 8:M`). Slice `s[1:7:2]` starts at `1`, stops before `7`, with step `2`: indices `1, 3, 5` $\to$ `'L'`, `'O'`... wait: `s[1]='L'`, `s[3]='O'`, `s[5]='I'`! So `s[1:7:2]` is **`LOI`**!
  *(Always index carefully: `0:A, 1:L, 2:G, 3:O, 4:R, 5:I, 6:T`. Indices `1, 3, 5` are `L`, `O`, `I`.)*
- **Q4:** **`[1, 2, 3, 4] [1, 2, 3, 4] [1, 2, 3, 5]`**.
  `b = a` aliases `a`. `b += [4]` mutates the list in place, so both `a` and `b` become `[1, 2, 3, 4]`. `c = a[:]` creates a new shallow copy, so `c.append(5)` only modifies `c`.
- **Q5:** Prints **`Done`**.
  The `for` loop iterates `i = 0, 1, 2, 3`. The condition `i == 5` is never `True`, so `break` never executes. Therefore, the loop's `else` clause executes upon normal completion.
- **Q6:**
  ```text
  [1]
  [1, 2]
  [3]
  [1, 2, 4]
  ```
  The default list `lst=[]` is created once at function definition time. Calls `f(1)`, `f(2)`, and `f(4)` omit `lst` and mutate that same shared list. `f(3, [])` passes a fresh list, leaving the default list untouched.
- **Q7:** **`42`**.
  Precedence: `and` binds tighter than `or`, so this parses as `0 or ("AI" and []) or 42`. `"AI" and []` evaluates to `[]` (since `"AI"` is truthy, `and` returns the second operand `[]`). Then `0 or [] or 42`: `0` is falsy, `[]` is falsy, `42` is truthy $\to$ returns `42`.
- **Q8:** **`[[1, 99], [3, 4]]`**.
  `b = a.copy()` creates a shallow copy: `b[0]` and `a[0]` still reference the same inner list `[1, 2]`, so `b[0][1] = 99` mutates `a[0]` as well. However, `b[1] = [7, 8]` rebinds `b[1]` to a brand-new list without touching `a[1]`.
- **Q9:** **`2`**.
  A `finally` block *always* executes before leaving the function. Since `finally` contains `return 2`, it overrides the pending `return 1` from `try`.
- **Q10:** **`6`**.
  `mystery(4)` $\to$ `4 + mystery(2)` $\to$ `4 + (2 + mystery(0))` $\to$ `4 + 2 + 0 = 6`.
- **Q11:** **`25 10`**.
  `nonlocal x` inside `inner()` refers to `outer`'s local `x` (`20`), not the global `x` (`10`). So `outer`'s `x` becomes `25`, while global `x` remains `10`.
- **Q12:** **`[1, 4]`**.
  `d = {1: 1, 2: 2, 3: 0, 4: 1, 5: 2}`. Keys whose value `v == 1` are `1` and `4`.

---

### Section 2 Solutions (Q13–Q21)

- **Q13:** $\log n < n \log n < n^{1.5} < n^2 < 2^n$.
- **Q14:** **$\Theta(\log n)$**.
  `i` is divided by `3` on each iteration: $n, n/3, n/9, \dots, 1$. It takes $\lfloor \log_3 n \rfloor + 1 = \Theta(\log n)$ iterations.
- **Q15:** **$\Theta(n \log n)$**.
  For a fixed `i`, the inner loop runs $\lfloor n / i \rfloor$ times. Total iterations $= \sum_{i=1}^n \frac{n}{i} = n \sum_{i=1}^n \frac{1}{i} = n \cdot H_n = \Theta(n \log n)$ (Harmonic series $H_n \approx \ln n$).
- **Q16:** **$\Theta(n)$**.
  There are $n$ active stack frames simultaneously on the call stack before the base case returns.
- **Q17:** **$\Theta(n^2)$**.
  $a = 4, b = 2, d = 1$. Compare $a = 4$ with $b^d = 2^1 = 2$. Since $a > b^d$ (Case 1), $T(n) = \Theta(n^{\log_2 4}) = \Theta(n^2)$.
- **Q18:** **(A), (B), and (C) are TRUE; (D) is FALSE**.
  - (A) $n^2 \le c \cdot n^3$ for $n \ge 1$ $\to$ True.
  - (B) $n^3 \ge c \cdot n^2$ for $n \ge 1$ $\to$ True.
  - (C) $2^{n+1} = 2 \cdot 2^n = \Theta(2^n)$ $\to$ True (constant factor $2$).
  - (D) $2^{2n} = 4^n$, which grows strictly faster than $c \cdot 2^n$ $\to$ False.
- **Q19:** **$\Theta(\sqrt{n})$**.
  The loop continues while $i^2 \le n \iff i \le \sqrt{n}$, so it runs $\lfloor \sqrt{n} \rfloor$ times.
- **Q20:** **$\Theta(\log^2 n)$** (i.e., $\Theta((\log n)^2)$).
  Outer loop runs $\Theta(\log n)$ times; for *each* outer iteration, the inner loop resets `j = 1` and runs $\Theta(\log n)$ times. Total: $\Theta(\log n) \times \Theta(\log n) = \Theta(\log^2 n)$.
- **Q21:** **$\Theta(\log n \cdot \log \log n)$**.
  Let $n = 2^m$ (so $m = \log_2 n$). Then $T(2^m) = 2T(2^{m/2}) + m$. Define $S(m) = T(2^m)$: $S(m) = 2S(m/2) + m$. By Master Theorem (Case 2), $S(m) = \Theta(m \log m)$. Substituting $m = \log n$ gives $\Theta(\log n \cdot \log \log n)$.

---

### Section 3 Solutions (Q22–Q35)

- **Q22:** **`2, 4, 3`**.
  `push(1)` $\to [1]$; `push(2)` $\to [1,2]$; `pop()` $\to$ **2**; `push(3)` $\to [1,3]$; `push(4)` $\to [1,3,4]$; `pop()` $\to$ **4**; `pop()` $\to$ **3**; `push(5)` $\to [1,5]$.
- **Q23:** **`6` elements**.
  In a circular queue of capacity $N=8$, count $= ((\text{rear} - \text{front}) \bmod N) + 1 = ((2 - 5) \bmod 8) + 1 = 5 + 1 = 6$ (indices $5, 6, 7, 0, 1, 2$).
- **Q24:** **`7`**.
  Scan left to right:
  - `6, 2, 3` pushed $\to [6, 2, 3]$
  - `+` pops `3, 2`, pushes `2+3=5` $\to [6, 5]$
  - `-` pops `5, 6`, pushes `6-5=1` $\to [1]$
  - `3, 8, 2` pushed $\to [1, 3, 8, 2]$
  - `/` pops `2, 8`, pushes `8/2=4` $\to [1, 3, 4]$
  - `+` pops `4, 3`, pushes `3+4=7` $\to [1, 7]$
  - `*` pops `7, 1`, pushes `1*7=7` $\to [7]$.
- **Q25:** (i) Insert at beginning: **$O(1)$** (create node, point `next` to `head`, update `head`). (ii) Delete last node: **$O(n)$** (must traverse to the second-to-last node to set its `next = None`).
- **Q26:** **`31` nodes**.
  Maximum nodes in a binary tree of height $h$ (root at height $0$? Wait: if root is at depth $0$ and leaves are at depth $h=4$, max nodes $= 2^{h+1} - 1 = 2^5 - 1 = 31$).
- **Q27:** **`20, 40, 30, 60, 80, 70, 50`**.
  Root is `50`, left child `30` (children `20, 40`), right child `70` (children `60, 80`). Postorder (Left, Right, Root): `(20, 40, 30)`, `(60, 80, 70)`, `50`.
- **Q28:** **(D) `10, 75, 64, 43, 60, 57, 36`**.
  In a BST search, once we go *left* at `43` (because `36 < 43`), every subsequent node in the search path must be $< 43$! Sequence (D) visits `60` and `57` after `43`, which is impossible in a valid BST.
- **Q29:** **`D E B F C A`**.
  Preorder `A B D E C F` $\implies$ Root is `A`. In Inorder `D B E | A | F C`, left subtree has `{D, B, E}` (Preorder `B D E`, Inorder `D B E` $\implies$ root `B`, left `D`, right `E`, postorder `D E B`), right subtree has `{F, C}` (Preorder `C F`, Inorder `F C` $\implies$ root `C`, left `F`, postorder `F C`). Combining: `D E B F C A`.
- **Q30:** **Index `3`**.
  Table size $m = 9$, $h(k) = k \bmod 9$:
  - `19 % 9 = 1` $\to$ slot `1`
  - `27 % 9 = 0` $\to$ slot `0`
  - `36 % 9 = 0` (collision at `0`, probe `1` occupied, probe `2` free) $\to$ slot `2`
  - `10 % 9 = 1` (collision at `1`, probe `2` occupied, probe `3` free) $\to$ **slot `3`**.
- **Q31:** **`3` elements**.
  To output `2`: push `1`, push `2`, pop `2` (stack `[1]`, size 1). To output `4`: push `3`, push `4` (stack `[1, 3, 4]`, **peak size = 3**), pop `4`, pop `3`, pop `1`.
- **Q32:** **$O(1)$ amortized**.
  Each element is pushed onto $S_1$ once, popped from $S_1$ and pushed onto $S_2$ at most once, and popped from $S_2$ once—at most $4$ stack operations per element over its lifetime.
- **Q33:** It **deletes the last node** cleanly! `curr.next` was the last node, so `curr.next.next` is `None`. Setting `curr.next = None` makes `curr` the new last node.
- **Q34:** **`5` structurally distinct BSTs**.
  $C_3 = \frac{1}{4}\binom{6}{3} = \frac{20}{4} = 5$.
- **Q35:** **$O(1)$** expected time.
  With separate chaining and uniform hashing, an unsuccessful search inspects all $\alpha = 0.75$ elements on average in the target bucket, which is $O(1 + \alpha) = O(1)$.

---

### Section 4 Solutions (Q36–Q42)

- **Q36:** **`11` comparisons** (or $10$–$11$ depending on whether `==` and `<` count as one 3-way comparison).
  After each check, size halves: $1024 \to 511 \to 255 \to 127 \to 63 \to 31 \to 15 \to 7 \to 3 \to 1 \to 0$. $\lfloor \log_2(1024) \rfloor + 1 = 10 + 1 = 11$.
- **Q37:** **`3, 1, 2`**.
  - `low=0, high=7`: `mid = 3` (`arr[3]=18`? Wait: `arr = [2, 6, 12, 18, 24, 30, 36, 42]`. `arr[3] = 18`!). So it finds `18` immediately at `mid = 3`! (Only index **`3`** is checked.)
- **Q38:** Because a singly linked list does **not** support $O(1)$ random access to the middle element `mid`. Finding the middle node takes $O(n)$ traversal, making the overall search $O(n)$ instead of $O(\log n)$.
- **Q39:** It **fails when the target is at the single remaining element** (`low == high`). For example, `arr = [5]`, `target = 5`: `low = 0, high = 0`, `while 0 < 0` is `False`, so it wrongly returns `-1`.
- **Q40:** **Linear Search ($O(n)$)** is faster for a single search, because sorting an unsorted array takes at least $\Omega(n \log n)$ time before Binary Search can even run. (Sorting + Binary Search only pays off if you perform many searches.)
- **Q41:** When `arr[mid] == target`, do **not** return immediately; instead record `ans = mid` and continue searching the **left half** by setting `high = mid - 1`.
- **Q42:** **Yes**, in $O(\log n)$. At every `mid`, at least one half (`[low..mid]` or `[mid..high]`) is **guaranteed to be normally sorted**. Check if `arr[low] <= arr[mid]` (left half sorted): if `target` lies within `[arr[low], arr[mid])`, search left (`high = mid - 1`), else search right (`low = mid + 1`). Symmetrically if the right half is sorted.

---

### Section 5 Solutions (Q43–Q52)

- **Q43:** **Selection Sort** (always $\Theta(n^2)$ regardless of input order).
- **Q44:** **`0` swaps/shifts** (and $n - 1$ comparisons, giving $\Theta(n)$ best-case time).
- **Q45:**
  Start: `[29, 10, 14, 37, 13]`
  - Pass 1: min is `10` (idx 1), swap with `29` $\to$ `[10, 29, 14, 37, 13]`
  - Pass 2: min in `[29, 14, 37, 13]` is `13` (idx 4), swap with `29` $\to$ **`[10, 13, 14, 37, 29]`**.
- **Q46:** **`6` comparisons and `6` shifts**.
  For `i = 1, 2, 3`, `key` is smaller than all `i` elements to its left: $1 + 2 + 3 = 6$ comparisons and $6$ shifts.
- **Q47:** **`10` comparisons**.
  On `[1, 2, 3, 4, 5]` with last element as pivot, Lomuto partition compares every element in `[low..high-1]` against the pivot, giving $(5-1) + (4-1) + (3-1) + (2-1) = 4 + 3 + 2 + 1 = 10$ comparisons.
- **Q48:** Any **stable** sorting algorithm: **Bubble Sort, Insertion Sort, and Merge Sort** (Selection Sort and Quick Sort are not stable).
- **Q49:** **`15` times**.
  A full binary recursion tree with $16$ leaves (base cases of size $1$) has $16 - 1 = 15$ internal nodes, and `merge` is called once at each internal node.
- **Q50:** **$\Theta(n \log n)$**.
  At every level of the recursion tree, the total work is $cn$, and the longest root-to-leaf path (along the $9/10$ branch) has depth $\log_{10/9} n = \Theta(\log n)$. Total work $\le cn \cdot \Theta(\log n) = O(n \log n)$ (and $\Omega(n \log n)$ by the shorter branch/full levels).
- **Q51:** **$\frac{n(n-1)}{2}$ inversions** (in a reverse-sorted array). Every adjacent swap in Bubble Sort fixes **exactly one** inversion, so Bubble Sort performs $\frac{n(n-1)}{2}$ swaps in the worst case.
- **Q52:** A comparison-based sort can be modeled as a binary **decision tree** where each leaf represents one of the $n!$ possible permutations of the input. A binary tree with at least $n!$ leaves must have height at least $\log_2(n!) = \Omega(n \log n)$ (by Stirling's approximation).

---

### Section 6 Solutions (Q53–Q58)

- **Q53:** **`8` edges**.
  By the Handshaking Lemma: $2|E| = 2 + 3 + 3 + 4 + 2 + 2 = 16 \implies |E| = 8$.
- **Q54:** **No.** The sum of degrees is $3 + 3 + 3 + 2 = 11$, which is **odd**. By the Handshaking Lemma, $\sum \deg(v) = 2|E|$ must always be even.
- **Q55:** **Yes.** Any connected undirected graph with $|V|$ vertices and $|V| - 1$ edges cannot contain a cycle (if it had a cycle, removing an edge from the cycle would still leave it connected, contradicting the minimum $n-1$ edges needed for connectivity). Thus it is acyclic and connected—a tree.
- **Q56:** **Adjacency List**.
  Adjacency Matrix needs $10{,}000^2 = 10^8$ entries. Adjacency List needs only $|V| + 2|E| = 10{,}000 + 40{,}000 = 50{,}000$ entries.
- **Q57:** **$\frac{n(n-1)}{2}$** (which is $\binom{n}{2}$, achieved by a complete graph $K_n$).
- **Q58:** **`5` trees (connected components)**.
  If a forest has $k$ trees with $n_1, \dots, n_k$ vertices, total edges $|E| = \sum (n_i - 1) = |V| - k$. Thus $k = |V| - |E| = 20 - 15 = 5$.

---

### Section 7 Solutions (Q59–Q65)

- **Q59:** **BFS** uses a **Queue (FIFO)**; **DFS** uses a **Stack (LIFO)** (explicit or recursion call stack).
- **Q60:** **`0, 1, 3, 2`**.
  Visit `0` $\to$ enqueue `1, 3`. Pop `1` $\to$ enqueue `2`. Pop `3` $\to$ `0, 2` already visited/queued. Pop `2` $\to$ done.
- **Q61:** BFS explores vertices strictly in increasing order of distance (number of edges) from the source—all distance-$k$ vertices are visited before any distance-$(k+1)$ vertex. DFS dives deep along one arbitrary path first, which may reach a target via a longer path before a shorter one is ever explored.
- **Q62:** Let `A -> B (5)`, `A -> C (2)`, `B -> C (-10)`.
  Dijkstra starts at `A`: `dist[B]=5, dist[C]=2`. It picks the minimum unvisited vertex `C` (`2`) and **finalizes** `dist[C] = 2`. Next it visits `B` (`5`) and sees `5 + (-10) = -5`, which is shorter, but `C` was already finalized (or if not re-finalized, `dist[C]` stays `2` instead of `-5`).
- **Q63:** **$\Theta(|V|^2)$**, because for each of the $|V|$ vertices, BFS must scan an entire row of length $|V|$ in the matrix to find its neighbors.
- **Q64:** During DFS on an undirected graph, if we encounter an edge $(u, v)$ where `v` is already `visited` **and `v` is NOT the immediate `parent` of `u`** in the DFS tree, then a **cycle** exists!
- **Q65:** **No!** Adding $+10$ to every edge penalizes paths with **more edges** more heavily than paths with fewer edges. For example, a 1-edge path of weight `5` becomes `15`, while a 3-edge path of weights `1+1+1 = 3` becomes `11+11+11 = 33`, flipping which path appears shortest!

---

## 9. References

1. **Official GATE DA Syllabus (IIT/IISc):** Data Science and Artificial Intelligence (DA) — *Programming, Data Structures and Algorithms*.
2. **Python Software Foundation:** *The Python Tutorial & Standard Library Documentation* — https://docs.python.org/3/
3. **Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C.:** *Introduction to Algorithms* (CLRS), MIT Press.
4. **Goodrich, M. T., Tamassia, R., & Goldwasser, M. H.:** *Data Structures and Algorithms in Python*, Wiley.
5. **NPTEL / IIT Madras:** *Programming, Data Structures and Algorithms using Python* — https://nptel.ac.in/
