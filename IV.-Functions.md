## Introduction

So far we have seen and used some functions without delving too deep into them. In this section, we will look at them more closely, and also make our own functions.

Here are some of the functions we have used so far:
```py
>>> print("Hello")
Hello

>>> type(3)
<class 'int'>

>>> dir(str) # this function is used to know what sort of functions (methods) can be directly called on primitive types (here str - strings)
.... # long list of function/method names (we'll look into what methods are later on for now we will use them interchangeably)

>>> "random@gmail.com".count('@') # this method is provided by default for str types by python and can be used by using the ".". We can see what is available by checking the dir for other types (int, float, etc.)
1
```

## What is a scope?

This is by far the most important section in all of Python. And it would be better to do some external reading on this.

Here's a resource that's simple to read and understand.

[Python Scopes](https://www.w3schools.com/python/python_scope.asp)

## What is a function?

Functions are similar to the Maths kind `f(x) = x + 1` where there is an input (recall the first wiki intro article) and there is some computation (here x + 1) that is performed by the computer and a result is returned (in the above example `x + 1` is returned).

One could also understand them to be blocks of code that are named, hence making them reusable.

To use `x + 1` repeatedly on different numbers, we call the function `f` and together with its input `f(x)` (i.e. f of x).

## `return`

The `return` keyword is used to terminate the function, signifying that we are done with our work and we are not ready to return a result to the place that called the function (see the following examples to understand what function call is).

The `return` type (what kind of data is to be given back, i.e int/float/str/list/bool/dict/tuple etc.) of the function is decided based on what is returned.

For the `print` function, we see that the return value is None (NoneType). This means that we do not want any result from the function we simply wish to tell the computer to print the value we give the function.

```py
>>> type(print('hello'))
hello
<class 'NoneType'>
```

Notice, that in order to get the return type (type of data) of the print function we must call it i.e. `print(<some value of your choice>)` (because for the function to output it's return type it first needs to execute which is done when using `()` to call/use the function).

If we simply wish to know what type print is and not its return type we could do the following:

```py
>>> type(print)
<class 'builtin_function_or_method'>
```

This tells us that `print` is a function built into Python, that is, it is given to us free by Python we did not have to create it, we simply use it.

Also notice that it says that it is a function or method. Which should strike you as something to look out for. Something to think about (will be covered later) the difference between a function and a method.


##  Python Functions

```py

# function that adds 1

# Option 1
def f(x):
    return x + 1

# Option 2 - With Type Hinting (hints about the types of values and return types of functions)

# var: type
# -> type: (This tells us what type will be returned by the function. Python ignores all these types. But it is useful when reading code for understanding)
def f(x: int) -> int:
    return x + 1


# Option 3 - Multiple type hints

# int|float - either int or float
def f(x: int|float) -> int|float:
    return x + 1

# NOTE: Python ignores type hints but we write them to make code reasoning about code and documenting it easy.

```


### How do you use these functions? (Function Calling)

```py

# we will have to print the value else we won't be able to see what the function returns


# This is called "calling" functions
v = f(3)
print(v)

l = 4.5
y = f(l)
print(y)
```

### Can functions return nothing?

We've been using it all along with print
```py
>>> type(print(3)) # to see the return type you will have to call the function as the type is defined after some work is done and returned by the computer
3 # this is the printed output to the computer's console/terminal
<class NoneType> # this is the returned value
```

How do we define our own functions that don't return anything?

```py

# Option 1
# this function also takes no input
def return_nothing():
    # insert your code
   return

# Option 2
def return_nothing() -> None:
    # your code
    return None

# Option 3 - Implict return None (does it automatically)
def return_nothing(x):
   print(x)
  

# To call the functions just use the function name with the (<if parameters are present>)
return_something()
return_something("hello")

```

### Here's some examples

1. Function that computes even/odd
```py

def is_even(num: int) -> bool:
    if num % 2 == 0:
        return True
    # else: <- Omitting else because there is no code after this and return anyway ends the function.
    
    # this acts as an else
    return False

# Option 2 - same as the previous function

def is_even_2(num):
    if num % 2 == 0:
        return True
    else:
        return False

# Here's how you take input from a user

x = input("Enter a value to check for even or odd: ")
x = int(x) # we have to convert the previous value of x to int, because the `input` function always returns a string, which won't work with our even/odd logic

result = is_even(x)

print(f"is_even({x}) -> {result}")

```

2. Function that calculates mean
```py

# function that calculates mean

def mean(l: list) -> float:
    total = 0
    no_of_items = len(l)

    if no_of_items == 0:
        print("No values were provided hence no mean")
        return 0

    print(f"No. of items: {no_of_items}")

    for i in l:
        total += i
    
    print(f"Total: {total}")
    
    mn = total / no_of_items
    
    return mn

list_of_nums = [1,2,3,4,5]
m = mean(list_of_nums)

print(f'Calculated mean: {m}')
```

## `lambda` functions

In Python, a lambda function is like a tiny, anonymous (unnamed) function that you can use when you need a small piece of code to do something simple. It's often used for quick tasks, like sorting or filtering data.

```py
add = lambda x, y: x + y
result = add(5, 3)
print(result)  # Output: 8
```

In this example, we create a lambda function called add that takes two arguments x and y, and returns their sum. Then, we call the add function with 5 and 3 as arguments, which adds them together and stores the result in the result.

Lambda functions are typically used for small, simple operations where defining a full function with `def` would be overkill or less readable.


## Parameters and arguments for functions

Functions can take parameters, which are variables or values that you pass into the function when you call it. These parameters are also referred to as arguments. Parameters define the input requirements of a function, and arguments are the actual values or variables you provide when calling the function.

1. Parameters in Function Definition:
When you define a function, you can specify one or more parameters. Parameters act as placeholders for the values that will be passed to the function when it's called. They are declared in the function's signature using parentheses.

Example:

```py
def greet(name):
    print(f"Hello, {name}!")

# In this function, 'name' is a parameter.
```

2. Arguments in Function Call:
When you call a function, you provide the actual values or variables that match the parameters defined in the function's signature. These values or variables are called arguments.

Example:
```py
greet("Alice")
# Here, "Alice" is the argument passed to the 'name' parameter in the 'greet' function.
```

3. Multiple Parameters:
Functions can have multiple parameters, and you pass arguments for each parameter in the order they are defined.

Example:
```py
def add_numbers(a, b):
    result = a + b
    return result

sum_result = add_numbers(5, 3)
# Here, 5 and 3 are arguments passed to the 'a' and 'b' parameters in the 'add_numbers' function.
```


4. Default Parameters:
You can assign default values to parameters in a function. If an argument is not provided for a parameter, the default value will be used.

Example:
```py
def greet(name="Guest"):
    print(f"Hello, {name}!")

greet()
# Here, no argument is passed, so the default value "Guest" is used for the 'name' parameter.
```

---
## Tasks
1. Write 5 of your own functions demonstrating different things you've learnt and also document them with comments explaining them.
2. (Challenging) Use the `sorted` function with the `key` attribute and pass in a lambda. If you can't get it, ask Google or ChatGPT and try many examples on your own.