## What is a Programming?

Here's a diagram visualizing what it looks like
<br>
![Anatomy of a program](https://github.com/sansqra/learnpy/blob/a7e1ec529303ba0cc7f3164b656fec1fe3893fa6/wiki_media/small_programs_and_data/anatomy_of_a_program.png)

- The data that wish to perform some operation on is passed to the computer along with the `instructions/code` that you write, so as to do what you wish said data.
- If your program has no errors, it executes the instructions you provided over the data and returns the desired result.

> Example: Writing a program that takes two numbers and adds them.

## What is Python?
- Like many programming languages out there, Python is one of the many that is known for its ease and community support in case you get stuck.
- In general, it helps you write programs quickly, and get work done quickly as compared to many other languages that have a steep learning curve.

---

## How do I learn it?
- Every language out there has grammar (syntax) and semantics, i.e a correct way to spell and/or form sentences & creating meaningful sentences.
- It's the same thing with Python. You've to learn the valid rules to write valid code, and then write code that is meaningful, i.e. doesn't have errors.

> Example: A program that would be valid in writing but invalid when executing, could be a program that does division. Dividing a number with Zero is an error, but you can still write it out in your program since it is valid.

---
NOTE:

- Code samples will be represented with ">>>" unless mentioned otherwise, to denote the IDLE UI.

---

# Python Variables

- Now that we know, that a program requires data to perform operations, we need to know how to store and use that data in our code.
- For that, we have variables.

```py

>>> age = 18
>>> print(age)
18
```
(Don't forget to hit enter after you finish typing to execute the instruction of creating the variable as shown in the snippet.)

- The above code snippet, reserves a place in memory (the RAM in your computer) and references it with the name `age`.
- 
- The reason it is called `variable`, is because the value stored in `age` can be reassigned to something else, that is, the value can change/vary.

```py
>>> age = 18
>>> print(age)
18
>>> age = 55
>>> age # <- can also do this
55

```

---

