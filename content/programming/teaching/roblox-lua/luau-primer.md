+++
title = "Luau Primer (WIP)"
draft = false
+++

## Luau Primer {#luau-primer}

This is page written for beginner programmers learning to code with Roblox Lua. Besides this page you should also examine some basic information about Roblox Lua and the most important features on the [index page]({{< relref "_index" >}}).

For younger students: read patiently. As you read if there are words you do not know, search them up or ask Google/Gemini to simplify any phrases and words. As well, you will see blue-highlighted texts which are links I suggest you check out and read.

To get an idea of what you're going to learn step-by-step, take a look at the [programming fundamentals roadmap]({{< relref "programming/teaching/programming-fundamentals" >}}).


### Variables {#variables}

The first programming concept usually introduced to a student are variables. In order to understand variables, it's recommended to understand vaguely what values and data types are.

> [!TIP]
> **What You Must Know Now**
>
> 1.  A computer program contains instructions to the computers on how to manage values: storing, computing, releasing information. **Values** are simply information.
> 2.  1s and 0s are the most basic representation of information for computers because you either have electricity (current) going through a wire or you do not. These different 1s and 0s can stand for different types of values that describe number, characters. Some common **data types** that can be found in many programming languages are **int** (integers e.g. -12), **float** (fractional numbers e.g. 12.4), **string** (collection of characters e.g. hello), **bool** (short for boolean, which includes **true** and **false** or **1** and **0**). Different programming languages have different ways to describe the different types of values.
> 3.  **Variables** are a labeled tracker of value. You use a variable to shorten values and therefore describe them more easily.

These three concepts values, data types, and variables are already written in depth in the following pages. They are quite lengthy so only check when you have a lot of time:

1.  [Values]({{< relref "programming/teaching/programming-fundamentals/values" >}})
2.  [Data Types]({{< relref "programming/teaching/programming-fundamentals/data-types" >}})
3.  [Variables]({{< relref "programming/teaching/programming-fundamentals/variables" >}})

Here's a simple Lua program `function` that returns a greeting of the player's user name. `Functions` are a separate concept that will be explained later in this primer. There are many things that you won't understand yet and that's perfectly fine. For now, create a `Script` in `ServerScriptService` and then paste this code inside. Then, open up the game's output. Afterwards, run the game and get used to how Roblox Studio work first.

```lua { filename="ServerScriptService/Script (Normal/Server Script)" }
-- Gets the number of players currently in the game.
local numOfPlayers = #game.Players:GetPlayers()

-- Function that's run when a player joins the game.
local function returnGreeting(player: Player)
   -- Change the numOfPlayers variable to current value plus 1.
   numOfPlayers = numOfPlayers + 1
   -- The .. joins the strings together. The tostring function converts
   -- the data type int to the data type string so it an be joined with the rest.
   print("Player " .. tostring(numOfPlayers) .. " named " .. player.Name .. "joined")
end

-- Connect the returnGreeting function to the PlayerAdded event.
game.Players.PlayerAdded:Connect(returnGreeting)
```

After the game is run and you've joined the game with your character spawned, you should see a greeting written inside the output.

Let's modify some of the code. First, the lines that begin with `--` (dashes) are comments, which will be ignored by Roblox. Look at the first line without the `--`.

```lua
local numOfPlayers = #game.Players:GetPlayers()
```

This first line of code shows the instruction of creating a variable called `numOfPlayers`. As well, this variable keeps track of the value that's on the right of the `=` (equal) sign. In short, you're asking Roblox to get a list of players in the game with `game.Players:GetPlayers()` where `GetPlayers` is a function that will give you the list of players. Then, the `#` in front of that gives you the number of people currently in the game. The point is you **don't have to understand** this yet but you can just see that Roblox has to process each line of instructions and it do so according to the rule that the makers of Roblox Studio has decided.

Change this line to

```lua
local numOfPlayers = 100
```

Now, run the game again and see what's different about the greeting printed in the output.

{{% details title="What's Different" %}}
You can see that instead of 1, the number is 101 instead.
{{% /details %}}

Now change it back and we'll change another place instead.

Look at the line

```lua
numOfPlayers = numOfPlayers + 1
```

Instead of `+ 1` change it to `+ 2`. Then see what's different about the greeting printed in the output once again.

{{% details title="Difference In Greeting 2" %}}
Instead of 1, you should see the number 2.
{{% /details %}}

And that's it for Day 1. You can ask AI (Gemini, ChatGPT) to give you more examples of variables in Lua, then paste it in your game and try to modify the code and make some guesses about the truths of `Roblox Lua`. In the mean time, make sure to click on the links on this page and read all the pages mentioned, which should also feature some examples regarding **values**, **data types**, and **variables**.
