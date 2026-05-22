<div align="center">

# 🌱 Beginner Guide

### *Your first steps into the MYTH Lang ecosystem*

<br>

[![Beginner Friendly](https://img.shields.io/badge/Level-Beginner%20Friendly-22c55e?style=for-the-badge)](#)
[![Syntax](https://img.shields.io/badge/Syntax-Simple%20%26%20Readable-8b5cf6?style=for-the-badge)](#)
[![Extension](https://img.shields.io/badge/File%20Extension-.my-f59e0b?style=for-the-badge)](#)

<br>

Welcome to MYTH Lang — a retro-futuristic scripting language designed to be approachable, creative, and fun to use.

This guide will walk you through:
- creating your first program
- variables and data
- control flow
- loops
- functions
- classes & objects
- collections
- modules
- file I/O

No previous experience with MYTH Lang is required.

</div>

---

# 🚀 Running Your First Program

Create a file called:

```text
hello.my
```

Add the following code:

```python
print "Hello, World!"
```

Run it from the command line:

```bash
python main.py hello.my
```

Or press:

```text
F5
```

inside the MYTH IDE.

Expected output:

```text
Hello, World!
```

---

# 📦 Variables

Variables store data.

```python
name = "Jeremy"
score = 100
online = true

print name
print score
print online
```

Output:

```text
Jeremy
100
True
```

---

# 🔤 Strings

Strings are wrapped in quotation marks.

```python
message = "Welcome to MYTH Lang"

print message
```

You can combine strings using `+`.

```python
name = "Jeremy"

print "Hello " + name
```

Output:

```text
Hello Jeremy
```

---

# 🔢 Numbers

MYTH Lang supports integer numbers.

```python
x = 10
y = 20

print x + y
print y - x
print x * 2
```

Output:

```text
30
10
20
```

---

# 🔀 Conditionals

Use `if`, `else`, and `end` to control logic flow.

```python
hp = 50

if hp > 75 then

    print "Healthy"

else

    print "Needs healing"

end
```

Output:

```text
Needs healing
```

---

# 🧠 Boolean Logic

MYTH Lang supports:
- `and`
- `or`
- `not`

Example:

```python
x = 10
y = 20

if x < y and y > 5 then

    print "Condition passed"

end
```

---

# 🔁 Loops

## While Loop

```python
count = 1

while count <= 5

    print count

    count = count + 1

end
```

---

## For Loop

```python
for i = 1 to 5

    print i

end
```

---

## Foreach Loop

```python
players = ["Alice", "Bob", "Charlie"]

foreach player in players

    print player

end
```

---

# ⚙️ Functions

Functions let you organize reusable logic.

## Creating a Function

```python
function greet(name)

    print "Hello " + name

end
```

## Calling a Function

```python
greet("Jeremy")
```

Output:

```text
Hello Jeremy
```

---

# ↩️ Returning Values

Functions can return data using `return`.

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

# 🧩 Classes & Objects

MYTH Lang supports object-oriented programming using:
- classes
- methods
- constructors
- properties
- object instances

---

## Creating a Class

```python
class Player

    init name hp

        this.name = name
        this.hp = hp
        this.alive = true

    end

end
```

This creates a reusable object blueprint.

---

## Creating an Object

Create an object instance by calling the class:

```python
p = Player("Jeremy", 100)
```

---

## Accessing Properties

Properties use dot syntax.

```python
print p.name

print p.hp
```

Output:

```text
Jeremy
100
```

---

## Methods

Methods define object behavior.

```python
class Player

    method greet()

        print "Welcome " + this.name

    end

end
```

Call methods using dot syntax:

```python
p.greet()
```

---

## Modifying Objects

Objects are mutable.

```python
p.hp = p.hp - 25

print p.hp
```

Output:

```text
75
```

---

## Complete Example

```python
class Player

    init name hp

        this.name = name
        this.hp = hp
        this.alive = true

    end

    method take_damage amount

        this.hp = this.hp - amount

        if this.hp < 1 then
            this.alive = false
        end

    end

    method get_status()

        return this.name + " HP:" + to_str(this.hp)

    end

end

p = Player("Jeremy", 100)

p.take_damage(30)

print p.get_status()
```

Output:

```text
Jeremy HP:70
```

---

# 📋 Lists

Lists store ordered collections of values.

```python
scores = [10, 50, 25]

print scores
```

---

## List Functions

```python
scores = [42, 7, 99]

print first(scores)
print last(scores)
print sort(scores)
```

Output:

```text
42
99
[7, 42, 99]
```

---

# 🗂️ Dictionaries

Dictionaries store key/value pairs.

```python
player = {
    "name": "Knight",
    "hp": 100,
    "mana": 50
}
```

Access dictionary information:

```python
print keys(player)
print values(player)
```

Check if a key exists:

```python
print exists(player, "hp")
```

---

# 🔄 Type Conversion

Convert values between types.

```python
number = to_int("50")

text = to_str(123)

flag = to_bool(1)

print number
print text
print flag
```

---

# 📁 File I/O

MYTH Lang includes built-in file functions.

## Writing a File

```python
write_file("notes.txt", "Hello from MYTH")
```

---

## Reading a File

```python
content = read_file("notes.txt")

print content
```

---

## Appending to a File

```python
append_file("notes.txt", "\nAnother line")
```

---

# 📦 Modules

Split code across multiple files.

## utils.my

```python
function double(n)

    return n + n

end
```

---

## main.my

```python
import utils

result = double(21)

print result
```

Output:

```text
42
```

---

# 🧰 Useful Built-in Functions

| Function | Description |
|---|---|
| `length(x)` | Get length of string/list/dictionary |
| `upper(s)` | Convert string to uppercase |
| `lower(s)` | Convert string to lowercase |
| `random(a, b)` | Random integer between values |
| `sort(list)` | Return sorted list |
| `keys(dict)` | Return dictionary keys |
| `values(dict)` | Return dictionary values |
| `type_of(x)` | Return type name |

---

# 🖥️ Using the MYTH IDE

The MYTH IDE includes:

- Syntax highlighting
- Live analysis
- Token viewer
- AST viewer
- Breakpoints
- Debugger
- Autocomplete
- Themes
- Built-in terminal

Common shortcuts:

| Action | Shortcut |
|---|---|
| Run Program | `F5` |
| Debug Program | `F7` |
| Stop Program | `F6` |
| Jump to Line | `Ctrl + G` |
| Autocomplete | `Ctrl + Space` |

---

# ⚠️ Common Beginner Mistakes

## Missing `end`

Incorrect:

```python
if x > 5 then

    print "Hello"
```

Correct:

```python
if x > 5 then

    print "Hello"

end
```

---

## Forgetting Parentheses in Function Calls

Incorrect:

```python
greet "Jeremy"
```

Correct:

```python
greet("Jeremy")
```

---

## Using Undefined Variables

Incorrect:

```python
print score
```

when `score` was never created.

Always define variables first:

```python
score = 100

print score
```

---

# 🗺️ Next Steps

Now that you understand the basics, continue with:

- [[Language Specification]]
- [[Built-in Functions]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

MYTH Lang is designed to make programming:
- approachable
- expressive
- experimental
- creative

Take your time exploring the language and experimenting with ideas.

The best way to learn is by building things.

<div align="center">

## Happy Coding.

</div>