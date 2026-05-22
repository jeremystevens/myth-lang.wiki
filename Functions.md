<div align="center">

# ⚙️ Functions

### *Reusable logic and structured programming in MYTH Lang*

<br>

[![Functions](https://img.shields.io/badge/System-Functions-8b5cf6?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-AST%20Execution-ec4899?style=for-the-badge)](#)
[![Syntax](https://img.shields.io/badge/Syntax-function%20name(...)-22c55e?style=for-the-badge)](#)

<br>

Functions are one of the core building blocks of MYTH Lang.

They allow programs to:
- organize reusable logic
- reduce duplicate code
- structure larger projects
- simplify debugging
- improve readability

Functions integrate directly with:
- the parser
- AST runtime
- debugger
- traceback system
- module loader

</div>

---

# 🌌 Overview

A function is a reusable block of code.

Functions may:
- accept parameters
- execute logic
- return values
- call other functions

Example:

```python
function greet(name)

    print "Hello " + name

end
```

---

# ⚙️ Creating Functions

Functions are declared using:

```python
function
```

and terminated using:

```python
end
```

---

# 📖 Basic Function Example

```python
function greet(name)

    print "Hello " + name

end
```

---

# ▶️ Calling Functions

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

# 📖 Function Output

Example:

```python
function greet(name)

    print "Hello " + name

end

greet("Jeremy")
```

Output:

```text
Hello Jeremy
```

---

# 📦 Function Parameters

Functions may accept one or more parameters.

Example:

```python
function add(a, b)

    print a + b

end

add(10, 20)
```

Output:

```text
30
```

---

# ↩️ Returning Values

Functions may return values using:

```python
return
```

---

# 📖 Return Example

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

# 🧠 Multiple Parameters

Functions can accept multiple arguments.

Example:

```python
function player_info(name, score)

    print name + " scored " + to_str(score)

end

player_info("Jeremy", 100)
```

---

# 🔄 Nested Function Calls

Functions may call other functions.

Example:

```python
function double(n)

    return n + n

end

function quadruple(n)

    return double(double(n))

end

print quadruple(5)
```

Output:

```text
20
```

---

# 🧩 Functions Inside Modules

Functions are commonly organized inside modules.

## math_utils.my

```python
function square(n)

    return n * n

end
```

---

## main.my

```python
import math_utils

print square(5)
```

Output:

```text
25
```

---

# 🧠 Variable Scope

Variables created inside functions are local to that function.

Example:

```python
function test()

    value = 100

    print value

end

test()
```

---

# ⚠️ Local Scope Rules

Variables inside functions should not automatically overwrite global variables.

Example:

```python
score = 10

function test()

    score = 50

    print score

end

test()

print score
```

Expected output:

```text
50
10
```

---

# 🔁 Recursive Functions

Functions may call themselves recursively.

Example:

```python
function countdown(n)

    print n

    if n > 0 then

        countdown(n - 1)

    end

end

countdown(5)
```

Output:

```text
5
4
3
2
1
0
```

---

# 🧠 Function Execution Pipeline

Function calls follow the runtime pipeline:

```text
Function Call
    ↓
Argument Evaluation
    ↓
Scope Creation
    ↓
Runtime Execution
    ↓
Return Value
```

---

# 🌳 AST Function Structure

Functions are represented internally as AST nodes.

Example:

```python
function greet(name)

    print "Hello " + name

end
```

Conceptual AST:

```text
FunctionNode(
    name=greet,
    params=[name],
    body=[...]
)
```

---

# ⚡ Function Call AST

Example:

```python
greet("Jeremy")
```

Conceptual AST:

```text
CallNode(
    name=greet,
    args=[
        StringNode("Jeremy")
    ]
)
```

---

# 🔍 Function Parsing

The parser validates:
- function names
- parameter lists
- argument counts
- return statements
- call syntax

Functions integrate directly with:
- expression parsing
- operator precedence
- AST generation

---

# 🧠 Function Call Rules

MYTH Lang officially requires:

```python
function_name(...)
```

for all calls.

This improves:
- parser stability
- AST consistency
- expression parsing
- future compiler support

---

# 📖 Valid Function Calls

```python
greet("Jeremy")

add(10, 20)

random(1, 5)

length(players)
```

---

# 🚫 Invalid Function Calls

```python
greet "Jeremy"

add 10 20

random 1 5
```

These produce syntax or runtime errors.

---

# ⚠️ Common Function Errors

| Error | Cause |
|---|---|
| Undefined function | Function does not exist |
| Invalid call syntax | Missing parentheses |
| Wrong argument count | Missing or extra parameters |
| Invalid return behavior | Returning malformed expressions |

---

# 📖 Example Runtime Error

```python
hello_world()
```

Possible output:

```text
RUNTIME ERROR:
Undefined function: hello_world
```

---

# 🧠 Stack Traces

The runtime tracks nested function calls.

Example:

```python
function third()

    print missing_var

end

function second()

    third()

end

function first()

    second()

end

first()
```

Possible traceback:

```text
MyLang Traceback:

third()
second()
first()
```

---

# 🧪 Example Program

```python
function add(a, b)

    return a + b

end

function show_result(total)

    print "Total: " + to_str(total)

end

result = add(10, 20)

show_result(result)
```

Output:

```text
Total: 30
```

---

# ⚠️ Common Beginner Mistakes

## Forgetting Parentheses

Incorrect:

```python
add 10 20
```

Correct:

```python
add(10, 20)
```

---

## Missing `end`

Incorrect:

```python
function greet(name)

    print name
```

Correct:

```python
function greet(name)

    print name

end
```

---

## Using Undefined Variables

Incorrect:

```python
function test()

    print score

end
```

when `score` does not exist.

---

# 🧠 Recommended Practices

## Keep Functions Focused

Good:

```python
function add(a, b)
```

Avoid giant functions doing too many unrelated tasks.

---

## Use Descriptive Names

Good:

```python
calculate_total()
load_save_file()
update_inventory()
```

Avoid vague names:

```python
do_stuff()
thing()
```

---

## Break Large Systems Into Modules

Combine:
- functions
- modules
- reusable systems

for cleaner project organization.

---

# 🖥️ IDE Integration

The MYTH IDE integrates function systems with:
- debugger
- call stack viewer
- autocomplete
- runtime tracing
- AST visualization
- live diagnostics

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| Named arguments | Planned |
| Default parameters | Planned |
| Lambda functions | Planned |
| Closures | Planned |
| Async functions | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Language Basics]]
- [[Boolean Expressions]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

Functions are one of the most important systems in MYTH Lang.

They provide:
- organization
- scalability
- reusable logic
- cleaner architecture
- easier debugging

As the language evolves, the function system will continue expanding with:
- advanced runtime features
- debugger integration
- future compiler support
- VM optimization systems

<div align="center">

## Happy Coding.

</div>