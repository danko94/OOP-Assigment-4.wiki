Welcome to the Maze of Waze wiki!

## Overview

The _Maze of Waze_ game is a simple game, in which the "Mario" avatar collects red/yellow mushrooms with two game modes:

* Manual
* Automatic

### Manual mode

In the manual mode, first you choose where to place the marios. Depending on the level you have to place one, two or three marios.
After setting up the board, the time starts running automatically. In the top right corner the remaining time is displayed.
Your objective is to collect as many points as possible before the time runs out. To collect points move a mario over the a mushroom. 

**How to move the marios:**
Press the _Move_ button, at the top of the window. Choose the ID of the mario you want to move (IDs range from 0-2). Then, choose the node you want to move the mario to. The chosen node has to be an adjacent node to the one the mario is currently standing on.

**Important note:**
* Red mushrooms are on the edge from the node with the lower ID to the node with the higher ID (for example: 23 -> 34)
* Yellow mushrooms are on the edges directed from the higher ID node to lower ID node (like 31 -> 8)
* Mushrooms have different values (points you get for collecting them)
* Edges have length/weights, i.e. time it takes to traverse the edge


### Automatic mode

In this mode we tried our best to automatically lead the marios on their way through the maze to collect the highest possible amount of points.
We are aware of the fact, that we have not reached an optimal solution, but here is a short explanation of our attempt:

1. We placed the mario(s) next to the fruits with the highest value
2. Each mario runs in its own thread, in which it calculates the "profit" for each mushroom, chooses the highest profit mushroom and then moves it towards the found mushroom on the respective shortest path.
3. How do we calculate the "profit": The profit is the ratio of value of the mushroom to distance to the mushroom. The value is given and the distance is calculating by making use of the graph data structure and its algorithms from previous projects
4. After the mario chooses its mushroom, it is made inaccessible to the other marios. This is to prevent every mario to move towards the same target. We know that this is not quite optimal since the same mushroom could bring a higher profit to another mario, but it is a step in the right direction.

### Ideas for Improvements

We had a couple of ideas how we could optimise our algorithm and reach a higher point count. These are not implemented yet, because of lack of time:

* Instead of deleting making the mushroom "inaccesible" to the other marios, place it in a data structure, so it can still be chosen for a different mario as a target, if its respective profit is higher than of the mario who has previously chosen that mushroom
* Optimization of the "profit" function: The profit of a mushroom for a mario does not include any mushrooms it might pass on its way to the target mushroom


