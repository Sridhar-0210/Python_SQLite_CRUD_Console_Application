# 🗂️ Python SQLite CRUD Console Application

A simple **Command-Line Interface (CLI)** application built with Python that performs **CRUD operations** (Create, Read, Update, Delete) using an **SQLite database**.

This project is beginner-friendly and demonstrates how to manage data locally without requiring a separate database server.

---

## 🚀 Features

* ➕ Insert new records

* 📄 Fetch and display all records

* ✏️ Update specific fields (Name, Age, Gender, Address, Contact, Mail)

* ❌ Delete records by ID

* 🗃️ Automatic database & table creation

---

## 🛠️ Technologies Used

* Python 3
* SQLite (`sqlite3` - built-in module)

---

## 📦 Installation

1. Clone the repository:

```bash
git clone https://github.com/Sridhar-0210/Python_SQLite_CRUD_Console_Application.git
cd your-repo-name
```

2. No external dependencies required 🎉
   (SQLite comes pre-installed with Python)

---

## ▶️ How to Run

Run the Python script:

```bash
python your_script_name.py
```

---

## 🗄️ Database Details

* Database Name: `Sqlitedatabasenew.db`

* Table Name: `datas`

### Table Structure:

```sql
CREATE TABLE datas(
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER NOT NULL,
    gender TEXT NOT NULL,
    address TEXT NOT NULL,
    contact TEXT NOT NULL,
    mail TEXT NOT NULL
);
```

---

## 🧭 Menu Options

```text

1) Insert Record

2) Fetch Record

3) Update Record

4) Delete Record
```

---

## 📸 Sample Output

```text
List of Records
---------------
(1, 'John', 25, 'Male', 'Chennai', '9876543210', 'john@email.com')
```

---

## ⚠️ Notes

* The database file is created automatically on first run

* Ensure valid input while entering data (no strict validation implemented)

* Uses simple CLI prompts for interaction

* Data is stored locally in `.db` file

---

## 📌 Future Improvements

* Add input validation and error handling

* Improve output formatting (tabular view)

* Add search/filter functionality

* Convert to GUI (Tkinter / PyQt)

* Export data to CSV/Excel

---

## 👨‍💻 Author

**Sridhar**

---

## 📄 License

This project is open-source and available under the MIT License.
