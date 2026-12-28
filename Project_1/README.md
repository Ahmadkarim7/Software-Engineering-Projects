# Dynamic Character Array

A resizable character array built from scratch in C++, similar to a simple `std::vector<char>`.

## Features
- Grows automatically when full
- Adds, removes, and accesses characters
- Inserts characters in sorted order
- Finds values shared by two sorted arrays
- Loads characters from a CSV file

## Key functions
| Function | Purpose | Time |
|---|---|---|
| `push_back()` | Add to the end | O(1) amortized |
| `pop_back()` | Remove the last character | O(1) |
| `at()` | Access by index | O(1) |
| `sortedInsert()` | Insert in order | O(n) |
| `erase()` | Remove by index | O(n) |
| `commonValues()` | Compare two sorted arrays | O(n + m) |

## Concepts used
Classes, constructors and destructors, `new` and `delete[]`, pointers, two-pointer algorithms, file handling

## Run it
Requires a C++11 compiler and Make. From the main repository folder:

    cd Project_1
    make
    ./prog

## Known limitations
- `resize()` may not allocate enough memory when growing to more than twice the current capacity
- The parameterized constructor is declared but not implemented

## Team contributions
Built by a team for ET-580 at Queensborough Community College, Fall 2025. See the [project tracker](./issue_tracker.csv) for who did what.

[← Back to all projects](../README.md)
