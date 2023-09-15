## Introduction

```py
>>> type(int)
<class 'int'>
```

From the above example, we already are aware of the type function and have used it in several examples before. We are also aware of `int` being a data type. The type hinting syntax below sheds light on this,

```py
# creating a variable and mentioning its type (remember that this is optional and ignored by python, but is great for code readabilility)
>>> x: int = 0
>>> x
0  
```

Furthermore, we have sometimes used `int` as a function. For example, when converting a string (str) to an int (incase we need the input to be of type int).

```py
>>> x = int(input("Enter value for x: "))
Enter some value: <type your value here>

>>> print(x)
... # prints the value you entered
```

*STRANGE?*

`int` works as a type and a function. And the type of int (from the first example)
