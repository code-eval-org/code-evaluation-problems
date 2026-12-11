# Dijkstra Shortest Path

You are given a directed weighted graph with `n` nodes numbered from `0` to `n - 1`. Every edge weight is non-negative.

Find the shortest distance from source `s` to target `t`. If `t` is unreachable from `s`, print `-1`.

## Input

The first line contains four integers `n`, `m`, `s` and `t`. The next `m` lines each contain three integers `u`, `v` and `w`, describing a directed edge from `u` to `v` with weight `w`.

## Output

Print the shortest distance from `s` to `t`, or `-1` if no path exists.

## Example

Input:

```
5 6 0 4
0 1 2
0 2 4
1 2 1
1 3 7
2 4 3
3 4 1
```

Output:

```
6
```
