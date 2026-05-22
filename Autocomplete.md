<div align="center">

# ⚡ Autocomplete

### *Smart code suggestions and intelligent editor assistance in the MYTH IDE*

<br>

[![Autocomplete](https://img.shields.io/badge/System-Autocomplete-8b5cf6?style=for-the-badge)](#)
[![IDE](https://img.shields.io/badge/IDE-Smart%20Editor%20Features-ec4899?style=for-the-badge)](#)
[![Productivity](https://img.shields.io/badge/Productivity-Faster%20Coding-22c55e?style=for-the-badge)](#)

<br>

The MYTH IDE includes an integrated autocomplete system designed to:
- speed up development
- reduce typing
- minimize syntax mistakes
- improve discoverability
- assist beginner users

Autocomplete integrates directly with:
- the lexer
- parser
- AST runtime
- built-in function system
- module system

</div>

---

# 🌌 Overview

Autocomplete provides intelligent suggestions while writing code.

The system can suggest:
- keywords
- variables
- functions
- built-in functions
- module functions
- runtime symbols
- snippets

The goal is to make coding feel:
- faster
- smoother
- more approachable
- more interactive

---

# ⚡ Opening Autocomplete

Inside the MYTH IDE:

Press:

```text
Ctrl + Space
```

OR begin typing normally.

The autocomplete popup will appear automatically when suggestions are available.

---

# ✏️ Keyword Suggestions

The IDE can suggest MYTH Lang keywords.

Example:

Typing:

```python
fun
```

may suggest:

```python
function
```

---

# 📖 Example Keyword Suggestions

Suggestions may include:

| Keyword |
|---|
| `if` |
| `else` |
| `while` |
| `foreach` |
| `function` |
| `return` |
| `import` |

---

# ⚙️ Function Suggestions

Autocomplete can suggest:
- user-defined functions
- built-in functions
- imported module functions

Example:

Typing:

```python
gre
```

may suggest:

```python
greet()
```

---

# 🧰 Built-in Function Suggestions

The IDE recognizes built-in runtime functions.

Example suggestions:

```python
print()
length()
upper()
lower()
random()
sort()
read_file()
write_file()
```

---

# 📋 Variable Suggestions

Variables currently available in scope may appear automatically.

Example:

```python
player_name
player_score
players
```

This helps:
- reduce typing
- avoid misspellings
- improve readability

---

# 📦 Module Function Suggestions

Imported module functions may also appear in autocomplete results.

Example:

## math_utils.my

```python
function double(n)

    return n + n

end
```

---

## main.my

```python
import math_utils

dou
```

Autocomplete may suggest:

```python
double()
```

---

# 🧠 Context-Aware Suggestions

The autocomplete system is designed to become context aware.

Example:

Inside a conditional:

```python
if 
```

the IDE may prioritize:
- variables
- comparison operators
- boolean functions

---

# 🌳 AST Integration

Autocomplete integrates directly with AST generation.

This allows the IDE to understand:
- scope
- variables
- functions
- imports
- parser state

instead of relying only on raw text matching.

---

# 🔍 Parser Integration

The autocomplete system communicates with:
- lexer output
- parser diagnostics
- expression trees
- runtime symbols

This helps avoid invalid suggestions.

---

# 📖 Example Function Workflow

```python
function greet(name)

    print "Hello " + name

end

gre
```

Autocomplete popup:

```text
greet()
```

Pressing:
```text
TAB
```

or:
```text
ENTER
```

may complete the suggestion.

---

# ⚡ Snippet Support

Future autocomplete systems may support snippets.

Example:

Typing:

```python
if
```

could expand into:

```python
if condition then

end
```

---

# 🧠 Smart Parentheses

The IDE may automatically insert:
- parentheses
- quotes
- brackets
- braces

Example:

Typing:

```python
greet
```

then accepting autocomplete may produce:

```python
greet()
```

with the cursor placed inside the parentheses.

---

# 📋 Signature Help

Future systems may display function parameter hints.

Example:

```python
random(
```

Popup:

```text
random(min, max)
```

---

# 🧩 Runtime Symbol Tracking

Autocomplete may track:
- active variables
- imported modules
- runtime functions
- local scopes
- global scopes

This improves suggestion accuracy.

---

# ⚠️ Syntax-Aware Suggestions

Autocomplete attempts to avoid invalid syntax.

Example:

Incorrect:

```python
greet "Jeremy"
```

Preferred suggestion:

```python
greet("Jeremy")
```

This reinforces official language syntax rules.

---

# 📂 Multi-File Awareness

Future systems may support project-wide indexing.

This would allow autocomplete across:
- imported modules
- project files
- shared runtime symbols

---

# 🖥️ IDE Integration

Autocomplete integrates with:
- syntax highlighting
- debugger
- parser diagnostics
- AST viewer
- token viewer
- module loader

This allows suggestions to remain synchronized with the runtime architecture.

---

# ⚠️ Common Beginner Mistakes

## Ignoring Parentheses

Incorrect:

```python
add 10 20
```

Correct:

```python
add(10, 20)
```

Autocomplete is designed to reinforce proper syntax.

---

## Undefined Variables

Autocomplete only suggests variables known to the parser/runtime.

If a variable does not appear:
- it may not exist yet
- it may be out of scope

---

## Invalid Imports

Module functions will not autocomplete if the module fails to load.

Example:

```python
import missing_module
```

---

# 🧠 Recommended Workflow

Recommended usage:

```text
1. Begin typing
2. Review suggestions
3. Accept autocomplete
4. Continue writing
5. Run with F5
```

This creates a faster development workflow.

---

# 🌳 Internal Architecture

Autocomplete integrates with:

```text
Editor
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Symbol Tracking
    ↓
Suggestion Engine
```

---

# 🧠 Planned Autocomplete Features

Future planned systems include:
- fuzzy search
- AI-assisted suggestions
- inline documentation
- auto-import support
- snippet expansion
- predictive runtime suggestions
- project indexing
- type-aware suggestions

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| AI suggestions | Planned |
| Snippet expansion | Planned |
| Auto-imports | Planned |
| Type inference | Planned |
| Project-wide indexing | Planned |
| Documentation popups | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[IDE Overview]]
- [[Debugger]]
- [[Themes]]
- [[Language Basics]]
- [[Functions]]

---

# 🌌 Final Notes

The MYTH autocomplete system is designed to make programming feel:
- smoother
- faster
- more interactive
- more beginner friendly

As the language and IDE evolve, autocomplete will become increasingly intelligent and deeply integrated with the runtime and parser architecture.

<div align="center">

## Happy Coding.

</div>