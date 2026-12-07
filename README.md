# Algorithms Step by Step

Interactive walkthroughs of 16 coding interview patterns in Python. For each one, you step through a real solution line by line and watch the data change next to the code: arrays, pointers, stacks, queues, heaps, grids and DP tables.

It's a single `index.html` file with no build step and no dependencies. Open it in a browser and it works.

![The "How to pick a pattern" page: keywords from a problem statement mapped to the pattern that solves it](docs/screenshot.png)

## What's inside

**Basics**
- Constraints → algorithm: how the input limits in a problem statement tell you which complexity will pass, with a slider that estimates Python run time for each complexity class
- How to pick a pattern: keywords in the statement mapped to the pattern that usually solves it

**Patterns**, each tied to a LeetCode problem or a classic variant of one:

| Group | Patterns |
|---|---|
| Brute force (small n) | All subsets, all orders (permutations) |
| Arrays and strings | Hash map, two pointers, sliding window, prefix sums |
| Data structures | Stack, heap, quickselect |
| Binary search | Binary search, binary search on the answer |
| Grids and graphs | BFS shortest path, DFS islands |
| Dynamic programming | Staircase, coins on a grid |
| Greedy | Non-overlapping meetings |

Every pattern page has the problem statement, the core idea in plain words, when to use it, keywords to watch for, its complexity, and the mistake people make most often with it.

The solution comes in three views you can switch between: the Python code, the same code explained line by line in plain words, and a brute-force version with its own step-by-step run. The brute-force view shows why the slow approach is slow, for example by counting how many pairs or recursive calls it has to check. The complexity card puts the optimal and brute-force Big O side by side.

![The prefix sums walkthrough: the Python solution with the current line highlighted, next to the array, the prefix_count map and the variables at that step](docs/screenshot-prefix-sums.png)

## Controls

- `←` / `→`: step back and forward
- `Space`: autoplay
- The slider jumps to any step, and the example buttons switch inputs

## Run it

```sh
open index.html          # macOS
xdg-open index.html      # Linux
```

Or serve the folder with any static server, for example `python3 -m http.server`.

## How it's built

Each pattern in `PATTERNS` holds its Python code and a `trace()` function. `trace()` runs the same algorithm in JavaScript and records a step at every line: which line is active, a note, the variables, and what to draw. The renderer only plays those steps back.

To add a pattern, copy an existing entry, write its code and `trace()`, and add the problem to `PROBLEMS`.

## License

The code and explanations are released under the [MIT License](LICENSE).

Problem titles and links that point to LeetCode (leetcode.com) are there only to name the original problem. The problem statements here are short paraphrases with our own examples. LeetCode content is not covered by this license, and this project is not affiliated with LeetCode.
