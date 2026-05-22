<div align="center">

# ⚙️ Installation

### *Setting up the MYTH Lang runtime and IDE*

<br>

[![Platform](https://img.shields.io/badge/Platform-Windows%20Focused-8b5cf6?style=for-the-badge)](#)
[![Python](https://img.shields.io/badge/Python-3.11%2B-ec4899?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Setup-Simple%20Installation-22c55e?style=for-the-badge)](#)

<br>

This guide explains how to install and run:
- the MYTH Lang runtime
- the MYTH IDE
- example `.my` programs

The setup process is lightweight and beginner-friendly.

</div>

---

# 🌌 Requirements

MYTH Lang currently requires:

| Requirement | Version |
|---|---|
| Python | 3.11 or newer |
| Operating System | Windows 10/11 recommended |
| Disk Space | Minimal |
| Additional Compilers | Not required |

---

# 🐍 Installing Python

If Python is not already installed:

Visit:

```text
https://www.python.org/downloads/
```

Download:
- Python 3.11+
- or newer

---

# ⚠️ Important During Installation

Enable:

```text
Add Python to PATH
```

before clicking Install.

This allows:

```bash
python
```

to work from the command line.

---

# 🔍 Verify Python Installation

Open:

```text
Command Prompt
```

or:

```text
PowerShell
```

Run:

```bash
python --version
```

Expected output:

```text
Python 3.11.x
```

---

# 📥 Downloading MYTH Lang

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/myth-lang.git
```

Or download the ZIP directly from GitHub.

---

# 📂 Project Structure

After downloading, the project should look similar to:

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
│
└── docs/
```

---

# ▶️ Running the MYTH IDE

Open a terminal inside the project folder.

Run:

```bash
python ide.py
```

The MYTH IDE window should appear.

---

# ▶️ Running MYTH Programs

Programs can also be executed directly from the runtime.

Example:

```bash
python main.py examples/hello.my
```

Expected output:

```text
Hello, World!
```

---

# 📄 Creating Your First Program

Create a file called:

```text
hello.my
```

Add:

```python
print "Hello, World!"
```

Run:

```bash
python main.py hello.my
```

---

# 🖥️ Running Programs Inside the IDE

Inside the IDE:

1. Open a `.my` file
2. Press:

```text
F5
```

OR click:

```text
Run
```

The output will appear in the integrated console.

---

# 📂 Example Programs

The `examples/` folder contains sample programs demonstrating:
- variables
- functions
- loops
- lists
- dictionaries
- modules
- file I/O
- boolean expressions
- parser diagnostics

Example files:

```text
hello.my
function_test.my
while_test.my
dictionary_test.my
module_test.my
```

---

# 🧠 Recommended Workflow

Recommended development flow:

```text
1. Open IDE
2. Write code
3. Press F5
4. Read output
5. Experiment
```

MYTH Lang is designed for:
- rapid iteration
- experimentation
- fast scripting workflows

---

# 📦 Installing Git (Optional)

Git is recommended for:
- updating MYTH Lang
- contributing
- version control
- wiki editing

Download:

```text
https://git-scm.com/downloads
```

Verify installation:

```bash
git --version
```

---

# 🔄 Updating MYTH Lang

If using Git:

```bash
git pull
```

This downloads the latest updates.

---

# 🧩 Installing IDE Dependencies

Current MYTH IDE dependencies may include:

```text
tkinter
ttkbootstrap
```

Most Python installations already include `tkinter`.

Install additional packages:

```bash
pip install ttkbootstrap
```

---

# ⚠️ Common Installation Problems

## Python Not Found

Error:

```text
python is not recognized
```

Cause:
- Python not added to PATH

Fix:
- reinstall Python
- enable "Add Python to PATH"

---

## Missing Modules

Error:

```text
ModuleNotFoundError
```

Fix:

```bash
pip install package_name
```

---

## Wrong Python Version

Verify version:

```bash
python --version
```

MYTH Lang recommends:
- Python 3.11+

---

# 🖥️ Recommended VS Code Setup (Optional)

Although the MYTH IDE is recommended, some users may also use:
- VS Code
- Sublime Text
- Notepad++

Recommended VS Code extensions:
- Python
- Dark themes
- Bracket pair colorizers

---

# 🌳 Runtime Architecture

The runtime pipeline:

```text
Source Code
    ↓
Lexer
    ↓
Parser
    ↓
AST
    ↓
Interpreter
    ↓
Runtime Output
```

The IDE integrates directly with this pipeline.

---

# 🧪 Testing the Installation

Run:

```bash
python main.py examples/hello.my
```

If successful, your installation is working correctly.

---

# 🗺️ Next Steps

Continue reading:
- [[Beginner Guide]]
- [[Language Specification]]
- [[Built-in Functions]]
- [[Module System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

MYTH Lang is designed to be:
- lightweight
- approachable
- easy to install
- beginner friendly
- experimentation focused

As the ecosystem evolves, installation and packaging systems will continue improving.

<div align="center">

## Welcome to the MYTH ecosystem.

</div>