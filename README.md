# 🚀 **AI-Powered Face Based Student Attendance System**

An intelligent **Face Recognition Attendance System** built using **Python, Django, OpenCV, and FaceNet** that automatically detects and records student attendance through facial recognition.

---

# 🎯 **Project Overview**

Traditional attendance systems are slow, manual, and prone to errors.  
This project solves that problem by implementing an **AI-driven automated attendance system** that uses **real-time face recognition** to mark attendance instantly.

The system detects faces from a webcam feed, matches them with stored student images, and automatically records attendance in the database.

---

# 🧠 **Key Features**

✅ AI-Based Face Recognition  
✅ Automatic Attendance Marking  
✅ Real-Time Webcam Detection  
✅ Student Registration System  
✅ Admin Dashboard with Statistics  
✅ Camera Configuration Management  
✅ Attendance Tracking (Check-In / Check-Out)  
✅ Django Web Interface  
✅ Database Storage for Records  

---

# 🖥 **Dashboard Overview**

The system includes an **AI Dashboard** that displays real-time statistics:

• Total Students  
• Total Attendance Records  
• Total Check-ins  
• Total Check-outs  
• Total Cameras Connected  

This dashboard helps administrators monitor attendance activity efficiently.

---

# 🏗 **System Architecture**

User → Web Interface → Django Backend → Face Recognition Engine → Database Storage

Workflow:

1️⃣ Register Student  
2️⃣ Capture Student Face  
3️⃣ Train Face Recognition Model  
4️⃣ Start Camera  
5️⃣ Detect & Recognize Face  
6️⃣ Mark Attendance Automatically  
7️⃣ Store Data in Database  

---

# 🧩 **Technologies Used**

Python  
Django  
OpenCV  
FaceNet / Deep Learning Face Embeddings  
SQLite Database  
HTML / CSS / Bootstrap  
JavaScript  

---

# 📂 **Project Structure**



Face-Attendance-System
│
├── Project101/ # Django main project settings
│
├── app1/ # Main application
│ ├── models.py # Database models
│ ├── views.py # Application logic
│ ├── forms.py # Form handling
│ ├── urls.py # App routing
│
├── templates/ # HTML frontend pages
│
├── media/students/ # Student face images
│
├── manage.py # Django management script
│
├── db.sqlite3 # Database
│
└── requirements.txt # Project dependencies


---

# 📊 **Database Models**

### Student
Stores student information and facial images.

Fields:
- Name
- Student ID
- Face Image

### Attendance
Stores attendance logs.

Fields:
- Student
- Date
- Check-in Time
- Check-out Time

### Camera Configuration
Stores camera source information.

Fields:
- Camera Source
- Camera ID

---

# 📷 **Face Recognition Pipeline**

The system uses a multi-step AI pipeline:

1️⃣ **Face Detection** using OpenCV  
2️⃣ **Face Embedding Extraction** using FaceNet  
3️⃣ **Face Comparison** with stored embeddings  
4️⃣ **Identity Recognition**  
5️⃣ **Attendance Logging**

---

# ⚙ **Installation Guide**

### 1️⃣ Clone Repository



git clone https://github.com/yourusername/face-attendance-system.git


### 2️⃣ Navigate to Project



cd face-attendance-system


### 3️⃣ Install Dependencies



pip install -r requirements.txt


### 4️⃣ Run Database Migration



python manage.py migrate


### 5️⃣ Start Server



python manage.py runserver


### 6️⃣ Open Browser



http://127.0.0.1:8000


---

# 🎥 **How the System Works**

Step 1 → Admin registers a student  
Step 2 → Student face images are captured  
Step 3 → System extracts facial embeddings  
Step 4 → Camera detects faces in real-time  
Step 5 → Recognized students are marked present  
Step 6 → Attendance is saved automatically

---

# 🔒 **Security Features**

• CSRF Protection for Forms  
• Secure Login System  
• Restricted Admin Dashboard  
• Database Integrity Checks  

---

# 🚀 **Future Improvements**

Possible upgrades:

• Mask detection support  
• Anti-spoofing face detection  
• Mobile app integration  
• Cloud database deployment  
• Multi-camera support  
• Real-time analytics dashboard  

---

# 🎓 **Use Cases**

🏫 Schools & Colleges  
🏢 Corporate Offices  
🏫 Training Institutes  
🏢 Secure Building Entry Systems  

---

# 📸 **Screenshots**

Dashboard showing:

• Student statistics  
• Attendance analytics  
• Camera monitoring system

---

# 🤝 **Contributing**

Contributions are welcome!

1. Fork the repository  
2. Create a feature branch  
3. Commit changes  
4. Submit a pull request  

---

# ⭐ **Support**

If you like this project, consider giving it a **⭐ Star on GitHub**!

---

# 👨‍💻 **Author**

Developed by **Priyansu Sikdar**

AI | Computer Vision | Full Stack Development
