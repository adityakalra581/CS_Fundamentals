# Class 12 Computer Science (083) — Chapter-wise Notes
### (Structured to match the 14-chapter layout of the Sumita Arora 2026 edition)

---

## Chapter 1: Python Revision Tour — I

**Tokens in Python** — the smallest individual units of a program.
- **Keywords**: reserved words with special meaning (`if`, `else`, `while`, `def`, `True`, `None`, etc.) — cannot be used as variable names.
- **Identifiers**: names given to variables, functions, classes. Rules: must start with a letter or underscore, can contain letters/digits/underscore, case-sensitive, cannot be a keyword.
- **Literals**: fixed values written directly in code (numbers, strings, `True`/`False`, `None`).
- **Operators**: symbols that perform operations (`+`, `-`, `==`, `and`, etc.)
- **Punctuators**: symbols like `()`, `{}`, `[]`, `:`, `,` that structure code.

**Variables and Assignment**
- Python is **dynamically typed** — you don't declare a type; it's inferred from the value assigned, and can change if reassigned.
```python
x = 10        # x is int
x = "hello"   # now x is str — perfectly legal in Python
```
- **Multiple assignment** in one line:
```python
a, b, c = 1, 2, 3
x = y = z = 0      # all three assigned the same value
```

**Data Types**
- `int`, `float`, `complex`, `bool`, `str`, and container types (`list`, `tuple`, `dict`, `set`) — covered in depth in Chapter 2.

**Mutable vs Immutable**
- **Immutable** (cannot be changed after creation): `int`, `float`, `str`, `tuple`, `bool`.
- **Mutable** (can be changed in place): `list`, `dict`, `set`.
- This matters most when passing these to functions (see Chapter 3) — mutable objects can be changed by a function; immutable ones can't be changed in place.

**Expressions and Operators**
- Arithmetic: `+ - * / // % **` (`//` is floor division, `**` is exponentiation)
- Relational: `== != > < >= <=` (return `True`/`False`)
- Logical: `and`, `or`, `not`
- **Type casting**: explicit conversion using `int()`, `float()`, `str()`, etc.
```python
a = int("25")       # string to int
b = float(10)        # int to float
c = str(3.14)         # float to string
```
- **Math library functions** (`import math`): `math.sqrt()`, `math.ceil()`, `math.floor()`, `math.pow()`.

**Conditional Statements**
```python
if marks >= 90:
    print("A1")
elif marks >= 80:
    print("A2")
else:
    print("Needs improvement")
```
- **Nested if**: an `if` inside another `if` — used when a second condition only matters if the first is true.

**Looping Statements**
- **`for` loop**: iterates over a sequence (string, list, range, etc.) — used when the number of iterations is known/finite.
```python
for i in range(1, 6):
    print(i)
```
- **`while` loop**: repeats as long as a condition is true — used when the number of iterations is not known in advance.
```python
i = 1
while i <= 5:
    print(i)
    i += 1
```

**Jump Statements**
- `break` — exits the loop immediately.
- `continue` — skips the rest of the current iteration, moves to the next.

**Loop else & Nested Loops**
- A loop's `else` block runs only if the loop completes WITHOUT hitting a `break` — a feature unique to Python, worth highlighting since it surprises most students.
```python
for i in range(5):
    if i == 10:
        break
else:
    print("Loop completed without break")   # this WILL print here
```
- **Nested loops**: a loop inside another loop — common in pattern-printing and matrix-style problems.

---

## Chapter 2: Python Revision Tour — II

**Strings**
- Immutable — once created, individual characters cannot be reassigned (`s[0] = 'x'` raises an error).
- **Traversal**: iterate character by character using a `for` loop or indexing.
- **String Slicing**: `s[start:stop:step]` extracts a substring.
```python
s = "Aditya"
print(s[0:3])     # Adi
print(s[::-1])     # atyidA (reversed)
```
- **String operators**: `+` (concatenation), `*` (repetition), `in`/`not in` (membership).
- **String functions**: `len()`, `upper()`, `lower()`, `find()`, `replace()`, `split()`, `strip()`, `join()`.

**Lists**
- Ordered, **mutable** collection, can hold mixed data types.
```python
marks = [90, 85, 78]
marks.append(95)       # add element
marks[0] = 100          # modify element — allowed, unlike strings
marks.remove(78)        # remove by value
```
- **List vs String**: both support slicing/indexing, but lists are mutable, strings are not.
- **Making a true copy of a list**: `new_list = old_list.copy()` or `new_list = old_list[:]` — using `new_list = old_list` only copies the reference, not the data (a common exam trap).
- **List functions**: `len()`, `sort()`, `append()`, `insert()`, `pop()`, `extend()`, `index()`.

**Tuples**
- Ordered, **immutable** collection — once created, cannot be modified.
```python
point = (3, 4)
# point[0] = 5   # this would raise an error
```
- **Tuple vs List**: tuples are immutable and generally faster; lists are mutable and more flexible. Use tuples for fixed data that shouldn't change (e.g., coordinates, RGB values).
- **Tuple functions**: `len()`, `count()`, `index()`.

**Dictionaries**
- Unordered (conceptually; insertion order preserved since Python 3.7) collection of **key-value pairs**. Keys must be unique and immutable (string, int, tuple); values can be anything.
```python
student = {"name": "Aditya", "marks": 90}
print(student["name"])       # access by key
student["grade"] = "A"        # add new key-value pair
```
- **Characteristics**: fast lookup by key, no duplicate keys allowed, mutable.
- **Dictionary functions**: `keys()`, `values()`, `items()`, `get()`, `update()`, `pop()`.

**Sorting Techniques**
- **Bubble Sort**: repeatedly compares and swaps adjacent elements — see trace example in SQL/data-structures revision notes.
- **Insertion Sort**: builds the sorted list one element at a time, inserting each new element into its correct position among the already-sorted elements.
```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j+1] = arr[j]
            j -= 1
        arr[j+1] = key
    return arr

print(insertion_sort([5, 2, 9, 1, 5]))
```
**Bubble vs Insertion — the comparison exam question**: Bubble sort repeatedly swaps adjacent out-of-order pairs across full passes; insertion sort grows a sorted section by inserting each element into its correct place — insertion sort is generally more efficient on nearly-sorted data.

---

## Chapter 3: Working with Functions

**Why functions?** Avoid code repetition, improve readability, enable modular/reusable design.

**Python function types**
- **Built-in functions**: `print()`, `len()`, `type()` — provided by Python itself.
- **User-defined functions**: created using `def`.
- **Library/module functions**: from imported modules (covered in Chapter 4).

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Aditya")   # calling/invoking the function
```

**Arguments and Parameters**
- **Parameter**: the variable listed in the function definition.
- **Argument**: the actual value passed when calling the function.

**Types of arguments**
- **Positional/Required**: matched to parameters by position/order.
- **Default**: parameter has a pre-set value, used if no argument is passed for it.
- **Keyword/Named**: argument passed using `parameter_name=value`, order doesn't matter.
```python
def student(name, marks=50):       # marks has a default value
    print(name, marks)

student("Rahul")                    # uses default marks=50
student("Aditya", 90)                # positional
student(name="Priya", marks=85)      # keyword
student(marks=95, name="Rahul")      # keyword, order doesn't matter
```

**Returning values**
- `return` sends a value back to the caller; a function without `return` implicitly returns `None`.
- A function can **return multiple values** as a tuple:
```python
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 7, 1, 9])
```

**Scope of Variables**
- **Local scope**: variable defined inside a function, accessible only within it.
- **Global scope**: variable defined outside any function, accessible everywhere (read access by default inside functions; needs the `global` keyword to modify it from within a function).
```python
x = 10  # global

def show():
    x = 20   # this creates a NEW local x, doesn't affect the global one
    print(x)  # 20

show()
print(x)  # still 10
```
- **Name resolution**: Python looks up a name using the LEGB rule — Local → Enclosing → Global → Built-in.

**Mutable/Immutable properties in function calls**
- Passing a **mutable** object (like a list) to a function allows the function to modify the original object's contents.
- Passing an **immutable** object (like an int or string) means the function works on a copy — the original stays unchanged outside the function.
```python
def modify_list(lst):
    lst.append(100)   # modifies the ORIGINAL list

def modify_num(n):
    n += 10            # does NOT affect the original variable

my_list = [1, 2, 3]
modify_list(my_list)
print(my_list)   # [1, 2, 3, 100] — changed!

num = 5
modify_num(num)
print(num)   # still 5 — unchanged
```
This is one of the most important and most-tested conceptual points in this chapter — worth a dedicated session.

---

## Chapter 4: Using Functions Defined in Modules

**Library vs Module**
- A **module** is a single `.py` file containing reusable functions/variables.
- A **library** is a collection of related modules.

**Importing modules**
```python
import math                    # import entire module
print(math.sqrt(16))

from math import sqrt, pi      # import specific objects
print(sqrt(16), pi)

import math as m               # import with an alias
print(m.sqrt(16))
```

**Commonly used standard modules for board exams**

*`random` module* — generates random numbers.
```python
import random
print(random.random())          # random float between 0 and 1
print(random.randint(1, 10))    # random integer between 1 and 10 (inclusive)
print(random.choice([1,2,3]))   # randomly picks one element from a sequence
```

*`string` module* — provides string constants.
```python
import string
print(string.ascii_lowercase)   # 'abcdefghijklmnopqrstuvwxyz'
print(string.digits)             # '0123456789'
```

*`statistics` module* — statistical calculations.
```python
import statistics
data = [10, 20, 30, 40]
print(statistics.mean(data))     # average
print(statistics.median(data))   # middle value
```

**Exam tip**: Students often get confused on `import X` vs `from X import Y` — with the first, you must prefix every call with `X.`; with the second, you call the function directly without a prefix.

---

## Chapter 5: Exception Handling

**What is an exception?** A runtime error that disrupts normal program flow (distinct from a syntax error, which prevents the program from running at all).

**try-except-else-finally**
```python
try:
    a = int(input("Enter numerator: "))
    b = int(input("Enter denominator: "))
    result = a / b
except ZeroDivisionError:
    print("Cannot divide by zero!")
except ValueError:
    print("Please enter valid integers.")
else:
    print("Result:", result)          # runs only if no exception
finally:
    print("Execution complete.")       # always runs
```

**Common built-in exceptions**
| Exception | Cause |
|---|---|
| `ZeroDivisionError` | Division by zero |
| `ValueError` | Invalid value for an operation |
| `TypeError` | Operation on incompatible types |
| `IndexError` | List/string index out of range |
| `KeyError` | Dictionary key doesn't exist |
| `FileNotFoundError` | File doesn't exist when opening in read mode |

**Handling multiple errors**
```python
try:
    x = int(input("Enter a number: "))
    y = 10 / x
except (ValueError, ZeroDivisionError) as e:
    print("Error occurred:", e)
```

**raise** — manually triggers an exception, often for custom validation.
```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age
```

**Exam trap**: order of `except` blocks matters — a general exception class placed before a specific one makes the specific block unreachable.

---

## Chapter 6: File Handling

**Why files?** Variables lose their values when a program ends. Files store data permanently on disk so it can be reused later.

**Types of data files**
| | Text file | Binary file | CSV file |
|---|---|---|---|
| Stores | Characters (readable) | Raw bytes (not readable) | Rows of values separated by commas |
| Line ending | EOL character `\n` ends each line | No EOL translation | Each row is one line |
| Open with mode | `'r'`, `'w'`, `'a'` | `'rb'`, `'wb'`, `'ab'` | text mode, with `newline=""` |
| Module used | none | `pickle` | `csv` |
| Typical use | Notes, logs, stories | Python objects (lists, dicts, records) | Spreadsheet-style data |

---

### Opening and closing a file

```python
f = open("data.txt", "r")      # open(filename, mode) returns a file object
# ... work with the file ...
f.close()                       # releases the file; also flushes buffered data
```
- The path can be relative (`"data.txt"`) or absolute (`r"C:\files\data.txt"`; the `r` prefix stops `\` being treated as an escape character).
- Useful attributes: `f.name`, `f.mode`, `f.closed` (True after closing).
- **`with` statement (preferred)**: closes the file automatically, even if an error occurs.
```python
with open("data.txt", "r") as f:
    content = f.read()
# file is closed here, no f.close() needed
```

**File modes**
| Mode | Meaning | If file is missing | Pointer starts at |
|---|---|---|---|
| `'r'` | Read only (default) | `FileNotFoundError` | Beginning |
| `'w'` | Write; **erases existing content** | Creates the file | Beginning |
| `'a'` | Append; keeps existing content | Creates the file | End |
| `'r+'` | Read and write | `FileNotFoundError` | Beginning |
| `'w+'` | Write and read; erases content | Creates the file | Beginning |
| `'a+'` | Append and read | Creates the file | End |

Add `b` for binary files: `'rb'`, `'wb'`, `'ab'`, `'rb+'`, `'wb+'`, `'ab+'`.

Handling a missing file:
```python
try:
    f = open("missing.txt", "r")
except FileNotFoundError:
    print("File does not exist")
```

---

### Working with text files

**Reading**
| Method | What it does |
|---|---|
| `read()` | Reads the entire file as one string |
| `read(n)` | Reads the next `n` characters |
| `readline()` | Reads one line (including `\n`); returns `''` at end of file |
| `readlines()` | Reads all lines into a list of strings |

```python
with open("story.txt", "r") as f:
    first = f.readline()          # first line
    rest = f.readlines()          # remaining lines as a list

with open("story.txt", "r") as f:
    for line in f:                # most memory-friendly way to read line by line
        print(line.strip())        # strip() removes the \n and surrounding spaces
```
- `strip()`, `lstrip()`, `rstrip()` are used to remove whitespace/newlines from what was read.
- `split()` breaks a line into words.

**Writing**
| Method | What it does |
|---|---|
| `write(string)` | Writes one string and returns the number of characters written; does **not** add `\n` |
| `writelines(list)` | Writes every string of a list; does **not** add `\n` between them |

```python
with open("out.txt", "w") as f:
    f.write("Hello\n")
    f.writelines(["Line 2\n", "Line 3\n"])

with open("out.txt", "a") as f:    # appends without erasing
    f.write("Line 4\n")
```
- Only strings can be written. Convert numbers first: `f.write(str(25))`.

**flush()** forces the buffered data to be written to disk immediately without closing the file. `close()` also flushes.

---

### File pointer: tell() and seek()

The **file pointer** marks the position (counted in **bytes** from the start of the file) where the next read or write will happen. It moves forward automatically as you read or write.

- **`f.tell()`** returns the current position of the file pointer.
- **`f.seek(offset, whence)`** moves the file pointer.
  - `offset` is the number of bytes to move.
  - `whence` says **what the offset is counted from**. It is optional and defaults to `0`.

**The three values of `whence`**
| `whence` | Also written as | Offset is counted from | Typical use |
|---|---|---|---|
| `0` (default) | `os.SEEK_SET` | The **beginning** of the file | `f.seek(0)` goes back to the start; `f.seek(6)` goes to byte 6 |
| `1` | `os.SEEK_CUR` | The **current** position of the pointer | `f.seek(5, 1)` moves 5 bytes forward; `f.seek(-5, 1)` moves 5 bytes back |
| `2` | `os.SEEK_END` | The **end** of the file | `f.seek(0, 2)` jumps to the end; `f.seek(-5, 2)` goes to 5 bytes before the end |

So yes: **`whence = 2` means "measure from the end of the file"**, and `f.seek(0, 2)` is the usual way to jump to the end. Because the offset is counted from the end, a **negative offset moves backward** into the file (positive offsets would go past the end).

```python
# demo.txt contains these 18 characters:  Hello World\nPython
f = open("demo.txt", "r")
print(f.tell())        # 0   (pointer at the start)
print(f.read(5))       # Hello
print(f.tell())        # 5
f.seek(6)              # same as f.seek(6, 0): go to byte 6 from the start
print(f.read(5))       # World
f.seek(0)              # back to the very start
f.seek(0, 2)           # jump to the end of the file
print(f.tell())        # 18  (the file size in bytes)
f.close()

# Binary mode allows every combination of offset and whence
f = open("demo.txt", "rb")
f.seek(-6, 2)          # 6 bytes before the end
print(f.read())        # b'Python'
f.seek(0)              # to the start
f.seek(6, 1)           # 6 bytes forward from the current position (0), so byte 6
print(f.read(5))       # b'World'
f.close()
```

**Text mode restriction (an important exam point):** in a file opened in **text mode** (`'r'`, `'w'`, `'a'`...), only these seeks are allowed:
- `f.seek(offset)` or `f.seek(offset, 0)`, which counts from the start
- `f.seek(0, 1)` (stay where you are) and `f.seek(0, 2)` (go to the end)

Any other end-relative or current-relative seek, such as `f.seek(-5, 2)` or `f.seek(3, 1)`, raises `io.UnsupportedOperation`. To move relative to the current position or the end by a non-zero amount, open the file in **binary mode** (`'rb'`, `'rb+'`).

**Other points**
- `seek(0)` is the standard way to re-read a file from the top without reopening it.
- After `read()` consumes the whole file, the pointer sits at the end, so a second `read()` returns an empty string unless you `seek(0)` first.
- Modes `'r+'`, `'w+'`, `'a+'` let you read and write the same file, and `seek()` decides where the next operation happens.
- `tell()` and `seek()` count **bytes**, not lines or characters. For plain English text one character is one byte, so the two agree.

---

### Standard input, output and error streams

Python provides three ready-made file-like objects in the `sys` module.
| Stream | Object | Purpose |
|---|---|---|
| Standard input | `sys.stdin` | Keyboard input (what `input()` reads from) |
| Standard output | `sys.stdout` | Normal output (what `print()` writes to) |
| Standard error | `sys.stderr` | Error messages |

```python
import sys
sys.stdout.write("Normal message\n")
sys.stderr.write("Error message\n")
line = sys.stdin.readline()       # reads one line including the newline
```

---

### Working with binary files (pickle)

**Pickling** converts a Python object (list, dict, tuple, etc.) into a byte stream so it can be stored; **unpickling** rebuilds the object from the stored bytes.

```python
import pickle

# Writing (pickling)
rec = [1, "Aditya", 90]
with open("students.dat", "wb") as f:
    pickle.dump(rec, f)                  # pickle.dump(object, file)

# Reading (unpickling)
with open("students.dat", "rb") as f:
    data = pickle.load(f)                # pickle.load(file)
    print(data)                          # [1, 'Aditya', 90]
```
- Use `'wb'` to create/overwrite and `'ab'` to **add records without erasing** the existing ones.
- Each `dump()` writes one object; each `load()` reads the next one.
- `load()` raises **`EOFError`** when no records are left, so reading all records needs a `try/except EOFError` loop.

**Reading all records**
```python
import pickle

with open("students.dat", "rb") as f:
    try:
        while True:
            rec = pickle.load(f)
            print(rec)
    except EOFError:
        pass                              # reached the end of the file
```

**Appending records**
```python
with open("students.dat", "ab") as f:
    pickle.dump([2, "Rahul", 85], f)
```

**Searching for a record**
```python
def search(roll):
    found = False
    try:
        with open("students.dat", "rb") as f:
            while True:
                rec = pickle.load(f)
                if rec[0] == roll:
                    print(rec)
                    found = True
                    break
    except EOFError:
        pass
    if not found:
        print("Record not found")
```

**Updating a record: method 1, rewrite the whole file (always safe)**
```python
def update_marks(roll, new_marks):
    records = []
    with open("students.dat", "rb") as f:
        try:
            while True:
                records.append(pickle.load(f))
        except EOFError:
            pass
    for rec in records:
        if rec[0] == roll:
            rec[2] = new_marks
    with open("students.dat", "wb") as f:
        for rec in records:
            pickle.dump(rec, f)
```

**Updating a record: method 2, in place using tell() and seek()**
```python
def update_in_place(roll, new_marks):
    with open("students.dat", "rb+") as f:
        try:
            while True:
                pos = f.tell()                 # remember where this record starts
                rec = pickle.load(f)
                if rec[0] == roll:
                    rec[2] = new_marks
                    f.seek(pos)                # go back to the start of that record
                    pickle.dump(rec, f)        # overwrite it
                    print("Updated")
                    break
        except EOFError:
            print("Record not found")
```
This works only if the updated record takes the **same number of bytes** as the old one; otherwise it would overwrite the next record. Method 1 has no such restriction.

**Deleting a record (write the rest to a temporary file, then replace)**
```python
import pickle, os

def delete_record(roll):
    with open("students.dat", "rb") as f, open("temp.dat", "wb") as t:
        try:
            while True:
                rec = pickle.load(f)
                if rec[0] != roll:
                    pickle.dump(rec, t)
        except EOFError:
            pass
    os.remove("students.dat")                  # delete the old file
    os.rename("temp.dat", "students.dat")      # give the temp file the original name
```

---

### Working with CSV files

A CSV (Comma Separated Values) file stores tabular data as text, one row per line, with a delimiter (comma by default) between the values. The `csv` module reads and writes them.

**Writing**
```python
import csv

with open("emp.csv", "w", newline="") as f:     # newline="" avoids blank lines on Windows
    w = csv.writer(f)                            # writer object
    w.writerow(["empid", "name", "salary"])      # one row
    w.writerows([[1, "Asha", 50000],             # many rows at once
                 [2, "Ravi", 42000]])
```
- `writerow(list)` writes one row; `writerows(list of lists)` writes several.
- Use mode `'a'` to add rows to an existing CSV file.
- Another delimiter can be used: `csv.writer(f, delimiter=";")`.

**Reading**
```python
with open("emp.csv", "r") as f:
    r = csv.reader(f)                 # reader object (an iterator of rows)
    header = next(r)                  # reads and skips the header row
    for row in r:                     # each row is a list of strings
        print(row)
```
- Every value is read as a **string**. Convert when needed: `int(row[2])`.
- The reader is an iterator: you cannot index it (`r[0]` is an error). Use `list(r)` to get all rows at once.
- Reading once exhausts the reader. To read again, reopen the file or use `f.seek(0)`.

---

### Quick reference
| Task | Code |
|---|---|
| Open for reading | `open("f.txt", "r")` |
| Open for writing (erases) | `open("f.txt", "w")` |
| Open for appending | `open("f.txt", "a")` |
| Read everything | `f.read()` |
| Read one line | `f.readline()` |
| All lines as list | `f.readlines()` |
| Current position | `f.tell()` |
| Move to start | `f.seek(0)` |
| Write binary object | `pickle.dump(obj, f)` |
| Read binary object | `pickle.load(f)` |
| Write a CSV row | `csv.writer(f).writerow(list)` |

**Exam traps**
- `'w'` erases the file the moment it is opened; use `'a'` to keep old data.
- `write()` and `writelines()` do not add `\n`; add it yourself.
- Forgetting `newline=""` when writing CSV files gives blank lines between rows on Windows.
- Opening a binary file in `'wb'` while adding records wipes the old ones; use `'ab'`.
- A binary read loop without `except EOFError` crashes at the end of the file.
- `readline()` and `readlines()` keep the trailing `\n`; use `strip()` before comparing.
- `tell()` and `seek()` count in bytes, not lines.

---

## Chapter 7: Data Structures

**What is a data structure?** A way of organizing and storing data so it can be accessed and modified efficiently.

**Elementary data representation / types of data structures (conceptual overview)**
- **Linear**: Arrays/Lists, Stacks, Queues, Linked Lists — elements arranged in sequence.
- **Non-linear**: Trees, Graphs — elements arranged hierarchically or in networks (conceptual mention at this level, not implemented in Python here).

**Stack — the main focus of this chapter**
- **LIFO (Last In, First Out)** — the last element pushed is the first popped.
- Core operations: Push (add to top), Pop (remove from top), Peek (view top), isEmpty.

```python
stack = []

def push(item):
    stack.append(item)

def pop():
    if not stack:
        print("Stack is empty")
        return None
    return stack.pop()

def peek():
    return stack[-1] if stack else None

push(10)
push(20)
push(30)
print("Popped:", pop())   # 30
print("Top now:", peek()) # 20
```

**Stack applications — most exam-relevant part**
- **Infix to Postfix/Prefix conversion**: stacks help track operators and precedence.
- **Postfix expression evaluation**:
```python
def evaluate_postfix(expr):
    tokens = expr.split()
    s = []
    for token in tokens:
        if token.isdigit():
            s.append(int(token))
        else:
            b = s.pop()
            a = s.pop()
            if token == '+': s.append(a + b)
            elif token == '-': s.append(a - b)
            elif token == '*': s.append(a * b)
            elif token == '/': s.append(a / b)
    return s.pop()

print(evaluate_postfix("5 3 + 2 *"))  # (5+3)*2 = 16
```
- **Reversing a list/string**, **checking balanced parentheses** — other common stack applications worth demonstrating.

**Queue — conceptual + implementation**
- **FIFO (First In, First Out)** — the first element added is the first removed.
```python
from collections import deque

queue = deque()
queue.append("A")     # enqueue
queue.append("B")
print(queue.popleft()) # dequeue -> A
```
- **Circular Queue**: wraps the rear around to the start of the array when it reaches the end, reusing freed-up space — solves the wasted-space problem of a simple linear queue.

**Linked Lists and Trees** — mentioned conceptually at this level (what they are, how they differ from arrays) without full Python implementation expected in most board papers; check your specific year's sample paper for how deep to go.

---

## Chapter 8: Computer Networks — I

### 8.1 What is a computer network?
A **computer network** is a group of two or more computers and devices connected together, using wired or wireless media, so that they can share data and resources.

**Advantages:** resource sharing (printers, files, internet connection), fast communication (email, chat), centralised data and backup, lower cost (shared hardware and software), and better reliability (data can be copied on more than one machine).
**Disadvantages:** security risks (unauthorised access, viruses spreading from one machine to all), high set-up cost, dependence on the server (if it fails, users are affected), and the need for a skilled administrator.

**Components of a network**
| Component | Role |
|---|---|
| Node (workstation / host) | Any device on the network that can send or receive data (computer, printer, phone) |
| Server | A powerful computer that provides services or resources to other computers |
| Client | A computer that requests services from a server |
| NIC (Network Interface Card) | Hardware that connects a device to the network; has a unique MAC address |
| Transmission media | The cable or wireless channel that carries the signal |
| Connecting devices | Hub, switch, router, modem, etc. |
| Protocols | The rules that govern how data is sent and received |
| Network operating system | Software that manages the network resources and users |

---

### 8.2 Types of networks

**(a) Based on geographical spread**
| | PAN | LAN | MAN | WAN |
|---|---|---|---|---|
| Full form | Personal Area Network | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Range | A few metres (about 10 m) | One building or campus (up to a few km) | A city or town | Countries or the whole world |
| Speed | Low to moderate | High | Moderate to high | Lower than LAN (depends on links) |
| Owned by | One person | One organisation | Usually a company or the local authority | Many organisations; leased lines or ISPs |
| Cost | Very low | Low | Moderate | High |
| Example | Mobile with Bluetooth earbuds | School computer lab | Cable TV network of a city | The Internet |

**(b) Based on the roles of the components**
| | Peer-to-Peer (P2P) | Client-Server |
|---|---|---|
| Structure | All computers are equal; each is both client and server | Dedicated server(s) serve many clients |
| Control | No central control; each user manages their own resources | Centralised control, security and backup on the server |
| Cost | Cheap, no special server needed | Costly (server hardware and administrator) |
| Suitable for | Small networks (home, small office) | Large networks (offices, banks, schools) |
| Failure | One computer failing hardly matters | Server failure affects all clients |

---

### 8.3 Evolution of networking
- **ARPANET:** Advanced Research Projects Agency Network, started in 1969 with funding from the US Department of Defense. It was the first packet-switching network and linked a few universities and research centres. It is the ancestor of the Internet.
- **The Internet:** a worldwide **network of networks** that uses the **TCP/IP** protocols. ARPANET adopted TCP/IP in 1983, and the network grew into the Internet as more networks joined.
- **Interspace:** client-server software that lets many users communicate online in real time through audio, video and text chat, often in shared (3D) virtual spaces. It extends the idea of networking beyond web pages.

---

### 8.4 Switching techniques
**Switching** decides how data travels from the sender to the receiver across a network of nodes.

| | Circuit switching | Message switching | Packet switching |
|---|---|---|---|
| How it works | A dedicated physical path is set up before data transfer and kept for the whole session | The whole message is sent to the next node, stored, then forwarded (store and forward) | The message is broken into small packets; each packet is routed independently and reassembled at the destination |
| Path | Fixed, dedicated | Not fixed | Not fixed (packets may take different routes) |
| Delay | Setup delay, then no delay | High (the entire message is stored at each node) | Low, and shorter than message switching |
| Bandwidth use | Poor; the line is reserved even when idle | Better than circuit switching | Best; the line is shared by many users |
| Reliability | Good once connected | Messages can be lost if a node fails | Lost packets can be re-sent |
| Example | Traditional telephone call | Old telegraph and email-style systems | The Internet |

---

### 8.5 Data communication terminology
- **Sender / receiver / message / medium / protocol:** the five parts of any communication.
- **Channel:** the path (medium) over which the signal travels.
- **Bandwidth:** the range of frequencies a channel can carry (measured in **Hz**, KHz, MHz) for analog signals. For digital channels it also means the maximum data a channel can carry per second.
- **Data transfer rate:** the amount of data actually transferred per second, measured in **bits per second (bps)**: Kbps, Mbps, Gbps, Tbps. (Board answers usually take 1 Kbps = 1024 bps and 1 Mbps = 1024 Kbps; some sources use 1000. **1 Byte = 8 bits**, so 1 MBps = 8 Mbps.)
- **Baud:** the number of signal changes (symbols) per second on a channel.
- **Noise and attenuation:** unwanted signals that disturb the data, and the weakening of a signal as it travels, which is why repeaters are used.

**Numerical example:** how long to transfer a 20 MB file on a 10 Mbps link?
Size in bits = 20 x 8 = 160 Mb. Time = 160 / 10 = **16 seconds**.

---

### 8.6 Transmission media

**Transmission media** are the physical or wireless paths that carry data between devices. They are divided into **guided (wired)** and **unguided (wireless)** media.

#### Guided media (the signal travels through a physical cable)

**1. Twisted pair cable**
- Two insulated copper wires twisted around each other to reduce interference. Two types: **UTP** (Unshielded) and **STP** (Shielded, with a metal shield).
- Used in telephone lines and in LANs (Ethernet, with RJ-45 connectors).
- *Advantages:* cheap, light, flexible, easy to install and maintain.
- *Disadvantages:* low bandwidth, affected by electromagnetic interference, works over short distances only (about 100 m for Ethernet) before needing a repeater.

**2. Coaxial cable**
- A central copper conductor, surrounded by insulation, then a metal mesh shield, then an outer plastic jacket. Used for cable TV and older Ethernet networks.
- *Advantages:* higher bandwidth and better protection from interference than twisted pair; can run longer distances.
- *Disadvantages:* costlier and bulkier than twisted pair, harder to install, one break can stop the whole bus.

**3. Optical fibre**
- A thin glass or plastic core that carries data as **pulses of light** by total internal reflection. Two types: single-mode (long distance) and multi-mode.
- *Advantages:* very high speed and bandwidth, very long distances, no electromagnetic interference, hard to tap so highly secure, thin and light.
- *Disadvantages:* expensive, installation and joining need special skill, fragile, and light travels one way only (two fibres are needed for two-way communication).

**Guided media compared**
| | Twisted pair | Coaxial | Optical fibre |
|---|---|---|---|
| Signal carried | Electrical | Electrical | Light |
| Speed / bandwidth | Low | Medium | Very high |
| Cost | Lowest | Medium | Highest |
| Interference | Affected | Less affected | Not affected |
| Distance | Short | Medium | Long |
| Installation | Easiest | Moderate | Difficult |
| Typical use | Telephone, LAN | Cable TV | Backbone links, long-distance and high-speed links |

#### Unguided media (the signal travels through the air or space)

**1. Microwave (terrestrial microwave)**
- High-frequency waves sent between **towers in line of sight**, which are placed tens of kilometres apart.
- *Advantages:* no cables to lay (useful over rivers, hills or difficult land), high data rate, cheaper than laying cable over long distances.
- *Disadvantages:* towers must see each other, affected by rain and weather, can be intercepted, high set-up and maintenance cost.

**2. Radio waves**
- Travel in all directions (**omnidirectional**) and can pass through walls. Used in radio and TV broadcasting, mobile networks and Wi-Fi.
- *Advantages:* cheap, no line of sight needed, supports mobile devices.
- *Disadvantages:* easily affected by interference and weather, less secure (anyone in range can listen), limited bandwidth for a given band.

**3. Satellite microwave**
- Signals go up to a satellite (**uplink**), which amplifies and sends them back down (**downlink**) to a receiver. Used for TV broadcasting, GPS and remote or rural connectivity.
- *Advantages:* covers a very large area, works where cables cannot reach, useful for global broadcasting.
- *Disadvantages:* very expensive to set up, long signal delay because of the distance, affected by bad weather, needs costly ground equipment.

**4. Other unguided media**
- **Infrared:** short range, line of sight only, cannot pass through walls (TV remote, short links). Secure because the signal stays in the room.
- **Bluetooth:** short range (about 10 m) radio link between nearby devices such as phones, earbuds and keyboards (PAN).
- **Wi-Fi:** radio-based wireless LAN (2.4 GHz and 5 GHz bands) that connects devices to a router within a building.

**Unguided media compared**
| | Microwave | Radio wave | Satellite | Infrared |
|---|---|---|---|---|
| Direction | Directional (line of sight) | Omnidirectional | Directional (via satellite) | Directional (line of sight) |
| Range | Long, tower to tower | Medium | Very long (global) | Very short |
| Passes through walls? | No | Yes | No | No |
| Cost | Moderate | Low | Very high | Very low |
| Typical use | Long-distance telecom | Radio, TV, Wi-Fi, mobile | TV, GPS, remote areas | Remote controls |

#### Guided vs unguided media
| | Guided (wired) | Unguided (wireless) |
|---|---|---|
| Path | Physical cable | Air or space |
| Security | More secure; physical access needed | Less secure; signals can be intercepted |
| Mobility | Fixed | Devices can move |
| Interference | Less (especially fibre) | More |
| Installation | Cabling is costly and slow | Quick, no cabling |
| Speed | Generally higher and more stable | Generally lower and variable |
| Examples | Twisted pair, coaxial, fibre | Microwave, radio, satellite, infrared |

---

### 8.7 Network topologies
**Topology** is the way in which the nodes of a network are arranged and connected (the layout). The two kinds are the physical layout (the actual cabling) and the logical layout (how data flows).

#### 1. Point-to-point link
- A direct, dedicated link between **exactly two** devices.
- *Advantages:* simple, full bandwidth for the two devices, fast and secure.
- *Disadvantages:* connects only two devices, so it cannot be scaled; a network of many devices would need too many links.

#### 2. Bus (linear) topology
- All nodes connect to a single common cable called the **backbone (trunk)**, with **terminators** at both ends.
- *Advantages:* easy and cheap to set up, uses the least cable, and works well for small networks. A node failing does not stop the others.
- *Disadvantages:* a break in the main cable stops the entire network; hard to find faults; performance drops as more nodes are added (data collisions); limited cable length and number of nodes; low security because every node sees the data.

#### 3. Star topology
- Every node connects to a **central device** (hub or switch) by its own cable.
- *Advantages:* easy to install and to add or remove nodes; **failure of one node or cable affects only that node**; easy to find and fix faults; good performance with a switch.
- *Disadvantages:* **failure of the central hub/switch stops the whole network**; needs more cable than a bus; cost of the central device.

#### 4. Ring topology
- Each node connects to exactly **two neighbours**, forming a closed loop. Data travels in one direction (usually passed by a **token**).
- *Advantages:* orderly access (no collisions), equal chance for all nodes, performs reasonably well under heavy load.
- *Disadvantages:* a failure of one node or cable can break the whole ring (unless it is a dual ring); adding or removing a node disrupts the network; troubleshooting is hard; data passes through every node, so it is slower.

#### 5. Mesh topology
- Every node is connected to **every other node**. A fully connected mesh of *n* nodes needs **n(n-1)/2** links, and each node needs *n-1* ports.
- *Advantages:* very reliable (many alternative paths, no single point of failure); dedicated links give high speed; easy to find faults; good security.
- *Disadvantages:* very expensive and complex because of the amount of cabling and ports; difficult to install and maintain; unsuitable for large networks.

#### 6. Tree topology
- A **hierarchical** layout with a root node at the top and branches below; it combines star and bus ideas (a bus backbone linking several star networks).
- *Advantages:* easy to expand by adding branches; the network is divided into sections that are easy to manage; a fault can be limited to its branch.
- *Disadvantages:* the backbone or root failing splits the network or stops it; more cabling and a more complex set-up; costly to maintain.

**Topologies compared**
| | Bus | Star | Ring | Mesh | Tree |
|---|---|---|---|---|---|
| Cable needed | Least | More | Moderate | Most | More |
| Cost | Low | Moderate | Moderate | High | Moderate to high |
| Effect of one cable or node failing | Cable break stops all | Only that node | Whole ring can fail | Almost none | That branch only |
| Central device | No | Yes (hub/switch) | No | No | Yes (root and hubs) |
| Adding nodes | Easy, small limit | Very easy | Disrupts the ring | Hard | Easy |
| Fault finding | Hard | Easy | Hard | Easy | Moderate |

**Factors for choosing a topology:** cost (cable and devices), reliability (what happens when a part fails), expandability/scalability, speed and performance, ease of installation and maintenance, and security.

---

### 8.8 Identifying nodes on a network
Every node needs an address so data reaches the right device.

| | IP address | MAC address |
|---|---|---|
| Meaning | Logical address given to a device on a network | Physical hardware address of the network card (NIC) |
| Size | IPv4: 32 bits (e.g. `192.168.1.10`, four numbers from 0 to 255). IPv6: 128 bits | 48 bits (e.g. `00:1A:2B:3C:4D:5E`), written in hexadecimal |
| Assigned by | The network or ISP; can change | The manufacturer; fixed in the NIC |
| Works at | Between networks (used by routers) | Within a local network (used by switches and bridges) |
| Uniqueness | Unique on the network at a given time | Unique worldwide |

A **domain name** (like `www.cbse.gov.in`) is the easy-to-remember name for an IP address; the DNS converts one to the other (see Chapter 9).

---

### 8.9 Network layout (case-study) questions
Board case-study questions describe a few buildings and ask you to plan the network. A short checklist for the usual parts:
1. **Server location:** place it in the building with the **maximum number of computers** (this keeps most of the traffic inside that building).
2. **Layout/topology:** a **star topology** within each building (using a switch), and the buildings connected to each other in a star or bus layout.
3. **Repeater:** needed on a cable run longer than about **100 m** (for twisted-pair cable), to regenerate the signal.
4. **Cable:** twisted pair or Ethernet cable inside a building; **optical fibre** between buildings for speed and distance.
5. **Devices:** a switch (or hub) in each building, a **router** to connect to another network or the Internet, and a **modem** for broadband.
6. **Security:** install a **firewall** to guard against unauthorised access.
7. **Network type:** inside one campus is a **LAN**; across cities is a **WAN**; across one city is a **MAN**.
8. **Video conferencing / calls:** can use **VoIP** (Voice over Internet Protocol) over a broadband link.

**Exam tip for 2-mark answers:** give the definition in one line and then two points (a feature or advantage and a limitation). For topologies, always write both an advantage and a disadvantage.

---

## Chapter 9: Computer Networks — II

### 9.1 Network devices

| Device | What it does |
|---|---|
| **Modem** (Modulator-Demodulator) | Converts digital data from a computer into analog signals for a telephone/cable line (**modulation**) and converts incoming analog signals back to digital (**demodulation**). Needed to connect to the Internet over a telephone or cable line |
| **RJ-45** | An 8-pin connector fitted at the end of twisted-pair (Ethernet) cable, which plugs into the NIC, hub or switch. (RJ-11 is the smaller connector used for telephone lines) |
| **NIC** (Network Interface Card) | A card that lets a computer connect to a network. Also called network adapter or LAN card. Each NIC has a unique **MAC address** |
| **Hub** | A simple device with many ports. It receives data on one port and **broadcasts it to all other ports**, so every device gets the data. Slow and not secure |
| **Switch** | A smart hub. It learns the MAC addresses of the devices and sends data **only to the port of the intended receiver**. Faster, more secure, and reduces traffic |
| **Repeater** | Receives a weak signal, **regenerates (amplifies) it** and retransmits it, so the signal can travel a longer distance. Used when cable length exceeds the limit (about 100 m for twisted pair) |
| **Bridge** | Connects **two LAN segments** that use the same protocol, and filters traffic using MAC addresses so only necessary data crosses over |
| **Router** | Connects **different networks** (e.g. a LAN to the Internet) and forwards data packets between them by choosing the **best path** using IP addresses and routing tables |
| **Gateway** | A device that connects networks that use **different protocols or architectures** and translates between them. It is the entry and exit point of a network |
| **Wi-Fi card** | A wireless network card that lets a computer connect to a wireless network (Wi-Fi) using radio waves; no cable needed |

**Hub vs switch**
| | Hub | Switch |
|---|---|---|
| Sends data to | All ports (broadcast) | Only the destination port |
| Intelligence | None | Reads MAC addresses |
| Speed and traffic | Slower, more collisions | Faster, less traffic |
| Security | Low | Better |
| Cost | Cheaper | Costlier |

**Router vs bridge vs gateway**
| | Bridge | Router | Gateway |
|---|---|---|---|
| Connects | Two LAN segments | Different networks | Networks with different protocols |
| Works with | MAC addresses | IP addresses | Protocols (converts them) |
| Decision | Filters traffic | Chooses the best path | Translates data formats |

---

### 9.2 Network protocols
A **protocol** is a set of rules that decides how data is formatted, sent, received and checked on a network. Devices must follow the same protocol to understand each other.

| Protocol | Full form | Purpose (2-mark answer) | Port |
|---|---|---|---|
| **HTTP** | HyperText Transfer Protocol | Transfers web pages (hypertext, images, etc.) between a web server and a web browser. It follows a request-response model and sends data as plain text | 80 |
| **HTTPS** | HTTP Secure | HTTP combined with **SSL/TLS encryption**, so data such as passwords and card numbers is protected during transfer | 443 |
| **FTP** | File Transfer Protocol | Used to **upload and download files** between a client and a server over a network. Needs a login (or anonymous access) and sends data unencrypted | 21 |
| **TCP** | Transmission Control Protocol | Breaks data into **packets**, numbers them, delivers them reliably and in order, and re-sends lost packets. It is **connection-oriented and reliable** | |
| **IP** | Internet Protocol | Gives every device an **IP address** and **routes packets** from source to destination. It is connectionless and does not guarantee delivery | |
| **TCP/IP** | | The set of protocols on which the Internet works. IP handles addressing and routing; TCP handles reliable delivery | |
| **SLIP** | Serial Line Internet Protocol | An old, simple protocol to carry IP over a **serial line or dial-up** modem. It has no error checking, no authentication and supports IP only | |
| **PPP** | Point-to-Point Protocol | The improved successor of SLIP. It supports **authentication, error detection and compression**, can work with several network protocols, and can assign an IP address dynamically | |
| **SMTP** | Simple Mail Transfer Protocol | Used to **send** email from the sender's mail client to the mail server and to pass it between mail servers. It handles outgoing mail only | 25 (587 is common for submission) |
| **POP3** | Post Office Protocol, version 3 | Used to **receive** email. It **downloads mail to the user's device** (usually deleting it from the server), so mail can be read offline on that one device | 110 |
| **IMAP** | Internet Message Access Protocol | Used to **receive and manage** email **on the server**. Messages stay on the server, so the same mailbox can be seen and synchronised on many devices | 143 |
| **VoIP** | Voice over Internet Protocol | Converts voice into **digital packets and sends them over the Internet** instead of the telephone network. Gives cheap or free voice and video calls (e.g. WhatsApp or Zoom calls) | |
| **Telnet** | Telecommunication Network | Lets a user **log in to a remote computer** and work on it through a text-based terminal. It sends data unencrypted, so **SSH** (port 22) is used instead where security matters | 23 |

**Email protocols compared**
| | SMTP | POP3 | IMAP |
|---|---|---|---|
| Used for | Sending mail | Receiving mail | Receiving and managing mail |
| Where mail is kept | Passes it on to the server | Downloaded to the device (removed from the server, by default) | Stays on the server |
| Multiple devices | Not applicable | Poor (mail on one device) | Excellent (all devices stay in sync) |
| Offline reading | Not applicable | Yes | Only the parts already downloaded |

**MIME** (Multipurpose Internet Mail Extensions) is an extension that lets email carry attachments such as images, audio and documents, not only plain text.

**Quick way to remember:** *SMTP sends; POP3 pulls it down; IMAP keeps it on the server.*

**TCP vs IP**
| | TCP | IP |
|---|---|---|
| Job | Reliable delivery, ordering, error recovery | Addressing and routing of packets |
| Connection | Connection-oriented | Connectionless |
| Reliability | Guaranteed delivery | Best effort, no guarantee |

---

### 9.3 Internetworking terms and concepts

- **WWW (World Wide Web):** a system of interlinked hypertext documents (web pages) stored on web servers and accessed through the Internet with a browser. It was invented by **Tim Berners-Lee** (proposed in 1989 at CERN). **The Internet is the network; the WWW is one service that runs on it.**
- **Web browser:** software used to request, fetch and display web pages (Chrome, Firefox, Edge).
- **Web server:** a computer (and software) that stores websites and sends the requested pages to browsers.
- **Website, web page and web address:** a *web page* is a single document; a *website* is a collection of related web pages; a *web address* is the location (URL) of a page.
- **URL (Uniform Resource Locator):** the full address of a resource on the web.
  `https://www.example.com/products/index.html`
  - `https` = protocol, `www.example.com` = domain name, `/products/index.html` = path to the page.
- **Domain name:** a human-readable name for a website's IP address, e.g. `cbse.gov.in`. It has a top-level part such as `.com`, `.org`, `.edu`, `.gov` or a country code like `.in`.
- **DNS (Domain Name System):** the Internet's "phone book". It converts a domain name into the matching **IP address** (a DNS server does this lookup), because computers locate each other by IP address.
- **Web hosting:** a service that provides space on a server to store a website and make it available on the Internet. Types: **free**, **shared** (many sites on one server), **dedicated** (one server for one site) and **cloud/VPS**.
- **Web 2.0:** the interactive web: users can create and share content (social media, blogs, wikis, video sites).
- **Web 3.0:** the "intelligent" or semantic web, where data is machine-readable and personalised, using AI, and more decentralised (blockchain-based ideas).

**Markup languages**
- **HTML (HyperText Markup Language):** the language used to **create and display** web pages, using predefined **tags** (`<h1>`, `<p>`, `<a>`).
- **XML (eXtensible Markup Language):** used to **store and transport data** (not to display it), with **user-defined tags**. It is case-sensitive and strict about closing tags.
- **DHTML (Dynamic HTML):** a combination of HTML, CSS and scripting (JavaScript) that makes pages **dynamic** and interactive, e.g. menus that change or content that updates without reloading.

| | HTML | XML |
|---|---|---|
| Purpose | Display data | Describe and carry data |
| Tags | Predefined | User-defined |
| Case | Not case-sensitive | Case-sensitive |
| Closing tags | Some are optional | Compulsory |

| | Static web page | Dynamic web page |
|---|---|---|
| Content | Same for every visitor, fixed | Changes with user, time or database |
| Built with | HTML/CSS | Scripting and database (DHTML, server-side code) |
| Speed and cost | Faster, cheaper to build | Slower, costlier |
| Update | Edited manually | Updates automatically from data |

---

### 9.4 Network security and protection methods

**Common threats**
- **Malware:** harmful software. Types: **virus** (attaches to files and spreads when they are run), **worm** (spreads by itself across a network), **Trojan horse** (looks useful but hides harmful code), **spyware** (secretly collects information), **adware** (shows unwanted ads), **ransomware** (locks files and demands money).
- **Phishing:** fake emails or websites that trick users into giving passwords or card numbers.
- **Spam:** unwanted bulk messages.
- **Denial of Service (DoS) attack:** flooding a server or network with requests so legitimate users cannot use it (**DDoS** does this from many computers at once).
- **Snooping:** unauthorised access to someone's data or messages. **Eavesdropping:** secretly listening to the communication in transit.
- **Intrusion/unauthorised access:** getting into a system without permission.

**Protection methods**
- **Firewall:** a hardware or software barrier that monitors incoming and outgoing traffic and blocks anything that breaks the set security rules. It protects a network from unauthorised access.
- **Antivirus software:** detects, blocks and removes malware; must be updated regularly.
- **Authentication and strong passwords:** verifying the user (passwords, OTP, biometrics); two-factor authentication adds a second check.
- **Encryption:** converting data into a coded form (using HTTPS, for example) so only the intended receiver can read it.
- **Regular updates and backups:** patch software flaws and keep copies of important data.
- **Safe browsing habits:** do not open unknown links or attachments, avoid public Wi-Fi for sensitive work.

**Cookies**
A **cookie** is a small text file that a website stores on the user's computer (through the browser) to remember information such as login status, preferences or items in a shopping cart. *Session cookies* last until the browser is closed; *persistent cookies* stay until they expire. They make browsing convenient but can track users' activity, which is a **privacy concern**; users can delete or block cookies in the browser settings.

**Hackers vs crackers**
| | Hacker | Cracker |
|---|---|---|
| Who | A skilled person who studies systems to find weaknesses | A person who breaks into systems with a harmful intent |
| Intent | Often to improve security (ethical or "white hat" hacking) | To steal, damage or misuse data |
| Legal? | Can be legal when permitted | Illegal |

---

**Exam tips for 2-mark answers**
- For a protocol: write the **full form**, then **what it is used for**, and one distinguishing feature (for example "reliable" for TCP, "secure" for HTTPS).
- For a device: write its **function** and **where it is used**.
- For a difference question: give **two points** for each side, in a table if there is time.

---

## Chapter 10: Relational Databases

**Purpose of a DBMS**
Solves the problems of flat-file storage — data redundancy, inconsistency, lack of security, and difficulty with concurrent multi-user access.

**Relational Model terminology**
| Term | Meaning |
|---|---|
| Relation | A table |
| Tuple | A row (record) |
| Attribute | A column (field) |
| Domain | Set of valid values for an attribute |
| Degree | Number of columns |
| Cardinality | Number of rows |

**Keys**
- **Candidate Key**: an attribute(s) that can uniquely identify a tuple.
- **Primary Key**: the chosen candidate key; cannot be NULL, must be unique.
- **Alternate Key**: candidate keys not chosen as primary.
- **Foreign Key**: an attribute referencing the primary key of another table, enforcing relationships.

**Views**
A **View** is a virtual table — it doesn't store data itself, but presents data derived from one or more real tables via a stored query.
```sql
CREATE VIEW PassedStudents AS
SELECT RollNo, Name, Marks
FROM Student
WHERE Marks >= 33;

SELECT * FROM PassedStudents;
```
Why use views: simplicity (hide complex queries), security (show only specific columns to certain users), and data independence.

**MySQL Database System**
- **MySQL Server (Instance)**: the background process that stores and manages databases, processes queries (typically on port 3306).
- **MySQL Client**: the tool used to connect to the server and send commands — could be the command-line `mysql` tool, MySQL Workbench, or a Python program using a connector.

**Classification of SQL Statements (recap, detailed in Chapter 12)**
- DDL (structure), DML (data), DQL (retrieval) — covered fully with examples in Chapter 12.

---

## Chapter 11: Simple Queries in SQL

**SQL Elements**
- **Literals**: fixed values (numbers, strings) written directly in a query.
- **Data types**: numeric (`INT`, `TINYINT`, `SMALLINT`, `MEDIUMINT`, `BIGINT`, `FLOAT`, `DECIMAL`), string (`CHAR`, `VARCHAR`), date/time (`DATE`, `TIME`, `DATETIME`).
- **NULL values**: represent "unknown"/absence of data — NOT the same as zero or an empty string.
- **Comments**: `-- single line` or `/* multi-line */`.

**CHAR vs VARCHAR**
- `CHAR(n)`: fixed-length, always reserves `n` characters (padded with spaces).
- `VARCHAR(n)`: variable-length, uses only as much storage as the actual data needs.

**FLOAT vs DECIMAL**
- `FLOAT`: approximate precision, fine for values where tiny rounding differences don't matter.
- `DECIMAL(m,d)`: exact precision — `m` total digits, `d` after the decimal point. Correct choice for money/marks.

**The SELECT command**
```sql
SELECT * FROM Student;                           -- all columns
SELECT Name, Marks FROM Student;                  -- specific columns
SELECT DISTINCT ClassID FROM Student;              -- removes duplicates
DESC Student;                                       -- shows table structure
```

**Scalar expressions and aliases**
```sql
SELECT Marks, Marks*5 AS Percentage FROM Student;   -- AS gives a column alias
```

**Handling NULLs**
```sql
SELECT * FROM Student WHERE Email IS NULL;
SELECT * FROM Student WHERE Email IS NOT NULL;
```
**Exam trap**: `= NULL` never works — always use `IS NULL` / `IS NOT NULL`.

**WHERE clause with operators** (for `WHERE` vs `HAVING`, see Chapter 13)
- Relational: `= != > < >= <=`
- Logical: `AND OR NOT`
- Range: `BETWEEN ... AND ...`
- List: `IN (...)`
- Pattern: `LIKE` with `%` (any sequence of characters) and `_` (exactly one character)

```sql
SELECT * FROM Student WHERE Marks BETWEEN 60 AND 90;
SELECT * FROM Student WHERE ClassID IN (101, 102);
SELECT * FROM Student WHERE Name LIKE 'A%';          -- starts with A
SELECT * FROM Student WHERE Name LIKE '_d%';          -- 2nd letter is 'd'
```

---

## Chapter 12: Table Creation and Data Manipulation Commands

**Databases in MySQL**
```sql
CREATE DATABASE school;
USE school;              -- opening/selecting a database
DROP DATABASE school;    -- removing a database
```

**Creating tables with constraints**
```sql
CREATE TABLE Student (
    RollNo INT PRIMARY KEY,
    Name VARCHAR(30) NOT NULL,
    Email VARCHAR(50) UNIQUE,
    Marks INT CHECK (Marks >= 0 AND Marks <= 100),
    Status VARCHAR(10) DEFAULT 'Active',
    ClassID INT,
    FOREIGN KEY (ClassID) REFERENCES Class(ClassID)
);
```
| Constraint | Meaning |
|---|---|
| PRIMARY KEY | Unique identifier, no NULLs, one per table |
| NOT NULL | Value is mandatory |
| UNIQUE | No duplicate values, multiple allowed per table |
| DEFAULT | Pre-set value if none provided |
| CHECK | Restricts values to a condition |
| FOREIGN KEY | References another table's primary key |

**DML Commands**
```sql
INSERT INTO Student VALUES (1, 'Aditya', 'a@mail.com', 90, 'Active', 101);
UPDATE Student SET Marks = 95 WHERE RollNo = 1;
DELETE FROM Student WHERE RollNo = 1;
```

**More DDL — ALTER and DROP**
```sql
ALTER TABLE Student ADD Age INT;              -- add column
ALTER TABLE Student MODIFY Marks DECIMAL(5,2); -- change datatype
ALTER TABLE Student DROP COLUMN Age;           -- remove column
DROP TABLE Student;                             -- delete entire table
```

**Exam tip**: Know the difference between `DELETE` (removes specific rows, can target with `WHERE`, DML) and `DROP TABLE` (removes the entire table structure + data, DDL) — a very frequently confused pair.

---

## Chapter 13: Grouping Records, Joins in SQL

**Types of SQL functions**
- **Single-row functions**: operate on each row individually (string/math/date functions).
- **Aggregate (multi-row) functions**: operate on a set of rows, return one summary value — `SUM()`, `AVG()`, `COUNT()`, `MAX()`, `MIN()`.

**GROUP BY**
```sql
SELECT ClassID, AVG(Marks) AS AvgMarks
FROM Student
GROUP BY ClassID;
```
- **Grouping on multiple columns**: groups are formed based on unique combinations of all listed columns.
```sql
SELECT ClassID, Status, COUNT(*) 
FROM Student 
GROUP BY ClassID, Status;
```

**HAVING clause** — filters **groups** after aggregation. It is always used together with `GROUP BY`.
```sql
SELECT ClassID, AVG(Marks) AS AvgMarks
FROM Student
GROUP BY ClassID
HAVING AVG(Marks) > 75;
```

#### WHERE vs HAVING (very important, asked almost every year)

**Definition in one line:** `WHERE` filters **individual rows before grouping**; `HAVING` filters **groups after grouping and aggregation**.

| | WHERE | HAVING |
|---|---|---|
| Filters | Individual **rows** | **Groups** formed by `GROUP BY` |
| Applied | **Before** `GROUP BY` | **After** `GROUP BY` |
| Aggregate functions (`SUM`, `AVG`, `COUNT`...) | **Cannot** be used | **Can** be used |
| Used with | `SELECT`, `UPDATE`, `DELETE` | `SELECT` only (with `GROUP BY`) |
| Position in query | Before `GROUP BY` | After `GROUP BY` |
| Can it work without GROUP BY? | Yes | Normally used with `GROUP BY` |
| Speed | Faster, because rows are removed early | Slower, because groups are built first |

**Order in which a query is written and evaluated**
```
Written:    SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ...
Evaluated:  FROM  ->  WHERE  ->  GROUP BY  ->  HAVING  ->  SELECT  ->  ORDER BY
```
This is why `WHERE` cannot see an aggregate such as `AVG(Salary)`: the groups do not exist yet when `WHERE` runs.

**Worked example.** Table **EMP**:

| EmpID | Name | Dept | Salary |
|---|---|---|---|
| 1 | Asha | HR | 30000 |
| 2 | Ravi | IT | 45000 |
| 3 | Meera | IT | 55000 |
| 4 | Karan | HR | 25000 |
| 5 | Neha | Sales | 40000 |
| 6 | Omar | Sales | 20000 |
| 7 | Tina | IT | 35000 |

**(a) Only WHERE (a condition on a single row's column):**
```sql
SELECT Name, Salary FROM EMP WHERE Salary > 40000;
```
Output: Ravi 45000, Meera 55000.

**(b) Only HAVING (a condition on an aggregate):** departments whose average salary is above 35000.
```sql
SELECT Dept, AVG(Salary) FROM EMP GROUP BY Dept HAVING AVG(Salary) > 35000;
```
Output: `IT | 45000`. (HR averages 27500 and Sales 30000, so both are dropped.)

**(c) Wrong use of WHERE with an aggregate:**
```sql
SELECT Dept FROM EMP WHERE AVG(Salary) > 35000 GROUP BY Dept;
-- ERROR: Invalid use of group function
```

**(d) Both together:** first keep rows with salary above 30000, then group them, then keep only departments with more than one such employee.
```sql
SELECT Dept, COUNT(*)
FROM EMP
WHERE Salary > 30000
GROUP BY Dept
HAVING COUNT(*) > 1;
```
Step by step: `WHERE` keeps Ravi (IT), Meera (IT), Neha (Sales) and Tina (IT); `GROUP BY` makes IT with 3 rows and Sales with 1 row; `HAVING COUNT(*) > 1` keeps only IT.
Output: `IT | 3`.

**Which one should I use? (rule of thumb)**
- The condition is about a **column's value in each row** (`Salary > 30000`, `City = 'Delhi'`) → **WHERE**.
- The condition is about a **summary of a group** (`AVG(Salary) > 35000`, `COUNT(*) > 2`) → **HAVING**.
- If a condition can be written in either place, prefer `WHERE`: it removes rows early and is faster.

**Model answer for a 2-mark question:** "`WHERE` is used to filter rows before they are grouped and cannot contain aggregate functions, while `HAVING` is used to filter the groups produced by `GROUP BY` and can contain aggregate functions. Example: `SELECT Dept, AVG(Salary) FROM EMP WHERE Salary > 20000 GROUP BY Dept HAVING AVG(Salary) > 35000;`"

**Non-group expressions with GROUP BY** — every column in the `SELECT` list that is not inside an aggregate function must also appear in the `GROUP BY` clause; otherwise the result is ambiguous and strict SQL mode raises an error.

**Joins**
- **Cartesian Product**: combining every row of one table with every row of another (no condition).
```sql
SELECT * FROM Student, Class;
```
- **Table Aliases**: short names for tables, making queries more readable, especially in joins.
```sql
SELECT S.Name, C.ClassName
FROM Student S, Class C
WHERE S.ClassID = C.ClassID;
```
- **Equi Join**: joins tables based on an equality condition between matching columns.
- **Natural Join**: automatically joins tables based on columns with the same name — convenient but requires careful schema design to avoid unintended matches.
```sql
-- Equi Join
SELECT Student.Name, Class.ClassName
FROM Student, Class
WHERE Student.ClassID = Class.ClassID;
```
- **Additional search conditions in joins**: you can combine a join condition with further filtering using `AND`.
```sql
SELECT S.Name, C.ClassName
FROM Student S, Class C
WHERE S.ClassID = C.ClassID AND S.Marks > 80;
```

---

## Chapter 14: Interface Python with MySQL

**Why connect Python to MySQL?** A Python program can store, fetch and change data in a real database instead of flat files. This is the basis of the board practical project.

**Roles:** the Python program acts as the **MySQL client** and the MySQL server holds the database (see Chapter 10).

### Setup and import
- Install the connector once: `pip install mysql-connector-python` (for the `pymysql` library used in the book: `pip install pymysql`). Appendix B of the book covers installation.
- Import in the program:
```python
import mysql.connector          # or: import pymysql
```

### Steps of a database connectivity program
1. Import the connector module.
2. Open a **connection** to the MySQL server (`connect()`).
3. Create a **cursor** from the connection (`cursor()`).
4. Execute the SQL statement with the cursor (`execute()`).
5. For `SELECT`: fetch the results. For `INSERT`/`UPDATE`/`DELETE`: **commit** the changes.
6. Close the cursor, then close the connection.

---

### 1. Connecting: `mysql.connector.connect()`
```python
import mysql.connector

con = mysql.connector.connect(
    host="localhost",       # where the MySQL server runs
    user="root",            # MySQL user name
    password="pass",        # MySQL password (older code uses passwd=)
    database="school"       # database to use (optional)
)

if con.is_connected():
    print("Connected to MySQL")
else:
    print("Connection failed")
```
- `connect()` returns a **connection object**. Arguments: `host`, `user`, `password`, `database` (and `port`, which defaults to 3306).
- `con.is_connected()` returns `True` if the connection is open (this method exists in `mysql.connector`).
- With **pymysql** the call is the same except for the module name: `pymysql.connect(host="localhost", user="root", password="pass", database="school")`. The cursor methods work the same way. (pymysql checks the connection with `con.open`.)
- If `database` is left out, you connect to the server only, which is needed to create a new database:
```python
con = mysql.connector.connect(host="localhost", user="root", password="pass")
cur = con.cursor()
cur.execute("CREATE DATABASE IF NOT EXISTS school")
cur.execute("USE school")
```

**Connection object: key methods**
| Method | Purpose |
|---|---|
| `cursor()` | Creates a cursor for running queries |
| `commit()` | Permanently saves the changes made by `INSERT`/`UPDATE`/`DELETE` |
| `rollback()` | Cancels the changes made since the last `commit()` |
| `close()` | Closes the connection |
| `is_connected()` | Checks whether the connection is open |

---

### 2. The cursor
A **cursor** is the object that sends SQL statements to the server and holds the results, which you then read row by row (it works like a pointer over the result set).
```python
cur = con.cursor()
cur.execute("SELECT * FROM STUDENT")
```

**Cursor: key methods and attributes**
| Name | Purpose |
|---|---|
| `execute(query, params)` | Runs one SQL statement |
| `fetchone()` | Returns the **next row** as a tuple, or `None` if no rows are left |
| `fetchmany(n)` | Returns the next **n rows** as a list of tuples |
| `fetchall()` | Returns **all remaining rows** as a list of tuples |
| `rowcount` | Number of rows affected (`INSERT`/`UPDATE`/`DELETE`) or retrieved (`SELECT`) |
| `close()` | Closes the cursor |

**Fetching results**
```python
cur.execute("SELECT * FROM STUDENT")

row = cur.fetchone()           # first row, e.g. (1, 'Aman', 85, 'Delhi')
some = cur.fetchmany(2)        # next 2 rows
rest = cur.fetchall()          # everything that is left
print(cur.rowcount)            # rows retrieved so far
```
- Rows come back as **tuples**, so `row[0]` is the first column, `row[1]` the second, and so on.
- The cursor moves forward only. Once rows are fetched they are consumed, so a second `fetchall()` returns an empty list `[]`. Run `execute()` again to read the data again.
- For `SELECT`, call `rowcount` **after** `fetchall()` (or use `len(rows)`) to get the number of rows reliably.
- Always fetch the result of a `SELECT` before running another query on the same cursor; otherwise MySQL may report an "unread result" error.

**Displaying all records**
```python
cur.execute("SELECT * FROM STUDENT")
rows = cur.fetchall()
for r in rows:
    print(r)
print("Total records:", len(rows))
```

---

### 3. Parameterised queries (passing values into SQL)
Values entered by the user must be passed into the query. There are two ways.

**(a) Parameterised query, `%s` placeholders (recommended)**
```python
roll = int(input("Roll no: "))
cur.execute("SELECT * FROM STUDENT WHERE RollNo = %s", (roll,))
print(cur.fetchone())
```
- Use `%s` as the placeholder for **every** data type (numbers, strings, dates), and do **not** put quotes around it.
- The values go in a **tuple** as the second argument. A tuple with one value needs a trailing comma: `(roll,)`.
- The connector handles quoting and special characters correctly and protects against SQL injection.

**(b) Building the string yourself (`format()` / f-string / `%` operator)**
```python
name = input("Name: ")
q = "SELECT * FROM STUDENT WHERE Name = '{}'".format(name)    # text values need quotes
cur.execute(q)
```
This is accepted in some textbooks, but it is unsafe. If a user types `x' OR '1'='1` as the name, the query becomes `... WHERE Name = 'x' OR '1'='1'`, which returns **every** row (SQL injection). Prefer the parameterised form.

---

### 4. INSERT, UPDATE and DELETE (and when to commit)

**INSERT**
```python
cur.execute("INSERT INTO STUDENT VALUES (%s, %s, %s, %s)",
            (7, "Gauri", 88, "Delhi"))
con.commit()
```

**UPDATE**
```python
cur.execute("UPDATE STUDENT SET Marks = %s WHERE RollNo = %s", (95, 7))
con.commit()
print(cur.rowcount, "record(s) updated")
```

**DELETE**
```python
cur.execute("DELETE FROM STUDENT WHERE RollNo = %s", (7,))
con.commit()
print(cur.rowcount, "record(s) deleted")
```

**When to commit**
| Statement | Needs `con.commit()`? |
|---|---|
| `SELECT` | No (it only reads data) |
| `INSERT`, `UPDATE`, `DELETE` | **Yes.** Without it the change stays temporary and is lost when the connection closes |
| `CREATE`, `ALTER`, `DROP` (DDL) | No. MySQL saves these automatically |

- By default the connector does **not** auto-commit, so `commit()` has to be called after DML statements.
- You can run several DML statements and call `commit()` **once**; they are then saved together as one transaction.
- `con.rollback()` undoes everything since the last commit, which is useful if something goes wrong in the middle.
- Always call `commit()` on the **connection** (`con.commit()`), not on the cursor.

**Safe pattern with rollback**
```python
try:
    cur.execute("INSERT INTO STUDENT VALUES (%s, %s, %s, %s)", (8, "Hari", 70, "Pune"))
    cur.execute("UPDATE STUDENT SET Marks = Marks + 5 WHERE City = %s", ("Pune",))
    con.commit()                       # both succeed together
except Exception as e:
    con.rollback()                     # neither is saved if anything fails
    print("Error:", e)
```

---

### 5. Closing: `cursor.close()` and `con.close()`
```python
cur.close()      # close the cursor first
con.close()      # then close the connection
```
- Closing releases memory and the server connection. Do it when all work is finished.
- **Order:** cursor first, then connection. After `con.close()` the cursor can no longer be used.
- Make sure `commit()` has been called **before** closing, otherwise uncommitted changes are lost.

---

### 6. Complete menu-driven program
```python
import mysql.connector

con = mysql.connector.connect(host="localhost", user="root",
                              password="pass", database="school")
cur = con.cursor()

def add_student():
    roll = int(input("Roll no: "))
    name = input("Name: ")
    marks = int(input("Marks: "))
    city = input("City: ")
    cur.execute("INSERT INTO STUDENT VALUES (%s, %s, %s, %s)",
                (roll, name, marks, city))
    con.commit()
    print("Record added")

def show_students():
    cur.execute("SELECT * FROM STUDENT")
    for row in cur.fetchall():
        print(row)

def update_marks():
    roll = int(input("Roll no: "))
    marks = int(input("New marks: "))
    cur.execute("UPDATE STUDENT SET Marks = %s WHERE RollNo = %s", (marks, roll))
    con.commit()
    print(cur.rowcount, "record(s) updated")

def delete_student():
    roll = int(input("Roll no: "))
    cur.execute("DELETE FROM STUDENT WHERE RollNo = %s", (roll,))
    con.commit()
    print(cur.rowcount, "record(s) deleted")

while True:
    print("\n1. Add  2. Show  3. Update  4. Delete  5. Exit")
    ch = input("Choice: ")
    if ch == "1":
        add_student()
    elif ch == "2":
        show_students()
    elif ch == "3":
        update_marks()
    elif ch == "4":
        delete_student()
    elif ch == "5":
        break
    else:
        print("Invalid choice")

cur.close()
con.close()
```

---

### 7. Common errors
| Error / problem | Likely cause |
|---|---|
| `Access denied for user` | Wrong user name or password |
| `Unknown database 'xyz'` | The database does not exist yet |
| `ProgrammingError` | Mistake in the SQL (spelling, missing quotes, missing table) |
| `IntegrityError` | Duplicate primary key or a broken foreign key |
| `ModuleNotFoundError` | The connector is not installed (`pip install ...`) |
| Changes missing after the program ends | `commit()` was never called |
| "Unread result found" | A `SELECT` result was not fetched before the next query |

### Quick reference
| Task | Code |
|---|---|
| Connect | `con = mysql.connector.connect(host=..., user=..., password=..., database=...)` |
| Create cursor | `cur = con.cursor()` |
| Run SQL | `cur.execute(query, (values,))` |
| One / some / all rows | `fetchone()` / `fetchmany(n)` / `fetchall()` |
| Rows affected or fetched | `cur.rowcount` |
| Save DML changes | `con.commit()` |
| Undo changes | `con.rollback()` |
| Close | `cur.close()` then `con.close()` |

**Exam traps**
- Forgetting `con.commit()` after `INSERT`, `UPDATE` or `DELETE`.
- Putting quotes around `%s` or passing a single value without the trailing comma.
- Using string formatting for user input instead of a parameterised query (injection risk).
- Calling `fetchall()` twice and expecting the rows the second time.
- Closing the connection before the cursor, or using the cursor after `con.close()`.
- Calling `commit()` on the cursor instead of the connection.

**Project tie-in:** this chapter plus Chapter 6 (file handling) and Chapters 10 to 13 (SQL) are what the practical project is built from: a menu-driven program backed by a MySQL table.

---

## Appendix: Frequently Asked "Differentiate Between" Questions (2 marks)

Each row gives the two points that usually earn full marks. Fuller tables are in the chapters named in brackets.

**Python**
| Differentiate | Point 1 | Point 2 |
|---|---|---|
| Mutable vs immutable (Ch 1) | Mutable objects can be changed in place (list, dict) | Immutable objects cannot (int, str, tuple) |
| List vs tuple (Ch 2) | List is mutable, written in `[ ]` | Tuple is immutable, written in `( )`, and is faster |
| `sort()` vs `sorted()` (Ch 2) | `L.sort()` sorts the list in place and returns `None` | `sorted(L)` returns a new sorted list and leaves `L` unchanged |
| Local vs global variable (Ch 3) | Local is created inside a function and exists only there | Global is created outside functions and is visible everywhere (modify it inside a function with `global`) |
| Parameter vs argument (Ch 3) | Parameter is the variable in the function definition | Argument is the actual value passed in the call |
| `break` vs `continue` (Ch 1) | `break` ends the loop completely | `continue` skips to the next iteration |
| `import m` vs `from m import f` (Ch 4) | Call as `m.f()` | Call directly as `f()` |
| Syntax error vs exception (Ch 5) | Syntax error is found before running and stops the program from starting | Exception occurs at run time in valid code |
| `append()` vs `extend()` (Ch 2) | `append(x)` adds `x` as one element | `extend(seq)` adds each element of `seq` |

**Files**
| Differentiate | Point 1 | Point 2 |
|---|---|---|
| Text vs binary file (Ch 6) | Text stores readable characters with line endings | Binary stores raw bytes (used with `pickle`) |
| `'w'` vs `'a'` mode (Ch 6) | `'w'` erases existing content | `'a'` keeps content and adds at the end |
| `read()` vs `readline()` vs `readlines()` (Ch 6) | `read()` gives the whole file as one string | `readline()` gives one line; `readlines()` gives a list of all lines |
| `write()` vs `writelines()` (Ch 6) | `write()` writes one string | `writelines()` writes a list of strings (neither adds `\n`) |
| `tell()` vs `seek()` (Ch 6) | `tell()` returns the current file pointer position | `seek(offset, whence)` moves the pointer |
| `pickle.dump()` vs `pickle.load()` (Ch 6) | `dump()` writes an object to a binary file | `load()` reads the next object back |
| Stack vs queue (Ch 7) | Stack is LIFO: insert and delete at the same end (top) | Queue is FIFO: insert at the rear, delete from the front |

**Networks**
| Differentiate | Point 1 | Point 2 |
|---|---|---|
| LAN vs WAN (Ch 8) | LAN covers a building or campus, faster, privately owned | WAN covers cities and countries, slower, uses leased or public links |
| Guided vs unguided media (Ch 8) | Guided uses a physical cable | Unguided travels through air or space |
| Circuit vs packet switching (Ch 8) | Circuit uses a dedicated path for the whole session | Packet splits data into packets that take independent routes |
| IP address vs MAC address (Ch 8) | IP is a logical address, can change | MAC is a physical address fixed in the NIC |
| Hub vs switch (Ch 9) | Hub broadcasts to all ports | Switch sends only to the intended port |
| Router vs bridge (Ch 9) | Router connects different networks using IP addresses | Bridge connects LAN segments using MAC addresses |
| POP3 vs IMAP (Ch 9) | POP3 downloads mail to one device | IMAP keeps mail on the server, synced on all devices |
| HTTP vs HTTPS (Ch 9) | HTTP sends data as plain text | HTTPS encrypts data using SSL/TLS |
| HTML vs XML (Ch 9) | HTML displays data with predefined tags | XML stores and carries data with user-defined tags |
| Hacker vs cracker (Ch 9) | Hacker finds weaknesses, often to improve security | Cracker breaks in to steal or damage |

**Databases and SQL**
| Differentiate | Point 1 | Point 2 |
|---|---|---|
| Degree vs cardinality (Ch 10) | Degree is the number of columns (attributes) | Cardinality is the number of rows (tuples) |
| Primary vs candidate vs alternate key (Ch 10) | Primary key is the chosen candidate key (unique, not NULL) | Alternate keys are the candidate keys that were not chosen |
| Primary key vs foreign key (Ch 10) | Primary key uniquely identifies a row in its own table | Foreign key refers to the primary key of another table |
| `CHAR` vs `VARCHAR` (Ch 11) | `CHAR(n)` is fixed length and pads with spaces | `VARCHAR(n)` is variable length and uses only the space needed |
| `UNIQUE` vs `DISTINCT` (Ch 11) | `UNIQUE` is a constraint that prevents duplicate values being stored | `DISTINCT` is a `SELECT` keyword that removes duplicates from the result |
| Primary key vs `UNIQUE` (Ch 12) | Primary key: one per table, no NULL | `UNIQUE`: many per table, NULL allowed |
| `DELETE` vs `DROP TABLE` (Ch 12) | `DELETE` removes selected rows; the table stays | `DROP TABLE` removes the table structure and data |
| `ALTER` vs `UPDATE` (Ch 12) | `ALTER` changes the structure of a table | `UPDATE` changes the data in rows |
| DDL vs DML (Ch 10/12) | DDL defines structure (`CREATE`, `ALTER`, `DROP`) | DML changes data (`INSERT`, `UPDATE`, `DELETE`) |
| **`WHERE` vs `HAVING`** (Ch 13) | `WHERE` filters rows before grouping; no aggregates | `HAVING` filters groups after `GROUP BY`; aggregates allowed |
| Cartesian product vs equi-join (Ch 13) | Cartesian product pairs every row with every row | Equi-join keeps only the rows whose join columns match |
| `COUNT(*)` vs `COUNT(col)` (Ch 13) | `COUNT(*)` counts all rows | `COUNT(col)` counts only rows where `col` is not NULL |
| `fetchone()` vs `fetchall()` (Ch 14) | `fetchone()` returns the next single row | `fetchall()` returns all remaining rows as a list |
| `commit()` vs `rollback()` (Ch 14) | `commit()` permanently saves the changes | `rollback()` cancels the changes since the last commit |

---

