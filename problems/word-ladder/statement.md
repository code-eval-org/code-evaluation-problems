# Word Ladder

You are given a starting word, a target word, and a dictionary of allowed words. In one step you may change exactly one letter of the current word. Every word you use after the starting word must appear in the dictionary.

Find the length of the shortest transformation sequence from the starting word to the target word, counting both the starting and target words. If no such sequence exists, print `-1`.

## Input

The first line contains the starting word. The second line contains the target word. The third line contains an integer `n`. The next `n` lines contain the dictionary words.

## Output

Print the length of the shortest transformation sequence, or `-1` if the target cannot be reached. If the starting word equals the target word, print `1`.

## Example

Input:

```
hit
cog
6
hot
dot
dog
lot
log
cog
```

Output:

```
5
```

One shortest sequence is `hit -> hot -> dot -> dog -> cog`.
