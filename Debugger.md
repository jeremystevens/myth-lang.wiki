<div align="center">

# 🐞 Debugger

### *Runtime inspection, breakpoints, stack traces, and live debugging in the MYTH IDE*

<br>

[![Debugger](https://img.shields.io/badge/System-Integrated%20Debugger-8b5cf6?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-Live%20Inspection-ec4899?style=for-the-badge)](#)
[![Diagnostics](https://img.shields.io/badge/Diagnostics-Stack%20Tracing-22c55e?style=for-the-badge)](#)

<br>

The MYTH IDE includes an integrated debugger system designed to help developers:
- inspect runtime behavior
- trace execution flow
- analyze variables
- diagnose runtime errors
- debug parser/runtime systems

The debugger is deeply integrated with:
- the AST runtime
- traceback system
- runtime diagnostics
- parser infrastructure

</div>

---

# 🌌 Overview

The MYTH debugger allows programs to be paused during execution so developers can inspect:
- variables
- call stacks
- active functions
- runtime state
- parser output
- AST structures

The debugger is designed to remain:
- beginner friendly
- visual
- readable
- lightweight
- deeply integrated with the language runtime

---

# ▶️ Starting the Debugger

Inside the MYTH IDE:

Press:

```text
F7
```

OR click:

```text
Debug
```

The IDE will:
1. save the current file
2. tokenize source code
3. parse the AST
4. launch the runtime debugger
5. begin traced execution

---

# 🔴 Breakpoints

Breakpoints pause execution at specific lines.

When execution pauses:
- variables become inspectable
- stack traces become visible
- runtime state is frozen
- execution may continue step-by-step

---

# 📍 Adding Breakpoints

Breakpoints may be added by:
- clicking the editor gutter
- pressing a breakpoint shortcut
- using the debugger panel

Breakpoint markers appear beside line numbers.

---

# 📖 Breakpoint Example

```python
function greet(name)

    print "Hello " + name

end

greet("Jeremy")
```

A breakpoint placed on:

```python
print "Hello " + name
```

will pause execution before printing.

---

# 📋 Variables Panel

The Variables panel displays:
- active variables
- current values
- runtime scope information

Example:

| Variable | Value |
|---|---|
| player | "Jeremy" |
| score | 100 |
| online | True |

---

# 🌳 Call Stack Viewer

The Call Stack panel displays nested function execution.

Example:

```text
main()
  → game_loop()
    → update_player()
```

This helps developers understand:
- execution order
- nested calls
- recursion
- runtime flow

---

# ⚠️ Exceptions Panel

The Exceptions panel displays:
- runtime errors
- parser diagnostics
- stack traces
- traceback information

Example:

```text
Undefined variable: score
```

---

# 🧠 Stack Traces

The debugger integrates directly with the runtime traceback system.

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

# 🔄 Step Execution

The debugger is designed to support:
- Step Into
- Step Over
- Step Out
- Continue Execution

These systems help developers inspect runtime flow one step at a time.

---

# ▶️ Continue Execution

After pausing at a breakpoint:

```text
Continue
```

resumes runtime execution until:
- the next breakpoint
- runtime completion
- an exception

---

# ⏹️ Stop Execution

Press:

```text
F6
```

or click:

```text
Stop
```

to terminate runtime execution.

---

# 🔍 Runtime Inspection

The debugger can inspect:
- local variables
- global variables
- function parameters
- lists
- dictionaries
- nested runtime states

---

# 📖 Example Variable Inspection

Example runtime state:

```python
player = {
    "name": "Knight",
    "hp": 100
}
```

Debugger view:

```text
player
 ├── name = "Knight"
 └── hp = 100
```

---

# 🧩 AST Integration

The debugger integrates directly with AST execution.

The runtime may visualize:
- current AST node
- active expression
- nested execution trees

This helps debug:
- parser systems
- expression handling
- runtime evaluation

---

# 🌳 Token Viewer Integration

The debugger may also integrate with the Token Viewer.

Example token stream:

```text
FUNCTION:greet
IDENTIFIER:name
PRINT:"Hello"
```

Useful for:
- lexer debugging
- parser diagnostics
- language development

---

# 🧠 Expression Tracing

The debugger supports runtime expression tracing.

Example:

```python
result = add(10, 20)
```

Debugger tracing may show:

```text
add(10, 20)
→ 30
```

---

# ⚡ Function Call Tracing

The debugger tracks:
- function entry
- function exit
- nested calls
- parameter values

Example trace:

```text
CALL greet("Jeremy")
RETURN greet()
```

---

# 📦 Module Import Tracing

Import activity may also appear in debugger output.

Example:

```python
import utils
```

Possible trace:

```text
Loading module: utils.my
```

---

# 📁 Runtime Console Integration

The debugger integrates directly with:
- runtime output
- parser diagnostics
- stack traces
- warning systems

All runtime activity appears in the integrated console.

---

# ⚠️ Parser Diagnostics

The debugger helps diagnose parser issues such as:
- malformed expressions
- invalid function calls
- precedence problems
- boolean parsing errors

Example:

```text
SyntaxError:
Function calls require parentheses
```

---

# 🧠 Runtime Safety Systems

The debugger integrates with:
- file sandbox systems
- runtime validation
- variable checks
- function existence validation

This improves:
- runtime stability
- debugging clarity
- error visibility

---

# 📖 Example Debug Session

```python
function add(a, b)

    return a + b

end

result = add(10, 20)

print result
```

Debug flow:

```text
1. Breakpoint hit
2. Inspect variables
3. Step into add()
4. Observe return value
5. Continue execution
```

---

# 🖥️ Debugger Panels

| Panel | Purpose |
|---|---|
| Variables | Inspect runtime values |
| Call Stack | View execution hierarchy |
| Exceptions | View errors and tracebacks |
| Output Console | Runtime logs and diagnostics |
| AST Viewer | Visualize runtime AST nodes |
| Token Viewer | Inspect lexer output |

---

# ⚠️ Common Beginner Mistakes

## Forgetting Breakpoints

Execution only pauses when:
- breakpoints exist
- exceptions occur

---

## Debugging Invalid Syntax

The debugger cannot run malformed programs.

Example invalid syntax:

```python
if x > 5

    print "Hello"
```

Parser errors must be fixed first.

---

## Modifying Variables Unexpectedly

Be careful when changing:
- global variables
- shared lists
- dictionary contents

during debugging sessions.

---

# 🧠 Recommended Debugging Workflow

Recommended process:

```text
1. Set breakpoint
2. Run debugger
3. Inspect variables
4. Step through execution
5. Read stack traces
6. Fix issue
7. Re-run program
```

---

# 🌳 Internal Debugger Architecture

The debugger integrates directly with:
- lexer
- parser
- AST runtime
- traceback systems
- runtime diagnostics

Execution flow:

```text
Source Code
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Debugger Hooks
    ↓
Runtime Execution
```

---

# 🧠 Planned Debugger Features

Future planned systems include:
- visual AST stepping
- conditional breakpoints
- watch expressions
- runtime profiling
- memory inspection
- execution timeline view
- debugger scripting APIs

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| Conditional breakpoints | Planned |
| Watch expressions | Planned |
| Memory profiler | Planned |
| Visual AST graphing | Planned |
| Remote debugging | Planned |
| Time-travel debugging | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[IDE Overview]]
- [[Error System]]
- [[Functions]]
- [[Language Specification]]
- [[Architecture]]

---

# 🌌 Final Notes

The MYTH debugger is designed to make runtime behavior:
- visible
- understandable
- interactive
- educational

As MYTH Lang evolves, the debugger will continue expanding into a more advanced runtime analysis and development system.

<div align="center">

## Happy Debugging.

</div>