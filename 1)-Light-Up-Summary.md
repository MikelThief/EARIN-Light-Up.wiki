## Introduction
### About the game 

**Light Up** is also called **Akari**, is a binary-determination (logic puzzle) published by Nikoli - a Japanese publisher that specializes in games and, especially, logic puzzles.

### Rules
Light Up is played on a rectangular grid of white and black cells. The player places light bulbs in white cells such that no two bubbles are in the same column or row if they are not separated by a wall (with or without number). Bulb illuminates’ cells in row and column it is placed until its light is blocked by a wall (black cell)

A black cell may have a number on it -  from 0 to 4- indicating how many bulbs must be placed adjacent to its four sides for example cell with number 3 must have 3 bulbs placed adjacent to its sides, and a cell with 0 cannot have a bulb next to any of its sides.
An unnumbered black cell may have any number of bulbs nearby. 


### Solution methods

A standard approach is firstly to put bulbs around cell with number 4 or smaller but surrounded with another walls - places where is only one configuration, after that other cells with numbers are taken under consideration. 
Another common technique is to look for a cell that is not yet lit and determine if there is only one possible cell in which bulb can be placed.
