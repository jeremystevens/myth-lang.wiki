<div align="center">

# 🏗️ Architecture

### *Internal systems, runtime flow, and core design of MYTH Lang*

<br>

[![Architecture](https://img.shields.io/badge/System-Language%20Architecture-8b5cf6?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-AST%20Interpreter-ec4899?style=for-the-badge)](#)
[![IDE](https://img.shields.io/badge/IDE-Custom%20Tooling-22c55e?style=for-the-badge)](#)

<br>

This page documents the internal architecture of the MYTH ecosystem, including:
- lexer systems
- parser systems
- AST generation
- interpreter execution
- runtime diagnostics
- IDE integration

The architecture is designed around:
- modularity
- readability
- experimentation
- extensibility
- educational clarity

</div>

---

# 🌌 Overview

MYTH Lang uses an:

```text
AST-based interpreted runtime
```

The runtime pipeline transforms source code through several stages before execution occurs.

Core stages include:
- lexing
- parsing
- AST generation
- runtime interpretation
- diagnostics
- IDE integration

---

# 🌳 High-Level Runtime Pipeline

The MYTH runtime follows this flow:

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

Each stage has a dedicated responsibility.

---

# 📄 Source Code Layer

Programs are written in:

```text
.my
```

files.

Example:

```python
print "Hello World"
```

The raw source text is first processed by the lexer.

---

# 🔍 Lexer Architecture

The lexer converts raw characters into tokens.

Responsibilities include:
- scanning source code
- recognizing keywords
- parsing strings
- identifying operators
- generating token streams

---

# 🧠 Lexer Responsibilities

The lexer detects:
- identifiers
- keywords
- numbers
- strings
- operators
- delimiters

Example source:

```python
x = 10
```

Possible token output:

```text
IDENTIFIER:x
ASSIGN
NUMBER:10
```

---

# ⚡ Token Stream

The lexer produces an ordered stream of tokens.

Example:

```text
PRINT
STRING:"Hello"
```

This token stream becomes input for the parser.

---

# 🌳 Token Viewer Integration

The Token Viewer visualizes lexer output directly.

Pipeline:

```text
Editor
    ↓
Lexer
    ↓
Token Viewer
```

This helps debug:
- tokenization
- syntax recognition
- expression boundaries

---

# 🧩 Parser Architecture

MYTH Lang uses:

```text
Recursive Descent Parsing
```

The parser consumes tokens and generates an AST.

Responsibilities include:
- syntax validation
- expression parsing
- precedence handling
- AST construction
- parser diagnostics

---

# 🧠 Parser Pipeline

Parser flow:

```text
Tokens
    ↓
Recursive Descent Parser
    ↓
AST Nodes
```

---

# ⚙️ Parser Stages

Core parser stages include:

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

These stages enforce:
- operator precedence
- expression grouping
- logical trees
- function call handling

---

# 🔄 Expression Parsing

Expressions are parsed into nested AST nodes.

Example:

```python
10 + 5 * 2
```

Conceptual AST:

```text
BinaryOperationNode(
    10,
    '+',
    BinaryOperationNode(
        5,
        '*',
        2
    )
)
```

This preserves correct precedence.

---

# 🌳 AST Architecture

The parser generates an:

```text
Abstract Syntax Tree
```

The AST represents program structure using nested nodes.

The interpreter executes these nodes directly.

---

# 📖 AST Node Categories

Core node types include:

| Node Type | Purpose |
|---|---|
| `PrintNode` | Print statements |
| `AssignNode` | Variable assignments |
| `FunctionNode` | Function declarations |
| `CallNode` | Function calls |
| `IfNode` | Conditional logic |
| `WhileNode` | Loops |
| `ListNode` | Lists |
| `DictionaryNode` | Dictionaries |
| `BinaryOperationNode` | Expressions/operators |

---

# 📖 Example AST

Source:

```python
print "Hello"
```

AST:

```text
PrintNode(
    StringNode("Hello")
)
```

---

# 🖥️ AST Viewer Integration

The AST Viewer visualizes parser output directly.

Pipeline:

```text
Parser
    ↓
AST
    ↓
AST Viewer
```

This helps diagnose:
- malformed trees
- precedence issues
- parser bugs
- runtime structure

---

# ⚡ Interpreter Architecture

The interpreter executes AST nodes recursively.

Execution flow:

```text
AST Node
    ↓
Interpreter Visit
    ↓
Runtime Evaluation
    ↓
Result
```

---

# 🧠 Runtime Responsibilities

The runtime manages:
- variables
- function calls
- scopes
- lists
- dictionaries
- modules
- file I/O
- built-in functions
- diagnostics

---

# ⚙️ Function Execution

Function runtime flow:

```text
CallNode
    ↓
Argument Evaluation
    ↓
Scope Creation
    ↓
Execute Body
    ↓
Return Value
```

---

# 🌍 Scope System

The runtime maintains:
- global scope
- function scope
- module scope

This prevents:
- variable collisions
- accidental overwrites
- runtime contamination

---

# 📦 Module System Architecture

The module system:
- loads `.my` files
- lexes/parses modules
- executes module ASTs
- caches imports

Module flow:

```text
import module
    ↓
Locate File
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Execute
    ↓
Cache
```

---

# 🔒 File Sandbox Architecture

File operations are sandboxed for safety.

Sandbox responsibilities:
- path validation
- traversal prevention
- project directory restriction

Blocked example:

```python
read_file("../../secret.txt")
```

---

# 🧠 Built-in Function System

Built-ins are integrated directly into the runtime.

Examples:
- `print()`
- `length()`
- `random()`
- `read_file()`

The interpreter resolves these through internal runtime dispatch systems.

---

# ⚠️ Error System Architecture

The error system integrates with:
- lexer
- parser
- AST runtime
- debugger
- IDE diagnostics

Supported diagnostics include:
- parser errors
- runtime errors
- stack traces
- nested tracebacks
- function tracing

---

# 📖 Traceback Pipeline

Runtime failure flow:

```text
Runtime Error
    ↓
Call Stack Collection
    ↓
Traceback Formatting
    ↓
IDE / Console Output
```

---

# 🐞 Debugger Architecture

The debugger integrates directly with:
- AST execution
- runtime scopes
- stack tracing
- variable inspection

Debugger flow:

```text
AST Execution
    ↓
Debugger Hooks
    ↓
Breakpoint Detection
    ↓
Runtime Pause
```

---

# 🧩 IDE Architecture

The MYTH IDE is tightly integrated with the runtime pipeline.

Core IDE systems include:
- editor
- syntax highlighting
- debugger
- AST viewer
- token viewer
- autocomplete
- diagnostics

---

# 🖥️ IDE Pipeline

IDE flow:

```text
Editor
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Runtime
    ↓
Debugger/Diagnostics
```

---

# ⚡ Autocomplete Architecture

Autocomplete integrates with:
- token streams
- parser state
- AST scopes
- module imports
- runtime symbols

Suggestion flow:

```text
Editor Input
    ↓
Parser Context
    ↓
Symbol Lookup
    ↓
Autocomplete Suggestions
```

---

# 🎨 Theme System Architecture

The theme system integrates with:
- Tkinter
- ttkbootstrap
- syntax highlighting
- debugger panels
- runtime console

Themes affect:
- editor colors
- widgets
- syntax palettes
- panel styling

---

# 📂 Suggested Project Structure

Typical structure:

```text
myth-lang/
│
├── ide.py
├── main.py
├── lexer.py
├── parser.py
├── ast_nodes.py
├── ast_interpreter.py
├── stdlib.py
│
├── examples/
├── docs/
└── themes/
```

---

# 🧠 Design Philosophy

The architecture prioritizes:
- readability
- modularity
- educational value
- experimentation
- parser clarity
- extensibility

The project intentionally avoids:
- unnecessary complexity
- enterprise-heavy architecture
- opaque runtime systems

---

# ⚡ Why AST Interpretation?

AST interpretation provides:
- simpler debugging
- easier experimentation
- readable runtime behavior
- easier parser iteration
- educational transparency

It is ideal for:
- language experimentation
- rapid runtime iteration
- IDE integration

---

# 🧠 Future Architecture Goals

Planned future systems include:
- bytecode VM
- AST optimization
- parser recovery systems
- plugin APIs
- package manager integration
- JIT experimentation
- runtime profiling

---

# 🌳 Future VM Architecture

Potential future flow:

```text
Source Code
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Bytecode
    ↓
Virtual Machine
```

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| Bytecode VM | Planned |
| JIT compilation | Experimental |
| Incremental parsing | Planned |
| Runtime optimizer | Planned |
| Static analysis engine | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Language Specification]]
- [[Debugger]]
- [[Token Viewer]]
- [[AST Viewer]]
- [[Roadmap]]

---

# 🌌 Final Notes

The MYTH architecture is intentionally designed to remain:
- understandable
- extensible
- educational
- experimental
- developer friendly

As the ecosystem evolves, the architecture will continue expanding while preserving the readability and creative spirit at the core of the project.

<div align="center">

## Happy Coding.

</div>