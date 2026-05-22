<div align="center">

# 📦 Module System

### *Organizing reusable code in MYTH Lang*

<br>

[![Modules](https://img.shields.io/badge/System-Module%20Imports-8b5cf6?style=for-the-badge)](#)
[![Architecture](https://img.shields.io/badge/Runtime-Scoped%20Module%20Loading-ec4899?style=for-the-badge)](#)
[![Imports](https://img.shields.io/badge/Syntax-import%20module-22c55e?style=for-the-badge)](#)

<br>

The MYTH Lang module system allows code to be split across multiple `.my` files for:
- organization
- reuse
- scalability
- cleaner project structure

Modules make it possible to build:
- utility libraries
- reusable systems
- shared functions
- larger multi-file applications

</div>

---

# 🌌 Overview

Modules are separate `.my` files that can be loaded using:

```python
import module_name
```

When imported:
- the module is parsed
- converted into an AST
- executed once
- cached by the runtime
- made available to the current program

---

# 📂 Basic Module Structure

## math_utils.my

```python
function double(n)

    return n + n

end

function triple(n)

    return n + n + n

end
```

---

## main.my

```python
import math_utils

print double(10)

print triple(5)
```

Output:

```text
20
15
```

---

# 📦 Import Syntax

Imports use the `import` keyword.

```python
import utils
```

This loads:

```text
utils.my
```

from the current project directory.

---

# 🧠 Module Loading Process

When MYTH Lang encounters:

```python
import utils
```

the runtime performs the following steps:

```text
1. Locate utils.my
2. Read file contents
3. Run lexer
4. Generate tokens
5. Parse AST
6. Execute module
7. Cache loaded module
8. Expose module functions
```

---

# ⚡ Module Caching

Modules are only loaded once per runtime session.

Example:

```python
import utils
import utils
import utils
```

The module executes only once.

This prevents:
- duplicate execution
- repeated parsing
- repeated AST generation
- recursive import loops

---

# 🔄 Circular Import Protection

MYTH Lang includes basic circular import protection.

Example problematic structure:

```text
a.my → imports b
b.my → imports a
```

The runtime detects already-loading modules and prevents infinite recursion.

---

# 🌍 Module Scope

Modules execute inside isolated scopes.

Variables created inside modules do not automatically overwrite variables in the importing file.

Example:

## config.my

```python
version = "1.0"
```

---

## main.my

```python
version = "2.0"

import config

print version
```

Output:

```text
2.0
```

---

# ⚙️ Exported Functions

Functions defined inside imported modules become callable after import.

Example:

## helpers.my

```python
function greet(name)

    print "Hello " + name

end
```

---

## main.my

```python
import helpers

greet("Jeremy")
```

Output:

```text
Hello Jeremy
```

---

# 📋 Multiple Functions

Modules may contain:
- many functions
- variables
- lists
- dictionaries
- constants
- helper systems

Example:

```python
function add(a, b)

    return a + b

end

function subtract(a, b)

    return a - b

end

PI = 3
```

---

# 🧩 Organizing Projects

Modules help structure larger projects.

Example project:

```text
project/
│
├── main.my
├── math_utils.my
├── player_system.my
├── inventory.my
└── ui.my
```

---

# 🧠 Recommended Module Practices

## Keep Modules Focused

Good:

```text
math_utils.my
string_utils.my
file_utils.my
```

Less ideal:

```text
everything.my
```

---

## Use Descriptive Names

Good:

```text
inventory_system.my
```

Avoid:

```text
stuff.my
```

---

## Separate Reusable Logic

Move reusable systems into modules instead of duplicating code.

---

# ⚠️ Function Call Rules

MYTH Lang requires parentheses for all function calls.

Correct:

```python
double(10)
```

Incorrect:

```python
double 10
```

---

# 📁 Module File Rules

Module files:
- must use `.my`
- must contain valid MYTH Lang syntax
- should avoid duplicate names

Valid:

```text
utils.my
math_tools.my
player_data.my
```

Invalid:

```text
utils.txt
```

---

# 🔍 Import Resolution

Current module lookup behavior:
- searches current script directory
- loads matching `.my` file
- caches successful imports

Example:

```python
import inventory
```

Loads:

```text
inventory.my
```

---

# ⚠️ Common Mistakes

## Missing `.my` File

Incorrect:

```python
import missing_module
```

when:

```text
missing_module.my
```

does not exist.

---

## Forgetting Parentheses

Incorrect:

```python
double 10
```

Correct:

```python
double(10)
```

---

## Circular Dependencies

Avoid:

```text
a.my imports b.my
b.my imports a.my
```

Even with protection, circular designs can become difficult to manage.

---

# 🧪 Example Multi-Module Project

## math_utils.my

```python
function add(a, b)

    return a + b

end
```

---

## greetings.my

```python
function greet(name)

    print "Hello " + name

end
```

---

## main.my

```python
import math_utils
import greetings

result = add(10, 20)

print result

greet("Jeremy")
```

Output:

```text
30
Hello Jeremy
```

---

# 🌳 Internal Runtime Architecture

The MYTH module system integrates directly with:
- lexer
- parser
- AST runtime
- runtime diagnostics
- traceback systems

Module loading includes:
- token generation
- AST construction
- runtime execution
- import caching
- scope management

---

# 🧠 Future Module System Plans

Planned future improvements include:
- package folders
- namespace support
- package manager integration
- relative imports
- dependency metadata
- remote package installation
- module versioning

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| Relative imports | Planned |
| Nested packages | Planned |
| Namespaces | Planned |
| Package manifests | Planned |
| Version pinning | Planned |
| Remote package registry | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Beginner Guide]]
- [[Language Specification]]
- [[Built-in Functions]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

The MYTH Lang module system is designed to keep projects:
- organized
- scalable
- readable
- reusable

As the language evolves, the module system will expand into a larger ecosystem supporting packages, plugins, and reusable community libraries.

<div align="center">

## Happy Coding.

</div>