
---

# 📝 Flask Todo App

A simple **CRUD Todo App** built with **Flask** and **SQLite**.

## 🔧 Features

* ✅ Create a new task
* 📋 Read/view all tasks
* ✏️ Update existing tasks
* ❌ Delete tasks
* 🗃️ Connected to a SQLite database

## 📦 Tech Stack

* **Backend:** Python, Flask
* **Database:** SQLite
* **Frontend:** HTML, CSS (Jinja2 templating)

## 📁 Folder Structure

```
/project
│
├── templates/
│   ├── base.html
│   ├── index.html
│   └── update.html
│
├── static/
│   └── (optional CSS files)
│
├── tasks.db          # SQLite Database
├── app.py            # Main Flask app
└── README.md         # Project documentation
```

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/flask-todo-app.git
   cd FLASK
   ```

2. Create a virtual environment and activate it (optional but recommended):

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install Flask:

   ```bash
   pip install flask flask_sqlalchemy
   ```

4. Run the app:

   ```bash
   python app.py
   ```

5. Visit [http://localhost:5000](http://localhost:5000) in your browser.

## ✍️ Author

Developed by \[Fawad Ahmad]

---