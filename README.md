# 🎓 EduSmart — Student Performance Tracker

A full-stack web app with **Node.js + Express + MongoDB** backend and a complete frontend.

---

## 📁 Project Structure

```
edusmart/
├── backend/
│   ├── models/
│   │   ├── Student.js
│   │   ├── Teacher.js
│   │   ├── Guardian.js
│   │   ├── Mark.js
│   │   ├── Attendance.js
│   │   ├── Assignment.js
│   │   ├── Announcement.js
│   │   ├── Message.js
│   │   └── Skill.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── student.js
│   │   ├── teacher.js
│   │   └── guardian.js
│   ├── middleware/
│   │   └── auth.js
│   ├── server.js
│   ├── seed.js
│   ├── package.json
│   └── .env.example
└── frontend/
    └── index.html
```

---

## 🚀 Setup & Run

### Prerequisites
- Node.js v16+ → https://nodejs.org
- MongoDB running locally → https://www.mongodb.com/try/download/community
  OR use MongoDB Atlas (free cloud): https://cloud.mongodb.com

### Step 1 — Install Dependencies
```bash
cd edusmart/backend
npm install
```

### Step 2 — Configure Environment
```bash
cp .env.example .env
```
Edit `.env`:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/edusmart
JWT_SECRET=your_super_secret_key_here
```
For MongoDB Atlas, replace URI with your connection string:
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/edusmart
```

### Step 3 — Seed Demo Data
```bash
npm run seed
```

### Step 4 — Start Server
```bash
npm start
# OR for development with auto-reload:
npm run dev
```

### Step 5 — Open in Browser
Go to: **http://localhost:5000**

---

## 🔐 Demo Login Credentials (after seeding)

| Role     | Credential            | Password    | Notes                         |
|----------|-----------------------|-------------|-------------------------------|
| Teacher  | kavita@school.com     | teach123    | Class 10-A Coordinator        |
| Student  | EN001                 | student123  | Arjun Sharma                  |
| Student  | EN002                 | student123  | Priya Patel                   |
| Student  | EN003                 | student123  | Ravi Kumar                    |
| Student  | EN004                 | student123  | Sneha Joshi                   |
| Student  | EN005                 | student123  | Dev Mehta                     |
| Guardian | EN001 (enrollment)    | guard123    | Parent of Arjun (added by teacher) |
| Guardian | EN002 (enrollment)    | guard123    | Parent of Priya               |
| Guardian | EN004 (enrollment)    | guard123    | Parent of Sneha               |

---

## 🔒 Key Design Decisions

### Guardian Login-Only Policy
- Guardians **CANNOT self-register**
- Only the **class teacher** can create guardian accounts (via Teacher → Guardians menu)
- Guardian logs in using the **student's enrollment number** + password set by teacher

### Student Login with Enrollment Number
- Students login with their **enrollment number** (e.g. EN001), not email
- Students are added by the teacher or can be pre-seeded

---

## 📡 API Endpoints

### Auth
- `POST /api/auth/login` — Login for all roles

### Student (JWT required)
- `GET /api/student/dashboard`
- `GET/PUT /api/student/profile`
- `PUT /api/student/password`
- `GET /api/student/marks`
- `GET /api/student/attendance`
- `GET /api/student/assignments`
- `POST /api/student/assignments/:id/submit`
- `GET/POST/DELETE /api/student/skills`
- `GET/POST /api/student/messages/:teacherId`
- `GET /api/student/announcements`
- `GET /api/student/teacher-info`

### Teacher (JWT required)
- `GET /api/teacher/dashboard`
- `GET/POST/DELETE /api/teacher/students`
- `GET/PUT /api/teacher/marks/:studentId`
- `GET/PUT /api/teacher/attendance/:studentId`
- `GET/POST/DELETE /api/teacher/assignments`
- `GET/POST /api/teacher/announcements`
- `GET/POST/DELETE /api/teacher/guardians`
- `GET/POST /api/teacher/messages/:studentId`
- `PUT /api/teacher/password`

### Guardian (JWT required)
- `GET /api/guardian/dashboard`
- `PUT /api/guardian/password`

---

## 🎨 Features

### Student Dashboard
- Overall percentage, attendance %, class rank, subjects count
- Subject performance bars with color-coded grades
- Line chart: attendance trend (6 months)
- Assignments list with submit button
- Announcements panel

### Student Subjects
- Card view for each subject with grade badge
- Bar chart: subject comparison

### Student Grades
- Grade table with remarks
- Radar chart: performance across subjects

### Student Skills
- Add/delete skills with circular progress indicators

### Student Achievements
- Auto-generated badges based on real data

### Student Messages
- Real-time chat with class coordinator

### Teacher Dashboard
- Class stats: total students, class avg, attendance avg, alerts
- Bar chart: class performance overview
- Top 5 performers leaderboard
- Low attendance & low marks alerts with notify button

### Teacher Students
- Add/remove students with enrollment number
- View average marks and attendance per student

### Teacher Marks Entry
- Table-based entry for all students × all subjects

### Teacher Attendance
- Update attendance % per student with progress bar

### Teacher Assignments
- Create/delete assignments
- Submission tracking with progress bar

### Teacher Guardians
- Add guardian accounts (login-only policy enforced)
- Remove guardians

### Teacher Reports
- Full class report table
- Subject-wise class average bar chart
- Grade distribution doughnut chart

### Teacher Announcements
- Post announcements visible to students and guardians

### Teacher Messages
- Chat with individual students

### Guardian Dashboard
- View child's stats, alerts, subject bars, announcements
- Low attendance and low marks alerts

### Guardian Attendance
- Monthly breakdown + calendar view

### Guardian Marks
- Detailed marks table + polar area chart

---

## 🛠 Tech Stack
- **Backend**: Node.js, Express.js, Mongoose
- **Database**: MongoDB
- **Auth**: JWT (jsonwebtoken) + bcryptjs
- **Frontend**: Vanilla HTML/CSS/JS (no framework)
- **Charts**: Chart.js 4.4
