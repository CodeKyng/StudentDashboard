# UniJos Student Dashboard

A modern university portal for the **University of Jos** — built for students, staff, parents, and administrators.

**Live:** [student-dashboard-code-kyng.vercel.app](https://student-dashboard-code-kyng.vercel.app) · [student-dashboard-woad-three.vercel.app](https://student-dashboard-woad-three.vercel.app)

React + TypeScript + Vite + Firebase Auth + Cloud Firestore. Progressive Web App with offline-ready service worker.

---

## Features

### Student
- Dashboard overview with identity, placement, and auto-computed CGPA
- Course registration from faculty/department/level catalog (+ failed carry-overs), enforced unit limits
- School fees (Remita-style RRR payment placeholder) — registration opens after fees are marked paid
- Results with semester GPA, CGPA, and class of degree
- Attendance, exams, assignments, announcements, e-library, hostel
- Transcript request after clearance (matric + fees + published results)
- Invite parents/guardians via passwordless email magic link

### Staff
- Course-centric workspace at `/staff`
- Only sees courses assigned by Admin
- Roster = students who self-registered that course
- Mark attendance, enter CA/exam scores, publish results (auto grade + GPA/CGPA)
- Assignments and exam schedule

### Parent / Guardian
- **Invite-only** — no public Parent signup
- Student generates invite → parent receives Firebase email sign-in link
- Parent dashboard shows full academic snapshot of the linked student

### Admin
- Institutional structure: faculties, departments, courses (units + description)
- Student directory: matric assignment, role promotion (Student → Staff/Admin)
- Staff Manager: assign courses to staff
- Unit limits (faculty + department + level → max units)
- Global announcements
- Transcript request queue (Pending → Processing → Ready → Collected / Rejected)

---

## Roles & access

| Role    | How you get it                         | Home path   |
|---------|----------------------------------------|-------------|
| Student | Public signup / login                  | `/dashboard` |
| Staff   | Admin assigns via Students directory   | `/staff`     |
| Admin   | Admin assigns via Students directory   | `/admin`     |
| Parent  | Student invite + email magic link only | `/parent`    |

Public signup always creates a **Student**. Staff and Admin cannot self-register. Parent has no password form — access is passwordless via Firebase email link.

Firestore rules: clients may only create `Student` or `Parent` on signup; only Admin may change role to `Staff` or `Admin`.

---

## Tech stack

- **React 19** + **TypeScript** + **Vite**
- **Tailwind CSS v4** + **shadcn/ui** + Radix
- **Firebase** (Auth + Cloud Firestore)
- **React Router 7**
- **Lenis** smooth scroll (landing)
- **PWA** — `manifest.webmanifest`, service worker, theme color `#009BC9`

Design: light cream canvas `#FFFBF7`, cyan `#009BC9`, gold `#C9A227`.

---

## Local development

```bash
git clone https://github.com/CodeKyng/StudentDashboard.git
cd StudentDashboard
npm install
cp .env.example .env
```

Fill `.env` with your Firebase web app config:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

1. Enable **Email/Password** and **Email link (passwordless)** in Firebase Authentication.
2. Create a Cloud Firestore database and deploy the included `firestore.rules` (and indexes if needed).
3. Start the app:

```bash
npm run dev
```

---

## Deploy to Vercel

Configured via `vercel.json` (SPA rewrites, PWA headers for SW/manifest).

1. Import `CodeKyng/StudentDashboard` at [vercel.com/new](https://vercel.com/new).
2. Framework: **Vite** (auto-detected).
3. Add all six `VITE_FIREBASE_*` env vars for Production, Preview, and Development.
4. Deploy. Pushes to `main` ship production automatically.

After deploy, add your Vercel domain(s) under Firebase Authentication → Settings → **Authorized domains**.

**CLI alternative**

```bash
npm i -g vercel
vercel login && vercel link
# vercel env add … for each VITE_FIREBASE_* variable
vercel --prod
```

Never commit a real `.env`. Firebase web API keys are public by design; security is enforced by Auth + Firestore rules.

---

## Data model (Firestore)

| Collection / doc              | Purpose |
|-------------------------------|---------|
| `users/{uid}`                 | Profile, role, matric, placement |
| `dashboardData/{uid}`         | Student academic record (courses, fees, results, attendance, …) |
| `faculties`, `departments`, `courses` | Institutional catalog |
| `unitLimits`                  | faculty + department + level → max units |
| `courseEnrollments`           | Written when a student registers a course |
| `staffCourseAssignments`      | Admin assigns courses to staff |
| `announcements`               | Institution-wide notices (Admin write, signed-in read) |
| `parentInvites`, `parentLinks` | Invite tokens; link id `parentUid_studentUid` |
| `transcriptRequests`          | Student creates Pending; operators update status |

Students self-register courses from the catalog. Staff roster is derived from who registered that course. Results: staff **Save** computes grade + semester GPA + CGPA; **Publish** sets `resultsPublished` for the student view.

---

## Scripts

| Command              | Description                    |
|----------------------|--------------------------------|
| `npm run dev`        | Development server             |
| `npm run build`      | Type-check + production build  |
| `npm run preview`    | Preview production build       |
| `npm run lint`       | ESLint                         |
| `npm run typecheck`  | TypeScript only                |
| `npm run format`     | Prettier                       |

---

## Project structure (high level)

```
src/
  components/     # Auth, admin, staff, landing, layout, ui
  lib/            # auth, student-data, staff-data, grades, transcripts, …
  pages/          # Student, Staff, Admin, Parent, Auth routes
  App.tsx         # Routing + role shells
public/           # PWA assets, service worker, UniJos logo
```

---

Built by [@CodeKyng](https://github.com/CodeKyng)
