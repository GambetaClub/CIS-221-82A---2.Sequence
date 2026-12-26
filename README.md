<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="CIS-221-82A---2.Sequence icon"></p>

<div align="center">

# Sequence (dynamic array)

**A C++ sequence class with a cursor, stored in a dynamic array that grows as needed.**

</div>

Coursework: assignment 2 of CIS-221-82A, Data Structures.

## What it does

A sequence of `double` values with a current item: `start`, `advance`, `insert` before, `attach` after, `remove_current`, plus copy, assignment and comparison.

## How to build and test

```sh
g++ sequence_exam.cpp sequence.cpp -o sequence_exam && ./sequence_exam
g++ sequence_test.cpp sequence.cpp -o sequence_test && ./sequence_test
```

## Credits

- `sequence.cpp`: my implementation.
- `sequence.h`: class interface from the course starter (`main_savitch` namespaces).
- `sequence_exam.cpp`, `sequence_test.cpp`: test programs from the course, not my code. Their headers name the author.
