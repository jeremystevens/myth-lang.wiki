<div align="center">

# 📖 Language Specification

### *The official technical reference for MYTH Lang*

<br>

[![Specification](https://img.shields.io/badge/Documentation-Language%20Specification-8b5cf6?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-AST%20Interpreter-ec4899?style=for-the-badge)](#)
[![Parser](https://img.shields.io/badge/Parser-Recursive%20Descent-06b6d4?style=for-the-badge)](#)

<br>

This page documents the official syntax, runtime behavior, operators, expressions, and architectural rules of MYTH Lang.

The specification is intended for:
- language users
- contributors
- parser/runtime developers
- IDE developers
- future compiler/VM work

</div>

---

# 🌌 Overview

MYTH Lang is a lightweight interpreted scripting language built around:

- recursive descent parsing
- AST-based execution
- readable syntax
- rapid scripting workflows
- integrated IDE tooling

MYTH Lang emphasizes:
- readability
- simplicity
- experimentation
- parser stability
- clean runtime behavior

---

# 📂 File Extension

MYTH Lang source files use:

```text
.my
```

Example:

```text
hello.my
```

---

# 🔤 Tokens

The lexer converts source code into tokens before parsing.

## Token Categories

| Category | Examples |
|---|---|
| Keywords | `if`, `else`, `while`, `function`, `return` |
| Identifiers | `score`, `player_name`, `total` |
| Numbers | `10`, `42`, `-5` |
| Strings | `"hello"` |
| Operators | `+`, `-`, `*`, `/`, `==`, `>` |
| Delimiters | `(` `)` `[` `]` `{` `}` `,` |

---

# 🧠 Variables

Variables are dynamically typed.

```python
name = "Jeremy"
score = 100
active = true
```

Variable names:
- must begin with a letter or underscore
- may contain numbers after the first character
- are case-sensitive

Valid:

```python
score
player_name
_total
```

Invalid:

```python
1score
player-name
```

---

# 🔢 Data Types

## Supported Types

| Type | Example |
|---|---|
| INTEGER | `100` |
| STRING | `"hello"` |
| BOOLEAN | `true` |
| LIST | `[1, 2, 3]` |
| DICTIONARY | `{"name": "Jeremy"}` |
| NULL | `null` |

---

# 🔤 Strings

Strings are enclosed in double quotes.

```python
message = "Hello World"
```

## Escape Sequences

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

# ➕ Operators

## Arithmetic Operators

| Operator | Description |
|---|---|
| `+` | Addition / concatenation |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |

Example:

```python
print 10 + 20
```

---

## Comparison Operators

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

## Boolean Operators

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

# 🔀 Control Flow

## IF Statements

```python
if score > 50 then

    print "Passed"

else

    print "Failed"

end
```

---

## WHILE Loops

```python
count = 0

while count < 5

    print count

    count = count + 1

end
```

---

## FOR Loops

```python
for i = 1 to 5

    print i

end
```

---

## FOREACH Loops

```python
players = ["Alice", "Bob"]

foreach player in players

    print player

end
```

---

# ⚙️ Functions

Functions group reusable logic.

## Function Definition

```python
function greet(name)

    print "Hello " + name

end
```

---

## Function Calls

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

## Return Values

```python
function add(a, b)

    return a + b

end

result = add(10, 20)
```

---

# 📋 Lists

Lists store ordered collections.

```python
scores = [10, 20, 30]
```

## Index Access

```python
print scores[0]
```

## Common Operations

```python
append(scores, 50)

print first(scores)

print last(scores)

print sort(scores)
```

---

# 🗂️ Dictionaries

Dictionaries store key/value pairs.

```python
player = {
    "name": "Knight",
    "hp": 100
}
```

## Access Functions

```python
print keys(player)

print values(player)

print exists(player, "hp")
```

---

# 📦 Module System

Import reusable code using:

```python
import utils
```

Modules:
- are loaded once
- use isolated scopes
- are cached after import
- expose functions globally after loading

Example:

```python
import math_utils

result = double(10)
```

---

# 📁 File I/O

MYTH Lang supports sandboxed file operations.

## Supported Functions

```python
read_file(path)

write_file(path, content)

append_file(path, content)

file_exists(path)

delete_file(path)
```

---

# 🔒 File Sandbox

File access is restricted to the current script directory.

Blocked example:

```python
read_file("../../system/passwords.txt")
```

This prevents unsafe filesystem access.

---

# 🌳 AST Architecture

MYTH Lang uses an AST-based runtime.

Pipeline:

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

# 🧩 Parser Architecture

MYTH Lang uses:
- recursive descent parsing
- operator precedence parsing
- expression chaining
- logical expression trees

Core parsing stages include:

```text
parse_expression()
parse_or()
parse_and()
parse_not()
parse_comparison()
parse_term()
parse_factor()
parse_unary()
parse_call()
parse_primary()
```

---

# 🧠 Expression Rules

Expressions support:
- arithmetic
- string concatenation
- boolean logic
- nested calls
- grouped expressions

Example:

```python
print "Score: " + to_str(add(10, 20))
```

---

# ⚠️ Runtime Errors

MYTH Lang includes:
- parser errors
- runtime exceptions
- stack traces
- function tracing
- nested traceback formatting

Example:

```text
RuntimeError:
Undefined variable: score
```

---

# 🖥️ IDE Integration

The MYTH IDE integrates directly with:
- lexer
- parser
- AST
- runtime
- debugger

Features include:
- syntax highlighting
- live analysis
- AST viewer
- token viewer
- debugger
- variable inspector
- breakpoints
- autocomplete

---

# 📏 Syntax Rules

## Blocks

Blocks terminate using:

```python
end
```

Examples:
- `if`
- `while`
- `for`
- `foreach`
- `function`

---

## Indentation

Indentation improves readability but is not syntactically required.

---

## Parentheses

Required for:
- function calls
- grouped expressions

Examples:

```python
add(10, 20)

(x + y)
```

---

# 🧪 Example Program

```python
function greet(name)

    print "Hello " + name

end

players = ["Alice", "Bob"]

foreach player in players

    greet(player)

end
```

Output:

```text
Hello Alice
Hello Bob
```

---

# ⚠️ Current Limitations

The following features are planned but not fully implemented:

| Feature | Status |
|---|---|
| Floats / decimals | Planned |
| `>=` and `<=` | Planned |
| `elif` | Planned |
| `break` / `continue` | Planned |
| Exception handling | Planned |
| Bytecode VM | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Beginner Guide]]
- [[Built-in Functions]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

The MYTH Lang specification continues evolving alongside the runtime and IDE architecture.

As the language grows, this page will serve as the canonical technical reference for:
- syntax
- parser behavior
- runtime rules
- IDE integration
- future compiler systems

<div align="center">

## Happy Coding.

</div>