# Grid Shortest Path

Find the length of the shortest path from the start cell `S` to the end cell
`E` in a grid. You may move up, down, left, or right between neighbouring cells.
Cells marked `#` are walls and cannot be entered.

The length of a path is the number of moves between cells.

## Input

The first line contains two integers `r` and `c` (`1 <= r, c <= 100`).
The next `r` lines each contain `c` characters describing the grid, using:
`S` for the start, `E` for the end, `.` for an open cell, and `#` for a wall.

## Output

Print the minimum number of moves from `S` to `E`, or `-1` if `E` cannot be
reached.

## Example

Input:

```
3 5
S...E
.....
.....
```

Output:

```
4
```
