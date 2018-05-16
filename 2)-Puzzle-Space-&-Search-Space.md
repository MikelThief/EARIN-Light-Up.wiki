
# Introduction

Solving *Light Up* puzzle using Depth First Search (short: DFS) or A* based algorithms require an entity named **search space** to be defined prior to evaluation of the algorithm. It should represent a **puzzle space** (i.e. structure of the puzzle - in *Light Up* this is a board with different various fields) and allow for an algorithm to solve a puzzle through its adaptation to the requirements of data structures required by the algorithm.

# Search Space Definition
*Light Up* is a state-based puzzle. Therefore a graph consists of single vertices, each of them indicated a particular, unique and full state of the board.
A search space is simply a **full binary tree**, where each level represents a number of fields taken into consideration so far. Image below represents a full binary tree for 2x2 board. 

![Full binary tree for four 2x2 board](http://doctrina.org/images/full-complete-binary-tree.png)

Each leaf contains an information about an item placed on it. If the field has a bulb on top, DFS will travel to the next level (i.e reach a descendant node) choosing the one which corresponds to the state of the parent leaf (bulb is placed on the field or not). Removing a bulb causes an algorithm to come back to a lower level and choose another descendant.
A* on the other hand, uses heuristics to guess the right field to place a bulb. If take path appears to be wrong, A* will come back and try to guess a better way yet again.

A sample 2x2 board is shown below. Fields are numbered (numbers do not indicate field types here)  equivalently to the tree levels with the lowest level being on top.

|0| 1 |
|--|--|
|**2**  |  **3**|




