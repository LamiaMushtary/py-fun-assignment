<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->
# Assignment C1: Python Expressions

## Overview

This assignment demonstrates Python's one-line expressions using built-in functions, list slicing, list comprehensions, set comprehensions, and conditional expressions.

The implementation is contained in `src/expressions/expressions.py`. All expressions are initialized in the `Expressions` class constructor without defining additional custom functions.

## 1. Branch Setup

Created the local branch `c1-expressions` from the professor's updated `upstream/main` branch to retain the shared project infrastructure.

```bash
git fetch upstream
git switch -c c1-expressions upstream/main
git merge upstream/c1-expressions --allow-unrelated-histories
```

Resolved the merge conflicts in:

- `README.md`
- `src/__init__.py`

Kept the shared project infrastructure, including `Makefile`, `setup.py`, and `pytest.ini`.

Removed the previous Calculator and Collection source code and tests, following the classroom implementation.

## 2. Project Structure

```text
py-fun/
├── Makefile
├── README.md
├── main.py
├── pytest.ini
├── requirements.txt
├── setup.py
├── src/
│   ├── __init__.py
│   └── expressions/
│       ├── __init__.py
│       ├── driver.py
│       └── expressions.py
└── tests/
    ├── __init__.py
    └── expressions/
        ├── __init__.py
        └── test_expressions.py
```

## 3. Expression Implementation

The default input list is:

```python
[4, 12, 3, 8, 17, 12, 1, 8, 7]
```

The following expressions were implemented:

| Task | Description | Expected result |
|---|---|---|
| a | Number of numbers | `9` |
| b | First three numbers | `[4, 12, 3]` |
| c | Last three numbers | `[1, 8, 7]` |
| d | Last three numbers in reverse | `[7, 8, 1]` |
| e | Odd numbers | `[3, 17, 1, 7]` |
| f | Number of odd numbers | `4` |
| g | Sum of odd numbers | `28` |
| h | Remove duplicate numbers | `[4, 12, 3, 8, 17, 1, 7]` |
| i | Number of duplicate occurrences | `2` |
| j | Sorted, unique squared numbers | `[1, 9, 16, 49, 64, 144, 289]` |
| k | Classify list by length | `ODD_LIST` |

### Python concepts used

- List slicing and reverse slicing
- List comprehensions
- `len()` and `sum()`
- `enumerate()`
- Set comprehensions
- `sorted()`
- Conditional expressions

## 4. Running the Program

Run the application from the project root:

```bash
make run
```

This executes:

```bash
python -m main
```

## 5. Running the Tests

Run the complete test suite:

```bash
make tests
```

Additional test commands:

```bash
python -m pytest -v
pytest -v
python -m unittest
```

## 6. Test Results

**Status: All 11 Expressions tests passed.**

The following test cases were successfully executed:

- `test_a_number_of_numbers`
- `test_b_first_three_numbers`
- `test_c_first_three_numbers`
- `test_d_last_three_in_reverse`
- `test_e_odd_numbers`
- `test_f_number_of_odd_numbers`
- `test_g_sum_of_odd_numbers`
- `test_h_duplicates_removed`
- `test_i_number_of_duplicate_numbers`
- `test_j_ascending_squaredClass_no_duplicates`
- `test_k_classify_as_odd_even_empty`

The program output was verified using `make run`, and the test suite passed using `make tests`.

## 7. GitHub

Branch: `c1-expressions`

Remote repository: [LamiaMushtary/py-fun-assignment](https://github.com/LamiaMushtary/py-fun-assignment)

