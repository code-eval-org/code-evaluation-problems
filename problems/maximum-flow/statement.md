# Maximum Flow

You are given a directed network with `n` nodes numbered from `0` to `n - 1`. Each edge `u v c` allows up to `c` units of flow from `u` to `v`.

Find the maximum amount of flow that can be sent from source `s` to sink `t`.

## Input

The first line contains four integers `n`, `m`, `s` and `t`. The next `m` lines each contain three integers `u`, `v` and `c`.

## Output

Print the maximum flow from `s` to `t`.

## Example

Input:

```
4 5 0 3
0 1 3
0 2 2
1 2 5
1 3 2
2 3 3
```

Output:

```
5
```
