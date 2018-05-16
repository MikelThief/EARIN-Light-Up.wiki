# Light up game

## Introduction
### About the game 

**Light Up** is also called  **Akari**, is a binary-determination  (logic puzzle)  published by  Nikoli - is a Japanese publisher that specializes in games and, especially, logic puzzles.

### Rules
Light Up is played on a rectangular grid of white and black cells. The player places light bulbs in white cells such that no two bubles are in the same column or row if they are not seperated by a wall(with or without number). Bulb eluminates cells in row and coum it is placed until its light is blocked by a wall(black cell)

A black cell may have a number on it from 0 to 4 i, indicating how many bulbs must be placed adjacent to its four sides for example cell with number 3 must have 3 bulbs placed adjacent to its sides, and a cell with 0 cannoct have a bulb ext to any of its sides.
An unnumered black cell may have any number of bulbs near. 


### Solution methods

A standard approach is firstly to put bulbs around cell with number 4 or smaller but surrander with andother walls - places where is only one configuration, after that other cells with numbers are taken under consideration. 
Another common technique is to look for a cell that is not yet lit and determine if there is only one possible cell in which bulb can be placed. 

# Algorithms - introduction

Solving *Light Up* puzzle using Depth First Search (short: DFS) or A* based algorithms require an entity named **search space** to be defined prior to evaluation of the algorithm. It should represent a **puzzle space** (i.e. structure of the puzzle - in *Light Up* this is a board with different various fields) and allow for an algorithm to solve a puzzle through its adaptation to the requirements of data structures required by the algorithm.

# Search Space Definition
*Light Up* is a state-based puzzle. Therefore a graph consists of single vertices, each of them indicated a particular, unique and full state of the board.
A search space is simply a **full binary tree**, where each level represents a particular field. Image below represents a full binary tree for 2x2 board. 

![Full binary tree for four 2x2 board](http://doctrina.org/images/full-complete-binary-tree.png)

Each leaf contains an information about an item placed on it. If the field has a bulb on top, DFS will travel to the next level (i.e reach a descendant node) choosing the one which corresponds to the state of the parent leaf (bulb is placed on the field or not). Removing a bulb causes an algorithm to come back to a lower level and choose another descendant.

A sample 2x2 board is shown below. Fields are numbered (numbers do not indicate field types here)  equivalently to the tree levels with the lowest level being on top.

|0| 1 |
|--|--|
|**2**  |  **3**|