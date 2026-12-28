# Athlete and Exercise Manager

A menu-based C++ application where athletes join exercises and trainers manage them.

## Features
**Athletes can:**
- View available exercises
- Enroll in or drop exercises
- See their booked exercises

**Trainers can:**
- Create and delete exercises
- View all athletes and exercises
- See who is enrolled in each exercise

## Classes
| Class | Role |
|---|---|
| `Athlete` | Stores athlete details and enrollments |
| `Exercise` | Stores exercise details and participants |
| `Trainer` | Creates, finds, and removes exercises |
| `UserInterface` | Abstract base class for both menus |
| `AthleteUI` | Athlete menu |
| `TrainerUI` | Trainer menu |

## Concepts used
Inheritance, runtime polymorphism, abstract classes, templates, operator overloading, STL vectors and iterators, many-to-many relationships

## Run it
Requires a C++11 compiler and Make. From the main repository folder:

    cd Project_3
    make
    ./prog

The program opens with this menu:

    LOGIN AS:
    1) Athlete
    2) Trainer
    3) Exit Program
    Select:

## Known limitations
- The login menu selects a role and does not verify a password
- Changes are not saved after the program closes
- Menus need stronger input validation
- `UserInterface` needs a virtual destructor
- Athlete and exercise records can get out of sync at the enrollment limit

## Team contributions
Built by a team for ET-580 at Queensborough Community College, Fall 2025. See the [project tracker](./issue_tracker.csv) for who did what.

[← Back to all projects](../README.md)
