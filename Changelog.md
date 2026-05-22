<div align="center">

# 📜 Changelog

### *Version history and major milestones of the MYTH ecosystem*

<br>

[![Versions](https://img.shields.io/badge/Releases-Version%20History-8b5cf6?style=for-the-badge)](#)
[![Development](https://img.shields.io/badge/Development-Active-22c55e?style=for-the-badge)](#)
[![Architecture](https://img.shields.io/badge/System-Evolving%20Runtime-ec4899?style=for-the-badge)](#)

<br>

This page tracks the major development milestones of MYTH Lang, including:
- runtime systems
- parser upgrades
- IDE expansion
- debugger integration
- ecosystem tooling
- architectural improvements

Versions are listed newest first.

</div>

---

# 🌌 Overview

MYTH Lang evolves in phases.

Each major version focuses on expanding:
- language features
- runtime systems
- tooling
- IDE functionality
- ecosystem infrastructure

This changelog documents those milestones and serves as a historical timeline of the project. :contentReference[oaicite:0]{index=0}

---

# 🚀 v0.8.0 — Current

## ⚠️ Language Runtime — Phase 4: Error System Expansion

### Major Additions

- Structured runtime tracebacks
- Multi-line boxed call stack formatting
- Source line display inside tracebacks
- Local variable snapshots
- Module import tracing
- Syntax error caret indicators
- Full runtime traceback formatting systems

### Runtime Improvements

- Added `TraceFrame` internal class
- Added:
  ```text
  MyLangRuntimeError.format_traceback()
  ```
- Added:
  ```text
  MyLangSyntaxError.format_traceback()
  ```
- Added:
  ```text
  ASTInterpreter.set_source()
  ```
- Added:
  ```text
  ASTInterpreter._enrich_error()
  ```

### Diagnostic Improvements

The runtime now:
- tracks call stacks unconditionally
- captures nested function calls
- preserves import chains
- enriches errors before propagation

### CLI Improvements

`main.py` now:
- supplies source paths to the interpreter
- formats all errors through the traceback system

---

# 📁 v0.7.0

## 📂 Language Runtime — Phase 3: File I/O System

### New File Functions

| Function | Purpose |
|---|---|
| `read_file()` | Read file contents |
| `write_file()` | Write/overwrite files |
| `append_file()` | Append to files |
| `file_exists()` | File existence checks |
| `delete_file()` | Delete files |

### Sandbox System

Introduced:
- filesystem sandboxing
- path validation
- traversal blocking
- project-relative file safety

Blocked example:

```python
../../etc/passwd
```

### Escape Sequence Improvements

Added proper handling for:
- `\n`
- `\t`
- `\\`

### Runtime Improvements

Added:

```text
ASTInterpreter.file_root
```

to enforce file sandbox boundaries.

---

# 📚 v0.6.0

## ⚙️ Language Runtime — Phase 2: Standard Library Expansion

### String Functions Added

```text
trim
replace
split
contains
starts_with
ends_with
repeat_str
reverse
```

### Math Functions Added

```text
abs
max
min
pow
floor
ceil
sqrt
clamp
```

### List Functions Added

```text
first
last
reverse_list
slice
contains_item
sort
index_of
flatten
```

### Dictionary Functions Added

```text
delete
merge
get
```

### Type Conversion Functions Added

```text
to_int
to_str
to_bool
type_of
```

### Parser Improvements

- Negative number parsing fixed
- Multi-digit integers improved
- Leading `-` handling corrected
- `parse_primary()` upgraded

### Runtime Improvements

- Variadic built-in arity support added
- Optional argument handling improved
- Better argument count diagnostics

---

# 📦 v0.5.0

## 🧩 Language Runtime — Phase 1: Module / Import System

### Major Features

- `import` keyword added
- `.my` module loading support
- module caching
- shared function registry
- isolated variable scopes

### New Runtime Systems

Added:
- `ImportNode`
- `IMPORT` lexer token
- `module_search_paths`

### Import Architecture

Modules now:
- execute only once
- safely support circular imports
- share functions globally
- isolate variables locally

### Interpreter Architecture

Introduced:
- child interpreter instances
- shared runtime registries
- isolated module execution

---

# 🧰 v0.4.0

# 🖥️ IDE — Phase 5: Full Ecosystem

### Package Manager

Added support for:
- package installation
- uninstall systems
- local/URL packages
- automatic import path integration

### Plugin System

Introduced:
- Python plugin support
- `register(ide)` plugin API
- persistent plugin state

### Integrated Terminal

Features:
- tabbed terminal console
- real shell execution
- command history
- working directory synchronization

### Project Templates

Built-in templates:
- Hello World
- Calculator
- File Logger
- Data Processor
- Module Library
- Interactive Input

### Export / Build Tools

Added export modes:
- standalone script
- ZIP package
- Markdown documentation
- JSON syntax report

### UI Improvements

- ecosystem toolbar
- simplified primary toolbar
- tabbed terminal integration
- workspace cleanup

---

# 🛠️ v0.3.0

## ⚡ IDE — Phase 4: Advanced Tooling

### SymbolTable System

Added live extraction for:
- functions
- variables
- imports
- call sites

### Autocomplete System

Features:
- Ctrl+Space popup
- symbol-aware suggestions
- keyword coloring
- built-in function support

### Function Hint Bar

Displays:
- function signatures
- active argument highlighting

### Navigation Tools

Added:
- Find References
- Go to Definition
- Symbol Panel

### Code Formatter

Introduced:
- indentation normalization
- spacing cleanup
- blank-line formatting

### Editor Improvements

Added:
- right-click context menus
- symbol-aware navigation
- advanced analysis integration

---

# 🐞 v0.2.0

# 🖥️ IDE — Phase 3: Runtime Integration

### Integrated Debugger

Added:
- `DebugController`
- runtime debugging hooks
- live pause/resume systems

### Breakpoints

Features:
- gutter breakpoints
- execution arrows
- runtime stepping

### Debugger Panels

Added:
- Variable Inspector
- Call Stack panel
- Exception Viewer

### Runtime Integration

Added:
- `set_debug_controller()`
- debug hooks in `run()`
- call stack push/pop tracking

---

# ⚡ IDE — Phase 2: Language Services

### Syntax Highlighting

Introduced:
- `MyLangHighlighter`
- theme-aware syntax coloring

### Live Analysis

Added:
- background parser analysis
- delayed syntax checking
- live diagnostics

### Error Diagnostics

Features:
- red squiggly underlines
- status bar error reporting

### Developer Tools

Added:
- Token Viewer
- AST Viewer
- Jump to Line
- force re-analysis

---

# 🎨 IDE — Phase 1: Core Editor

### PySide6 Rewrite

Replaced:
- original Tkinter implementation

### Editor Systems

Added:
- `CodeEditor`
- line-number gutter
- current-line highlighting
- unlimited undo/redo

### UI Features

Added:
- file explorer
- runtime console
- toolbar system
- status bar
- theme selector

### Runtime Execution

Added:
- threaded run system
- non-blocking execution
- streamed runtime output

### Keyboard Shortcuts

Introduced:
- F5/F6/F7
- Ctrl+G
- Ctrl+T
- Ctrl+K
- Ctrl+D

---

# 🌱 v0.1.0 — Initial Release

## ⚙️ Language Runtime — Core

### Core Language Features

Added:
- variables
- arithmetic operators
- comparison operators
- logical operators
- `print`
- `if / else`
- loops
- functions
- lists
- dictionaries

### Built-in Functions

Initial built-ins included:

```text
upper
lower
length
append
remove
random
keys
values
exists
```

### Runtime Architecture

Implemented:
- lexer
- parser
- AST interpreter
- runtime exceptions
- CLI runner
- REPL

### Error Types

Introduced:
- `MyLangRuntimeError`
- `MyLangSyntaxError`

---

# 🌌 Development Philosophy

Throughout every version, MYTH Lang has prioritized:
- readability
- modularity
- parser transparency
- educational value
- retro-inspired tooling
- extensibility

The project intentionally evolves in structured phases to keep architecture stable and understandable.

---

# 🧠 Long-Term Direction

Future versions are expected to expand:
- IDE systems
- debugger tooling
- plugin APIs
- package management
- AST visualization
- runtime optimization
- VM experimentation

---

# 📖 Full Historical Source

This changelog page is based on the official project changelog documentation. :contentReference[oaicite:1]{index=1}

---

# 🗺️ Related Pages

Continue reading:
- [[Roadmap]]
- [[Architecture]]
- [[IDE Overview]]
- [[Plugin System]]
- [[Package Manager]]

---

# 🌌 Final Notes

The MYTH changelog represents the evolution of:
- the language runtime
- parser systems
- debugger tooling
- IDE architecture
- ecosystem infrastructure

Each phase builds toward a larger vision of a:
- retro-futuristic
- educational
- extensible
- community-driven scripting ecosystem.

<div align="center">

## Happy Coding.

</div>