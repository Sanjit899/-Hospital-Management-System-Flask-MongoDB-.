# 🏥 Hospital Management System (Flask + MongoDB)

This is a **Hospital Management System** built using **Flask** and **MongoDB**.  
It supports patient booking, complaints, doctor scheduling, image uploads, and an admin dashboard.

---

## 🚀 Features
- Contact form (patients can send queries)
- Complaint submission
- Appointment booking
- Doctor scheduling
- Check booking by email
- Image uploads (stored in `static/images/`)
- Admin login & dashboard:
  - View all contacts, complaints, bookings, schedules, images
  - Delete entries
- Auto-generated Bootstrap HTML templates
- MongoDB backend (`hospital_db` by default)

---

## 📂 Project Structure
hospital-management/
│── app.py # Main Flask app (backend + DB logic)
│── templates/ # HTML templates (auto-generated if missing)
│── static/
│ └── images/ # Uploaded images
│── requirements.txt # Dependencies
│── .gitignore
│── README.md


---

## ⚙️ Setup & Run

### 1️⃣ Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/hospital-management-system.git
cd hospital-management-system

2️⃣ Create virtual environment & install dependencies
python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows

3️⃣ Configure Environment Variables

Create a .env file in the root folder:
SECRET_KEY=super-secret-key
MONGODB_URI=mongodb://localhost:27017
DB_NAME=hospital_db
ADMIN_USER=admin
ADMIN_PASS=password

4️⃣ Run the app
python app.py
Visit 👉 http://127.0.0.1:5000

👨‍⚕️ Admin Login

Username: admin

Password: password
(You can change these in .env)

🌍 Deployment

You can deploy this app on:

Render

Heroku

Railway

🛠️ Tech Stack

Flask (Backend)

MongoDB (Database)

Bootstrap 5 (Frontend styling)

✨ Author


