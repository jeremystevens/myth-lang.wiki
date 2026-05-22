<div align="center">

# 📚 Language Basics

### *Core syntax and fundamentals of MYTH Lang*

<br>

[![Syntax](https://img.shields.io/badge/Syntax-Clean%20%26%20Readable-8b5cf6?style=for-the-badge)](#)
[![Learning](https://img.shields.io/badge/Learning-Beginner%20Friendly-22c55e?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-AST%20Interpreter-ec4899?style=for-the-badge)](#)

<br>

This page covers the foundational concepts of MYTH Lang.

You will learn:
- syntax structure
- variables
- strings
- numbers
- conditions
- loops
- functions
- collections
- modules

These are the core building blocks used throughout the language.

</div>

---

# 🌌 Overview

MYTH Lang is designed around:
- readable syntax
- minimal boilerplate
- simple structure
- rapid scripting workflows

Programs are built using:
- statements
- expressions
- functions
- control flow
- collections

---

# 📄 Basic Program Structure

Example MYTH Lang program:

```python
print "=== PROGRAM START ==="

name = "Jeremy"

print "Hello " + name

print "=== PROGRAM END ==="
```

---

# 🔤 Variables

Variables store values.

```python
score = 100
name = "Jeremy"
active = true
```

Variables are dynamically typed.

You do not need to declare types manually.

---

# 📖 Variable Naming Rules

Variable names:
- must start with a letter or underscore
- may contain numbers after the first character
- are case-sensitive

Valid:

```python
score
player_name
_total
score1
```

Invalid:

```python
1score
player-name
```

---

# 🔢 Numbers

MYTH Lang supports integer values.

```python
x = 10
y = 20

print x + y
```

Output:

```text
30
```

---

# ➕ Arithmetic Operators

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |

Example:

```python
print 10 * 5
```

Output:

```text
50
```

---

# 🔤 Strings

Strings are wrapped in double quotes.

```python
message = "Hello World"
```

---

# ➕ String Concatenation

Strings can be combined using `+`.

```python
name = "Jeremy"

print "Hello " + name
```

Output:

```text
Hello Jeremy
```

---

# 🔄 Escape Sequences

| Escape | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Tab |
| `\"` | Quote |
| `\\` | Backslash |

Example:

```python
print "Line 1\nLine 2"
```

---

# 🧠 Booleans

Boolean values represent:
- true
- false

Example:

```python
online = true

print online
```

---

# ⚖️ Comparison Operators

| Operator | Description |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |

Example:

```python
if score > 50 then
```

---

# 🧩 Boolean Operators

| Operator | Description |
|---|---|
| `and` | Logical AND |
| `or` | Logical OR |
| `not` | Logical NOT |

Example:

```python
if x > 5 and y < 10 then
```

---

# 🔀 IF Statements

IF statements control conditional logic.

```python
score = 75

if score > 50 then

    print "Passed"

end
```

---

# 🔀 ELSE Statements

```python
score = 25

if score > 50 then

    print "Passed"

else

    print "Failed"

end
```

---

# 🔁 WHILE Loops

WHILE loops repeat while a condition is true.

```python
counter = 0

while counter < 5

    print counter

    counter = counter + 1

end
```

---

# 🔁 FOR Loops

FOR loops iterate over ranges.

```python
for i = 1 to 5

    print i

end
```

---

# 🔁 FOREACH Loops

FOREACH loops iterate over collections.

```python
players = ["Alice", "Bob"]

foreach player in players

    print player

end
```

---

# ⚙️ Functions

Functions organize reusable code.

## Creating Functions

```python
function greet(name)

    print "Hello " + name

end
```

---

## Calling Functions

MYTH Lang requires parentheses for all function calls.

Correct:

```python
greet("Jeremy")
```

Incorrect:

```python
greet "Jeremy"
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

Lists store ordered collections.

```python
scores = [10, 20, 30]
```

---

# 📋 List Access

```python
print scores[0]
```

---

# 📋 List Functions

```python
print first(scores)

print last(scores)

print sort(scores)
```

---

# 🗂️ Dictionaries

Dictionaries store key/value data.

```python
player = {
    "name": "Knight",
    "hp": 100
}
```

---

# 🗂️ Dictionary Functions

```python
print keys(player)

print values(player)

print exists(player, "hp")
```

---

# 🔄 Type Conversion

MYTH Lang supports conversion functions.

```python
number = to_int("50")

text = to_str(123)

flag = to_bool(1)
```

---

# 📦 Modules

Modules allow reusable multi-file projects.

## Importing Modules

```python
import utils
```

---

# 📁 File I/O

MYTH Lang includes built-in file functions.

## Writing Files

```python
write_file("notes.txt", "Hello")
```

---

## Reading Files

```python
content = read_file("notes.txt")

print content
```

---

# 🧠 Expressions

Expressions may contain:
- arithmetic
- function calls
- boolean logic
- grouped operations

Example:

```python
print "Score: " + to_str(add(10, 20))
```

---

# 🌳 Program Execution Pipeline

Every MYTH Lang program follows this flow:

```text
Source Code
    ↓
Lexer
    ↓
Tokens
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

# ⚠️ Common Beginner Mistakes

## Missing `end`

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

## Missing Parentheses

Incorrect:

```python
add 10 20
```

Correct:

```python
add(10, 20)
```

---

## Undefined Variables

Incorrect:

```python
print score
```

when `score` does not exist.

---

# 🧪 Example Program

```python
function greet(name)

    print "Hello " + name

end

players = ["Alice", "Bob", "Charlie"]

foreach player in players

    greet(player)

end
```

Output:

```text
Hello Alice
Hello Bob
Hello Charlie
```

---

# 🗺️ Related Pages

Continue reading:
- [[Quick Start]]
- [[Beginner Guide]]
- [[Language Specification]]
- [[Built-in Functions]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

The MYTH Lang language basics are intentionally designed to remain:
- readable
- approachable
- beginner friendly
- expressive
- scalable

As the language evolves, these core concepts will remain the foundation of the MYTH ecosystem.

<div align="center">

## Happy Coding.

</div>