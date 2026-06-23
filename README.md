ঠিক আছে! পুরো plan গুছিয়ে দিচ্ছি —

---

# 🪺 EduNest — Full Project Plan

---

## 📌 Project Overview
UIU students দের জন্য একটা Smart Student Companion যেটা exam readiness, study assistance, ELMS integration আর AI powered learning একসাথে দেবে।

---

## 🛠️ Tech Stack
| Part | Technology |
|---|---|
| Frontend | React.js + Tailwind CSS + Framer Motion |
| PWA | Vite PWA Plugin |
| Backend | Node.js + Express |
| Database | PlanetScale (MySQL) |
| Notification | Firebase FCM |
| AI | Gemini API |
| Scraping | Puppeteer |
| Cache | Upstash Redis |
| Frontend Deploy | Vercel |
| Backend Deploy | Render |

---

## 📁 Project Structure
```
EduNest/
├── frontend/
│   ├── public/
│   │   ├── manifest.json        # PWA config
│   │   └── sw.js                # Service Worker
│   ├── src/
│   │   ├── modules/
│   │   │   ├── ExamReadiness/
│   │   │   ├── StudyAssistant/
│   │   │   ├── ELMS/
│   │   │   ├── Performance/
│   │   │   ├── Attendance/
│   │   │   ├── NoticBoard/
│   │   │   ├── Career/
│   │   │   ├── Budget/
│   │   │   └── Productivity/
│   │   ├── components/          # Shared components
│   │   ├── pages/               # Route pages
│   │   ├── hooks/               # Custom hooks
│   │   ├── context/             # Global state
│   │   ├── services/            # API calls
│   │   └── utils/               # Helper functions
├── backend/
│   ├── modules/
│   │   ├── examReadiness/
│   │   ├── studyAssistant/
│   │   ├── elms/
│   │   ├── performance/
│   │   ├── attendance/
│   │   ├── noticeBoard/
│   │   ├── career/
│   │   ├── budget/
│   │   └── productivity/
│   ├── config/                  # DB, Firebase config
│   ├── middleware/              # Auth, error handling
│   └── utils/                  # Helper functions
└── README.md
```

---

## 🚀 Phase Plan

**Phase 1 — Foundation**
- Project setup (React + Vite + Tailwind)
- PWA configuration
- Authentication (JWT)
- Firebase FCM setup
- Module 1: Exam Readiness
  - Exam date/time set করা
  - Custom checklist
  - 3 tier notification system
    - আগের দিন রাতে
    - বের হওয়ার ১৫ মিনিট আগে
    - Last 5 minutes

**Phase 2 — AI Integration**
- Gemini API connect
- Module 2: Smart Study Assistant
  - Course name দিলে material suggest
  - PDF/Slide upload → AI summary
  - Syllabus analyze
  - Topic wise resource suggest

**Phase 3 — ELMS Integration**
- Puppeteer দিয়ে ELMS scraping
- Module 3: ELMS Sync
  - Course list
  - Slides, previous questions
  - Assignment deadlines
  - CT dates

**Phase 4 — Student Life**
- Module 4: Performance Tracker
- Module 5: Attendance Tracker
- Module 6: Campus Notice Board

**Phase 5 — Career & Productivity**
- Module 7: Career Corner
- Module 8: Budget Tracker
- Module 9: Pomodoro + Mental Health

**Phase 6 — Polish & Launch**
- UI/UX refinement
- Framer Motion animations
- Performance optimization
- Beta testing UIU students দের সাথে

---

## 📊 Current Status
- [ ] Phase 1 — In Progress
- [ ] Phase 2 — Pending
- [ ] Phase 3 — Pending
- [ ] Phase 4 — Pending
- [ ] Phase 5 — Pending
- [ ] Phase 6 — Pending

---

## 🔗 Important Links
- GitHub Repo: _(link দাও)_
- Frontend (Vercel): _(deploy করার পর)_
- Backend (Render): _(deploy করার পর)_

---

## 🤖 AI Session Handoff Guide
> This section helps any new Claude session understand 
> the project instantly.

### Project in one line
EduNest — A Smart Student Companion PWA for UIU students 
built with React + Node.js + Firebase FCM + Gemini AI.

### Current Phase
- Phase: ___ 
- Last worked on: ___
- Currently building: ___
- Stuck at: ___

### Completed So Far
- [ ] _(list korte thakbo)_
- [ ] 
- [ ] 

### What to do next
- [ ] _(next task)_
- [ ] 
- [ ] 

### Known Issues
- _(kono problem thakle likhbo)_

### How to run locally
# Frontend
cd frontend
npm install
npm run dev

# Backend
cd backend
npm install
npm run dev

### Important decisions already made
- PWA instead of native app — PC + Mobile both
- PlanetScale instead of Railway MySQL — better free tier
- Gemini API instead of Claude — free tier generous
- Render instead of Railway — better free backend hosting
- Modular architecture — easy to add features later

### For new Claude session — start here
1. README.md poro
2. Current Status section dekho
3. AI Session Handoff Guide dekho
4. GitHub er latest commit dekho
5. Kaj shuru koro!
