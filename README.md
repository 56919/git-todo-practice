# git-todo-practice

A simple Python command-line todo app for practicing Git and GitHub workflows.

## Project goal

This project is designed as a small practice project for learning Git step by step.

The final program will support basic todo operations from the command line.

## Planned features

* Add a todo item
* List all todo items
* Mark a todo item as done
* Remove a todo item
* Store todo items in a local JSON file

## Example usage

```bash
uv run python main.py add "Learn git commit"
uv run python main.py list
uv run python main.py done 1
uv run python main.py remove 1
```

## Learning goals

Through this project, I will practice:

* Creating commits
* Creating feature branches
* Viewing changes with `git diff`
* Merging branches
* Pushing changes to GitHub
* Keeping local and remote repositories synchronized
