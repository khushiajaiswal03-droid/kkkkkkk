# 🏛️ CivicVoice — Civic Complaint Portal

A full-stack civic complaint management system for Pune, Maharashtra.

## Stack
- **Frontend**: React 18 + TypeScript + Vite + Tailwind CSS + shadcn/ui
- **Backend**: Node.js + Express + TypeScript + NeDB (embedded database)
- **Auth**: JWT-based admin authentication

## Getting Started

### 1. Start the Backend
```bash
cd backend
npm install
npm run dev   # Starts on http://localhost:3001
```

### 2. Start the Frontend
```bash
npm install
npm run dev   # Starts on http://localhost:5173
```

### 3. Open in Browser
- Citizen Portal: http://localhost:5173
- Admin Login: http://localhost:5173/admin/login
  - Username: `admin`
  - Password: `admin123`

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/health | - | Health check |
| POST | /api/auth/login | - | Admin login |
| GET | /api/auth/me | JWT | Current user |
| POST | /api/complaints | - | Submit complaint |
| GET | /api/complaints/track/:id | - | Track complaint |
| GET | /api/complaints | JWT | List all (admin) |
| GET | /api/complaints/:id | JWT | Get one (admin) |
| PATCH | /api/complaints/:id/status | JWT | Update status |
| GET | /api/complaints/analytics/summary | JWT | Analytics |

## Features
- ✅ Submit civic complaints with photo evidence
- ✅ Track complaint status by ID
- ✅ Admin dashboard with real-time data
- ✅ Update complaint status, assign departments, add notes
- ✅ Analytics charts (by category, location, monthly trend)
- ✅ Protected admin routes with JWT auth
- ✅ Multilingual UI (English, Hindi, Marathi labels)
- ✅ Persistent data storage with NeDB
