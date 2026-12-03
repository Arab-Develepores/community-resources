# Python: Core Concepts with Examples

Python is a general-purpose programming language used for automation, web development, data work, scripting, and many other tasks.

This guide introduces core concepts. Type the examples yourself, change the values, and observe the results.

## 1. Your first program

```python
print("Hello, world!")
```

`print()` displays information in the terminal. Text is written inside quotes.

A comment begins with `#` and is ignored by Python:

```python
# This line explains the code
print("Welcome!")
```

## 2. Variables and data types

A variable is a name that refers to a value:

```python
username = "Sam"
age = 19
height = 1.75
is_learning = True
```

Common built-in types:

| Type | Example | Meaning |
|---|---|---|
| `str` | `"Hello"` | Text |
| `int` | `19` | Whole number |
| `float` | `1.75` | Decimal number |
| `bool` | `True` | True or false |

Check a value's type:

```python
print(type(age))
```

Python is dynamically typed: you do not normally declare a variable's type before assigning a value.

## 3. Input and type conversion

`input()` reads text entered by the user:

```python
name = input("What is your name? ")
print("Hello,", name)
```

Even if the user types digits, `input()` returns a string. Convert it when you need a number:

```python
age = int(input("Enter your age: "))
print(age + 1)
```

Common conversions:

```python
int("25")
float("4.5")
str(100)
```

An invalid conversion can raise `ValueError`, so validate user input when necessary.

## 4. Operators

```python
a = 10
b = 3

print(a + b)   # 13
print(a - b)   # 7
print(a * b)   # 30
print(a / b)   # 3.333...
print(a // b)  # 3: floor division
print(a % b)   # 1: remainder
print(a ** b)  # 1000: exponent
```

Comparison operators return a Boolean:

```python
print(a > b)   # True
print(a == b)  # False
```

Logical operators combine conditions:

```python
age = 20
has_permission = True

if age >= 18 and has_permission:
    print("Access allowed")
```

## 5. Conditions

Use `if`, `elif`, and `else` to choose which code runs:

```python
score = 76

if score >= 90:
    print("Excellent")
elif score >= 60:
    print("Passed")
else:
    print("Try again")
```

Indentation matters in Python. The indented block belongs to the condition above it.

## 6. Loops

A `for` loop iterates over items or a range:

```python
for number in range(5):
    print(number)
```

`range(5)` produces 0, 1, 2, 3, and 4.

A `while` loop repeats while its condition is true:

```python
count = 0

while count < 3:
    print(count)
    count += 1
```

Be careful: if the condition never becomes false, the loop may run forever.

- `break` exits the loop.
- `continue` skips the rest of the current iteration.

## 7. Lists, tuples, sets, and dictionaries

A **list** is ordered and changeable:

```python
languages = ["Python", "C++", "JavaScript"]
languages.append("Java")
print(languages[0])
```

A **tuple** is ordered and cannot be changed after creation:

```python
screen_size = (1920, 1080)
```

A **set** stores unique values:

```python
numbers = {1, 2, 2, 3}
print(numbers)  # Contains 1, 2, and 3
```

A **dictionary** stores key-value pairs:

```python
user = {
    "name": "Sam",
    "age": 19
}

print(user["name"])
user["age"] = 20
```

Use `dict.get()` when a key may be missing:

```python
print(user.get("country", "Unknown"))
```

## 8. Functions

Functions package reusable logic:

```python
def calculate_total(price, quantity):
    return price * quantity

total = calculate_total(12, 3)
print(total)
```

- Parameters are names in the function definition.
- Arguments are values passed when calling the function.
- `return` sends a result back to the caller.
- A function without an explicit return value returns `None`.

Try adding a discount parameter with a default value.

## 9. Scope: local and global variables

A variable created inside a function is usually local to that function:

```python
def show_message():
    message = "Hello"
    print(message)

show_message()
```

The variable `message` cannot normally be accessed outside the function. Prefer passing values as parameters and returning results instead of relying on global variables.

## 10. Handling errors

Use `try` and `except` when an operation may fail:

```python
try:
    number = int(input("Enter an integer: "))
    print(100 / number)
except ValueError:
    print("Please enter a valid integer.")
except ZeroDivisionError:
    print("The number must not be zero.")
```

Catch specific exceptions when possible. Avoid using a bare `except` to hide unexpected bugs.

## 11. Files

Use `with` so Python closes the file automatically:

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("First note\n")

with open("notes.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

`"w"` writes and replaces existing content. `"a"` appends. `"r"` reads.

## 12. Modules and packages

A module is a Python file or importable component that provides reusable code:

```python
import random

secret_number = random.randint(1, 10)
print(secret_number)
```

Install third-party packages with pip:

```bash
python -m pip install package-name
```

For projects, consider using a virtual environment so dependencies are isolated:

```bash
python -m venv .venv
```

Activate it using the instructions for your operating system, then install the project's dependencies.

## 13. Common beginner mistakes

- Forgetting that `input()` returns a string.
- Using `=` when you meant `==` in a comparison.
- Incorrect indentation.
- Accessing a list index that does not exist.
- Creating an infinite `while` loop.
- Catching every exception and hiding the real problem.
- Repeating code that belongs in a function.

## Practice projects

Try these without copying a complete solution:

1. **Number guessing game:** generate a random number and let the user guess it.
2. **Expense tracker:** store expenses in a list and calculate the total.
3. **Quiz app:** ask questions, check answers, and calculate a score.
4. **To-do list:** add, show, and remove tasks.
5. **Simple bank menu:** show a balance, deposit, withdraw, and validate input.

## Official resources

- Python tutorial: https://docs.python.org/3/tutorial/
- Python library reference: https://docs.python.org/3/library/
- Python package index: https://pypi.org/

---

*Arab Developers — Learn. Build. Connect.*
