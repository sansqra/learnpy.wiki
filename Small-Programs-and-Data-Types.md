## What is a Programming?

Here's a diagram visualizing what it looks like
<br>
![Anatomy of a program](https://github.com/sansqra/learnpy/blob/a7e1ec529303ba0cc7f3164b656fec1fe3893fa6/wiki_media/small_programs_and_data/anatomy_of_a_program.png)

- The data that you wish to perform some operation on is passed to the computer along with the `instructions/code` that you write, to get an output.
- If your program has no errors, it executes the instructions you provided over the data and returns the desired result.

> Example: Writing a program that takes two numbers and adds them.

## What is Python?
- Like many programming languages out there, Python is one of the many that is known for its ease and community support in case you get stuck.
- In general, it helps you write programs quickly, and get work done quickly as compared to many other languages that have a steep learning curve.

---

## What do I keep in mind when learning Python to speed up my overall learning?
- Every language out there has grammar (syntax) and semantics, i.e a correct way to spell and/or form sentences & creating meaningful sentences.
- It's the same thing with Python. You've to learn the valid rules to write valid code, and then write code that is meaningful, i.e. doesn't have errors.

> Example: A program that would be valid in writing but invalid when executing, could be a program that does division. Dividing a number with Zero is an error, but you can still write it out in your program since it is valid.

---
NOTE:

- Code samples will be represented with ">>>" unless mentioned otherwise, to denote the IDLE UI.

---

## Python Variables

- Now that we know, that a program requires data to perform operations, we need to know how to store and use that data in our code.
- For that, we have variables.

```py

>>> age = 18
>>> print(age)
18

```
(Don't forget to hit enter after you finish typing to execute the instruction of creating the variable as shown in the snippet.)

- We can read this as "store 18 in some memory location and call that location age".
- The above code snippet, reserves a place in memory (the RAM in your computer) and references it with the name `age`.
- Every variable has a type that is associated with the data that is stored in it (here `age` is an integer). We will see this in the next section.
- The reason it is called `variable`, is because the value stored in `age` can be reassigned to something else, that is, the value can change/vary.

```py

>>> age = 18
>>> print(age)
18
>>> age = 55
>>> age # <- can also do this to avoid writing "print" in the IDLE env
55

```

NOTE: The "# ..." hash symbol followed by some text is known as a comment. And it is ignored by Python when executing code. It is used to leave a message for other developers, or for yourself for an explanation or reference.

---

## Python Data Types

- We have seen some number, in the `age` variable we created.
- Let's see its type
```py
>>> age = 18
>>> print(type(age)) # printing the type of the data stored in the variable 'age'
<class 'int'>
```
- We see that age has the type int.

- Let's see what other types exist.

```py

>>> type("hello")
<class 'str'>
>>> type('hello')
<class 'str'>
>>> type("hello123")
<class 'str'>
>>> type(1.3)
<class 'float'>
>>> type(True)
<class 'boolean'>
```
- Here we see that there are string, which are just text data, and are represented with double or single quotes. 
- There's also floating point numbers, that have a decimal point.
- There are also True/False types, known as booleans.

NOTE:
- Python Strings can contain numbers, spaces and special characters ( eg: "2434_sf lwt!`") as long as it is within single or double quotes.
- A single unit of a string is known as a character, i.e in the string "2hello", "2" is a character.

## Arithmetic Operations on `int` and `float`

Note: Using values directly without having them stored in any variables, like the examples shown below, eg: 9, "hello", 4.2 are known as **literals**
```py
>>> 8 + 1 # addition
9

>>> 9.3 + 6 # addition with floating point
15.3

>>> 1.2 - 1.3 # floating point subtraction: note computers are not very good with precision of floating points, hence this output
-0.10000000000000009

>>> 99 / 3 # division always returns floating point numbers.
33.0

>>> 99 / 4
24.75

>>> 99 // 4 # this is truncated division. It rounds down the floating point to the nearest integer.
24

>>> 4 * 5 # this is multiplication, it returns a float or int, depending on the type of values you provide. you can just check the type with: type(4 * 5)
20

>>> 4 ** 5 # this is the power operator. 4 raised to 5 -> 4^5
1024

>>> 4 + 5 * 3 # this will follow bodmas, but if you want to know the grouping of operations to give precedence, you can follow the below example.
19

>>> 4 + (5 * 3)
19

>>> 7 / 0 # check out what happens on a divide by 0
Traceback (most recent call last):
  File "<pyshell#19>", line 1, in <module>
    7 / 0
ZeroDivisionError: division by zero

>>> 7 % 1 # this is known as modulus or mod, used to get the remainder after division.
0
```

## Relational Operators / Comparisons

- We mentioned earlier that `=` is an assignment operator, i.e. it is used to store a value in some memory location with some variable name.
- So how would we check for equality and other comparisons?
- Remember, comparison operators return a Boolean (True/False)

```py
>>> 77 == 3
False

>>> 77 == 77
True

>>> 77 > 3
True

>>> 77 < 3
False

>>> 77 >= 77 # greater than or equal to
True

>>> 77 <= 77 # less than or equal to
True

>>> 77 != 77 # does not equal to
False
```

