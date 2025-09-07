# 📱 Tamil Quiz System  

A gamified learning platform built for Tamil school students, teachers, and admins.  
Inspired by RapL, designed in **Xcode (SwiftUI)**, and powered by **CloudKit/Firebase**.  

---

## ✨ Features  

### 🎓 Students  
- Login with **Name + Student ID**  
- Take quizzes every **Mon/Wed/Fri** (min 10 questions each)  
- Notifications:  
  - 5 min *after* quiz posts → “Your quiz is ready”  
  - 5 min *before* deadline → “Hurry! Quiz closing soon”  
- **Scoring system**:  
  - ✅ Full points if completed within 24 hrs  
  - 🕒 Half points if completed in grace period (24–48 hrs)  
  - ❌ Missed after 48 hrs  
- **Tabs UI**:  
  - Today’s Quiz  
  - Previous Quizzes (review history, see correct/wrong/missed)  
  - Leaderboards (class + school)  
  - Grades (stats + graphs over time)  

### 👩‍🏫 Teachers  
- Login with teacher credentials  
- **Tabs UI**:  
  - Students (quiz history + grade progress graphs)  
  - Leaderboards (class + school)  
- Track student progress & export reports  

### 👑 Admin (Sid’s God Mode)  
- Manage quizzes and classes  
- **Tabs UI**:  
  - Current Quiz (monitor live stats or create/edit quiz)  
  - Past Quizzes (archive + stats)  
  - Leaderboards (school + classes)  
  - Classes (teachers, students, and their progress)  

---

## 🛠️ Tech Stack  
- **Frontend:** SwiftUI (Xcode)  
- **Backend:** CloudKit (Apple ecosystem) or Firebase (cross-platform)  
- **Database:** JSON → scalable to Firestore/Postgres  
- **Version Control:** GitHub  

---

## 🗂️ Project Structure  
TamilQuizSystem/
│
├── App.swift
├── Models/
│ ├── Student.swift
│ ├── Teacher.swift
│ ├── Quiz.swift
│ └── Leaderboard.swift
│
├── Views/
│ ├── LoginView.swift
│ ├── StudentDashboard.swift
│ ├── TeacherDashboard.swift
│ ├── QuizView.swift
│ ├── LeaderboardView.swift
│ └── HistoryView.swift
│
├── Controllers/
│ ├── QuizManager.swift
│ ├── LeaderboardManager.swift
│ ├── NotificationManager.swift
│ └── AuthManager.swift
│
├── Data/
│ └── questions.json
│
├── Assets/
│ └── Fonts, Icons, Colors
│
└── Info.plist


---

## 📊 Leaderboard Logic  
- **Class Leaderboard:** Individual student points in class  
- **School Leaderboard:** Combined class totals  
- **Streak Bonus:** +20 points for 5 on-time quizzes in a row  

---

## 🚀 Roadmap  
- [ ] Build student login & dashboard  
- [ ] Add quiz engine (MCQ + T/F + fill-in)  
- [ ] Store results in Firebase/CloudKit  
- [ ] Implement notifications  
- [ ] Add leaderboards  
- [ ] Add teacher dashboards  
- [ ] Add admin god-mode  
- [ ] Publish on App Store / Google Play  

---

## 🙌 Credits  
- Idea: **Dad**  
- Backend sweat & full system build: **Sid (Iconic Legend)**  
- Inspiration: RapL  

---

