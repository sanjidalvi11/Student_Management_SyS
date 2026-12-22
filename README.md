# 🎓 Student Management System (CLI Based)

A Command-Line Interface (CLI) based Student Management System developed using **Python**. This project allows users to manage student records efficiently through the terminal.

---

## 📌 Project Overview

This system is designed to perform basic student record management tasks such as:

- Adding new student records
- Searching student information by roll number
- Removing student records
- Displaying all students
- Storing data persistently using a JSON file

The project follows modular programming principles and uses only Python standard libraries.

---

## 🚀 Features

- ➕ Add Student (Name, Roll, Department, Batch)
- 🔍 Search Student by Roll Number
- 📋 Display All Students
- ❌ Remove Student by Roll Number
- 💾 Persistent storage using JSON file
- ⚠️ Input validation (string & integer checking)
- 🧩 Modular code structure (OOP + packages)

---

## 🛠️ Technologies Used

- Python 3
- JSON (for data storage)
- Object-Oriented Programming (OOP)
- CLI (Command Line Interface)

---

## 📁 Project Structure

```text
Student_Management_SyS/
├── main.py
├── StudentManagementSys/
│   ├── __init__.py
│   └── S_M_S_HandleFile.py
├── student/
│   ├── __init__.py
│   └── student_class.py
├── fileHandling/
│   ├── __init__.py
│   ├── mainFileHandling.py
│   └── studentFile.json
├── utilsfile/
│   ├── __init__.py
│   └── Helper_function.py
├── .gitignore
└── README.md
```

---

## ▶️ How to Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/sanjidalvi11/Student_Management_SyS.git
```

### 2️⃣ Go to project folder

```bash
cd Student_Management_SyS
```

### 3️⃣ Run the program

```bash
python main.py
```

---

## 🧭 Menu Options

```text
1. Add Student
2. Search Student
3. Display All Students
4. Remove Student
5. Exit
```

---

## 📦 Data Storage

Student data is stored in `fileHandling/studentFile.json`, which is automatically created if it does not exist.

---

## 🎯 Learning Outcomes

- Python OOP concepts
- File handling with JSON
- Modular project structure
- Input validation
- CLI application development

---

## 👤 Author

- Name: Sanjid Alvi
- Role: Aspiring Data Analyst / Python Learner
- GitHub: https://github.com/sanjidalvi11

---

## 📄 License

This project is open-source and free to use for learning purposes.
