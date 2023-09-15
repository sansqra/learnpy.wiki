## Introduction

Consider the following example:

```py
>>> s = "   hello"
>>> s.strip() # this method (function) removes the starting and ending spaces of a string
'hello'


>>> "hi".count('h') # instead of creating a variable, we can do it directly on a str value too.
1
```

> How is it possible to call functions directly on a value with `.` ?

So far we have only dealt with primitive types (int, float, str, bool) and collections (list, tuple, set, dictionary). And Python gives us some functions to use on them for free by using the `.` (dot) operator. 

---
NOTE:
Here's how you look up the methods (and more - will be explained later) that are available on the types:

```py
>>> dir(str)  
['__add__', '__class__', '__contains__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__getnewargs__', '__getstate__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__iter__', '__le__', '__len__', '__lt__', '__mod__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__rmod__', '__rmul__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', 'capitalize', 'casefold', 'center', 'count', 'encode', 'endswith', 'expandtabs', 'find', 'format', 'format_map', 'index', 'isalnum', 'isalpha', 'isascii', 'isdecimal', 'isdigit', 'isidentifier', 'islower', 'isnumeric', 'isprintable', 'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower', 'lstrip', 'maketrans', 'partition', 'removeprefix', 'removesuffix', 'replace', 'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split', 'splitlines', 'startswith', 'strip', 'swapcase', 'title', 'translate', 'upper', 'zfill']

>>> "yo".upper() # This function/method was available in the list shown above.
'YO'
```

---

> What's so special about str?

Let's look at the type for str

```py
>>> type(str)
<class 'type'>
```

This is new, we haven't seen this before. But what does it mean?

We can notice that str represents the type of data, and it has some methods (functions) built into it that we can call using the `.` operator. And this proves to be useful, to have your data and functions so tightly bound to each other.

* How do you make your own type?

So far we have only used the built-in types. But what if we want to make our own, like the ones we have seen, str, int, float, etc.

WE CAN!!

We will make a new data type called Cat and have some methods/functions on it.

```py

class Cat: # We write in the capital because that is tradition
    
    # Here we create our variables
    name = "pixel"
    age = "2"

print(type(Cat))

# Result
<class 'type'>
```

Congratulations! We have managed to copy the type of int, and float, and made our own custom-type called Cat. Let's enhance it though.

```py
x = Cat()
print(x.name)
print(x.age)

# Result
'pixel'
2
```

Here we managed to combine two variables of type str (name) and int (age) to make a new type Cat. We've also learned how to access them.
First, we need to create an `Object` i.e. `x =  Cat()` the `Cat()` is called an object or instance of the class Cat.

Why is it called an `Object`?
Because the class that we created is just a blueprint of a real value that we have stored in `x`.

Think of a class as a drawing of a building. 
Think of the object as the real building once it is done being constructed. 

`x` here has a real value of the design shown in Cat.

Here's another way of understanding it. `int` is the blueprint/design. And any of the numbers, for example, -1, 0, 5, 10... are all real values of the type int (primitive types are a little more complex underneath, so this example is just for illustration).

You can now make as many Cat objects as you want and store it in variables. But that's not enough, we need more. We'll do that in the next section.

What we have learnt so far?
- Class: blueprint to create new types as a combination of primitive or collection types.
- Objects: Real/Actual values created by calling the class
- Attributes: variables created inside a class and accessible through objects.

## Methods

When we call values directly on types we call them methods. As we have seen that we can create our own types, we ought to also have some methods too, so as to use the `.` operator to directly access them.

Let's enhance our example

```py

class Cat:
    name = 'pixel'
    age = 2

    def make_sound(self):
        print("--This is a method. A function written inside a class is called a method--")
        return "meow-meow"

cat_1 = Cat() # <- object i.e. real constructed value of type Cat
sound = cat_1.make_sound() # <- once we created the value, we can call the method and use its result
print(f"{cat_1.name}, {cat_1.age}, {sound}")

# RESULT
--This is a method. A function written inside a class with self as a parameter is called a method--
pixel, 2, meow-meow

```

We can have multiple cats now:

```py

cat_2 = Cat()
cat_3 = Cat()
```

Here's the problem though, the variables `name` and `age` will be shared between `cat_1`, `cat_2` and `cat_3`. These are known as *class* attributes (class variables).

We don't always want that. To change that, we have a method (recall its similarity with function). Here we use a function called `__init__` (yes function names and variable names can start and end with underscores).

```py
class Cat:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def make_sound(self):
        print("--This is a method. A function written inside a class is called a method--")
        return "meow-meow"
```

In the above code, when we create our cat object (a real cat) from our class (blueprint), we can give custom names and ages to our cats and hence have unique cats. Yay!

`self` refers to the object that is unique. Ignore it for now if it is too confusing. We only pass in two values, and not three.

Here's how:
```py

# Option 1
cat_1 = Cat('pixel', 2)

print(cat_1.name)
# RESULT
# 'pixel'

# Option 2
cat_2 = Cat(name='pebbles', 7)

print(cat_2.name)
# RESULT
# 'pebbles'

```

`__init__` is called the initializer/constructor method and is used to create a real cat and give it custom values like we did when we do `Cat(...)`.

If we omit writing `__init__` Python creates one on its own and calls it when we type `Cat()` or `Cat(...)`.

---
NOTE:
- `__init__` is not technically a constructor the same way you find in other languages like Java. The actual constructor in Python is __new__ which is also created automatically by python if you don't write it and called automatically when you create an object, i.e when you type `Cat()` (with the round brackets the same way you call a function)
---