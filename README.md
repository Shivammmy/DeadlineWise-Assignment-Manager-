# DeadlineWise

A menu-driven assignment deadline tracker written in C. It helps students keep track of assignments, spot urgent ones, and mark them as completed.

## Features
- Add an assignment (name, subject, days remaining)
- View all assignments with their status
- Priority alerts: pending assignments due in 2 days or less are marked URGENT
- Mark an assignment as completed
- Input validation for invalid menu choices and invalid day counts

## Concepts used
- `struct` to group assignment data
- Pointers and dynamic memory (`realloc`, `free`)
- Functions, `for` and `do-while` loops, `switch`, `if/else`, ternary operator
- Input handling with `scanf` and buffer clearing

## How to run
1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/DeadlineWise.git
cd DeadlineWise
```
2. Compile and run:
```bash
gcc main.c -o deadlinewise
./deadlinewise
```

## Sample menu
```
================ DeadlineWise ================
1. Add assignment
2. View assignments
3. Check priority alerts
4. Mark assignment completed
5. Exit
```

## Limitations and future work
- Data is lost when the program exits (no file saving yet)
- Assignments are not sorted by deadline
- "Days left" is entered manually instead of using real dates

## Author
Shivam, B.Tech CSE
