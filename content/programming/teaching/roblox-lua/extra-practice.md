+++
title = "Practice"
draft = false
+++

## Additional Practice {#additional-practice}

This page includes small exercises of many concepts that's detached from any specific long-term project.


## For-Loops {#for-loops}

There are two types of for-loops in Roblox: the numeric and general for loop. The `numeric for-loop` allows the programmer to get the indices of the table array and additionally specify what indices he uses. The `generic for-loop` on the other hand gives two variables: one keeps track of the indices, and the other one the values. However, the generic for loop will run for all the values inside the table array. Some of the exercises below will include solutions for both kinds of for-loops.


### Printing Even Numbers {#printing-even-numbers}

Make a function called `printEvens` which takes in a list of arbitrary values (the values can be of any type). Then, print the even numbers into the output.

{{% details title="Hint 1 - Function signature" %}}
The function `printEvens` should only accept a single value which is list of anything. The function signature should be the following:

```lua { filename="ServerScriptService/Script" }
function printEvens(list: {any}): nil
end
```
{{% /details %}}

{{% details title="Hint 2 - Functions and Operators Needed" %}}
The function `typeof` allows you to get the type of the value.

```lua { filename="Example - typeof" }
print(typeof(10)) --> Prints "number"
print(typeof("Hello")) --> Prints "string"
print(typeof(workspace.Part)) --> Prints "Instance"
```

The modulo operator `%` allows you to get the remainder of the right value dividing the left value.

```lua { filename="Example - evenness condition" }
x = 10
if x % 2 == 0 then
   print(tostring(x) .. " is of course even")
end
```
{{% /details %}}

Part of this exercise is a challenge for you research the tools you need to use. Find the Roblox tutorial/documentation pages on the for-loops.

{{% details title="Hint 3 - Important Document Pages on For-Loops" %}}
-   The numeric for-loop: <https://create.roblox.com/docs/en-us/tutorials/fundamentals/coding-4/intro-to-for-loops>
-   The generic for-loop (ipairs, array): <https://create.roblox.com/docs/en-us/tutorials/fundamentals/coding-5/pairs-and-ipairs#arrays-and-ipairs>
{{% /details %}}

{{% details title="Numeric For-Loop Solutions" %}}
```lua { filename="Solution" }
function printEvens(list: {any}): nil
   for i = 1, #list do
      local value = list[i]
      if typeof(value) == "number" then
         if value % 2 == 0 then
            print(value)
         end
      end
   end
end

printEvens({1, 2, 3, false, "hello", workspace})
```

```lua { filename="Alternative Solution with the conjunction logical operator =and=." }
function printEvens(list: {any}): nil
   for i = 1, #list do
      local value = list[i]
      if typeof(value) == "number" and value % 2 == 0 then
         print(value)
      end
   end
end

printEvens({1, 2, 3, false, "hello", workspace})
```
{{% /details %}}

{{% details title="Generic For-Loop Solutions" %}}
```lua { filename="Solution" }
function printEvens(list: {any}): nil
   for _, value in list do
      if typeof(value) == "number" then
         if value % 2 == 0 then
            print(value)
         end
      end
   end
end

printEvens({1, 2, 3, false, "hello", workspace})
```

```lua { filename="Alternative Solution with the conjunction logical operator =and=." }
function printEvens(list: {any}): nil
   for _, value in list do
      if typeof(value) == "number" and value % 2 == 0 then
         print(value)
      end
   end
end

printEvens({1, 2, 3, false, "hello", workspace})
```
{{% /details %}}


### Concatenating Strings From List {#concatenating-strings-from-list}

Make a `function` called `bulkConcat` that takes in a list of strings. This function should return one single string which `concatenates` all of the strings inside the list.

The function also takes in a `second value`, which is a string that's going to separate different strings `concatenated` together.

Put the following line of code **after** your solution. The game yielding no errors would prove that your function works.

```lua
assert(bulkConcat({"hello", "hey", "what"}, " ") == "hello hey what")
```

{{% details title="Helpful Examples" %}}
Example: concatenating a string

```lua
string1 = "Hello"
string2 = " World"
print(string1 .. string2) --> Prints "Hello World"
```

Example: concatenating a string2

```lua
string1 = "Hello"
string1 = string1 .. "Hello2"
string1 = string1 .. "Hello3"
print(string1) --> Print "HelloHello2Hello3"
```

Related Example: Sum of numbers inside a list

```lua
local totalNumber = 0
local numbers = {1, 2, 3}
for index, number in numbers do
   totalNumber = totalNumber + number
end
```
{{% /details %}}

{{% details title="Hint - Function Signature" %}}
Your function signature should look like this with type hinting:

```lua { filename="ServerScriptService/Script" }
function bulkConcat(strings: {string}, separator: string)
end
```
{{% /details %}}

{{% details title="Solution - Numeric For-Loop" %}}
```lua
function bulkConcat(strings: {string}, separator: string)
   result = ""
   for i = 1, #strings do
      local value = strings[i]
      result = result .. value
      if i < #strings then
         result = result .. separator
      end
   end
   return result
end

assert(bulkConcat({"hello", "hey", "what"}, " ") == "hello hey what")
```
{{% /details %}}

{{% details title="Solution - Generic For-Loop" %}}
```lua
function bulkConcat(strings: {string}, separator: string)
   result = ""
   for index, value in strings do
      result = result .. value
      if index < #strings then
         result = result .. separator
      end
   end
   return result
end

assert(bulkConcat({"hello", "hey", "what"}, " ") == "hello hey what")
```
{{% /details %}}


## Selection Sort {#selection-sort}


### Sorting Numbers (Selection Sort) {#sorting-numbers--selection-sort}

Make a function that sorts an array of integers using two for-loops. There are three kinds of loops you could use (bubble sort, insertion sort, selection sort). For now, just do selection sort.

For selection sort you're sorting from the left to the right side of the list. The outer loop is the loop that will put a number in the right position at a certain index while the inner for-loop gets the smallest number out of the numbers that's left.

Sort the list in-place (don't make a copy that's sorted):

```lua { filename="ServerScriptService/SelectionSortNumbers" }
numbers = {1, 5, 6, 2, 1, 4}

-- TODO:

-- The code below checks if the loop was done properly.
expectedNumbers = {1, 1, 2, 4, 5, 6}

for i = 1, #expectedNumbers do
   assert(numbers[i] == expectedNumbers[i], "Not sorted properly")
end
```

{{% details title="Hint (If You've Spent 20 Minutes Already" %}}
```lua { filename="ServerScriptService/SelectionSort" }
for i = 1, #numbers do
   local smallest = numbers[i]
   for j = i, #numbers do
      -- TODO: Make the inner for loop assign the actuall smallest number
      -- to the variable smallest when the outer for loop finishes
   end

   if smallest ~= numbers[i] then
      -- TODO: Swap numbers[i] with smallest
   end
end
```
{{% /details %}}

{{% details title="Full Solution (Look at when you run out of time)" %}}
```lua { filename="ServerScriptService/SelectionSort" }
for i = 1, #numbers do
   local smallest = numbers[i]
   local smallestIndex = i
   for j = i, #numbers do
      -- DONE: Make the inner for loop assign the actuall smallest number
      -- to the variable smallest when the inner for loop finishes
      if numbers[i] < smallest then
         smallest = numbers[i]
         smallestIndex = i
      end
   end

   if smallest ~= numbers[i] then
      -- DONE: Swap numbers[i] with smallest
      local originalValue = numbers[i]
      numbers[i] = smallest
      numbers[smallestIndex] = originalValue
   end
end
```
{{% /details %}}


### Sorting Player Names (Selection Sort) {#sorting-player-names--selection-sort}

You can compare strings. Whether the first string is "larger" than the second string depends if a character in the first string at the same index is after the character in the alphabet in the second string at the same index.

```lua
RunService = game:GetService("RunService")
Players = game:GetService("Players")

--[[
   Get actual player names if the code is running in an actual game
   Or, provide some fake player names if we're testing in Roblox
   Studio

   Returns a table list of strings which are the player names
]]
function getPlayerNames(): {string}
   if RunService:IsStudio() then
      return {
         "david.baszucki",
         "Roblox",
         "Builderman",
         "Shedletsky"

      }
   end

   local playerNames = {}
   for _, player in Players:GetPlayers() do
      table.insert(playerNames, player.Name)
   end
   return playerNames
end

-- TODO: Put your code in a function called selectionSort
--[[
   Perform a selection sort on any table list of things that are
   comparable.

   list: table of things that are comparable

   Returns the provided list but sorted
]]
function selectionSort(list: {any}): {any}
   -- TODO: selection sort
   -- Use selection sort of the previous exercise but just return it sorted

   return list
end

-- The code here will check if it's correct
sorted = selectionSort(getPlayerNames())
expected = {
   "Builderman",
   "Roblox",
   "Shedletsky",
   "david.baszucki"
}

for i = 1, #expected do
   assert(expected[i] == sorted[i], "Not sorted properly")
end
```

{{% details title="Full Solution" %}}
```lua { filename="ServerScriptService/SortingPlayerNames" }
function selectionSort(list: {any}): {any}
   -- DONE: selection sort
   -- Use selection sort of the previous exercise but just return it sorted

   for i = 1, #list do
      local smallest = list[i]
      local smallestIndex = i
      for j = i, #list do
         -- DONE: Make the inner for loop assign the actuall smallest number
         -- to the variable smallest when the inner for loop finishes
         if list[i] < smallest then
            smallest = list[i]
            smallestIndex = i
         end
      end

      if smallest ~= list[i] then
         -- DONE: Swap list[i] with smallest
         local originalValue = list[i]
         list[i] = smallest
         list[smallestIndex] = originalValue
      end
   end

   return list
end
```
{{% /details %}}


## Assessment - Events {#assessment-events}

This small assessment will check your ability to understand events in Roblox alongside concepts such as variables and functions.

Attribution (AI-Assistant): Chat GPT 6.2 Sol.


### A. Function Review {#a-dot-function-review}


#### A1. What's the Difference Between Defining a Function and Calling (Using) It? {#a1-dot-what-s-the-difference-between-defining-a-function-and-calling--using--it}

Answer in 2 concise short sentences.

{{% details title="Example solution" %}}
1.  Defining Function

    A. Give it a name and as well as where it is (in the script versus a table)

    B. List Parameters - variables standing for accepted inputs (e.g. `sum(number1, number2)`)
2.  Calling Function

    A. Use its name or call it as a member of a table (e.g. `doSomething()` or `things.doSomething()`)

    B. Provide the necessary inputs (e.g. `sum(1, 2)`)
{{% /details %}}


#### A2. Read the code - Identify Function Name, Parameters, Arguments, and Values It Printed {#a2-dot-read-the-code-identify-function-name-parameters-arguments-and-values-it-printed}

```lua
local function double(number)
   return number * 2
end

local result = double(5)
print(result)
```

1.  Function's name?
2.  Parameters of the function?
3.  Arguments of the function?
4.  What value does the code print?

{{% details title="Solution" %}}
1.  double
2.  number
3.  5
4.  10
{{% /details %}}


### B. Roblox Events and Touched Events {#b-dot-roblox-events-and-touched-events}

<!--list-separator-->

-  B1. What Is an Event?

    Answer in 2 concise sentences.

    Provide two examples of actions that might cause an event to occur in Roblox.

    {{% details title="Example solution" %}}
    An event represents something happening in a program. When an event occurs, the functions connected to that event can be called.

    Examples:

    1.  A player clicks a button.
    2.  A moving part touches another part.
    {{% /details %}}

<!--list-separator-->

-  B2. Understand the Touched Event

    Assume the following script is located inside a Part named `Pad`.

    ```lua
    local pad = script.Parent

    local function onTouch(otherPart)
       print(otherPart.Name)
    end

    pad.Touched:Connect(onTouch)

    print("Ready")
    ```

    1.  What is printed when the script first runs?
    2.  Is `onTouch` called immediately when the script runs?
    3.  When does `onTouch` get called?
    4.  What does the parameter `otherPart` represent?
    5.  What is printed when a Part named `Ball` touches `Pad`?

    {{% details title="Solution" %}}
    1.  Ready.
    2.  No. The function is connected to the event.
    3.  When the Touched event fires.
    4.  The other Part that touched Pad.
    5.  Ball.
    {{% /details %}}

<!--list-separator-->

-  B3. What Does the Connect Function Do?

    Consider the following statement:

    ```lua
    pad.Touched:Connect(onTouch)
    ```

    1.  What event are we referring to?
    2.  What argument are we providing to the Connect function?
    3.  What is the purpose of the Connect function?
    4.  Who is responsible for calling `onTouch` when the event occurs?

    {{% details title="Solution" %}}
    1.  The Touched event belonging to Pad.
    2.  The function `onTouch`.
    3.  Connect registers a function so that it can be called whenever the event fires.
    4.  Roblox's event system.
    {{% /details %}}

<!--list-separator-->

-  B4. Identify and Correct the Mistake

    Assume that `onTouch` has already been defined.

    ```lua
    pad.Touched:Connect(onTouch())
    ```

    1.  What is wrong with the statement above?
    2.  Rewrite the statement correctly.
    3.  Explain the difference between `onTouch` and `onTouch()`.

    {{% details title="Solution" %}}
    Using `onTouch()` attempts to call the function immediately instead of providing the function itself to Connect.

    ```lua
    pad.Touched:Connect(onTouch)
    ```

    -   `onTouch` refers to the function.
    -   `onTouch()` calls the function.
    {{% /details %}}

<!--list-separator-->

-  B5. Connecting Multiple Functions to an Event

    Read the following code.

    ```lua
    local pad = script.Parent

    local function functionA()
       print("Hello")
    end

    local function functionB()
       print("World")
    end

    pad.Touched:Connect(functionA)
    pad.Touched:Connect(functionB)
    ```

    1.  How many functions are connected to the Touched event?
    2.  Which functions are called when the event fires?
    3.  What messages are printed?
    4.  Does connecting `functionB` replace the connection to `functionA`?

    {{% details title="Solution" %}}
    1.  Two functions.
    2.  Both functionA and functionB.
    3.  Hello and World. Do not assume a particular execution order.
    4.  No. An event can have multiple connected functions.
    {{% /details %}}


### C. Understanding How Events Might Work Internally {#c-dot-understanding-how-events-might-work-internally}

The following exercises present a simplified model of an event system using familiar programming concepts.

Roblox does not necessarily implement its events exactly this way.

<!--list-separator-->

-  C1. Storing Functions Inside a Table

    Consider the following code.

    ```lua
    local functions = {}

    local function sayHello()
       print("Hello")
    end

    local function sayGoodbye()
       print("Goodbye")
    end

    table.insert(functions, sayHello)
    table.insert(functions, sayGoodbye)
    ```

    1.  How many elements are stored inside the table?
    2.  What type of values are stored inside the table?
    3.  Does inserting a function into the table call that function?
    4.  Write a statement that calls the first function stored inside the table.

    {{% details title="Solution" %}}
    1.  Two elements.
    2.  Functions.
    3.  No. We are only storing references to the functions.
    4.  The following statement calls the first function.

    <!--listend-->

    ```lua
    functions[1]()
    ```
    {{% /details %}}

<!--list-separator-->

-  C2. Implementing Our Own Connect Function

    Complete the following code so that the Connect function stores any function provided to it inside the `listeners` table.

    ```lua
    local listeners = {}

    local function Connect(callback)
       -- Complete this function.
    end

    local function sayHello()
       print("Hello")
    end

    local function sayGoodbye()
       print("Goodbye")
    end

    Connect(sayHello)
    Connect(sayGoodbye)
    ```

    1.  Complete the Connect function.
    2.  Explain the purpose of the `callback` parameter.
    3.  How many functions are stored inside `listeners` after the script runs?

    {{% details title="Solution" %}}
    ```lua
    local function Connect(callback)
       table.insert(listeners, callback)
    end
    ```

    -   The callback parameter represents the function provided to Connect.
    -   Two functions are stored inside listeners.
    {{% /details %}}

<!--list-separator-->

-  C3. Calling All Connected Functions

    Assume the following table already contains three functions.

    ```lua
    local listeners = {functionA, functionB, functionC}

    for i = 1, #listeners do
       -- Complete this statement.
    end
    ```

    1.  What does `#listeners` represent?
    2.  How many times will the loop iterate?
    3.  Complete the loop so that every function inside the table is called.

    {{% details title="Solution" %}}
    1.  The number of elements inside the table.
    2.  Three times.
    3.  The completed loop is:

    <!--listend-->

    ```lua
    for i = 1, #listeners do
       listeners[i]()
    end
    ```
    {{% /details %}}

<!--list-separator-->

-  C4. Implementing a Simplified Touched Event

    Assume we have an imaginary function called `isTouching()`.

    It returns either `true` or `false` depending on whether two particular parts are currently touching each other.

    Complete the missing parts of the following event system.

    ```lua
    local listeners = {}

    local function Connect(callback)
       -- A. Store the provided function.
    end

    local function message()
       print("Touch!")
    end

    local function score()
       print("Point!")
    end

    Connect(message)
    Connect(score)

    local wasTouching = false

    while true do
       local touching = isTouching()

       if touching and not wasTouching then
          for i = 1, #listeners do
             -- B. Call the connected function.
          end
       end

       -- C. Update wasTouching.

       task.wait(0.1)
    end
    ```

    1.  Complete A, B, and C.
    2.  What is the purpose of the listeners table?
    3.  What is the purpose of the while loop?
    4.  What condition must be satisfied before the connected functions are called?
    5.  Why do we have the variable `wasTouching`?

    {{% details title="Solution" %}}
    ```lua
    local listeners = {}

    local function Connect(callback)
       table.insert(listeners, callback)
    end

    local function message()
       print("Touch!")
    end

    local function score()
       print("Point!")
    end

    Connect(message)
    Connect(score)

    local wasTouching = false

    while true do
       local touching = isTouching()

       if touching and not wasTouching then
          for i = 1, #listeners do
             listeners[i]()
          end
       end

       wasTouching = touching

       task.wait(0.1)
    end
    ```

    -   The listeners table stores connected functions.
    -   The while loop repeatedly checks whether the parts are touching.
    -   The functions are called when the parts are currently touching but were not previously touching.
    -   The wasTouching variable prevents the functions from repeatedly executing while the same contact continues.
    {{% /details %}}

<!--list-separator-->

-  C5. Trace the Event System

    Using the completed event system from C4, determine what is printed during each iteration of the while loop.

    Initially, `wasTouching` is false.

    | Iteration | touching | Printed output |
    |-----------|----------|----------------|
    | 1         | false    |                |
    | 2         | true     |                |
    | 3         | true     |                |
    | 4         | false    |                |
    | 5         | true     |                |
    | 6         | false    |                |

    {{% details title="Solution" %}}
    | Iteration | touching | Printed output |
    |-----------|----------|----------------|
    | 1         | false    | Nothing        |
    | 2         | true     | Touch!, Point! |
    | 3         | true     | Nothing        |
    | 4         | false    | Nothing        |
    | 5         | true     | Touch!, Point! |
    | 6         | false    | Nothing        |

    The connected functions are called only when the touching state changes from false to true.
    {{% /details %}}

<!--list-separator-->

-  C6. Explain the Relationship Between Events and Functions

    Answer each question in 1-2 concise sentences.

    1.  Why might an event need to store a list of functions?
    2.  Why might an event system need to repeatedly check whether a condition has been satisfied?
    3.  What does Connect allow programmers to do?
    4.  Why do programmers not need to write their own while loop when using Roblox's Touched event?

    {{% details title="Example solution" %}}
    1.  Multiple functions may need to respond to the same event.
    2.  The simplified event system needs to detect when the condition becomes true.
    3.  Connect allows programmers to register functions that should be called when an event fires.
    4.  Roblox's engine already handles event detection and calls the connected functions.
    {{% /details %}}


### D. Practical Roblox Studio Assessment {#d-dot-practical-roblox-studio-assessment}

Create a touch-activated platform that responds differently depending on which Part touches it.

<!--list-separator-->

-  D1. Set Up the Environment

    Create the following objects inside Workspace:

    | Object  | Anchored | Purpose                   |
    |---------|----------|---------------------------|
    | Pad     | true     | Detects contact           |
    | Trigger | false    | Activates the platform    |
    | Decoy   | false    | Does not activate the pad |

    1.  Insert a Script inside Pad.
    2.  Ensure that CanTouch is enabled for all three Parts.
    3.  Set Pad to a color other than green.
    4.  Test Trigger and Decoy separately by allowing each Part to fall onto Pad.

<!--list-separator-->

-  D2. Create the First Event Listener

    Write a function named `onTouch` that accepts a parameter named `otherPart`.

    The function must:

    1.  Check whether the Part that touched Pad is named Trigger.
    2.  Change Pad's color to green if the condition is satisfied.
    3.  Print "Activated" if the condition is satisfied.
    4.  Do nothing if the Part that touches Pad is named Decoy.

    Connect this function to Pad's Touched event.

    {{% details title="Example solution" %}}
    ```lua
    local pad = script.Parent

    local function onTouch(otherPart)
       if otherPart.Name == "Trigger" then
          pad.Color = Color3.fromRGB(0, 255, 0)
          print("Activated")
       end
    end

    pad.Touched:Connect(onTouch)
    ```
    {{% /details %}}

<!--list-separator-->

-  D3. Create a Second Event Listener

    Without removing the previous function or its connection, create another function named `logTouch`.

    This function must:

    1.  Accept a parameter named `otherPart`.
    2.  Print the name of any Part that touches Pad.
    3.  Be connected to the same Touched event.

    {{% details title="Example solution" %}}
    ```lua
    local function logTouch(otherPart)
       print(otherPart.Name)
    end

    pad.Touched:Connect(logTouch)
    ```

    Both functions are now connected to the same event.
    {{% /details %}}

<!--list-separator-->

-  D4. Test Your Program

    Run your program and test both Parts individually.

    Reset Pad to its original color between tests.

    Complete the following table based on your observations.

    | Action              | Printed output | Does Pad become green? |
    |---------------------|----------------|------------------------|
    | Trigger touches Pad |                |                        |
    | Decoy touches Pad   |                |                        |

    {{% details title="Expected results" %}}
    | Action              | Printed output     | Does Pad become green? |
    |---------------------|--------------------|------------------------|
    | Trigger touches Pad | Trigger, Activated | Yes                    |
    | Decoy touches Pad   | Decoy              | No                     |

    The messages may appear in a different order or repeat if multiple physical contacts occur.
    {{% /details %}}

<!--list-separator-->

-  D5. Demonstrate Your Understanding

    Demonstrate your program to your instructor and answer the following questions verbally.

    1.  When are the two functions defined?
    2.  When are the two functions called?
    3.  Why are both functions called when Decoy touches Pad, even though Pad does not change color?
    4.  Why did we not need to write a while loop?
    5.  What would happen if neither function were connected to the Touched event?

    {{% details title="Example solution" %}}
    1.  When the script executes their function definitions.
    2.  When the Touched event fires.
    3.  Both functions are connected to the event, but the condition inside onTouch is false.
    4.  Roblox handles detecting contact and calling the connected functions.
    5.  Neither function would automatically respond to the Touched event.
    {{% /details %}}
