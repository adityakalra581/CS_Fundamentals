# Periodic Test-2 (2026-2027), Class XII Computer Science: Answers and Explanations

**Time:** 2 hours | **Maximum Marks:** 40

Question names and table names are used exactly as printed in the paper, including its spellings (`add_emplyoee`, `TRANSCATION`). Marks are shown next to each question, with a suggested split in brackets.

| Q | Marks | Topic |
|---|---|---|
| 1 | 1 | Operator precedence |
| 2 | 1 | List method `index()` |
| 3 | 1 | `sorted()` vs `sort()` |
| 4 | 2 | Basic MySQL commands |
| 5 | 2 | UNIQUE vs DISTINCT |
| 6 | 2 | ALTER TABLE |
| 7 | 2 | Dictionary function |
| 8 | 2 | Output prediction (strings, lists) |
| 9 | 3 | Text file handling |
| 10 | 3 | Relational model terms |
| 11 | 4 | SQL queries on one table |
| 12 | 3 | SQL on two tables, UPDATE |
| 13 | 3 | Python-MySQL connectivity |
| 14 | 3 | CSV file handling |
| 15 | 4 | Binary file handling |
| 16 | 4 | Stack |

---

## Q1. (1 mark)
```python
print(1*2**3**2/2)
```

**Answer:** `256.0`

**Explanation:**
1. `**` has the highest precedence here and works **right to left**, so `3**2` is done first: `3**2 = 9`.
2. Then `2**9 = 512`.
3. `*` and `/` have the same precedence and work **left to right**: `1 * 512 = 512`, then `512 / 2 = 256.0`.
4. `/` always gives a `float`, so the answer is `256.0`, not `256`.

**Common mistake:** doing `(2**3)**2 = 64`. Exponentiation is right-associative.

---

## Q2. (1 mark)
Find the index of the first occurrence of 10 in `mylist=[1,10,20,50,10,1]`.

**Answer:**
```python
mylist.index(10)       # 1
```

**Explanation:** `list.index(x)` returns the index of the **first** matching element. 10 first appears at position 1 (indexing starts at 0), so the result is `1`. To display it: `print(mylist.index(10))`.

---

## Q3. (1 mark)
Print the elements of list `L2` in descending order **without making any change in it**.

**Answer:**
```python
print(sorted(L2, reverse=True))
```

**Explanation:**
- `sorted()` returns a **new** sorted list and leaves `L2` unchanged, which is exactly what the question asks.
- `L2.sort(reverse=True)` would sort `L2` **in place** (it changes the original list), so it is wrong here.

---

## Q4. (2 marks)
Write MySQL commands to (i) create a database named CBSE, (ii) show the schema of table KVS.

**Answer:**
```sql
-- (i)
CREATE DATABASE CBSE;

-- (ii)
DESCRIBE KVS;
```
`DESC KVS;` is also accepted. *(1 mark each)*

**Explanation:**
- `CREATE DATABASE name;` creates a new database. To work inside it, use `USE CBSE;`.
- `DESCRIBE` (or `DESC`) shows the structure of a table: column names, data types, whether NULL is allowed, keys and defaults. This is what "schema of the table" means here.

---

## Q5. (2 marks)
Differentiate between UNIQUE and DISTINCT in SQL with a suitable example.

**Answer:**

| | UNIQUE | DISTINCT |
|---|---|---|
| What it is | A **constraint** on a column | A **keyword** used in a `SELECT` query |
| Purpose | Stops duplicate values from being stored in the column | Removes duplicate values from the **output** of a query |
| Used in | `CREATE TABLE` / `ALTER TABLE` | `SELECT` |
| Effect on the table | Controls what can be entered into the table | The stored data is not changed |

**Example:**
```sql
-- UNIQUE: no two students can have the same email
CREATE TABLE Student (
    RollNo INT PRIMARY KEY,
    Email  VARCHAR(40) UNIQUE,
    City   VARCHAR(20)
);

-- DISTINCT: show each city only once, even if many students live there
SELECT DISTINCT City FROM Student;
```
*(1 mark for the difference, 1 mark for the example)*

---

## Q6. (2 marks)
(i) Add a column "Address" of type VARCHAR(20) to the existing table "Teacher".
(ii) Make the column S_id the primary key of the existing table "Student".

**Answer:**
```sql
-- (i)
ALTER TABLE Teacher ADD Address VARCHAR(20);

-- (ii)
ALTER TABLE Student ADD PRIMARY KEY (S_id);
```
*(1 mark each)*

**Explanation:**
- `ALTER TABLE ... ADD column datatype` adds a new column.
- `ALTER TABLE ... ADD PRIMARY KEY (column)` makes an existing column the primary key. This works only if the column has no NULLs and no duplicate values, and if the table does not already have a primary key.
- `ALTER TABLE Student MODIFY S_id INT PRIMARY KEY;` is also accepted (assuming S_id is an integer).

---

## Q7. (2 marks)
Write a function `add_emplyoee()` that accepts a dictionary `D` (employee number as key; name and department as value). It should add a new key-value pair. If the employee number already exists, print "Employee already exists" instead of updating it.

**Answer:**
```python
def add_emplyoee(D):
    eno = int(input("Enter employee number: "))
    if eno in D:
        print("Employee already exists")
    else:
        name = input("Enter name: ")
        dept = input("Enter department: ")
        D[eno] = [name, dept]
        print("Employee added")
```

**Sample run:**
```python
D = {101: ["Asha", "HR"], 102: ["Ravi", "IT"]}
add_emplyoee(D)      # enter 101 -> Employee already exists
add_emplyoee(D)      # enter 103, Meera, Sales -> Employee added
print(D)             # {101: ['Asha', 'HR'], 102: ['Ravi', 'IT'], 103: ['Meera', 'Sales']}
```

**Explanation:**
- `eno in D` checks whether the **key** is present. A plain assignment `D[eno] = ...` would silently overwrite an existing employee, which the question forbids, so the check must come first.
- The value (name and department) is stored together as a list (a tuple is also fine).
- The dictionary is mutable, so the changes made inside the function are visible outside it; no `return` is needed.

*(1 mark for the existence check, 1 mark for adding the pair)*

---

## Q8. (2 marks)
Predict the output:
```python
rivers = ["Ganga", "Yamuna", "Narmada", "Godavari", "Brahmaputra", "Kaveri"]
result = []
for river in rivers:
    if river[0] in 'GK':
        result.append(river[-2:].upper())
print(result)
```

**Answer:** `['GA', 'RI', 'RI']`

**Explanation (trace):**

| river | `river[0]` | In `'GK'`? | `river[-2:]` | After `upper()` |
|---|---|---|---|---|
| Ganga | G | Yes | ga | **GA** |
| Yamuna | Y | No | | skipped |
| Narmada | N | No | | skipped |
| Godavari | G | Yes | ri | **RI** |
| Brahmaputra | B | No | | skipped |
| Kaveri | K | Yes | ri | **RI** |

- `river[0]` is the first letter; `in 'GK'` checks whether it is G or K.
- `river[-2:]` gives the last two characters.

---

## Q9. (3 marks)
Write a function `countwords()` to read the text file "story.txt" and display those words which are exactly four characters long.

**Answer:**
```python
def countwords():
    with open("story.txt", "r") as f:
        for line in f:
            for word in line.split():
                if len(word) == 4:
                    print(word)

countwords()
```

**Explanation:**
- `open(..., "r")` opens the file for reading; `with` closes it automatically.
- Reading line by line with `for line in f` is memory-friendly.
- `line.split()` breaks a line into words, and `len(word) == 4` selects the four-letter words.

**Marking split:** opening the file correctly (1), reading words (1), length check and display (1).

**Improved version (handles punctuation and also counts):**
```python
def countwords():
    count = 0
    with open("story.txt", "r") as f:
        for line in f:
            for word in line.split():
                word = word.strip('.,;:!?"\'()')    # "come," would otherwise count as 5 characters
                if len(word) == 4:
                    print(word)
                    count += 1
    print("Number of four-letter words:", count)
```
The basic version is enough for full marks; mention the punctuation point if the student wants to show extra care.

---

## Q10. (3 marks)
Table **STORE**:

| SCODE | SNAME | SQTY | SRATE |
|---|---|---|---|
| 1 | Eraser | 1150 | 10 |
| 2 | Pen | 2000 | 15 |
| 3 | Pencil | 2500 | 20 |
| 4 | Ball pen | 4500 | 35 |

**(i) Most appropriate column for the primary key**

**Answer:** `SCODE` *(1 mark)*

**Explanation:** A primary key must be unique and never NULL. `SCODE` is a code made for identifying each item. `SNAME` is also unique in this sample, but names can repeat in real data (two different products can share a name), and `SQTY` and `SRATE` can easily repeat.

**(ii) Degree**

**Answer:** The **degree** of a relation is the number of **attributes (columns)** in it. The degree of STORE is **4** (SCODE, SNAME, SQTY, SRATE). *(1 mark)*

**(iii) Tuple and cardinality**

**Answer:** A **tuple** is a **row (record)** of a relation. The **cardinality** is the number of tuples (rows). The cardinality of STORE is **4**. *(1 mark)*

**Quick memory aid:** Degree = columns, Cardinality = rows. Here both happen to be 4, so make sure the student gives the reason and not just the number.

---

## Q11. (4 marks)
Table **DOCTOR**:

| CODE | NAME | DEPARTMENT | GENDER | YEARS |
|---|---|---|---|---|
| 101 | SAHIL | ENT | M | 10 |
| 104 | LOKESH | CARDIOLOGY | M | 15 |
| 103 | SNEHA | MEDICINE | F | 12 |
| 102 | MOHAN | ENT | M | 11 |
| 108 | PRATAP | SKIN | M | 5 |
| 110 | ARPITA | MEDICINE | F | 4 |
| 107 | RAHUL | CARDIOLOGY | M | 9 |
| 115 | VIDYA | MEDICINE | F | 18 |
| 106 | SITA | ENT | F | 13 |

**(i) NAME of doctors whose name contains 'A' and have more than 10 years of experience** *(1 mark)*
```sql
SELECT NAME FROM DOCTOR WHERE NAME LIKE '%A%' AND YEARS > 10;
```
Output: SNEHA, MOHAN, VIDYA, SITA

Why: `%A%` means "an A anywhere in the name", and `YEARS > 10` means strictly more than 10. SAHIL contains an A but has exactly 10 years, so he is excluded. LOKESH has 15 years but no A.

**(ii) Number of doctors in each department** *(1 mark)*
```sql
SELECT DEPARTMENT, COUNT(*) FROM DOCTOR GROUP BY DEPARTMENT;
```
Output:

| DEPARTMENT | COUNT(*) |
|---|---|
| ENT | 3 |
| CARDIOLOGY | 2 |
| MEDICINE | 3 |
| SKIN | 1 |

Why: `GROUP BY` forms one group per department and `COUNT(*)` counts the rows in each group.

**(iii) Name of doctors in decreasing order** *(1 mark)*
```sql
SELECT NAME FROM DOCTOR ORDER BY NAME DESC;
```
Output: VIDYA, SNEHA, SITA, SAHIL, RAHUL, PRATAP, MOHAN, LOKESH, ARPITA

Why: `ORDER BY ... DESC` sorts from Z to A. (The question is read as "names in decreasing alphabetical order".)

**(iv) All information of female doctors having experience less than 5 years** *(1 mark)*
```sql
SELECT * FROM DOCTOR WHERE GENDER = 'F' AND YEARS < 5;
```
Output: `110 | ARPITA | MEDICINE | F | 4`

Why: `*` shows all columns. Both conditions must be true (`AND`). Only ARPITA is female with fewer than 5 years.

---

## Q12. (3 marks)
**CONSUMER**

| ANO | NAME | BALANCE | GENDER |
|---|---|---|---|
| 1 | Ram | 10000 | M |
| 2 | Mohan | 20000 | F |
| 3 | Anita | 30000 | F |

**TRANSCATION** (spelled as in the paper)

| ANO | TID | TYPE | TAMOUNT |
|---|---|---|---|
| 1 | 11 | Credit | 1000 |
| 5 | 12 | Debit | 2000 |
| 2 | 13 | Credit | 3000 |

**(i) Cartesian product of both tables** *(1 mark)*
```sql
SELECT * FROM CONSUMER, TRANSCATION;
```
Why: listing both tables with no join condition pairs every row of CONSUMER with every row of TRANSCATION. The result has 3 x 3 = **9 rows** and 4 + 4 = **8 columns** (ANO appears twice). `SELECT * FROM CONSUMER CROSS JOIN TRANSCATION;` is equivalent.

**(ii) Name, Type and Gender of those consumers whose Type is Credit** *(1 mark)*
```sql
SELECT NAME, TYPE, GENDER
FROM CONSUMER C, TRANSCATION T
WHERE C.ANO = T.ANO AND TYPE = 'Credit';
```
Output:

| NAME | TYPE | GENDER |
|---|---|---|
| Ram | Credit | M |
| Mohan | Credit | F |

Why: the two tables are linked through **ANO**, so the join condition `C.ANO = T.ANO` is needed. Without it you would get a Cartesian product. The extra condition keeps only the Credit transactions. ANO 5 appears only in TRANSCATION (no matching consumer) and Anita (ANO 3) has no transaction, so neither appears. `C.` and `T.` are table aliases; they are needed in `C.ANO = T.ANO` because ANO exists in both tables.

**(iii) Increase the balance of all consumers by 1000 whose gender is Female** *(1 mark)*
```sql
UPDATE CONSUMER SET BALANCE = BALANCE + 1000 WHERE GENDER = 'F';
```
Result: Mohan becomes 21000 and Anita becomes 31000; Ram stays at 10000.

Why: `UPDATE` changes existing rows, `BALANCE + 1000` adds to the current value, and `WHERE` limits the change to female consumers. Without `WHERE`, every consumer's balance would change.

---

## Q13. (3 marks)
Python-MySQL: in database `WarehouseDB`, table `product_inventory(Item_code, Product_name, Quantity, Cost)`. Username `admin_user`, password `warehouse2024`, host `localhost`. Change the Quantity to 91 for Item_code 208.

**Answer:**
```python
import mysql.connector

con = mysql.connector.connect(
    host="localhost",
    user="admin_user",
    password="warehouse2024",
    database="WarehouseDB"
)
cur = con.cursor()

cur.execute("UPDATE product_inventory SET Quantity = %s WHERE Item_code = %s",
            (91, 208))
con.commit()
print(cur.rowcount, "record(s) updated")

cur.close()
con.close()
```

**Explanation:**
1. **Import** the connector module.
2. **Connect** with the given host, user, password and database name.
3. Create a **cursor** and **execute** the `UPDATE` statement. `%s` placeholders with a tuple of values is the recommended style. Writing the values directly in the query also works: `"UPDATE product_inventory SET Quantity = 91 WHERE Item_code = 208"`.
4. **`con.commit()`** is essential. `UPDATE` is a DML statement, and without a commit the change is not saved permanently.
5. Close the cursor, then the connection.

**Marking split:** correct import and connection (1), correct UPDATE query with execute (1), `commit()` (1).

If the student's book uses `pymysql`, `import pymysql` and `pymysql.connect(...)` with the same arguments is equally correct.

---

## Q14. (3 marks)
Write a program that defines and calls two functions:
(i) `Add_book()`: accepts values from the user and inserts a book record (list with B_id, B_name, B_price) into the CSV file `books.csv`.
(ii) `Search_Book()`: displays the records of all books having a price more than 1000.

**Answer:**
```python
import csv

def Add_book():
    b_id = int(input("Enter Book ID: "))
    b_name = input("Enter Book name: ")
    b_price = float(input("Enter Book price: "))
    record = [b_id, b_name, b_price]
    with open("books.csv", "a", newline="") as f:
        csv.writer(f).writerow(record)
    print("Record added")

def Search_Book():
    with open("books.csv", "r") as f:
        for row in csv.reader(f):
            if float(row[2]) > 1000:
                print(row)

Add_book()
Search_Book()
```

**Explanation:**
- `"a"` mode **appends** a new record at the end, so older records are kept. Using `"w"` would erase the file each time.
- `newline=""` prevents blank lines between rows on Windows.
- `csv.writer(f).writerow(record)` writes one row, where the list `[id, name, price]` becomes one line of the file.
- `csv.reader` gives every row as a list of **strings**, so the price must be converted (`float(row[2])`) before comparing with 1000. Comparing a string with a number would raise a `TypeError`.
- `Search_Book()` expects the file to exist, so `Add_book()` is called first. The question asks to **define and call** both functions, so the two calls at the end are part of the answer.

**Marking split:** `Add_book()` (1.5), `Search_Book()` (1), calling both functions (0.5).

---

## Q15. (4 marks)
A librarian keeps records of books with Book_ID, Book_Title, Author_Name and Price. Write functions to (i) input book data and append it to the binary file `book.dat`, and (ii) update the price of all books written by "R.K. Narayan" to 500.

**Answer:**
```python
import pickle

def add_book():
    book_id = int(input("Enter Book ID: "))
    title = input("Enter Book Title: ")
    author = input("Enter Author Name: ")
    price = float(input("Enter Price: "))
    record = [book_id, title, author, price]
    with open("book.dat", "ab") as f:
        pickle.dump(record, f)
    print("Record added")

def update_price():
    records = []
    with open("book.dat", "rb") as f:
        try:
            while True:
                records.append(pickle.load(f))
        except EOFError:
            pass

    count = 0
    for rec in records:
        if rec[2] == "R.K. Narayan":
            rec[3] = 500
            count += 1

    with open("book.dat", "wb") as f:
        for rec in records:
            pickle.dump(rec, f)
    print(count, "record(s) updated")
```

**Explanation:**

*(i) Appending*
- Each book is stored as a list `[Book_ID, Book_Title, Author_Name, Price]`.
- `"ab"` opens the binary file in **append** mode, so existing records are kept. Using `"wb"` would wipe them.
- `pickle.dump(record, f)` writes one record.

*(ii) Updating*
1. Read **all** records into a list. `pickle.load()` is called repeatedly until `EOFError` signals the end of the file.
2. Change the price (`rec[3]`) of every record whose author (`rec[2]`) is "R.K. Narayan". The loop does **not** stop at the first match, because the question says "**all** books".
3. Rewrite the whole file in `"wb"` mode with the modified records. This is the safe method because a binary file cannot simply have one record edited inside the text.

**Marking split:** `add_book()` with append mode and `dump` (2), `update_price()` reading, updating and rewriting (2).

**Alternative for (ii), in place using `tell()` and `seek()`:**
```python
def update_price():
    with open("book.dat", "rb+") as f:
        try:
            while True:
                pos = f.tell()                 # where this record starts
                rec = pickle.load(f)
                if rec[2] == "R.K. Narayan":
                    rec[3] = 500.0             # same type as before (float), so same size in bytes
                    f.seek(pos)                # go back to the start of this record
                    pickle.dump(rec, f)        # overwrite it
        except EOFError:
            pass
```
This works only when the updated record takes exactly the same number of bytes as the old one. If the price was stored as a float, `500.0` keeps the size the same, but writing the int `500` instead would change the size and overwrite part of the next record. The read-all-and-rewrite method above has no such risk, so prefer it in an exam.

---

## Q16. (4 marks)
A stack `ClrStack` holds records of colors, each a tuple `(ColorName, RED, GREEN, BLUE)`, for example `('Yellow', 237, 250, 68)`. Write (i) `push_Clr(ClrStack, new_Clr)` to push a new record, and (ii) `pop_Clr(ClrStack)` to pop the topmost record and return it; if the stack is empty, display "Underflow".

**Answer:**
```python
def push_Clr(ClrStack, new_Clr):
    ClrStack.append(new_Clr)

def pop_Clr(ClrStack):
    if len(ClrStack) == 0:
        print("Underflow")
    else:
        return ClrStack.pop()
```

**Sample run:**
```python
ClrStack = []
push_Clr(ClrStack, ('Yellow', 237, 250, 68))
push_Clr(ClrStack, ('Red', 255, 0, 0))
print(pop_Clr(ClrStack))     # ('Red', 255, 0, 0)   (last in, first out)
print(pop_Clr(ClrStack))     # ('Yellow', 237, 250, 68)
pop_Clr(ClrStack)            # prints: Underflow
```

**Explanation:**
- A stack follows **LIFO** (Last In, First Out). With a list, the **end** of the list is the top of the stack: `append()` pushes and `pop()` removes from that end.
- The record is a tuple, so it is pushed as one item (`ClrStack.append(new_Clr)`), not split into four.
- Calling `pop()` on an empty list raises an `IndexError`, so the emptiness check comes first. `if not ClrStack:` is an equivalent test.
- The function must **return** the popped record on success and **print "Underflow"** only when the stack is empty.

**Marking split:** `push_Clr` (1.5), emptiness check with "Underflow" (1.5), `pop()` and return (1).

---

## Common mistakes to watch for in this paper
- Q1: using `(2**3)**2`; the answer is `256.0` and not `256`.
- Q3: using `L2.sort(reverse=True)`, which changes the list.
- Q5: describing DISTINCT as a constraint, or UNIQUE as a query keyword.
- Q8: forgetting that `upper()` is applied, so the output is `'GA'` and not `'ga'`.
- Q11(i): using `YEARS >= 10`, which wrongly includes SAHIL.
- Q12(ii): forgetting the join condition `C.ANO = T.ANO`.
- Q13: forgetting `con.commit()` after `UPDATE`.
- Q14: forgetting `newline=""`, or comparing the CSV price (a string) with 1000 without converting.
- Q15: opening `book.dat` in `"wb"` when appending, or stopping at the first match when updating.
- Q16: forgetting the empty-stack check before `pop()`.
