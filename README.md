# DSU BLE Attendance System

A Bluetooth Low Energy (BLE) based attendance system for DSU (Dow University of Science and Technology). Teachers start attendance sessions and broadcast a BLE beacon; students scan for the beacon and mark their attendance on their registered device. An admin web panel manages courses, enrollments, users, and reports.

## Repository Structure

```
bleapp/
├── frontend/              # Flutter mobile app (teacher + student)
├── backend/               # Node.js + Express API (Supabase backend)
├── admin-panel/           # React + Vite admin dashboard
├── README.md              # This file (project overview)
└── .gitignore             # Root-level ignores
```

Each folder contains its own setup instructions and dependencies. See the per-component READMEs:
- [frontend/README.md](frontend/README.md) — Flutter app setup
- [admin-panel/README.md](admin-panel/README.md) — React app notes

---

## Features

- **Authentication** — Register/Login with email + password. Roles: `student`, `teacher`, `admin`. Only `@dsu.edu.pk` emails (and authorized test emails) can register.
- **Device binding** — Each user's device is bound via a `device_signature` (Android ID / identifierForVendor). Login from a different device flags the old device as blocked (anti-proxy).
- **Teacher flow** — Start a 15-second attendance session for a course; the Flutter app advertises the `session_id` as a BLE beacon.
- **Student flow** — Scan for nearby BLE beacons, detect an active session, and call `POST /attendance/mark` with their `device_signature`.
- **Approval** — Teachers/admins can approve attendance by device signature or student ID (useful when BLE detection fails).
- **Admin panel** — Dashboard stats, course CRUD, student/teacher lists, enrollment management (incl. bulk), attendance reports, and per-student stats.
- **Supabase** — PostgreSQL database with Row Level Security, auth, and realtime capabilities.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Mobile App | Flutter (Dart) |
| Backend | Node.js + Express |
| Admin Panel | React + Vite + Tailwind CSS |
| Database / Auth | Supabase (PostgreSQL) |
| BLE | `flutter_blue_plus`, `beacon_broadcast` |
| Deployment | Vercel (backend) |

---

## Database Schema (Supabase)

Key tables (see `backend/schema.sql` for full DDL):

- **`profiles`** — `id`, `email`, `full_name`, `role` (student/teacher/admin), `device_signature`, `lms_id`, `blocked_signatures`
- **`courses`** — `id`, `course_code`, `course_name`, `teacher_id`
- **`sessions`** — `id`, `course_id`, `session_number`, `created_at`, `expires_at`, `is_active`
- **`attendance`** — `id`, `session_id`, `student_id`, `marked_at`
- **`enrollments`** — `id`, `course_id`, `student_id`, `enrolled_at`, `source`

---

## API Overview (Backend)

Base path: `/api`

### Authentication
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/register` | Register student or teacher | Public |
| POST | `/login` | Mobile app login (requires `device_signature`) | Student/Teacher |
| POST | `/admin/login` | Web admin login | Admin |
| GET | `/profiles/me` | Current user profile | Authenticated |

### Sessions & Attendance (Teacher / Student)
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| POST | `/sessions/start` | Start a new attendance session | Teacher/Admin |
| POST | `/sessions/:id/end` | End an active session | Teacher/Admin |
| GET | `/sessions/:id` | Get session details | Authenticated |
| GET | `/sessions/:id/attendance` | Get attendance list for a session | Authenticated |
| POST | `/attendance/mark` | Student marks own attendance | Student |
| POST | `/attendance/approve` | Teacher approves by device signature | Teacher/Admin |
| POST | `/attendance/approve_by_student` | Teacher approves by student ID | Teacher/Admin |

### Courses
| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| GET | `/courses` | List courses | Authenticated |
| GET | `/courses/:id/details` | Course details | Authenticated |
| GET | `/courses/:id/students` | Enrolled students | Authenticated |
| GET | `/courses/:id/sessions` | Course sessions | Authenticated |
| GET | `/courses/:id/sessions_count` | Session count | Authenticated |

### Admin Panel (Admin only)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/stats` | Dashboard statistics |
| GET | `/admin/reports/:courseId` | Download attendance report |
| GET | `/admin/student-stats/:studentId` | Per-student stats |
| GET | `/admin/users/students` | List all students |
| GET | `/admin/users/teachers` | List all teachers |
| GET | `/admin/courses` | List courses |
| POST | `/admin/courses` | Create course |
| PUT | `/admin/courses/:id` | Update course |
| DELETE | `/admin/courses/:id` | Delete course |
| GET | `/admin/courses/:id/enrollments` | List enrollments |
| POST | `/admin/courses/:id/enroll` | Enroll a student |
| DELETE | `/admin/courses/:id/unenroll` | Unenroll a student |
| POST | `/admin/courses/bulk-preview` | Preview bulk enrollments |
| POST | `/admin/courses/:id/bulk-commit` | Commit bulk enrollments |

---

## Getting Started

### Prerequisites
- **Flutter SDK** (for the mobile app) — https://docs.flutter.dev/get-started/install
- **Node.js** (for backend and admin panel)
- **Supabase account** — https://supabase.com
- A real Android/iOS device (BLE advertisement requires physical hardware)

### 1. Clone the repository

```bash
git clone https://github.com/MuhammadOusman/bleapp.git
cd bleapp
```

### 2. Backend (`/backend`)

```bash
cd backend
npm install
```

Create a `.env` file (see `backend/.gitignore` — `.env` is ignored and must NOT be committed):

```env
SUPABASE_URL=https://<your-project>.supabase.co
SUPABASE_SERVICE_KEY=<your-service-role-key>
ADMIN_EMAILS=admin@dsu.edu.pk
PORT=3000
```

Run the server:

```bash
npm start        # production
npm run dev      # with nodemon
```

The backend is configured for Vercel deployment (`vercel.json`).

### 3. Frontend — Flutter App (`/frontend`)

```bash
cd frontend
flutter pub get
```

Create a `.env` file at `frontend/.env` (ignored by git):

```env
BACKEND_BASE=https://<your-backend-url>/api
SUPABASE_URL=https://<your-project>.supabase.co
SUPABASE_ANON_KEY=<your-anon-key>
```

Run on a real device:

```bash
flutter run
```

> **Important:** BLE advertisement (teacher beacon) only works on a real device. Android 12+ requires runtime permissions for `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, and `BLUETOOTH_CONNECT`.

See `frontend/README.md` for full details.

### 4. Admin Panel (`/admin-panel`)

```bash
cd admin-panel
npm install
```

Create a `.env` / `.env.local` (ignored by git):

```env
VITE_BACKEND_BASE=https://<your-backend-url>/api
```

Run the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

---

## Environment Variables Summary

| File | Variable | Purpose |
|------|----------|---------|
| `backend/.env` | `SUPABASE_URL` | Supabase project URL |
| `backend/.env` | `SUPABASE_SERVICE_KEY` | Supabase service role key (server-side only) |
| `backend/.env` | `ADMIN_EMAILS` | Comma-separated admin email addresses |
| `frontend/.env` | `BACKEND_BASE` | Backend API base URL |
| `frontend/.env` | `SUPABASE_URL` | Supabase project URL |
| `frontend/.env` | `SUPABASE_ANON_KEY` | Supabase anon key (client-side) |
| `admin-panel/.env` | `VITE_BACKEND_BASE` | Backend API base URL |

> ⚠️ **Never commit `.env` files.** They are listed in each folder's `.gitignore` and contain secrets.

---

## How the BLE Attendance Flow Works

1. **Teacher** opens the app, selects a course, and taps "Start Session."
2. The backend creates a session record and returns a `session_id`.
3. The Flutter app advertises the `session_id` as a BLE beacon for the session duration.
4. **Student** opens the app, scans for beacons, and detects the teacher's session.
5. The student taps "Mark Attendance" → app sends `POST /attendance/mark` with the detected `session_id` and the device's `device_signature`.
6. The backend verifies the device signature matches the student's registered device, checks the session is active, and inserts an attendance record.
7. If BLE detection fails, a **teacher** can manually approve the student via "Approve by Device" or "Approve by Student ID."

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is developed for DSU attendance management. See individual component folders for any additional notices.

---

## Related Files

- `frontend/README.md` — Flutter app setup & BLE flow details
- `frontend/README_ADMIN_EXTENSION.md` — Admin dashboard integration notes
- `backend/schema.sql` — Database schema reference
- `backend/vercel.json` — Vercel deployment config