# 📌 Smart Task Manager (Core Java)

A **console-based task management system** built with **Core Java** to organize tasks with priorities and deadlines.  
This project demonstrates **OOP principles, Collections Framework, Exception Handling, and File I/O** in Java.  

---

## 🚀 Features
- ➕ Add tasks with **title, description, priority (High/Medium/Low), and due date**.  
- ✏️ Update or 🗑️ delete existing tasks by ID.  
- 📋 View all tasks in a clean format.  
- 🔀 Sort tasks by **priority** or **deadline** (using `Comparator`).  
- 💾 **Persistent storage** with file serialization (tasks are saved between runs).  
- ⚡ Robust **exception handling** for invalid inputs (e.g., wrong date format).  
- *(Optional)* Reminder feature using `TimerTask` (can be extended).  

---

## 🛠️ Tech Stack
- **Language:** Core Java  
- **Concepts Used:**  
  - Object-Oriented Programming (OOP)  
  - Collections Framework (`ArrayList`, `HashMap`, `Comparator`)  
  - Exception Handling  
  - File I/O (Serialization)  
  - (Optional) Multithreading with `TimerTask`  

---

## 📂 Project Structure
SmartTaskManager/
├── Task.java # Model class for Task
├── TaskManager.java # Manages task operations (CRUD + save/load)
└── MainApp.java # Entry point with console-based UI


---

## ▶️ How to Run
1. Clone this repository:  
   ```bash
   git clone https://github.com/your-username/Smart-Task-Manager-Java.git
   cd Smart-Task-Manager-Java

