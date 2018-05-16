A* algorithm delivers an optimal solution when used with an [_**admissible heuristic**_](http://en.wikipedia.org/wiki/Admissible_heuristic). The A* _graph_ search algorithm, however, only makes this guarantee when it used with a **consistent** ([**monotonic**](http://en.wikipedia.org/wiki/Consistent_heuristic)) heuristic, which is a stronger condition than admissibility.

## Admissibility
The heuristics function used in A* implementation is not expected to overestimate the cost needed to reach a goal during most of the times. It favours situations in which bulbs are placed fields with digits by choosing such a placement that the number of lit fields is minimal. Unfortunately at the ending phase this should be inverted (when fields with digits are surrounded with proper number of bulbs) as there might be a small set of situations in which function is not admissible (size of set depends on the board type). This makes this function not admissible. It is worth to note, that cost is replaced by profit and function does not underestimate it.

## Monotonicity
As monotonicity is stronger condition than admissibility, the function is not monotonic.
To gain monotonicity while the algorithm is only admissible, one can use PATHMAX method.