# Class 12 CS (083): Programming Questions

**Contents**
- Part A: Python programs (P1 to P25), including stacks, text, binary and CSV file handling
- Part B: Python-MySQL connectivity programs (C1 to C6)
- Part C: SQL queries (S1 to S25)

Attempt each question on paper or in the editor first. The matching answers are in **class12-programming-answers.md** (same question numbers).

---

## Part A: Python Programs

**P1.** Write a function `is_prime(n)` that returns `True` if `n` is a prime number, otherwise `False`.

**P2.** Write a program to print the following pattern:
```
1
12
123
1234
```

**P3.** Write a program to accept a string and count the number of vowels, consonants, digits and spaces in it.

**P4.** Write a program to accept a sentence and display it with every word reversed. Example: `hello world` becomes `olleh dlrow`.

**P5.** Write a program to find the largest and the smallest elements of a list without using `max()` or `min()`.

**P6.** Write a function `unique(L)` that returns a new list with the duplicate elements removed, keeping the original order.

**P7.** Write a program to accept a sentence and display the frequency of each word using a dictionary. Ignore the case of letters.

**P8.** Write a function `stats(L)` that accepts a list of numbers and returns the total, the average and the highest value. Show how the function is called.

**P9.** Write a function `simple_interest(p, r, t=1)` that returns the simple interest, where the time `t` defaults to 1 year. Show a call that uses the default and a call that uses a keyword argument.

**P10.** Write a function `bubble_sort(L)` that sorts a list in ascending order using bubble sort.

**P11.** Write a program to display the first `n` terms of the Fibonacci series, where `n` is entered by the user.

**P12.** Write a program that keeps asking the user for two numbers and prints their quotient. Handle division by zero and non-numeric input using exception handling, and stop only when a valid division has been done.

**P13.** Write functions `push(item)`, `pop()`, `peek()` and `display()` to implement a stack using a list. `pop()` must report an underflow when the stack is empty.

**P14.** Write a function `balanced(expr)` that uses a stack to check whether the brackets `()`, `[]` and `{}` in an expression are balanced. It should return `True` or `False`.

**P15.** A list `N` contains integers. Write a function `push_multiples(N, stack)` to push all multiples of 5 from `N` into the stack, and a function `pop_all(stack)` to pop and display every element of the stack, ending with the message `Stack is empty`.

**P16.** Write a program to count the number of lines, words and characters in a text file `story.txt`.

**P17.** Write a function to count how many times the word "the" appears in a text file `story.txt`. Ignore the case.

**P18.** Write a program to copy all the lines of `source.txt` that do not start with the character `#` into a new file `clean.txt`.

**P19.** Write a function to display the longest word present in the text file `story.txt`.

**P20.** A binary file `students.dat` stores records as lists `[rollno, name, marks]`. Write a program to add `n` new records to this file (existing records must remain).

**P21.** Write a function `search(roll)` that searches for a roll number in `students.dat` and displays the record, or a message if it is not found.

**P22.** Write a function to display all records of `students.dat` having marks above 75, and print how many such records there are.

**P23.** Write a function `update_marks(roll, new_marks)` that updates the marks of the given roll number in `students.dat`.

**P24.** Write a program to create a CSV file `emp.csv` with the header `empid, name, salary` and store three employee records in it.

**P25.** Write a program to read `emp.csv` and display the records of employees whose salary is more than 45000, followed by the total salary of all employees.

---

## Part B: Python-MySQL Connectivity

**Use this table for C1 to C6.** Database: `school`. Table:

`STUDENT(RollNo INT PRIMARY KEY, Name VARCHAR(30), Marks INT, City VARCHAR(20))`

Assume MySQL runs on `localhost` with user `root` and password `pass`.

**C1.** Write a program to connect to the database and display all the records of the STUDENT table.

**C2.** Write a function that accepts the details of a new student from the user and inserts them into the STUDENT table. Use a parameterised query.

**C3.** Write a function that accepts a roll number and new marks, and updates the marks of that student. Display how many records were updated.

**C4.** Write a function that accepts a roll number and deletes that student's record from the table.

**C5.** Write a program to search for a student by name and display the record. Display a suitable message if no such student exists.

**C6.** Write a program that accepts a city name and displays all students from that city, followed by the number of records displayed.

---

## Part C: SQL Queries

**Use these tables for S1 to S25.**

**EMPLOYEE**
| EmpID | Name | Gender | Salary | DeptID | City | JoinDate |
|---|---|---|---|---|---|---|
| 1 | Sneha | F | 55000 | 10 | Delhi | 2020-03-15 |
| 2 | Rahul | M | 42000 | 20 | Mumbai | 2021-07-01 |
| 3 | Sandeep | M | 38000 | 10 | Pune | 2022-01-10 |
| 4 | Anjali | F | 47000 | 30 | Delhi | 2023-05-20 |
| 5 | Ritu | F | 29000 | 20 | NULL | 2019-11-11 |

**DEPARTMENT**
| DeptID | DeptName | Location |
|---|---|---|
| 10 | IT | Delhi |
| 20 | Sales | Mumbai |
| 30 | HR | Delhi |

**S1.** Write a query to create the table EMPLOYEE with: `EmpID` integer primary key; `Name` up to 30 characters, not null; `Gender` one character; `Salary` decimal with 2 decimal places, default 20000; `DeptID` integer; `City` up to 20 characters; `JoinDate` date.

**S2.** (a) Write a query to create the table DEPARTMENT with `DeptID` as primary key, `DeptName` (not null) and `Location`.
(b) Write a query to make `DeptID` of EMPLOYEE a foreign key referring to `DEPARTMENT(DeptID)`.

**S3.** Write a query to insert a new employee: 6, Karan, M, 36000, department 10, city Delhi, joined on 1 August 2023.

**S4.** Write a query to add a column `Email` of up to 40 characters to the EMPLOYEE table.

**S5.** Write a query to change the size of the `Name` column of EMPLOYEE to 40 characters (it must remain not null).

**S6.** Write a query to increase the salary of all employees of department 20 by 10%.

**S7.** Write a query to delete the records of all employees who live in Pune.

**S8.** Display the name and salary of employees earning more than 40000, with the highest salary first.

**S9.** Display the different cities in which employees live, without repetition.

**S10.** Display the details of employees whose name starts with the letter 'S'.

**S11.** Display the names of employees whose name contains the letters "an" anywhere.

**S12.** Display the names of employees who live in Delhi or Mumbai (use the `IN` operator).

**S13.** Display the names of employees whose salary is between 30000 and 50000 (both inclusive).

**S14.** Display the names of employees whose city is not known.

**S15.** Display each employee's name along with the annual salary (salary for 12 months) under the heading `AnnualSalary`.

**S16.** Display the names of employees who joined after 1 January 2022.

**S17.** Display the total number of employees, the total salary, the average salary, the maximum salary and the minimum salary.

**S18.** Display each department ID along with the number of employees in it.

**S19.** Display each department ID along with the average salary of its employees, only for those departments whose average salary is more than 35000.

**S20.** Display the number of male and female employees.

**S21.** Display the number of different cities in which the employees live.

**S22.** Display the name of each employee along with the name of their department.

**S23.** Display the names of employees of the 'IT' department who earn more than 40000.

**S24.** Display each department name along with the total salary paid to its employees.

**S25.** Create a view `DelhiEmployees` containing the `EmpID`, `Name` and `Salary` of employees who live in Delhi, and then write a query to display all the records from the view.

---

*End of questions*
