## Introduction

So far, we've seen datatypes, some operators on the primitive types, and variables. However when working with such data we
bound by the rules Python enforces on us, i.e. statements and expressions.

Once we have figured out how to write syntactically and semantically (valid and sensible) Python code, we are then left to decide how it is written.

## Statements and Expressions

```py 
>>> str(6 + (9 * 4)) + "hello"
'42hello'
```

### Let's understand the above code snippet
```py
# steps only for explanation

> str(6 + (9 * 4)) + "hello"
> str(42) + "hello"
> '42' + "hello"
> '42hello' # result
```
1. Here we see that the result of the evaluation of `6 + (9 * 4)` is 42, i.e. that long calculation (expression) was *reduced* to a single value 42.
2. This 42 was then converted to a string, '42' by the str function. *
3. As mentioned before, Python does not per se differentiate between string literals of double or single quotes and both remain of the same type str.
4. Finally, since '42' and "hello" are both strings, the `+` is used to concatenate them which gives us the result seen in the last step.

* *NOTE: We have seen some functions before like `print` and `type` to print and get the type of data, respectively, the `str` function is one amongst the many Python provides.

### Expressions
From the example seen above, we develop the intuition that expressions deal with values only and some process of reducing operations to single values.

Here's another example of an expression that evaluates to a single value (here boolean: True/False).
```py
>>> 5 != 5
False
```

### Statements

```py
>>> x = 5
```

On the other hand, statements are those that cannot be reduced any further to a single value, and instead of returning a value, they act more as telling the computer what to do.

In the above example, we see that the assignment operation is an instruction to the computer to do something, i.e. store 5 in some memory and call that memory location `x`. It cannot be further reduced to any value.

## Lists, Tuples & Sets

So far we have dealt with primitive types: int, float, str, bool. At times, however, we would want to represent data as a collection.

* Note: A str is technically a collection of characters but Python considers it important to be a basic datatype considering how frequently it is used.

### Lists (and str)

Here's how you create and access data in a list. Similar rules are applied to that of strings.

#### Lists containing values of the same type
```py
>>> l = [5, 2, 4]
>>> l[0] # accessing data (also known as indexing) of the list at the first location. We start with 0
5
>>> l[1]
2
>>> l[2]
4
>>> l[-1] # negative indexing reverses the order of the list, i.e. -1 will give you the last element, -2 second last, and so on.
4
>>> l[2] = 99 # You can also reassign values at a given index.
>>> l
[5,2,99]
>>> l[3] # Here's what happens when you try to exceed the size of the list. ERROR
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```

#### Lists containing different types

```py

>>> l = [1,2,"helo"]
>>> l[-1]
'helo'
```

## Tuple
Tuples are similar to lists but are immutable, i.e. they cannot be modified once created.

```py

>>> l = (1,23,'yo')
>>> l[-1]
'yo'
>>> l[0] = 555 # ERROR
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```
#### str as a tuple
```py
>>> name = 'hello'
>>> name[0]
'h'
>>> name[0] = 'p' # str cannot be reassigned although they are lists underneath. ERROR
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
```

## Sets

These are the same sets seen in Maths. They do not have duplicate items (uniqueness). They are defined as follows:

```py

>>> some_nums = { 1, 2, 3 }
>>> print(type(some_nums))
<class 'set'>

```

***


## Conditionals and logical operators.

### if, if-else, if-elif-else statements

An `if` statement is used to check a condition (boolean expression: True/False) and only then execute code within its scope.

```py

# main.py
x = 5

if x > 6:
    # The TAB space we leave here is called the scope of the statement.
    x += 1
    print(x)

```
This program does not do anything but runs without an error because the expression `x > 6` is `False`, hence everything in its scope is skipped.

Let's correct the code to execute the code inside the scope (tab indent) of the if-statement.

```py
x = 5

if x < 6:
    x += 1 # this is equal to x = x + 1 - it adds 1 to the previous value of x.
    print('New Value of x: ', x)
```
```
# OUTPUT
New Value of x: 6
```


***

#### What if you wanted to check multiple conditions?

We use logical operators such as `and`, `or` & `not`. It is demonstrated as follows:

```py

'''
  This is how you write a multiline comment (docstring).

  You can also initialize multiple variables like this instead of the way shown below:
  >>> x, y = 5, 6

'''
x = 5
y = 6

# Option 1 - This is called a nested-if which works the same as "logical and" shown in the next example
if x < 6:
    if y == 6:
        x += 1
        y *= 3
        print("New value of x & y: ', x, ' ', y)

# Option 2 - If you want both conditions to be True
if x < 6 and y == 6:
    x += 1
    y *= 3
    
# Option 3 - If you want either one of the two conditions to be True
if x < 6 or y == 6:
    x += 1
    y *= 3

# Option 4 - If you want the opposite or the negative of the condition
# i.e. if x < 6 is True then -> not x < 6 is False
# It can be written as follows

if not x < 6:
    x += 1
    y *= 3

# Option 5 - You can chain multiple conditions by putting them in parentheses ()

# Making a random boolean variable here for demo
some_condition = False

if (x < 6 and y == 6) or (not (x > 6 and y <= 6)) and (some_condition):
    print("Hello")

```

***

Incase the condition in the `if` fails, we might want some other code to execute, we can do that with the else block as follows:

```py

x, y = 5, 6

if x < 5 and y > 6:
    print("This will print if the if condition passes")
else:
    print("This will print if the if condition fails and we are inside the else block")

```

***

If we have multiple conditions to check we could also use the elif (read as - else if) block:

```py

x, y = 5, 6

if x < 5:
    print(x)
elif y == 6:
    print("We are in the second condition")
elif x > 5 and y > 6:
    print("We are in the third condition")
else:
    print("None of the conditions may have matched hence we have reached the scope/block of the else statement")

```

* NOTE: You can mix and match if statements with logical operators and/or boolean conditions however you please.


***

## Iteration
Many a time, we might not want to repeat ourselves; when programming, and would like to perform some action repeatedly. Hence we have programming constructs called loops.
- Lists, strings, and tuples are collections of items, and you can perform some computation on them using some iteration too.

### for-loop
The for loop is used when we know exactly the number of times we wish to repeat something.

- Here we introduce the range function. The range() function in Python generates a sequence of numbers based on provided start, stop, and step arguments, commonly used for iteration
- We also introduce the `in` keyword that is similar to show belonging, i.e. it is the same as that seen when checking if an element belongs to a set. Example: 1 belongs to the set of Natural Numbers

```py

# Program to print numbers from 0 to 10

# range works from start_num to end_num-1
for i in range(0, 11):
    print(i)

```

```py

# Program that iterates over a list

l = [1,2,3]

# Option 1

# The len function gives us the length of the iterable item.
length_l = len(l)

for i in range(0, length_l):
    # indexes the list and squares the values
    print(l[i] * 2)

# Option 2
for i in l:
    # Here i is the element in l
    print(i * 2)

```

### while-loop

There may be cases where we don't know how many times we would want to iterate. However, we may - at that point - know that we wish to repeat some computation while some condition holds true. In such cases, we would opt-in to use a while-loop.

While loops will continue to iterate until the condition being evaluated is False (similar to if-statements).

?? What does the break statement do?

A while loop is written similarly to an if-statement, where a condition/expression that evaluates to a boolean is given, the difference being that here iteration takes place.

* NOTE: We can use the logical operators (`and, or, not`) the same way it was demonstrated with the if-statement.

```py

x, y = 5, 6
some_random_condition = (x > y) or (y == x) # this can evaluate to either True/False

# Does this loop end? - Answer this question in the discussions section.
while x != 0 and some_random_condition:
    y -= 1
    x -= 2

```


```py

# Here's an example of an infinite loop

while True:
    print("This will never stop until you force stop it.")

```

## Tasks
1. Explore list/tuple/set comprehensions and write some programs demonstrating them
2. Find the hidden questions in this wiki series (since the start) and answer them. 
3. Save all your code in a single `.py` file and run it using IDLE, maybe even try running it using the terminal.