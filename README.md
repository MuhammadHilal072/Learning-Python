# Learning Python

Eight beginner Python practice programs covering output, variables, strings, lists, dictionaries, loops, functions, file I/O, and object-oriented programming.

## Overview

This repository contains the programs I wrote while learning Python from the basics. Each file is a standalone script focused on one topic area, with commented section headings, small examples, and practice questions at the end of most topics. The files are meant to be read top to bottom and run one at a time; later programs build on concepts from earlier ones.

## Topics Covered

| # | Program | Topics covered | Run command |
| --- | --- | --- | --- |
| 1 | `FirstProgram.py` | Output with `print()`, variables and data types (`type()`), arithmetic, relational, assignment, and logical operators, and user input with `input()` (including `int()` / `float()` conversion) | `python3 FirstProgram.py` |
| 2 | `SecondProgram.py` | Strings: concatenation, length, slicing, and methods (`endswith`, `upper`, `capitalize`, `replace`, `find`, `count`); conditional statements (`if` / `elif` / `else`) with grade, even/odd, largest-number, and multiple-of-7 exercises | `python3 SecondProgram.py` |
| 3 | `ThirdProgram.py` | Lists: indexing, slicing, and methods (`append`, `sort`, `reverse`, `insert`, `pop`, `copy`); tuples (including single-value tuples); favourite-movies, palindrome, and grade-counting exercises | `python3 ThirdProgram.py` |
| 4 | `FourthProgram.py` | Dictionaries: nested dictionaries and methods (`keys`, `values`, `items`, `get`, `update`); sets and set methods (`add`, `remove`, `clear`, `pop`, `union`, `intersection`) | `python3 FourthProgram.py` |
| 5 | `FifthProgram.py` | Loops: `while` and `for` loops, `range()`, `break`, `pass`, loop `else`, searching lists/tuples, multiplication tables, sum and factorial exercises | `python3 FifthProgram.py` |
| 6 | `SixthProgram.py` | Functions: defining and calling functions, parameters and return values; recursion (countdown, factorial, sum, printing a list) | `python3 SixthProgram.py` |
| 7 | `SeventhProram.py` | File I/O: deleting, reading, writing, and appending files, `readline()`, the `with` statement, and exercises that create and edit `practice.txt` (see Notes — this one needs care before running) | `python3 SeventhProram.py` |
| 8 | `EighthProgram.py` | Object-oriented programming: classes and objects, constructors (`__init__`), class vs. object attributes, methods, static methods, `del`, private attributes, inheritance, `super()`, `@classmethod`, `@property`, polymorphism, and dunder methods (`__add__`, `__sub__`, `__gt__`) | `python3 EighthProgram.py` |

> Note: the seventh file is named `SeventhProram.py` (with that spelling) in the repository, so use exactly that name in the run command.

## Tech Stack

| Technology | Used for |
| --- | --- |
| Python 3 | All eight practice programs (standard library only — no external packages) |

## Project Structure

```text
Learning-Python/
├── FirstProgram.py     # Output, variables, operators, input
├── SecondProgram.py    # Strings and conditional statements
├── ThirdProgram.py     # Lists and tuples
├── FourthProgram.py    # Dictionaries and sets
├── FifthProgram.py     # While/for loops and range()
├── SixthProgram.py     # Functions and recursion
├── SeventhProram.py    # File I/O (demo.txt / practice.txt)
├── EighthProgram.py    # OOP: classes, inheritance, polymorphism
├── .gitignore
└── README.md
```

## Prerequisites

- [Python 3](https://www.python.org/downloads/) installed. Check with:

```bash
python3 --version
```

No third-party packages are required.

## Getting Started / How to Run

Clone the repository, move into its folder, and run any program by name:

```bash
git clone https://github.com/MuhammadHilal072/Learning-Python.git
cd Learning-Python
python3 FirstProgram.py
```

Replace `FirstProgram.py` with any file from the table above. Several programs (1–5) ask for keyboard input with `input()` prompts as they run, so type a value and press Enter at each prompt. On Windows, use `python` instead of `python3` if `python3` is not recognized.

## Notes & Limitations

- These are beginner learning scripts, not a library or application. There are no automated tests, and variable names, comments, and print messages reflect my notes while learning.
- **Read `SeventhProram.py` before running it.** It begins by deleting `demo.txt` (`os.remove("demo.txt")`) and then tries to read that same file, so as written it will raise an error unless the early lines are adjusted — and it can delete a real `demo.txt` in the folder you run it from. Later sections create and modify `practice.txt` in the current folder. Run it only in a scratch folder, or edit the first sections first.
- A few other snippets also raise errors partway through as written, because they were practice attempts: for example, `FourthProgram.py` calls `pop()` on a set right after clearing it, and the attributes section of `EighthProgram.py` reads `college_name` from an object before that attribute is properly defined on the class. Fixing these is a good exercise; the surrounding examples still show the intended concept.
- Programs that use `input()` will wait for typed answers and may raise an error if text is entered where a number is expected.
- The file name `SeventhProram.py` keeps its original spelling so existing links and references do not break.

## Future Improvements

- Fix the snippets noted above so every program runs start to finish without errors.
- Make `SeventhProram.py` safe to run as-is by creating `demo.txt` before reading/deleting it, in a sensible order.
- Continue the series with new topics (for example modules, exception handling, and list comprehensions) as separate numbered programs.
- Add a short expected-output example for each program.

## Author

**Muhammad Hilal**

- GitHub: https://github.com/MuhammadHilal072
- LinkedIn: https://www.linkedin.com/in/muhammad-hilal-376197359/
