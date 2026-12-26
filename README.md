# Task Manager CLI 📝

A lightweight command-line Task Manager built with Python. This project was my first step towards building practical Python applications while exploring my journey into AI and LLM engineering.

It allows users to create, view, complete, and delete tasks, with data stored persistently in a JSON file.

## ✨ Features

- Add tasks with optional due dates.
- List all pending tasks.
- View all tasks, including completed ones.
- Mark tasks as completed.
- Delete tasks using their IDs.
- Persistent JSON-based storage.
- Command-line argument handling using `argparse`.

## 🛠️ Technologies Used

- Python
- JSON
- argparse
- pathlib
- datetime

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Ms-inquisitive26/Task_manager_CLI.git
cd Task_manager_CLI
```

### 2. Run the application

No external dependencies are required.

```bash
python task_manager.py
```

## 💻 Usage

### Add a task

```bash
python task_manager.py add "Complete Python practice"
```

Add a task with a due date:

```bash
python task_manager.py add "Submit assignment" --due 2026-12-30
```

### List pending tasks

```bash
python task_manager.py list
```

### List all tasks

```bash
python task_manager.py list --all
```

### Mark a task as completed

```bash
python task_manager.py done 1
```

### Delete a task

```bash
python task_manager.py delete 1
```

## 📂 Data Storage

Tasks are stored in a local `tasks.json` file.

Each task contains:
- ID
- Title
- Completion status
- Creation timestamp
- Optional due date

The JSON file is automatically created when the first task is added.

## 📚 What I Learned

Through this project, I explored:

- Building command-line applications.
- Handling command-line arguments with `argparse`.
- Reading and writing JSON data.
- Working with Python modules and functions.
- Implementing basic CRUD operations.
- Organizing and structuring a Python project.

---

*One project at a time. One concept at a time. Always learning.* 🚀
