<div align="center">

# 📁 File I/O

### *Reading, writing, and managing files in MYTH Lang*

<br>

[![File System](https://img.shields.io/badge/System-File%20I%2FO-8b5cf6?style=for-the-badge)](#)
[![Sandbox](https://img.shields.io/badge/Security-Sandboxed%20Access-22c55e?style=for-the-badge)](#)
[![Built--ins](https://img.shields.io/badge/Built--ins-Integrated%20Runtime-ec4899?style=for-the-badge)](#)

<br>

MYTH Lang includes built-in file handling functions for:
- reading files
- writing files
- appending text
- checking file existence
- deleting files

The file system is integrated directly into the runtime and designed to remain:
- simple
- beginner friendly
- secure
- easy to use

</div>

---

# 🌌 Overview

File I/O stands for:

```text
Input / Output
```

In MYTH Lang, file operations allow programs to:
- save data
- load text
- create logs
- store settings
- build save systems
- generate reports

All file operations are available through built-in runtime functions.

No imports required.

---

# 📖 Reading Files

Use:

```python
read_file(path)
```

to load a file as text.

---

## Example

```python
content = read_file("notes.txt")

print content
```

If `notes.txt` contains:

```text
Hello from MYTH Lang
```

Output:

```text
Hello from MYTH Lang
```

---

# ✍️ Writing Files

Use:

```python
write_file(path, content)
```

to create or overwrite a file.

---

## Example

```python
write_file("log.txt", "Program started")
```

This creates:

```text
log.txt
```

with the contents:

```text
Program started
```

---

# ➕ Appending Files

Use:

```python
append_file(path, content)
```

to add text to an existing file.

---

## Example

```python
append_file("log.txt", "\nSecond line")
```

Result:

```text
Program started
Second line
```

---

# 🔍 Checking File Existence

Use:

```python
file_exists(path)
```

to check if a file exists.

---

## Example

```python
if file_exists("save.txt") then

    print "Save file found"

end
```

---

# ❌ Deleting Files

Use:

```python
delete_file(path)
```

to remove a file.

---

## Example

```python
delete_file("temp.txt")
```

---

# 📂 Example Save System

```python
score = 100

write_file("save.txt", to_str(score))
```

---

# 📂 Example Load System

```python
if file_exists("save.txt") then

    score = read_file("save.txt")

    print score

end
```

---

# 🧠 File Paths

MYTH Lang currently uses relative file paths.

Example:

```python
read_file("notes.txt")
```

This reads files relative to:
- the current project
- the current script location

---

# 🔒 File Sandbox

MYTH Lang includes a sandboxed file system.

The sandbox prevents:
- unsafe filesystem access
- directory traversal
- reading outside project scope

---

# 🚫 Blocked Paths

The following example should be blocked:

```python
read_file("../../system/passwords.txt")
```

Possible runtime error:

```text
Access denied by sandbox
```

---

# 🛡️ Why Sandboxing Exists

Sandboxing helps protect:
- the operating system
- user files
- project safety
- runtime security

This is especially important for:
- beginner users
- downloaded scripts
- shared projects

---

# 🧪 Example Logging System

```python
write_file("app.log", "Program started\n")

append_file("app.log", "Loading assets...\n")

append_file("app.log", "Program finished\n")
```

---

# 📋 Example Configuration File

## settings.txt

```text
volume=80
fullscreen=true
```

---

## Reading Settings

```python
settings = read_file("settings.txt")

print settings
```

---

# 🧠 Combining File I/O with Functions

```python
function save_score(score)

    write_file("score.txt", to_str(score))

end

save_score(500)
```

---

# 📦 Combining File I/O with Lists

```python
scores = [10, 20, 30]

write_file("scores.txt", to_str(scores))
```

---

# 📁 Runtime Integration

The file system integrates directly with:
- runtime diagnostics
- sandbox protection
- module loading
- debugger systems

This allows:
- safe runtime execution
- detailed file error reporting
- IDE integration

---

# ⚠️ Common File Errors

| Error | Cause |
|---|---|
| File not found | File does not exist |
| Access denied | Sandbox blocked access |
| Invalid path | Malformed path |
| Empty file | File contains no data |

---

# 📖 Example Runtime Error

```python
content = read_file("missing.txt")
```

Possible output:

```text
RUNTIME ERROR:
File not found: missing.txt
```

---

# ⚠️ Common Beginner Mistakes

## Reading Missing Files

Incorrect:

```python
content = read_file("save.txt")
```

when the file does not exist.

Better approach:

```python
if file_exists("save.txt") then

    content = read_file("save.txt")

end
```

---

## Forgetting `to_str()`

Incorrect:

```python
write_file("score.txt", 100)
```

Better:

```python
write_file("score.txt", to_str(100))
```

---

## Unsafe Paths

Incorrect:

```python
read_file("../../secret.txt")
```

The sandbox will block this.

---

# 🧠 Recommended Practices

## Keep Save Files Organized

Example:

```text
saves/
logs/
data/
configs/
```

---

## Use Descriptive Names

Good:

```text
player_save.txt
settings.txt
runtime.log
```

Avoid:

```text
a.txt
stuff.txt
```

---

## Validate Files Before Reading

Use:

```python
file_exists(path)
```

before loading important files.

---

# 🌳 Internal Runtime Flow

File operations follow this flow:

```text
Script
    ↓
Built-in Function
    ↓
Sandbox Validation
    ↓
Filesystem Access
    ↓
Runtime Result
```

---

# 🧠 Future File System Plans

Planned future improvements include:
- JSON support
- binary file support
- directory listing
- folder creation
- save-game helpers
- async file operations
- project workspace APIs

---

# 📏 Current Limitations

| Feature | Status |
|---|---|
| JSON parser | Planned |
| Binary file support | Planned |
| Folder creation | Planned |
| Directory listing | Planned |
| Async I/O | Planned |

---

# 🗺️ Related Pages

Continue reading:
- [[Language Basics]]
- [[Built-in Functions]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

The MYTH Lang file system is designed to provide:
- simple APIs
- safe runtime behavior
- beginner-friendly workflows
- useful scripting utilities

As the language evolves, the file system will expand into a larger runtime storage and project-management ecosystem.

<div align="center">

## Happy Coding.

</div>