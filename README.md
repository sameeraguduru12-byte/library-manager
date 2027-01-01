# library-manager
A MERN stack Library Manager app - Books, Members, Borrow &amp; Return with JWT login for Librarian and Student roles.
mkdir library-manager
cd library-manager
git init -b main

# --- Commit 1: README ---
# Kindha README.md file create chesi save cheyyi
git add README.md .gitignore
git commit -m "docs: add README describing Library Manager app, features and setup"

# --- Commit 2: Backend Setup ---
git add backend/
git commit -m "feat(backend): setup Express server with health check and env config"

# --- Commit 3: Models ---
git add backend/src/models/
git commit -m "feat(models): add User, Book and Borrow schemas with role and status"

# --- Commit 4: Auth + Books API ---
git add backend/src/middleware/ backend/src/routes/
git commit -m "feat(api): add JWT auth middleware and Books CRUD routes with librarian guard"

# --- Commit 5: Frontend Scaffold ---
git add frontend/
git commit -m "feat(frontend): scaffold React app with 5 pages using React Router"

git remote add origin https://github.com/YOUR-USERNAME/library-manager.git
https://github.com/sameeraguduru12-byte/library-manager
git push -u origin main
# 📚 Library Manager

A full-stack MERN application to manage a college library — books, members, borrowing, and returns — with role-based access for Librarians and Students.

## ✨ Features
- JWT Authentication with 2 roles: **Librarian** & **Student**
- Books CRUD — Add, Edit, Delete, Search by title / author / category
- Members Management — Add students / members
- Borrow & Return System — Issue book, track due date, return with fine calculation
- Dashboard — Total books, available books, issued books, overdue list
- Search & Filter — By category, availability, author

## 🛠️ Tech Stack
- **Frontend:** React + Vite + React Router + Axios
- **Backend:** Node.js + Express.js
- **Database:** MongoDB Atlas + Mongoose
- **Auth:** JWT + bcryptjs
- **Testing:** Jest + Supertest
- **Deployment:** Vercel (Frontend), Render (Backend), MongoDB Atlas (DB)

## 📁 Project Structure
library-manager/
├── backend/src/models/ (User, Book, Borrow)
├── backend/src/routes/ (auth, books, members, borrow)
├── backend/src/middleware/auth.js
├── frontend/src/pages/ (Login, Dashboard, Books, Members, Borrow)
└── README.md

## 🚀 How to Run Locally
### Backend
cd backend
npm install
npm run dev

### Frontend
cd frontend
npm install
npm run dev

## 🔑 Demo Roles
- Librarian: librarian@college.edu / librarian123 — Full CRUD
- Student: student@college.edu / student123 — View + Borrow only
- node_modules/
.env
dist/
