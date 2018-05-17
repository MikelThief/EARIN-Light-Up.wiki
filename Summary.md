The testing boards are created as .txt file where
- "w" is a black cell
- "0","1","2","3","4" indicates black cells with numbers from 0 to 4
- "_" is a white cell 


1. Examplary 7x7 board:

| _ | _ | _ | 2 | _ | 1 | _ |
|---|---|---|---|---|---|---|
| 1 | w | _ | _ | _ | 0 | _ |
| _ | _ | _ | _ | _ | _ | _ |
| w | _ | _ | _ | _ | _ | 1 |
| _ | _ | _ | _ | _ | _ | _ |
| _ | 0 | _ | _ | _ | 0 | w |
| _ | 0 | _ | 0 | _ | _ | _ |

The A* algorithm visited 578 nodes where DFS visited 345 nodes - the runtime of both algorithms was similar


2. Examplary 7x7 board 

| 0 | _ | _ | _ | _ | _ | w |
|---|---|---|---|---|---|---|
| _ | _ | 2 | _ | _ | _ | _ |
| _ | _ | _ | w | _ | 3 | _ |
| _ | _ | w | _ | 4 | _ | _ |
| _ | 3 | _ | 3 | _ | _ | _ |
| _ | _ | _ | _ | 1 | _ | _ |
| w | _ | _ | _ | _ | _ | 1 |

The A* algorithm visited 50911 nodes where DFS visited 193450 nodes - in this case A* managed to find solution much faster than DFS

3. Examplary 7x7 board

| _ | 1 | _ | _ | _ | w | _ |
|---|---|---|---|---|---|---|
| 1 | _ | _ | _ | _ | _ | w |
| _ | _ | 0 | _ | 1 | _ | _ |
| _ | _ | _ | _ | _ | _ | _ |
| _ | _ | 1 | _ | w | _ | _ |
| w | _ | _ | _ | _ | _ | 3 |
| _ | 1 | _ | _ | _ | w | _ |

The A* algorithm visited 493 nodes where DFS visited 579 nodes - in this case A* managed to find solution much faster than DFS


4. Examplary board 4x4

| _ | _ | 3 | _ |
|---|---|---|---|
| _ | _ | _ | _ |
| w | _ | _ | 1 |
| _ | _ | 1 | _ |

As we can see number of nodes visited depends on size of the board and number of black cells and they location

In tis case DFS visited 90 nodes where A* only 7 which is just 2 nodes more than the number of bulbs that should be placed in order to solve this puzzle.


