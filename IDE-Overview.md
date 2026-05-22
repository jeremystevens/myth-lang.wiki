<div align="center">

# 🖥️ IDE Overview

### *The official development environment for MYTH Lang*

<br>

[![IDE](https://img.shields.io/badge/IDE-MYTH%20IDE-8b5cf6?style=for-the-badge)](#)
[![Debugger](https://img.shields.io/badge/Debugger-Integrated%20Runtime-ec4899?style=for-the-badge)](#)
[![Themes](https://img.shields.io/badge/UI-Retro%20Inspired-22c55e?style=for-the-badge)](#)

<br>

The MYTH IDE is a custom-built development environment designed specifically for MYTH Lang.

Inspired by:
- retro programming environments
- classic BASIC systems
- modern code editors
- integrated debugger workflows

the MYTH IDE combines a nostalgic aesthetic with modern tooling and runtime integration.

</div>

---

# 🌌 Overview

The MYTH IDE is more than a text editor.

It is deeply integrated with:
- the lexer
- parser
- AST runtime
- debugger
- diagnostics system
- module loader
- runtime interpreter

The IDE is designed to provide:
- instant feedback
- visual debugging
- runtime inspection
- clean workflows
- beginner-friendly development

---

# 🖥️ Main Interface

The MYTH IDE interface is divided into multiple major areas:

| Area | Purpose |
|---|---|
| Editor | Write MYTH Lang code |
| Project Explorer | Browse project files |
| Output Console | Runtime output and diagnostics |
| Debugger Panel | Variables, stack traces, exceptions |
| Toolbar | Quick-access runtime actions |
| Status Bar | Runtime state and editor information |

---

# 📂 Project Explorer

The left sidebar contains the project file browser.

Features include:
- file navigation
- project browsing
- quick file switching
- symbol listing
- module organization

Supported files:
- `.my`
- project assets
- runtime output files

---

# ✏️ Code Editor

The integrated editor supports:

- syntax highlighting
- line numbers
- smart indentation
- live diagnostics
- runtime integration
- theme support

Example MYTH Lang syntax:

```python
function greet(name)

    print "Hello " + name

end

greet("Jeremy")
```

---

# 🎨 Syntax Highlighting

The editor colorizes:
- keywords
- strings
- numbers
- functions
- operators
- built-in functions

Highlighted keywords include:
- `if`
- `while`
- `foreach`
- `function`
- `return`
- `import`

---

# ⚡ Running Programs

Programs can be executed directly inside the IDE.

## Run Button

Click:

```text
Run
```

or press:

```text
F5
```

The IDE will:
1. save the file
2. run lexer
3. parse AST
4. execute runtime
5. display output

---

# 🐞 Debugger

The MYTH IDE contains an integrated debugger system.

Current debugger areas include:
- Variables
- Call Stack
- Exceptions

---

# 📋 Variables Panel

The Variables panel displays:
- runtime variables
- current values
- active execution state

Example:

| Variable | Value |
|---|---|
| counter | 3 |
| player | "Jeremy" |
| score | 100 |

---

# 🌳 Call Stack Panel

The Call Stack panel displays:
- active function calls
- nested execution hierarchy
- traceback information

Example:

```text
main()
  → game_loop()
    → update_player()
```

---

# ⚠️ Exceptions Panel

The Exceptions panel displays:
- parser errors
- runtime exceptions
- stack traces
- diagnostics

Example:

```text
Undefined variable: hp
```

---

# 🔴 Breakpoints

The IDE supports breakpoints for debugging.

Breakpoints allow execution to pause so developers can:
- inspect variables
- analyze execution flow
- examine stack traces
- debug runtime behavior

---

# 📖 Output Console

The output console displays:
- runtime output
- parser diagnostics
- tracebacks
- debugger messages
- file operation logs

Example:

```text
=== FUNCTION TEST ===
Hello Jeremy
```

---

# ⚠️ Runtime Diagnostics

The IDE integrates directly with the MYTH error system.

Supported diagnostics include:
- parser errors
- runtime exceptions
- stack traces
- function tracing
- module tracing

Example:

```text
RuntimeError:
Undefined variable: score
```

---

# 🧠 Live Analysis

The IDE includes live parser analysis tools.

Analysis systems help detect:
- syntax problems
- malformed expressions
- invalid function calls
- missing keywords

before runtime execution.

---

# 🔍 Token Viewer

The Token Viewer displays lexer output in real time.

Example token stream:

```text
PRINT:"Hello"
IDENTIFIER:score
NUMBER:100
```

This helps with:
- parser debugging
- lexer development
- language experimentation

---

# 🌳 AST Viewer

The AST Viewer displays parsed syntax trees.

Example:

```text
FunctionNode(
    name=greet,
    params=[name]
)
```

This is useful for:
- parser development
- runtime debugging
- language architecture work

---

# 🧩 Theme System

The IDE supports multiple themes.

Current styles include:
- dark retro themes
- neon-inspired themes
- QBasic-inspired layouts
- modern dark modes

The theme system affects:
- editor colors
- panels
- syntax highlighting
- toolbar appearance
- debugger visuals

---

# 🕹️ Retro UI Design

The MYTH IDE intentionally blends:
- retro computing aesthetics
- classic development workflows
- modern usability

Inspired by:
- QBasic
- Turbo Pascal
- old terminal environments
- modern IDE systems

---

# 📦 Integrated Runtime

The IDE communicates directly with:
- lexer.py
- parser.py
- ast_interpreter.py
- runtime diagnostics
- debugger systems

This allows:
- instant execution
- runtime inspection
- live debugging
- AST analysis

---

# ⚙️ Toolbar Features

The top toolbar provides quick access to:

| Button | Purpose |
|---|---|
| New | Create file |
| Open | Open file |
| Save | Save current file |
| Run | Execute program |
| Debug | Start debugger |
| Stop | Stop execution |
| Clear | Clear output |
| Analyse | Run parser analysis |
| Jump | Jump to line |
| Tokens | Open token viewer |

---

# ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `F5` | Run program |
| `F6` | Stop execution |
| `F7` | Start debugger |
| `Ctrl + S` | Save file |
| `Ctrl + O` | Open file |
| `Ctrl + G` | Jump to line |
| `Ctrl + Space` | Autocomplete |

---

# 📁 Supported Project Structure

Example project:

```text
project/
│
├── main.my
├── utils.my
├── inventory.my
├── player_system.my
│
└── assets/
```

---

# 🧠 Planned IDE Features

Future planned systems include:
- autocomplete engine
- inline warnings
- package manager
- plugin system
- visual debugger stepping
- AST graph visualization
- runtime profiler
- integrated terminal
- multi-tab editing
- workspace sessions

---

# ⚠️ Current Limitations

| Feature | Status |
|---|---|
| Multi-tab editing | Planned |
| Plugin API | Planned |
| Inline quick-fixes | Planned |
| Visual AST graphs | Planned |
| Profiler tools | Planned |
| Package browser | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Beginner Guide]]
- [[Language Specification]]
- [[Built-in Functions]]
- [[Module System]]
- [[Error System]]

---

# 🌌 Final Notes

The MYTH IDE is designed to make programming feel:
- approachable
- visual
- experimental
- creative
- interactive

The IDE will continue evolving alongside:
- the parser
- runtime
- debugger
- compiler architecture
- plugin ecosystem

<div align="center">

## Happy Coding.

</div>