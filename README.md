# Simple Calculator

A menu-driven command-line calculator written in Python. It supports basic arithmetic operations and runs in a loop until you choose to exit.

## Features

- Addition
- Subtraction
- Multiplication
- Division (with divide-by-zero protection)
- Input validation for menu choices and numeric values

## Requirements

- Python 3.6 or later

No external dependencies are required.

## Getting Started

Clone or download this project, then open a terminal in the project folder.

## Usage

Run the calculator:

```bash
python calculator.py
```

You will see a menu like this:

```
--- Simple Calculator ---
1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Exit
Enter your choice (1-5):
```

Choose an operation (1–4), enter two numbers when prompted, and view the result. Select **5** to exit.

### Example

```
Enter your choice (1-5): 1
Enter first number: 10
Enter second number: 5
Result (Addition): 15.0
```

## Project Structure

```
python-calculator/
├── calculator.py   # Main application
└── README.md
```

## Error Handling

- Invalid menu selections show a message and return to the menu.
- Non-numeric input is rejected with a retry prompt.
- Division by zero displays an error instead of crashing the program.
