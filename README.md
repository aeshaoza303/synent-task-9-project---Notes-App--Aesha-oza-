# 📝 Notes App – Flask Web Application

A full-stack Notes web application built with Python & Flask as part of my 
Python Developer Internship at Synent Technologies.

## 🚀 Features

- 🔐 User Registration & Login with hashed passwords (Werkzeug)
- 📝 Add, View & Delete personal notes
- 🗃️ SQLite database with SQLAlchemy ORM
- 🔒 Session-based authentication using Flask-Login
- 🎨 Glassmorphism UI with animated background orbs (Tailwind CSS)
- 📱 Fully responsive design

## 🛠️ Tech Stack

- **Backend:** Python, Flask, Flask-Login, Flask-SQLAlchemy
- **Database:** SQLite
- **Frontend:** HTML, Tailwind CSS, Animate.css
- **Security:** Werkzeug password hashing (pbkdf2:sha256)

## 📁 Project Structure

├── app.py                 
├── models.py               
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   └── dashboard.html
└── static/css/
    └── style.css

## ⚙️ How to Run

pip install flask flask-sqlalchemy flask-login werkzeug
python app.py
Then open http://127.0.0.1:5000 in your browser.
