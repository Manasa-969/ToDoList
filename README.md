# 📝 To-Do List App (Java)

A simple console-based **To-Do List Application** built in **Java**.  
This app allows you to add, view, mark, and delete tasks, with data persistence using file storage.  

---

## 🚀 Features
- ➕ Add new tasks  
- 📋 View all tasks  
- ✔️ Mark tasks as done  
- ❌ Delete tasks  
- 💾 Save tasks to a file (`tasks.dat`) so they persist between runs  

---

## 🛠️ Tech Stack
- **Language**: Java (Core)  
- **Storage**: File-based persistence using `ObjectOutputStream` / `ObjectInputStream`  

---

## 📂 Project Structure
```

ToDoListApp.java   # Main application code
tasks.dat          # Auto-generated file for storing tasks

````

---

## ▶️ How to Run

### 1. Clone the repository
```bash
git clone https://github.com/your-username/ToDoList.git
cd ToDoList.java
````

### 2. Compile the program

```bash
javac ToDoListApp.java
```

### 3. Run the program

```bash
java ToDoListApp
```

---

## 📸 Sample Usage

```
=== TO-DO LIST APP ===
1. View Tasks
2. Add Task
3. Mark Task as Done
4. Delete Task
5. Exit
Choose option: 2
Enter task description: Finish Java project
Task added!
```

---

## ✅ Future Enhancements

* Add **due dates** and **priority levels**
* Build a **JavaFX GUI version**
* Export tasks to **CSV/JSON**
* Add **search & filter** functionality

---
