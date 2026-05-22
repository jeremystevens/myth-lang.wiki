<div align="center">

# 🧰 Built-in Functions

### *The MYTH Lang Standard Library Reference*

<br>

[![Built-ins](https://img.shields.io/badge/Built--ins-40%2B%20Functions-8b5cf6?style=for-the-badge)](#)
[![Runtime](https://img.shields.io/badge/Runtime-Integrated%20Standard%20Library-ec4899?style=for-the-badge)](#)
[![No Imports](https://img.shields.io/badge/Usage-No%20Import%20Required-22c55e?style=for-the-badge)](#)

<br>

MYTH Lang includes a built-in standard library containing functions for:

- strings
- math
- lists
- dictionaries
- type conversion
- file I/O

All built-in functions are automatically available in every `.my` file.

No imports required.

</div>

---

# 🌌 Overview

Built-in functions are globally accessible helper functions integrated directly into the MYTH Lang runtime.

Example:

```python
print upper("hello")
```

Output:

```text
HELLO
```

---

# 🔤 String Functions

Functions for manipulating text and strings.

---

## `upper(s)`

Convert a string to uppercase.

```python
print upper("hello")
```

Output:

```text
HELLO
```

---

## `lower(s)`

Convert a string to lowercase.

```python
print lower("HELLO")
```

Output:

```text
hello
```

---

## `length(x)`

Return the length of:
- strings
- lists
- dictionaries

```python
print length("Jeremy")
```

Output:

```text
6
```

---

## `trim(s)`

Remove leading and trailing whitespace.

```python
print trim("   hello   ")
```

Output:

```text
hello
```

---

## `replace(s, old, new)`

Replace text inside a string.

```python
print replace("Hello Jeremy", "Jeremy", "World")
```

Output:

```text
Hello World
```

---

## `split(s, delimiter)`

Split a string into a list.

```python
items = split("a,b,c", ",")

print items
```

Output:

```text
["a", "b", "c"]
```

---

## `contains(s, sub)`

Check if a string contains another string.

```python
print contains("hello", "ell")
```

Output:

```text
True
```

---

## `starts_with(s, prefix)`

Check if a string starts with text.

```python
print starts_with("hello", "he")
```

Output:

```text
True
```

---

## `ends_with(s, suffix)`

Check if a string ends with text.

```python
print ends_with("hello", "lo")
```

Output:

```text
True
```

---

## `repeat_str(s, n)`

Repeat a string multiple times.

```python
print repeat_str("ha", 3)
```

Output:

```text
hahaha
```

---

## `reverse(s)`

Reverse a string.

```python
print reverse("hello")
```

Output:

```text
olleh
```

---

# 🔢 Math Functions

Functions for mathematical operations.

---

## `abs(n)`

Return absolute value.

```python
print abs(-10)
```

Output:

```text
10
```

---

## `max(a, b)`

Return the larger number.

```python
print max(10, 20)
```

Output:

```text
20
```

---

## `min(a, b)`

Return the smaller number.

```python
print min(10, 20)
```

Output:

```text
10
```

---

## `pow(base, exp)`

Raise a number to a power.

```python
print pow(2, 3)
```

Output:

```text
8
```

---

## `sqrt(n)`

Return square root.

```python
print sqrt(81)
```

Output:

```text
9
```

---

## `floor(n)`

Round downward.

```python
print floor(4.9)
```

Output:

```text
4
```

---

## `ceil(n)`

Round upward.

```python
print ceil(4.1)
```

Output:

```text
5
```

---

## `clamp(val, low, high)`

Restrict a value within a range.

```python
print clamp(150, 0, 100)
```

Output:

```text
100
```

---

## `random(a, b)`

Generate a random integer.

```python
print random(1, 6)
```

Possible output:

```text
4
```

---

# 📋 List Functions

Functions for working with lists.

---

## `append(list, item)`

Add an item to a list.

```python
scores = [10, 20]

scores = append(scores, 30)

print scores
```

Output:

```text
[10, 20, 30]
```

---

## `remove(list, item)`

Remove an item from a list.

```python
scores = remove(scores, 20)
```

---

## `first(list)`

Return first element.

```python
print first(scores)
```

---

## `last(list)`

Return last element.

```python
print last(scores)
```

---

## `sort(list)`

Return sorted list.

```python
print sort([5, 1, 9])
```

Output:

```text
[1, 5, 9]
```

---

## `reverse_list(list)`

Reverse a list.

```python
print reverse_list([1, 2, 3])
```

Output:

```text
[3, 2, 1]
```

---

## `slice(list, start, end)`

Return a portion of a list.

```python
print slice([1,2,3,4,5], 1, 3)
```

Output:

```text
[2, 3]
```

---

## `contains_item(list, value)`

Check if item exists in list.

```python
print contains_item([1,2,3], 2)
```

Output:

```text
True
```

---

## `index_of(list, value)`

Return item index.

```python
print index_of([5,10,15], 10)
```

Output:

```text
1
```

---

## `flatten(list)`

Flatten nested lists one level.

```python
print flatten([[1,2],[3,4]])
```

Output:

```text
[1,2,3,4]
```

---

# 🗂️ Dictionary Functions

Functions for dictionaries.

---

## `keys(dict)`

Return dictionary keys.

```python
player = {
    "name": "Knight",
    "hp": 100
}

print keys(player)
```

---

## `values(dict)`

Return dictionary values.

```python
print values(player)
```

---

## `exists(dict, key)`

Check if key exists.

```python
print exists(player, "hp")
```

Output:

```text
True
```

---

## `get(dict, key, default)`

Get value safely.

```python
print get(player, "mana", 0)
```

Output:

```text
0
```

---

## `delete(dict, key)`

Remove a key.

```python
player = delete(player, "hp")
```

---

## `merge(a, b)`

Merge dictionaries.

```python
a = {"x": 1}
b = {"y": 2}

print merge(a, b)
```

Output:

```text
{"x":1,"y":2}
```

---

# 🔄 Type Conversion Functions

Functions for converting data types.

---

## `to_int(v)`

Convert value to integer.

```python
print to_int("50")
```

Output:

```text
50
```

---

## `to_str(v)`

Convert value to string.

```python
print to_str(123)
```

Output:

```text
123
```

---

## `to_bool(v)`

Convert value to boolean.

```python
print to_bool(1)
```

Output:

```text
True
```

---

## `type_of(v)`

Return type name.

```python
print type_of([1,2,3])
```

Output:

```text
LIST
```

---

# 📁 File I/O Functions

Functions for filesystem access.

---

## `read_file(path)`

Read file contents.

```python
text = read_file("notes.txt")

print text
```

---

## `write_file(path, content)`

Write file contents.

```python
write_file("log.txt", "Hello")
```

---

## `append_file(path, content)`

Append text to a file.

```python
append_file("log.txt", "\nAnother line")
```

---

## `file_exists(path)`

Check if file exists.

```python
print file_exists("log.txt")
```

Output:

```text
True
```

---

## `delete_file(path)`

Delete a file.

```python
delete_file("log.txt")
```

---

# 🔒 File Sandbox

MYTH Lang restricts file access to the current script directory.

Blocked example:

```python
read_file("../../system/passwords.txt")
```

This helps prevent unsafe filesystem access.

---

# ⚠️ Common Mistakes

## Forgetting Parentheses

Incorrect:

```python
upper "hello"
```

Correct:

```python
upper("hello")
```

---

## Ignoring Return Values

Incorrect:

```python
append(scores, 50)
```

Correct:

```python
scores = append(scores, 50)
```

Some functions return modified data instead of mutating in-place.

---

## Invalid Type Usage

Incorrect:

```python
print upper(100)
```

Always provide correct types to functions.

---

# 🧠 Built-in Function Categories

| Category | Function Count |
|---|---|
| String Functions | 11 |
| Math Functions | 9 |
| List Functions | 10 |
| Dictionary Functions | 6 |
| Type Conversion | 4 |
| File I/O | 5 |

---

# 🗺️ Related Pages

Continue reading:
- [[Beginner Guide]]
- [[Language Specification]]
- [[Module System]]
- [[Error System]]
- [[IDE Overview]]

---

# 🌌 Final Notes

The MYTH Lang standard library is designed to provide:
- simple syntax
- fast scripting workflows
- practical utility
- readable code
- minimal boilerplate

Additional built-in functions and runtime systems will continue expanding as the language evolves.

<div align="center">

## Happy Coding.

</div>