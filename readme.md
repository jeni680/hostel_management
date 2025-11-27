📘 Hostel Management System — Python Backend

A simple and efficient Hostel Management System built using
Python,
Flask, and
MySQL.

This project manages hostel operations such as student registration, room allocation, fee management, and complaints tracking using a clean backend architecture.

🚀 Features
✔ Student Management

Add, update, delete student records

Assign rooms

View all student details

✔ Room Management

Add rooms

Track room capacity & availability

Assign/deallocate students

✔ Fee Management

Add fee payments

Track due/paid fees

Monthly fee history

✔ Complaint Handling

Students can raise complaints

Admin/warden can update status

✔ Authentication

Secure admin login

Session-based authentication

🛠 Tech Stack
Component	Technology
Backend	Flask
Database	MySQL
Language	Python
Frontend	HTML, CSS, Bootstrap
📂 Project Structure
hostel_management/
│
├── app.py
├── config.py
├── requirements.txt
│
├── templates/
│   ├── login.html
│   ├── dashboard.html
│   ├── students.html
│   ├── rooms.html
│   └── payments.html
│
└── static/
    └── css/

🗄 Database Setup

Create a new MySQL database:

CREATE DATABASE hostel_db;


Use the SQL tables provided in the project to set up:

student

room

payment

complaint

admin

⚙️ Installation & Setup
1️⃣ Install dependencies
pip install -r requirements.txt

2️⃣ Configure database connection

Edit config.py:

def get_db_connection():
    return MySQLdb.connect(
        host="localhost",
        user="root",
        passwd="",
        db="hostel_db"
    )

3️⃣ Run the server
python app.py

4️⃣ Open in browser
http://127.0.0.1:5000/

📌 API Endpoints (Backend)
🔹 Student Routes
Method	Route	Description
GET	/students	View all students
POST	/add_student	Add new student
🔹 Room Routes
Method	Route	Description
GET	/rooms	View all rooms
🔹 Payment Routes
Method	Route	Description
POST	/add_payment	Add a payment
🔹 Complaint Routes
Method	Route	Description
GET	/complaints	View complaints
🎯 Future Enhancements

JWT authentication using
FastAPI JWT Auth or Flask-JWT

Warden mobile app APIs

Student mobile app

Attendance tracking

Email/SMS notifications

🤝 Contributing

Pull requests and improvements are welcome!

🧑‍💻 Author

Developed using Python and Flask for educational purposes.
