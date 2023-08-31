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



## 
