# 🧾 Personal Data Collector — Python Script

A simple beginner-level Python program that collects a user's personal details (name, age, height, house number), calculates their birth year, and displays type/memory information for each variable.

---

## 📌 Objective

The goal of this program is to:
- Take basic personal information as input from the user (`Name`, `age`, `height`, `house number`).
- Demonstrate the use of different **data types** (`str`, `int`, `float`) in Python.
- Show how to use the built-in `type()` and `id()` functions to inspect variables.
- Perform a simple calculation (deriving **birth year** from age).
- Practice clean console output using separators and formatting.

---

## 🔄 Program Flow

```mermaid
flowchart TD
    A[Start] --> B[Print welcome banner]
    B --> C[Input: Name]
    C --> D[Input: Age]
    D --> E[Input: Height]
    E --> F[Input: House Number]
    F --> G[Calculate birth_year = 2026 - age]
    G --> H[Print type & id of each variable]
    H --> I[Print birth_year]
    I --> J[Print thank-you banner]
    J --> K[End]
```

**Step-by-step:**
1. The program prints a welcome banner.
2. It asks the user to input their **Name** (stored as a string).
3. It asks for **Age** (converted to `int`).
4. It asks for **Height** (converted to `float`).
5. It asks for **House Number** (converted to `int`).
6. It calculates `birth_year` by subtracting `age` from the fixed year `2026`.
7. It prints the **data type** and **memory address (`id`)** of each variable.
8. It prints the calculated `birth_year`.
9. It prints a thank-you banner and the program ends.

---

## 🧠 Statements Used

| Statement | Purpose |
|---|---|
| `print()` | Displays text/banners and results to the console |
| `input()` | Takes user input as a string by default |
| `int()` | Converts input string into an integer (used for `age`, `house`) |
| `float()` | Converts input string into a decimal number (used for `height`) |
| `type()` | Returns the data type of a variable |
| `id()` | Returns the unique memory address of a variable |
| Arithmetic operator `-` | Used to calculate `birth_year = 2026 - age` |
| Comments (`#` style not used, but structured print separators) | Used for visual formatting instead |

---

## ✍️ Author

*(Add your name here)*
> **Author:** `<Your Name>`
> **Date:** July 2026

---

## 📂 Given File

- **File name:** `python.py`
- **Description:** The original source code analyzed to generate this README.

```python
print("----------------------------------------------")
print("welcome our personal data ")
print("----------------------------------------------")


Name = input('enter value of name')
age  = int(input('enter value of age'))
height = float(input('enter value of height'))
house  = int(input('enter value of house num:'))


birth_year = 2026 - age

print()
print("---------------------------------------------")
print()
print(type(Name),id(Name),)
print(type(age),id(age),)
print(type(height),id(height),)
print(type(house),id(house),)
print()
print("----------------------------------------------")
print()
print(birth_year)


print("----------------------------------------------")
print("thank you for visit ")
print("----------------------------------------------")
```

---

## ▶️ How to Run

```bash
python python.py
```

You will be prompted to enter your name, age, height, and house number in sequence. The program will then display type/memory info and your calculated birth year.
