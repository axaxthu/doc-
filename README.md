# React Internship Project — Setup + Development Flow Guide

# Goal

Build a role-based certification management system for doctors.

You will build this in phases.

The project includes:

* Authentication
* Role-based routing
* Admin dashboard
* Candidate dashboard
* Diplomat dashboard
* Cycle management system
* Protected routes
* Axios + interceptors
* React Hook Form

---

# TECH STACK

## Frontend

* React
* TypeScript
* Vite
* React Router DOM
* Axios
* React Hook Form

---

# IMPORTANT RULES

## 1. Use ONLY pnpm

Never mix:

* npm
* yarn
* pnpm

Use ONLY:

```bash
pnpm
```

---

## 2. Open ONLY the actual project folder in VS Code

Correct:

```txt
project/
```

Wrong:

```txt
parent-folder/
   project/
```

Always open ONLY the project folder.

---

# STEP 1 — CREATE PROJECT

```bash
pnpm create vite
```

Choose:

* React
* TypeScript

---

# STEP 2 — OPEN PROJECT

```bash
cd project-name
```

Then:

```bash
code .
```

---

# STEP 3 — INSTALL DEPENDENCIES

## React Router

```bash
pnpm add react-router-dom
```

---

## Axios

```bash
pnpm add axios
```

---

## React Hook Form

```bash
pnpm add react-hook-form
```

---

# STEP 4 — RUN PROJECT

```bash
pnpm dev
```

---

# PROJECT STRUCTURE

```txt
src/
│
├── api/
│     └── axios.ts
│
├── components/
│     ├── Header.tsx
│     ├── Loader.tsx
│     └── DashboardCard.tsx
│
├── layouts/
│     └── DashboardLayout.tsx
│
├── pages/
│     ├── Login.tsx
│     │
│     ├── admin/
│     │     ├── AdminDashboard.tsx
│     │     ├── Candidates.tsx
│     │     └── Diplomates.tsx
│     │
│     ├── candidate/
│     │     ├── CandidateDashboard.tsx
│     │     └── Assessment.tsx
│     │
│     └── diplomat/
│           ├── DiplomatDashboard.tsx
│           └── CycleDetails.tsx
│
├── routes/
│     └── ProtectedRoute.tsx
│
├── services/
│     ├── authService.ts
│     ├── adminService.ts
│     ├── candidateService.ts
│     └── diplomatService.ts
│
├── App.tsx
└── main.tsx
```

---

# PHASE-WISE DEVELOPMENT FLOW

DO NOT build everything together.

Build in phases.

---

# PHASE 1 — ROUTING + AUTHENTICATION

# Goal

Create:

* Login page
* Protected routes
* Layout system
* Role-based redirects

---

# STEP 1

Setup BrowserRouter in:

```txt
main.tsx
```

---

# STEP 2

Create routes in:

```txt
App.tsx
```

Routes:

```txt
/
/admin
/candidate
/diplomat
```

---

# STEP 3

Create:

```txt
ProtectedRoute.tsx
```

Logic:

* Check token
* Allow access if token exists
* Else redirect to login

---

# STEP 4

Create:

```txt
DashboardLayout.tsx
```

Contains:

* Header
* Logout button
* Outlet

---

# STEP 5

Create:

```txt
Header.tsx
```

Contains:

* Username
* Role
* Logout button

Logout flow:

```txt
remove token
remove role
navigate to login
```

---

# STEP 6

Create Login Page using:

```txt
react-hook-form
```

Fields:

* Email
* Password

Validation:

* Required
* Min length

---

# STEP 7

Login Flow

```txt
Submit Form
   ↓
Call authService
   ↓
Axios POST request
   ↓
Receive:
   token
   role
   username
   ↓
Save to localStorage
   ↓
Navigate based on role
```

---

# ROLE-BASED REDIRECT

```txt
admin     → /admin
candidate → /candidate
diplomat  → /diplomat
```

---

# PHASE 2 — AXIOS + INTERCEPTORS

# Goal

Centralize API communication.

---

# Create

```txt
src/api/axios.ts
```

---

# Axios Instance

Contains:

* baseURL
* request interceptor
* response interceptor

---

# REQUEST INTERCEPTOR

Automatically attach:

```txt
Authorization: Bearer token
```

---

# RESPONSE INTERCEPTOR

If:

```txt
401 Unauthorized
```

Then:

* remove token
* redirect to login

---

# PHASE 3 — ADMIN DASHBOARD

# Goal

Admin can:

* View candidates
* View diplomates
* Schedule exams

---

# Admin Dashboard UI

Cards:

```txt
Current Candidates
Current Diplomates
Other cards later
```

Each card contains:

* title
* count

---

# Card Click Flow

Example:

```txt
Current Candidates
   ↓
/admin/candidates
```

---

# Candidate List Page

Show:

* Name
* Email
* Exam Scheduled?
* Action Button

---

# Schedule Exam Flow

```txt
Click Schedule Exam
   ↓
PATCH request
   ↓
Backend updates:
examScheduled = true
```

---

# PHASE 4 — CANDIDATE DASHBOARD

# Goal

Candidate sees:

* Exam scheduled status
* Payment option
* Complete assessment

---

# Candidate Flow

```txt
Admin schedules exam
   ↓
Candidate logs in
   ↓
Candidate dashboard fetches status
   ↓
If examScheduled = true
show payment section
```

---

# Payment Flow

Current version:

```txt
Toggle payment complete
```

Then:

```txt
PATCH request to backend
```

---

# Complete Assessment Flow

```txt
Click Complete Assessment
   ↓
Backend updates:
role = diplomat
   ↓
Backend returns updated role
   ↓
Frontend updates localStorage role
   ↓
Navigate to /diplomat
```

---

# IMPORTANT

Backend is source of truth.

localStorage is only cached session data.

---

# PHASE 5 — DIPLOMAT DASHBOARD

# Goal

Handle cycle system.

---

# Diplomat Dashboard

Show:

```txt
Cycle 1
Cycle 2
Cycle 3
```

as tabs/cards.

---

# Cycle Page

Each cycle contains 8 checklist items.

Example:

```txt
Exam Payment
Portal Payment
Certification Payment
License Upload
Degree Upload
MOC Upload
Marksheet Upload
Course Proof
```

---

# IMPORTANT DESIGN DECISION

DO NOT send API request on every toggle.

Use:

```txt
Local state updates first
```

Then:

```txt
Save Changes button
```

---

# Recommended Flow

```txt
User toggles items
   ↓
React state updates
   ↓
User clicks Save Changes
   ↓
ONE API request sent
```

---

# WHY THIS IS BETTER

* fewer API calls
* easier validation
* cleaner state management
* easier backend logic

---

# SAVE FLOW

Frontend sends:

```json
{
  "examPayment": true,
  "portalPayment": true,
  "mocUpload": true
}
```

Backend calculates:

* done
* delayed
* dangerously delayed

Frontend ONLY displays status.

---

# STATUS DISPLAY

Show:

```txt
DONE
DELAYED
DANGEROUSLY DELAYED
```

using:

* badges
* colors
* labels

---

# IMPORTANT ARCHITECTURE PRINCIPLE

Frontend should NOT calculate:

* delayed
* dangerous delay
* reassessment eligibility

Backend should calculate these.

Frontend only displays them.

---

# PHASE 6 — REASSESSMENT LOGIC

DO THIS LATER.

NOT NOW.

Current MVP is enough.

---

# LOCALSTORAGE STRUCTURE

Initially store:

```txt
token
role
username
```

Example:

```txt
localStorage.setItem("token", token)
localStorage.setItem("role", role)
localStorage.setItem("username", name)
```

---

# IMPORTANT REACT CONCEPTS USED IN THIS PROJECT

## React Router

Used for:

* navigation
* protected routes
* layouts
* outlets

---

## Axios

Used for:

* backend communication
* API requests

---

## Interceptors

Used for:

* attaching token
* handling unauthorized errors

---

## React Hook Form

Used for:

* login forms
* validation
* submission handling

---

## useState

Used for:

* UI state
* toggles
* loaders
* form state sometimes

---

## useEffect

Used for:

* fetching initial data
* dashboard loading

---

# IMPORTANT DEVELOPMENT STRATEGY

DO NOT try to build:

* reassessment
* delayed logic
* advanced cycle logic

initially.

FIRST COMPLETE:

```txt
Auth
Admin Dashboard
Candidate Flow
Diplomat Checklist Flow
```

THEN build advanced business logic.

---

# FINAL MVP FLOW

```txt
Login
   ↓
Role Redirect
   ↓
Admin Schedules Exam
   ↓
Candidate Makes Payment
   ↓
Complete Assessment
   ↓
Role becomes Diplomat
   ↓
Diplomat completes cycle tasks
   ↓
Backend returns status
   ↓
Frontend displays status
```

---

# MOST IMPORTANT THING

Do NOT try to make perfect architecture immediately.

Focus on:

* working flow
* clean structure
* understandable state
* incremental development

That is how real applications are built.
