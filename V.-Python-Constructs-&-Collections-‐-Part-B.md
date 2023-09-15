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

## Dictionaries

A Python Dictionary (also known as Maps or Hash maps or records in other programming languages) is a key-value pair. Think of it as an actual dictionary, where you have a word you want to look up, and besides the word - once you've found it - is its meaning.

Here the key would be the word you are looking up, and the value is the meaning of the word as a phrase/sentence.

Similar to that, are python dictionaries.

Most explanations in this section were contributed by two of your classmates and presented in class and will be presented below as-is, albeit with some formatting.

```py

# This is how you create a dictionary
student= { 
    "name": "vicky",
     "age": "18",
     "courses": ["maths", "compsci"]
}


#this will show us how many (number of) keys we have in our dictionary
print(len(student))

# This is to be used when we want to see what keys we have in the dictionary
print(student.keys())

# This is to be used when we want to see what values we have stored in the keys
print(student.values())

# This is to be used when we want to see both keys and the values in the dictionary
print(student.items())

# The for loop over here prints just the keys and not the values
for key in student :
    print(key)  

# when we use items in the for loop, we can print both keys and values simultaneously
for key, value in student.items():
    print(key, value)
        

# This is one way to update values in a dictionary using the keys as indexes.
student["phone"] = "9874321"
student["name"] = "jane"


# to update we can use either the upar ka method or the one mentioned down

student.update({"name":"jane",
                "age": "23",
              "phone": "9874561230"})


# Importance of [] when accessing values (indexing) in dictionaries with keys

print(student["courses"]) # "[]" compulsory
print(student.get("courses")) # "()" compulsory -> this is also known as a METHOD. (check the function's section to recall)


# will totally delete the value, and cannot access it again
del student["age"] 

# pop method will remove but also return that value, but the following will return an error as student["age"] was removed with del
dage = student.pop("age")
n = student.pop("courses")

# printing the entire dictionary
print(student)

# age has been deleted, trying to print will error
print(age)

```

## List Comprehensions

Python list comprehension is a concise and elegant way to create lists. It allows you to create a new list by applying an expression to each item in an iterable (e.g., a list, tuple, string, or range) and optionally filtering the items based on a condition.


Examples:

1. List containing squares of numbers

```py
squares = [x**2 for x in range(1, 6)]
# Result: [1, 4, 9, 16, 25]
```

2. Filtering even numbers from a list:

```py
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]
even_numbers = [x for x in numbers if x % 2 == 0]
# Result: [2, 4, 6, 8]
```

3. Creating a list of uppercase letters from a string:

```py
text = "Hello, World!"
uppercase_letters = [letter for letter in text if letter.isupper()]
# Result: ['H', 'W']
```

