# Nexa To-Do List

A Python/Tkinter desktop task manager with categories, priorities and due dates. Tasks are kept in memory for the current session.

![Application screenshot](screenshot.png)

## Run

Use Python 3 with Tkinter and an available desktop display. There are no third-party Python dependencies. Some Linux Python distributions require the OS `python3-tk` package.

```bash
git clone https://github.com/Oroskar/nexa-todo-list.git
cd nexa-todo-list
python3 nexa_todo_list.py
```

## Behavior and structure

- Add a title, notes, priority (1–5) and date.
- Group tasks into Studies, Work, Home, Personal and Other.
- Display higher priorities first, delete individual tasks or clear a category.
- `Task` and `Category` model the data; Tkinter callbacks render and update the interface in [nexa_todo_list.py](nexa_todo_list.py).

## Validation and limitations

There is no committed automated GUI test suite. Check syntax with `python3 -m py_compile nexa_todo_list.py`; manually verify add, ordering, delete and category reset in a desktop session.

Closing the app discards tasks. The interface displays at most ten task rows at a time. There is no database, synchronization, reminders service or authentication. This is a small desktop GUI project.
