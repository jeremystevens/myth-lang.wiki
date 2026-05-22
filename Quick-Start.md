<div align="center">

# ⚡ Quick Start

### *Get up and running with MYTH Lang in minutes*

<br>

[![Quick Start](https://img.shields.io/badge/Guide-Quick%20Start-8b5cf6?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-AST%20Interpreter-ec4899?style=for-the-badge)](#)
[![Beginner Friendly](https://img.shields.io/badge/Learning-Beginner%20Friendly-22c55e?style=for-the-badge)](#)

<br>

This page is designed to get you writing and running MYTH Lang code as quickly as possible.

By the end of this guide you will:
- run your first `.my` program
- understand basic syntax
- use variables
- create functions
- use loops
- run programs inside the MYTH IDE

</div>

---

# 🚀 Step 1 — Launch the IDE

Open a terminal inside the MYTH Lang project folder.

Run:

```bash
python ide.py
```

The MYTH IDE should appear.

---

# 📄 Step 2 — Create Your First Program

Create a new file called:

```text
hello.my
```

Add the following code:

```python
print "Hello, World!"
```

---

# ▶️ Step 3 — Run the Program

Inside the IDE:
- press `F5`

OR click:

```text
Run
```

Expected output:

```text
Hello, World!
```

Congratulations — your first MYTH Lang program is running.

---

# 🧠 Variables

Variables store data.

```python
name = "Jeremy"
score = 100

print name
print score
```

Output:

```text
Jeremy
100
```

---

# 🔤 Strings

Strings use quotation marks.

```python
message = "Welcome to MYTH Lang"

print message
```

You can combine strings using `+`.

```python
print "Hello " + "World"
```

Output:

```text
Hello World
```

---

# 🔢 Numbers

MYTH Lang supports arithmetic operations.

```python
x = 10
y = 20

print x + y
print y - x
print x * 2
```

Output:

```text
30
10
20
```

---

# 🔀 IF Statements

Use `if` statements for decision making.

```python
score = 80

if score > 50 then

    print "Passed"

end
```

Output:

```text
Passed
```

---

# 🧠 Boolean Logic

MYTH Lang supports:
- `and`
- `or`
- `not`

Example:

```python
x = 10
y = 20

if x < y and y > 5 then

    print "Condition passed"

end
```

---

# 🔁 Loops

## WHILE Loop

```python
counter = 0

while counter < 5

    print counter

    counter = counter + 1

end
```

---

## FOREACH Loop

```python
players = ["Alice", "Bob", "Charlie"]

foreach player in players

    print player

end
```

---

# ⚙️ Functions

Functions allow reusable code.

## Creating a Function

```python
function greet(name)

    print "Hello " + name

end
```

---

## Calling a Function

MYTH Lang requires parentheses for all function calls.

```python
greet("Jeremy")
```

Output:

```text
Hello Jeremy
```

---

# ↩️ Returning Values

Functions can return values.

```python
function add(a, b)

    return a + b

end

result = add(10, 20)

print result
```

Output:

```text
30
```

---

# 📋 Lists

Lists store collections of values.

```python
scores = [10, 20, 30]

print first(scores)

print last(scores)
```

---

# 🗂️ Dictionaries

Dictionaries store key/value data.

```python
player = {
    "name": "Knight",
    "hp": 100
}

print keys(player)
```

---

# 📦 Modules

Split code across multiple files.

## utils.my

```python
function double(n)

    return n + n

end
```

---

## main.my

```python
import utils

print double(10)
```

Output:

```text
20
```

---

# 📁 File I/O

MYTH Lang includes built-in file operations.

## Writing Files

```python
write_file("notes.txt", "Hello")
```

---

## Reading Files

```python
text = read_file("notes.txt")

print text
```

---

# 🖥️ Using the IDE

The MYTH IDE includes:
- syntax highlighting
- debugger
- token viewer
- AST viewer
- runtime console
- live analysis
- breakpoints
- variable inspector

---

# ⌨️ Important Shortcuts

| Shortcut | Action |
|---|---|
| `F5` | Run program |
| `F6` | Stop execution |
| `F7` | Start debugger |
| `Ctrl + S` | Save file |
| `Ctrl + G` | Jump to line |

---

# ⚠️ Common Beginner Mistakes

## Forgetting `end`

Incorrect:

```python
if x > 5 then

    print "Hello"
```

Correct:

```python
if x > 5 then

    print "Hello"

end
```

---

## Forgetting Parentheses

Incorrect:

```python
greet "Jeremy"
```

Correct:

```python
greet("Jeremy")
```

---

## Using Undefined Variables

Incorrect:

```python
print score
```

when `score` was never created.

---

# 🌳 Runtime Pipeline

Every MYTH Lang program follows this flow:

```text
Source Code
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Interpreter
    ↓
Runtime Output
```

---

# 🗺️ Where To Go Next

Continue learning with:
- [[Beginner Guide]]
- [[Language Specification]]
- [[Built-in Functions]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

MYTH Lang is designed to encourage:
- experimentation
- creativity
- rapid scripting
- approachable programming
- retro-inspired workflows

The best way to learn is by building small projects and experimenting with the language.

<div align="center">

## Happy Coding.

</div>