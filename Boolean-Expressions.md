<div align="center">

# 🧠 Boolean Expressions

### *Logical operations, comparisons, and conditional evaluation in MYTH Lang*

<br>

[![Logic](https://img.shields.io/badge/System-Boolean%20Logic-8b5cf6?style=for-the-badge)](#)
[![Parser](https://img.shields.io/badge/Parser-Expression%20Trees-ec4899?style=for-the-badge)](#)
[![Control Flow](https://img.shields.io/badge/Usage-IF%20%26%20Loops-22c55e?style=for-the-badge)](#)

<br>

Boolean expressions allow MYTH Lang programs to make decisions using:
- comparisons
- logical operators
- grouped conditions
- nested expressions

Boolean logic powers:
- `if` statements
- `while` loops
- runtime conditions
- flow control systems

</div>

---

# 🌌 Overview

A boolean expression evaluates to either:

```text
true
```

or:

```text
false
```

Example:

```python
x = 10

print x > 5
```

Output:

```text
True
```

---

# ⚖️ Comparison Operators

MYTH Lang supports comparison operators for evaluating values.

| Operator | Description |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |

---

# 📖 Equality Example

```python
score = 100

if score == 100 then

    print "Perfect score"

end
```

---

# 📖 Greater Than Example

```python
hp = 75

if hp > 50 then

    print "Healthy"

end
```

---

# 📖 Less Than Example

```python
coins = 3

if coins < 10 then

    print "Need more coins"

end
```

---

# 🧩 Boolean Operators

MYTH Lang supports:
- `and`
- `or`
- `not`

These operators combine multiple conditions together.

---

# 🔗 AND Operator

`and` requires BOTH conditions to be true.

Example:

```python
x = 10
y = 20

if x < y and y > 5 then

    print "Condition passed"

end
```

Output:

```text
Condition passed
```

---

# 🔀 OR Operator

`or` requires ONE condition to be true.

Example:

```python
score = 25

if score > 50 or score == 25 then

    print "Condition passed"

end
```

Output:

```text
Condition passed
```

---

# 🚫 NOT Operator

`not` reverses a boolean value.

Example:

```python
online = false

if not online then

    print "User is offline"

end
```

Output:

```text
User is offline
```

---

# 🧠 Combining Conditions

Boolean expressions may be chained together.

Example:

```python
x = 10
y = 20
z = 5

if x < y and y > z then

    print "All conditions passed"

end
```

---

# 🔄 Grouped Expressions

Parentheses may be used to group logic.

Example:

```python
if (x < y) and (y > 5) then

    print "Grouped condition"

end
```

Grouped expressions help:
- improve readability
- control precedence
- organize complex logic

---

# ⚡ Boolean Expressions in WHILE Loops

Boolean expressions are commonly used in loops.

Example:

```python
count = 0

while count < 5

    print count

    count = count + 1

end
```

---

# 🧠 Nested Boolean Logic

Complex logic may contain nested conditions.

Example:

```python
x = 10
y = 20

if (x < y and y > 5) or x == 100 then

    print "Complex condition passed"

end
```

---

# ⚙️ Boolean Expressions with Functions

Function calls may appear inside boolean expressions.

Example:

```python
players = ["Alice", "Bob"]

if length(players) > 0 then

    print "Players loaded"

end
```

---

# 🔢 Arithmetic Inside Conditions

Mathematical expressions may appear inside comparisons.

Example:

```python
x = 10

if x + 5 > 12 then

    print "Math condition passed"

end
```

---

# 📖 String Comparisons

Strings may also be compared.

Example:

```python
name = "Jeremy"

if name == "Jeremy" then

    print "Correct user"

end
```

---

# 🧠 Expression Evaluation Pipeline

Boolean expressions follow the parser pipeline:

```text
Source Code
    ↓
Lexer
    ↓
Tokens
    ↓
Parser
    ↓
Logical Expression Tree
    ↓
Runtime Evaluation
```

---

# 🌳 AST Structure

Boolean expressions are represented internally as AST nodes.

Example:

```python
if x < y and y > 5 then
```

Conceptual AST:

```text
LogicalOperationNode(
    ComparisonNode(x < y),
    'and',
    ComparisonNode(y > 5)
)
```

---

# ⚡ Operator Precedence

MYTH Lang evaluates operators in a specific order.

## Precedence Order

```text
1. not
2. comparison operators
3. and
4. or
```

---

# 📖 Precedence Example

```python
if not x == 5 and y > 10 then
```

Evaluation order:
1. `not`
2. comparison
3. `and`

---

# 🔍 Expression Parsing

The parser processes boolean expressions using:
- recursive descent parsing
- logical expression trees
- operator precedence handling
- expression termination rules

Core parser stages include:

```text
parse_or()
parse_and()
parse_not()
parse_comparison()
```

---

# ⚠️ Expression Boundaries

MYTH Lang correctly terminates boolean expressions before control-flow keywords such as:

```text
then
end
else
```

Example:

```python
if x < y and y > 5 then
```

The parser separates:
- the boolean expression
- the `then` keyword

to maintain stable AST generation.

---

# 🧪 Example Program

```python
print "=== BOOLEAN TEST ==="

x = 10
y = 20

if x < y and y > 5 then

    print "AND WORKS"

end

if x == 10 or y == 5 then

    print "OR WORKS"

end

if not x == 5 then

    print "NOT WORKS"

end
```

---

# ⚠️ Common Beginner Mistakes

## Missing `then`

Incorrect:

```python
if x > 5

    print "Hello"

end
```

Correct:

```python
if x > 5 then

    print "Hello"

end
```

---

## Invalid Grouping

Incorrect:

```python
if x < y and then
```

Expressions must remain complete before `then`.

---

## Confusing Assignment with Comparison

Incorrect:

```python
if x = 5 then
```

Correct:

```python
if x == 5 then
```

---

# 🧠 Recommended Practices

## Keep Conditions Readable

Good:

```python
if score > 50 and lives > 0 then
```

Avoid overly large single-line expressions.

---

## Use Parentheses for Complex Logic

Good:

```python
if (x < y) and (y > 5 or z == 1) then
```

This improves readability and avoids confusion.

---

# 🧠 Runtime Diagnostics

The MYTH Lang runtime detects:
- malformed boolean expressions
- invalid operators
- malformed logical trees
- parser termination problems

Example error:

```text
SyntaxError:
Invalid boolean expression
```

---

# 🧩 IDE Integration

The MYTH IDE integrates boolean parsing with:
- live syntax checking
- parser diagnostics
- AST visualization
- debugger systems

This allows developers to inspect:
- logical expression trees
- runtime evaluation
- condition flow

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| `>=` operator | Planned |
| `<=` operator | Planned |
| `xor` operator | Planned |
| Short-circuit evaluation | Planned |
| Ternary expressions | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Language Basics]]
- [[Language Specification]]
- [[Functions]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

Boolean expressions are a core part of:
- decision making
- runtime flow control
- parser architecture
- debugger systems

As MYTH Lang evolves, boolean logic systems will continue expanding with:
- additional operators
- improved diagnostics
- optimizer support
- future compiler integration

<div align="center">

## Happy Coding.

</div>