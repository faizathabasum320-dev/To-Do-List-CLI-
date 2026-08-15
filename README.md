# To-Do-List-CLI-
A terminal to-do list that saves tasks to a text file.
import os
FILE = "tasks.txt"

def load():
    return open(FILE).read().splitlines() if os.path.exists(FILE) else []

def save(tasks):
    with open(FILE, "w") as f:
        f.write("\n".join(tasks))

tasks = load()
while True:
    cmd = input("add/list/done/quit: ")
    if cmd == "add":
        tasks.append(input("Task: "))
    elif cmd == "list":
        for i, t in enumerate(tasks): print(i, t)
    elif cmd == "done":
        tasks.pop(int(input("Index: ")))
    elif cmd == "quit":
        save(tasks); break
