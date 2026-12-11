# Minimum Spanning Tree

You are given a connected or disconnected undirected weighted graph with `n` nodes numbered from `0` to `n - 1` and `m` edges.

Find the total weight of a minimum spanning tree. If the graph is disconnected, print `-1`.

## Input

The first line contains two integers `n` and `m`. The next `m` lines each contain three integers `u`, `v` and `w`, describing an undirected edge between `u` and `v` with weight `w`.

## Output

Print the total weight of the minimum spanning tree, or `-1` if no spanning tree exists.

## Example

Input:

```
4 5
0 1 1
0 2 4
1 2 2
1 3 5
2 3 3
```

Output:

```
6
```

The chosen edges have weights `1`, `2` and `3`.
