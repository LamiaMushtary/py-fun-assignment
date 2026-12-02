# Assignment C2: Recursive Problem Solving

## Overview

This assignment explores recursive problem solving using base cases, smaller sub-problems, and recursive function calls.

The implementations are located in:

- `src/recursion/recursion.py` — recursive functions
- `src/recursion/driver.py` — driver code and challenge selection
- `tests/recursion/test_recursion.py` — unit tests

## Step 1: Create the local branch

Created the local branch `c2-recursion` from the existing project branch containing the shared project infrastructure.

Fetched and merged the professor's remote branch:

```bash
git fetch upstream
git switch -c c2-recursion
git merge upstream/c2-recursion --allow-unrelated-histories
```

The project infrastructure, including the Makefile and setup files, was preserved.

## Step 2: Simple Recursion — Sum Numbers

Implemented `sum()` using recursion.

The function separates the first element from the remaining list, recursively calculates the sum of the remaining elements, and adds the first element.

**Expected output:**

```text
n1.numbers: [9, 4, 8, 10, 2, 4, 8, 3, 14, 4, 8]
sum(n1.numbers): 74
```

### Answers

**1. How many times is the first element stored? How much memory is used for a list of n numbers?**

The first element is stored once in each recursive call, resulting in n stored elements across the calls. List slicing creates additional copies, requiring O(n²) total memory in the worst case. The recursion stack uses O(n) space.

**2. What is the run-time estimate for `sum()`?**

The time complexity is O(n²) because each recursive call copies the remaining list through slicing.

**3. How many stack frames are used for a list of n numbers?**

There are n + 1 stack frames at the deepest point, including the base-case call for the empty list.

## Step 3: Fibonacci Numbers

Implemented:

- `fib()` — calculates Fibonacci numbers recursively.
- `fib_memo()` — uses memoization to avoid repeated calculations.
- `fib_gen()` — generates the Fibonacci sequence and yields two lists.

**Expected output:**

```text
n:      [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]
fib(n): [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765]
```

**Memoized results:**

```text
fib(30): 832040
fib(60): 1548008755920
fib(90): 2880067194370816120
```

### Answers

**1. Explain the concept of a generator in Python.**

A generator produces values one at a time using `yield`. It pauses its execution and continues when the next value is requested, rather than returning all values at once.

**2. Why can't `fib(60)` or `fib(90)` be computed recursively?**

The basic recursive implementation recalculates the same Fibonacci values many times. Its execution time grows exponentially, making large inputs impractical.

**3. What is the more limiting constraint: memory use or needed run time?**

Run time is the more limiting constraint. The basic recursive function uses relatively little stack memory compared with the enormous number of repeated calculations.

Memoization solves this problem by storing previously calculated results.

## Step 4: Permutation

Implemented `perm()` recursively to generate all possible arrangements of the input elements.

**Example:**

```python
perm([1, 2, 3])
```

**Output:**

```text
[[1, 2, 3], [1, 3, 2], [2, 1, 3],
 [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

### Answer

**With a rising length of the input list, how does the number of permutations grow?**

The number of permutations grows factorially. For n distinct elements, there are n! possible permutations.

For example:

- 3 elements: 6 permutations
- 4 elements: 24 permutations
- 5 elements: 120 permutations

## Step 5: Powerset

Implemented `pset()` recursively to generate all subsets, including the empty set.

**Example:**

```python
pset([1, 2, 3])
```

**Output:**

```text
[[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

### Answer

**With a rising length of the input list, how does the size of the Powerset grow?**

The size grows exponentially. A list containing n elements has 2ⁿ subsets.

For example:

- 3 elements: 8 subsets
- 4 elements: 16 subsets
- 5 elements: 32 subsets

## Step 6: Find Matching Pairs

Implemented three functions:

- `find()` — finds elements matching a given condition.
- `find_adjacent()` — finds the indexes of adjacent matching pairs.
- `find_pairs()` — finds unique pairs whose sum equals the target number.

**Expected output:**

```text
find numbers divisible by 3: [9, 3]

find_adjacent([4, 8], list): [1, 5, 9]

find_pairs(12, list) -> [[3, 9], [4, 8], [2, 10]]
```

### Answers

**With a rising length of the input list, how many steps are needed to complete each function in the best, worst, and average cases?**

| Function | Best case | Worst case | Average case |
|---|---:|---:|---:|
| `find()` | O(n) | O(n) | O(n) |
| `find_adjacent()` | O(n) | O(n) | O(n) |
| `find_pairs()` | O(n²) | O(n²) | O(n²) |

Explanation:

- `find()` examines the complete list, regardless of how many matching elements exist.
- `find_adjacent()` checks each neighboring pair.
- `find_pairs()` compares each element with the remaining elements, resulting in quadratic time complexity.

## Step 7: Combinatorial Problem of Finding Numbers

Implemented `find_all_sums()` to find combinations of input numbers that add up to a target value.

The implementation uses:

- Recursive include/exclude decisions.
- Memoization to avoid repeated calculations.
- Suffix-sum pruning to skip branches that cannot reach the target.
- Duplicate removal to avoid repeated combinations.

**Example:**

```python
lst = [8, 10, 2, 14, 4]
n = 14
```

**Output:**

```text
[[8, 2, 4], [10, 4], [14]]
```

**Larger input example:**

```text
find_all_sums(469, lst) -> [[179, 290], [101, 167, 201]]
```

### Answer

**With a rising length of the input list, how does the number of possible solutions rise that must be tested?**

The number of possible subsets grows exponentially as 2ⁿ. Each element can either be included or excluded.

Therefore, a brute-force approach may need to examine up to 2ⁿ combinations. Memoization and pruning reduce unnecessary exploration, but the worst-case complexity can still be exponential.

## Step 8: Hard Problem of Finding Numbers

Extended `find_all_sums()` to handle the larger input containing 64 numbers.

The implementation uses recursive decision-making, memoization, and suffix-sum pruning instead of blindly exploring every possible combination.

The result contains 18 valid combinations for the target value 469.

The output is ordered by solution length and then by numeric values.

## Step 9: Run Tests

Tests were executed using the project Makefile:

```bash
make tests
```

## Step 10: Final Test and Sign-off

Final test commands specified by the professor:

```bash
make tests

python -m pytest -v

pytest -v

python -m unittest
```

**Test result:**

```text
20 passed
```

All 20 collected test cases passed successfully.

## Step 11: Push the Branch to the Remote Repository

The completed branch is `c2-recursion`.

Push it to the personal GitHub repository:

```bash
git push -u origin c2-recursion
```

The professor's repository is configured as `upstream`. The assignment branch is pushed only to `origin`, the personal repository.
