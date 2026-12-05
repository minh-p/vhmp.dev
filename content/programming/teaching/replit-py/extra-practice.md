+++
title = "Practice"
draft = false
+++

## Additional Practice {#additional-practice}

In this page are exercises that are not part of any projects but are exercises that reinforce understanding of topics.

In your Replit Python project, let us setup a separate directory for your demonstration activities. First, open up your shell and make sure you're seeing `~/workspace`. If not type `cd ~/workspace`. Then we're creating a directory called `demonstration` by typing `mkdir demonstration`. To get into the `demonstration` directory, type `cd demonstration`.


## 2-Dimensional Lists {#2-dimensional-lists}

This exercise will help you understand how two dimensional lists work.
First, create change into the `demonstration` directory and create new Python file called `2d-array.py` by typing `touch 2d-array.py`.

Here are two functions that are provided to you. The first one `create_2d_list` creates an empty 2 dimensional list and the second `print_2d_list` will print that list out with some decorations.

```python { filename="demonstration/2d-array.py" }
from typing import Any

def create_2d_list(columns: int, rows: int, default_value: Any):
  list_2d = []
  for row in range(rows):
    list_2d.append([])
    for col in range(columns):
      list_2d[row].append(default_value)
  return list_2d

def print_2d_list(list_2d: list[list[Any]]):
  for row in range(len(list_2d)):
    for col in range(len(list_2d[row])):
      print("[", list_2d[row][col], "]", end=" ")
    print("\n")

print_2d_list(create_2d_list(5, 5, 0))
```


## 2-Dimensional Lists 2 {#2-dimensional-lists-2}

In the following problems, you'll be working with 2-D array. Make sure you understand the first [2-Dimensional Lists exercise](#2-dimensional-lists).


### Create 2D List Function Alternative Version {#create-2d-list-function-alternative-version}

First, try to make a function that makes your 2D array. Our current `create_2d_list` function has two for-loops. The outer for-loop works with the rows and the inner for-loop works with the columns of each row. Create the function `create_2d_list2` and make it so that the outer for-loop works with the columns and the inner for-loop works with the rows of each column.

Here is some code to get you started.

```python
from typing import Any
# This is our current function
def create_2d_list(columns: int, rows: int, default_value: Any):
  list_2d = []
  for row in range(rows):
    list_2d.append([])
    for col in range(columns):
      list_2d[row].append(default_value)
  return list_2d

# Make another 2-d array generation function that does the same thing but different code
def create_2d_list2(columns: int, rows: int, default_value: Any):
  # ...
```

{{% details title="Hint 1 - Skeleton" %}}
```python { filename="demonstration.py" }
def create_2d_list2(columns: int, rows: int, default_value: Any):
    list_2d = []

    for col in ...:
        ...
        for row in ...:
           ...

    return list_2d
```
{{% /details %}}

The rest is a work in progress


## Quick Catch Up (WIP) {#quick-catch-up--wip}

This guide is a set of exercises to quickly review the basics of Python.

We'll be focusing on the most important and basic concepts:

1.  Basics of Language - Variables, Statements, Terminals
2.  Variables - Variables
3.  Functions - How to Create a Function, Function Variables (Parameters), Using Functions With Arguments, Variables Scope in Functions
4.  If-Statements - Python Evaluation of Boolean Expressions and Operators to Setup Boolean Expressions
5.  Lists - Creating, Appending a List
6.  Loops - For Loop and While Loop


### Basics of Language {#basics-of-language}

We say that a natural language is everyday language like that of English. The way we talk is based on the context and much of it is implication. Consider these two sentences:

> My Grandpa went away last year.

<!--quoteend-->

> My Grandpa went away last year.

Does this mean death or just going somewhere?

In any case, when we talk through English, we often take the brain's ability to decipher the sentence in according to the context.

Programmed computers do not have this ability by default. They operate on instructions, which is the code written in the program. And these instructions have to be crystal clear and easily figured out without any guess work.

The mathematical definition of a language is the set of accepted tokens (phrases, words) accepted by a machine or a general collection. In computer programming, a language includes many components but not limited to at its very basic: variables, statements, terminals, and as well as other expressions (any code that yields a terminal when finished processing).

> [!TIP]
> **Python Needs to Process Your Code**
>
> When you're writing Python code, understand that what you wrote will be processed by Python, which means the most efficient way to write code would be in a way that enables Python to process less things.


### Variables and Scopes {#variables-and-scopes}

These are labels that keep track of objects in the computer's memory. Oftentimes, you would make a variable in order to keep track of some value. E.g. to get a result from a function and keep track of it to use later in the same block scope.

What about **scopes**? Scopes are areas where your variables can live. When you make a variable inside a function variable will only exist inside that function.

```python { filename="main.py" }
def check_status(is_active):
   if is_active:
       message = "System is online"

    # Accessible outside the if block because it shares the function's scope
   return message

print(check_status(True))  # Output: System is online
```


### Functions {#functions}

These are labels for a collection of code that serves as a programming design that eliminates code duplication while allowing variation (function can do the same thing but by different measure / conditional action) through parameters (function variables).

Consider a function that gives the absolute value of a difference of two numbers:

```python { filename="main.py" }
def get_diff_abs(a: int, b: int) -> int:
    if a > b:
        return a - b
    else:
        return b - a

print(get_diff_abs(10, 20))
print(get_diff_abs(20, 10))
```

```python { filename="Result" }
10
10
```


### If-Statements {#if-statements}

This is how you establish conditional actions. An if-statement includes its condition and action. We're going to create a function that explains whether we can sleep in or not depending on whether it's the weekend, or if it is not the weekend then we can also sleep in if it's we're on a vacation.

```python
def sleep_in(weekend: bool, vacation: bool) -> bool:
    if weekend:
        return True
    elif not weekend and vacation:
        return True
    else:
        return False

print(sleep_in(True, False)) # I'm sleeping in because weekend
print(sleep_in(True, True)) # Sleeping in! vacation and weekend!
print(sleep_in(False, True)) # Still on vacation zzZzz
```

Note that you need to have one `if`, at most one `else`, and as many `elif` as you want.

It's more important as well to tie in the idea that Python has to process these tokens into a terminal value. The rule is that if the terminal value after `if` or `elif` is true, then the action under them will run.

For the if-statement below, the function variable weekend gets processed (specifically looking up a variable's value) by Python and it ends with the terminal value of `True` or `False`.

```python
if weekend:
    return True
```

Later there's the `elif`:

```python
elif not weekend and vacation:
    return True
```

Python would have to first read the entire thing and see that we want it to check for a condition that is formed with two smaller conditions, being `not weekend` and `vacation`. It knows this because of the existence of the `and` operator which has higher precedence. It will then obviously process those smaller conditions first. For `vacation` it will just look up a variable called `vacation` in scope and check what its value is. For `not weekend` there's the logical `not` operator which reverses the value that Python gets when it finishes looking up the value kept track by the variable `weekend`. Note that in this paragraph we used the term `variables` as a general term, but more specifically, it is again `parameters`.


### Lists (WIP) {#lists--wip}


### Loops (WIP) {#loops--wip}
