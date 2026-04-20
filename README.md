# Learny: Educational Management System 🎓

[![Live Demo](https://img.shields.io/badge/demo-online-brightgreen)](https://learny-cw2-17636.onrender.com)
[![Django](https://img.shields.io/badge/Framework-Django%205.x-green)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Learny** is a comprehensive educational management platform designed to streamline the interaction between teachers and students. This project was developed as a final assignment for the **Full Stack Web Development** module at **Westminster International University in Tashkent (WIUT)**.

---

## 🚀 Live Application
Check out the deployed application here: [**learny-cw2-17636.onrender.com**](https://learny-cw2-17636.onrender.com)

---

## ✨ Main Features

### 🔐 Role-Based Access Control (RBAC)
Learny provides a tailored experience for different users:
- **Teacher Dashboard**: Manage courses, track student progress, and grade assignments.
- **Student Dashboard**: View enrolled courses, track attendance, and submit homework.
- **Admin Interface**: Full system management through Django’s robust administrative tools.

### 📝 Grading System
- Simplified **Pass/Fail** grading mechanism.
- Personalized **written feedback** from teachers for every assignment.
- Real-time grade tracking for students to monitor their academic performance.

### 📅 Attendance Tracking
- Digital attendance sheets for every course session.
- Historical data view for teachers to monitor student engagement.
- Automated status updates (Present/Absent).

### 💬 Feedback System
- Direct communication channel via homework submissions.
- Teachers can provide constructive feedback alongside grades to foster student growth.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Django 5.x, Django REST Framework |
| **Frontend** | HTML5, CSS3, Bootstrap 5 |
| **Database** | SQLite (Local), PostgreSQL (Production) |
| **Deployment** | Render, WhiteNoise, Gunicorn |

---

## 💻 Local Setup Instructions

Follow these steps to run Learny on your local machine:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/NatalyaKim21/Learny-.git
   cd Learny-
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # Windows:
   .\venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r learny/requirements.txt
   ```

4. **Navigate to the project directory:**
   ```bash
   cd learny
   ```

5. **Run migrations:**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser (optional):**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server:**
   ```bash
   python manage.py runserver
   ```
   *The app will be available at `http://127.0.0.1:8000/`*

---

## 🗺️ Future Roadmap

We are continuously working to improve Learny. Upcoming features include:

- [ ] **Excellence Certificate Eligibility**: Automated logic to identify and award certificates to top-performing students based on GPA and attendance.
- [ ] **Enhanced File Management**: Implementation of direct file uploads for assignments and bulk PDF/CSV export for grading reports.
- [ ] **Real-time Notifications**: Notify students immediately when homework is graded or new assignments are posted.

---

## 🎓 Academic Context
Produced for the **Full Stack Web Development** module at WIUT (Coursework 2). This project demonstrates proficiency in building scalable, secure, and user-centric web applications using the Django ecosystem.

---

### Developed with ❤️ by [NatalyaKim21](https://github.com/NatalyaKim21)
