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