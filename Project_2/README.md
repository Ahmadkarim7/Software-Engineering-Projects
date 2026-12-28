# Flight Record Manager

A C++ program that stores, searches, and sorts flight records using a custom doubly linked list.

## Features
- Loads flights from a CSV file
- Adds, removes, and finds flights
- Moves through the list in both directions
- Sorts by departure time, ascending or descending
- Merges, copies, and reverses lists

## Classes
| Class | Role |
|---|---|
| `Flight` | Stores the airline name and departure time |
| `Node` | Holds a flight and links to its neighbors |
| `List` | Manages the linked list |
| `Iterator` | Moves through the list |

## Performance
| Operation | Time |
|---|---|
| Add or remove at either end | O(1) |
| Find a flight | O(n) |
| Reverse the list | O(n) |
| Merge sort | O(n log n) |

## Concepts used
Doubly linked lists, custom iterators, recursion, deep copying, friend classes, dynamic memory

## Run it
Requires a C++11 compiler and Make. From the main repository folder:

    cd Project_2
    make
    ./prog

## Known limitations
- `clear()` deletes the nodes but does not reset the size counter
- The demo searches for a flight that is not in the sample data

## Team contributions
Built by a team for ET-580 at Queensborough Community College, Fall 2025. See the [project tracker](./issue_tracker.csv) for who did what.

[← Back to all projects](../README.md)
