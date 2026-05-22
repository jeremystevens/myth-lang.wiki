<div align="center">

# ⚠️ Error System

### *Runtime diagnostics, parser errors, tracebacks, and debugging in MYTH Lang*

<br>

[![Diagnostics](https://img.shields.io/badge/System-Runtime%20Diagnostics-8b5cf6?style=for-the-badge)](#)
[![Tracebacks](https://img.shields.io/badge/Feature-Stack%20Traces-ec4899?style=for-the-badge)](#)
[![Debugging](https://img.shields.io/badge/Debugger-Integrated%20IDE%20Support-22c55e?style=for-the-badge)](#)

<br>

The MYTH Lang error system is designed to provide:
- readable error messages
- structured runtime diagnostics
- stack traces
- parser error reporting
- debugging support
- nested traceback formatting

The goal is to make debugging easier and more understandable for both beginners and advanced users.

</div>

---

# 🌌 Overview

MYTH Lang contains two primary error categories:

| Error Type | Description |
|---|---|
| Parser Errors | Syntax problems detected before execution |
| Runtime Errors | Problems occurring during execution |

The runtime also supports:
- stack traces
- function tracing
- nested runtime diagnostics
- module import tracing
- IDE debugger integration

---

# 🧩 Parser Errors

Parser errors occur before execution begins.

These errors usually involve:
- invalid syntax
- missing keywords
- malformed expressions
- unexpected tokens

---

# 📖 Example Parser Error

Example:

```python
if x > 5 then

    print "Hello"
```

Missing:

```python
end
```

Possible error output:

```text
PARSER ERROR:
Expected 'end'
```

---

# 🔤 Common Parser Errors

| Error | Cause |
|---|---|
| Unexpected token | Invalid syntax structure |
| Expected `end` | Missing block terminator |
| Invalid function call | Missing parentheses |
| Unexpected EOF | File ended early |
| Invalid expression | Malformed expression tree |

---

# ⚡ Runtime Errors

Runtime errors occur while executing code.

These errors happen after:
- tokenization
- parsing
- AST generation

Common causes include:
- undefined variables
- invalid function calls
- invalid operations
- missing files
- type mismatches

---

# 📖 Example Runtime Error

```python
print score
```

when:

```python
score
```

was never created.

Possible output:

```text
RUNTIME ERROR:
Undefined variable: score
```

---

# 🧠 Stack Traces

MYTH Lang supports runtime stack tracing.

When nested functions fail, the runtime displays:
- call hierarchy
- execution chain
- source locations

---

# 📖 Example Stack Trace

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

Possible output:

```text
────────────────────────────────────────────
MyLang Traceback (most recent call last)
────────────────────────────────────────────

Function: third
Line 3

Undefined variable: missing_var

Called from:
    second()
    first()
────────────────────────────────────────────
```

---

# 🔄 Function Call Tracing

The runtime tracks:
- active function calls
- nested execution
- parameter flow
- call stack hierarchy

This improves:
- debugger support
- traceback generation
- runtime diagnostics

---

# 📦 Module Import Tracing

Import failures include module context information.

Example:

```python
import missing_module
```

Possible output:

```text
RUNTIME ERROR:
Could not import module: missing_module
```

The runtime may also display:
- importing module
- source file
- import chain

---

# 🌳 Nested Runtime Diagnostics

MYTH Lang includes enhanced nested diagnostics for:
- deep function calls
- recursive systems
- chained expressions
- module execution

This helps isolate:
- where failures occurred
- what triggered them
- how execution reached the failure point

---

# 🔍 Expression Diagnostics

The parser and runtime work together to detect:
- malformed expressions
- invalid operator usage
- bad function call syntax
- precedence problems

Example:

```python
greet "Jeremy"
```

Possible output:

```text
SyntaxError:
Function calls require parentheses.

Did you mean:
greet("Jeremy")
```

---

# 🧠 Boolean Expression Diagnostics

The parser validates:
- logical operators
- comparison operators
- expression boundaries
- control-flow keywords

Example:

```python
if x < y and y > 5 then
```

Parser systems ensure:
- `then` is not consumed into expressions
- logical trees remain valid
- precedence is preserved

---

# 🧪 Parser Stability Systems

MYTH Lang now includes:
- expression termination rules
- operator precedence parsing
- logical expression trees
- call-expression validation
- left-associative binary operations

These systems improve:
- parser reliability
- AST consistency
- future compiler readiness

---

# ⚙️ Runtime Safety Checks

The runtime validates:
- variable existence
- function existence
- argument counts
- type usage
- file sandbox access

---

# 📁 File I/O Errors

File operations may produce errors such as:

```text
File not found
```

or:

```text
Access denied by sandbox
```

Example blocked operation:

```python
read_file("../../system/passwords.txt")
```

---

# 🔒 Sandbox Diagnostics

The file system sandbox prevents:
- unsafe paths
- directory traversal
- unauthorized access outside project scope

Blocked paths generate runtime errors with descriptive messages.

---

# 🖥️ IDE Integration

The MYTH IDE integrates directly with:
- parser diagnostics
- runtime exceptions
- stack traces
- breakpoints
- variable inspection

IDE debugging tools include:
- error squiggles
- exception viewer
- call stack viewer
- variable inspector
- live parser analysis

---

# 🔴 Breakpoints

The debugger supports runtime breakpoints.

When execution pauses:
- variables become inspectable
- call stack becomes viewable
- execution state is preserved

---

# 📋 Common Error Examples

---

## Undefined Variable

```python
print hp
```

Error:

```text
Undefined variable: hp
```

---

## Invalid Function Call

```python
greet "Jeremy"
```

Error:

```text
Function calls require parentheses
```

---

## Missing END

```python
if x > 5 then

    print "Hello"
```

Error:

```text
Expected 'end'
```

---

## Missing Module

```python
import inventory
```

Error:

```text
Could not import module: inventory
```

---

## Invalid List Access

```python
scores = []

print first(scores)
```

Possible error:

```text
Cannot access first element of empty list
```

---

# 🧠 Error Formatting Goals

The MYTH Lang error system is designed to prioritize:
- readability
- source clarity
- beginner accessibility
- structured diagnostics
- useful debugging context

---

# 🌌 Traceback Formatting

Modern runtime tracebacks include:
- line numbers
- source snippets
- nested call hierarchy
- module context
- runtime categories

Example style:

```text
────────────────────────────────────────────
Line 12: RuntimeError: Undefined variable
────────────────────────────────────────────
```

---

# ⚠️ Common Beginner Mistakes

| Mistake | Fix |
|---|---|
| Missing `end` | Close all blocks |
| Missing parentheses | Use `function_name(...)` |
| Undefined variables | Define before use |
| Invalid imports | Ensure `.my` file exists |
| Type mismatches | Use correct value types |

---

# 🧠 Future Error System Plans

Planned improvements include:
- colored terminal diagnostics
- warning systems
- static analysis
- runtime profiling
- advanced debugger stepping
- exception categories
- IDE inline quick fixes
- syntax recovery systems

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| Exception handling (`try/catch`) | Planned |
| Warning system | Planned |
| Static type hints | Planned |
| Runtime profiler | Planned |
| Error recovery parsing | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Beginner Guide]]
- [[Language Specification]]
- [[Built-in Functions]]
- [[Module System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

The MYTH Lang error system continues evolving alongside:
- the parser
- AST runtime
- debugger
- IDE tooling
- future compiler systems

The long-term goal is to create diagnostics that are:
- readable
- informative
- beginner-friendly
- developer-friendly
- scalable

<div align="center">

## Happy Debugging.

</div>