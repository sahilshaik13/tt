# 🔌 API Routes Reference — E-Classroom SaaS

> All routes are Next.js App Router API handlers under `app/api/`.  
> All routes require a valid Supabase JWT. Role is verified in `middleware.ts` before the handler runs.  
> All responses follow the standard format below.

---

## Standard Response Format

```typescript
// Success
{ success: true, data: T, timestamp: string, requestId: string }

// Error
{ success: false, error: { code: string, message: string, details?: any }, timestamp: string, requestId: string }
```

### Error Codes
| Code | HTTP Status | Meaning |
|------|-------------|---------|
| `UNAUTHORIZED` | 403 | Valid JWT but wrong role for this route |
| `INVALID_CREDENTIALS` | 401 | No JWT or expired JWT |
| `NOT_FOUND` | 404 | Resource doesn't exist or RLS blocked it |
| `VALIDATION_ERROR` | 422 | Request body failed Zod schema validation |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## Auth Routes (`/api/auth/`)

| Method | Route | Role | Description |
|--------|-------|------|-------------|
| POST | `/api/auth/otp/send` | Public | Send OTP to phone number |
| POST | `/api/auth/otp/verify` | Public | Verify OTP, return session |
| POST | `/api/auth/login` | Public | Email + password login |
| POST | `/api/auth/mfa/enroll` | Admin | Start TOTP enroll, return QR code URI |
| POST | `/api/auth/mfa/verify` | Admin | Verify TOTP code, mark mfa_verified=true |
| POST | `/api/auth/logout` | Any | Invalidate session |

---

## Student Routes (`/api/classroom/`)

### Tasks
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/classroom/tasks/today` | Today's tasks with completion state |
| GET | `/api/classroom/tasks/week` | 7-day completion counts for progress bar |
| POST | `/api/classroom/tasks/[taskId]/complete` | Mark task complete |
| DELETE | `/api/classroom/tasks/[taskId]/complete` | Un-tick task |

**GET `/api/classroom/tasks/today` response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "title": "Memorise Surah Taha 1–10",
      "description": "Focus on verses 1-5 first",
      "task_type": "memorise",
      "day_number": 14,
      "completed": true,
      "completed_at": "2026-03-14T07:30:00Z",
      "notes": "verse 5 was difficult"
    }
  ]
}
```

### Classes
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/classroom/classes/my` | Student's enrolled classes |

### Doubts
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/doubts?status=pending` | List own doubts (filter by status) |
| POST | `/api/doubts` | Submit new doubt |

**POST `/api/doubts` request body:**
```json
{
  "title": "String – required",
  "body": "String – required",
  "class_id": "uuid – required",
  "task_id": "uuid – optional, links doubt to a specific task"
}
```

---

## Teacher Routes (`/api/teacher/`)

### Dashboard
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/teacher/pulse/today` | Per-student completion % + pending doubts count |
| GET | `/api/teacher/classes` | Teacher's assigned classes |

**GET `/api/teacher/pulse/today` response:**
```json
{
  "success": true,
  "data": [
    {
      "student_id": "uuid",
      "name": "Ahmed Al-Rashid",
      "completion_pct": 60,
      "pending_doubts": 2,
      "last_seen": "2026-03-14T08:00:00Z"
    }
  ]
}
```

### Students
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/teacher/students?search=&class_id=` | Student list with filters |

### Attendance
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/teacher/attendance` | Mark attendance for a session |
| GET | `/api/teacher/attendance/[classId]` | Calendar grid for a class (30 days) |

**POST `/api/teacher/attendance` request body:**
```json
{
  "class_id": "uuid",
  "session_date": "2026-03-14",
  "records": [
    { "student_id": "uuid", "status": "present" },
    { "student_id": "uuid", "status": "absent" },
    { "student_id": "uuid", "status": "late" }
  ]
}
```

### Doubts
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/teacher/doubts?status=pending` | All class doubts, filterable |
| POST | `/api/teacher/doubts/[doubtId]/reply` | Reply and mark resolved |

**POST `/api/teacher/doubts/[doubtId]/reply` request body:**
```json
{
  "body": "String – teacher's reply text – required"
}
```

### Grades & Reports
| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/teacher/grades` | Bulk save monthly grades |
| GET | `/api/teacher/reports/[studentId]` | Aggregated data for report card PDF |

**POST `/api/teacher/grades` request body:**
```json
{
  "class_id": "uuid",
  "month": "2026-03",
  "grades": [
    { "student_id": "uuid", "score": 85, "remarks": "Excellent tajweed" }
  ]
}
```

**GET `/api/teacher/reports/[studentId]` response:**
```json
{
  "success": true,
  "data": {
    "student": { "id": "uuid", "name": "Ahmed Al-Rashid" },
    "class": { "id": "uuid", "name": "Juz 30 — Beginner" },
    "month": "2026-03",
    "attendance_pct": 88,
    "task_completion_pct": 75,
    "grade": { "score": 85, "remarks": "Excellent tajweed progress" },
    "teacher": { "name": "Ustazah Fatima" }
  }
}
```

---

## Admin Routes (`/api/admin/`)

### Stats
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/admin/stats` | Center-wide KPI metrics |

**GET `/api/admin/stats` response:**
```json
{
  "data": {
    "total_students": 45,
    "total_classes": 6,
    "total_teachers": 4,
    "avg_attendance_pct": 82,
    "avg_task_completion_pct": 67,
    "active_doubts": 12
  }
}
```

### Students
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/admin/students?search=&class_id=&page=1&limit=20` | All students paginated |
| POST | `/api/admin/students` | Create new student |
| PATCH | `/api/admin/students/[studentId]` | Update student details |
| DELETE | `/api/admin/students/[studentId]` | Soft-delete (sets deactivated_at) |

**POST `/api/admin/students` request body:**
```json
{
  "name": "String – required",
  "phone": "String – required – E.164 format e.g. +971501234567",
  "class_id": "uuid – optional"
}
```

### Teachers
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/admin/teachers` | All teachers list |
| POST | `/api/admin/teachers` | Invite teacher by email |
| PATCH | `/api/admin/teachers/[teacherId]` | Update teacher details |
| DELETE | `/api/admin/teachers/[teacherId]` | Soft-delete teacher account |

**POST `/api/admin/teachers` request body:**
```json
{
  "email": "String – required",
  "name": "String – required"
}
```
> Calls `supabase.auth.admin.inviteUserByEmail()` — sends Supabase's built-in invite email with set-password link.

### Classes
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/admin/classes` | All classes with teacher + enrollment count |
| POST | `/api/admin/classes` | Create new class |
| PATCH | `/api/admin/classes/[classId]` | Update class (teacher, Zoom, schedule) |
| POST | `/api/admin/classes/[classId]/enroll` | Bulk enroll students |

**POST `/api/admin/classes` request body:**
```json
{
  "name": "String – required",
  "teacher_id": "uuid – required",
  "zoom_link": "String – HTTPS URL – required",
  "capacity": "Number – optional",
  "schedule_json": {
    "days": ["monday", "wednesday"],
    "time": "18:00",
    "timezone": "Asia/Dubai"
  }
}
```

### Study Plans
| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/admin/study-plans` | List all templates |
| POST | `/api/admin/study-plans` | Create new template |
| GET | `/api/admin/study-plans/[templateId]/tasks` | All tasks for a template |
| POST | `/api/admin/study-plans/[templateId]/tasks` | Add task to template |
| DELETE | `/api/admin/study-plans/[templateId]/tasks/[taskId]` | Remove task |
| POST | `/api/admin/study-plans/[templateId]/apply` | Apply template to a class |

**POST `/api/admin/study-plans/[templateId]/apply` request body:**
```json
{
  "class_id": "uuid – required",
  "start_date": "2026-03-17 – optional, defaults to today"
}
```
> Creates `task_completions` rows (status=pending) for all students enrolled in the class. Day 1 tasks are assigned to `start_date`, Day 2 to `start_date + 1`, etc.

---

## Pagination

All list endpoints support pagination:

```
GET /api/admin/students?page=1&limit=20

Response includes:
{
  "data": [...items],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "total_pages": 3,
    "has_more": true
  }
}
```

---

## New File Locations (Not in Existing Codebase)

Files to create that don't exist yet:

```
app/
├── api/
│   ├── auth/
│   │   ├── otp/send/route.ts
│   │   ├── otp/verify/route.ts
│   │   └── mfa/enroll/route.ts
│   │   └── mfa/verify/route.ts
│   ├── classroom/
│   │   ├── tasks/today/route.ts
│   │   ├── tasks/week/route.ts
│   │   ├── tasks/[taskId]/complete/route.ts
│   │   └── classes/my/route.ts
│   ├── doubts/route.ts
│   ├── teacher/
│   │   ├── pulse/today/route.ts
│   │   ├── students/route.ts
│   │   ├── attendance/route.ts
│   │   ├── attendance/[classId]/route.ts
│   │   ├── doubts/route.ts
│   │   ├── doubts/[doubtId]/reply/route.ts
│   │   ├── grades/route.ts
│   │   └── reports/[studentId]/route.ts
│   └── admin/
│       ├── stats/route.ts
│       ├── students/route.ts
│       ├── students/[studentId]/route.ts
│       ├── teachers/route.ts
│       ├── teachers/[teacherId]/route.ts
│       ├── classes/route.ts
│       ├── classes/[classId]/route.ts
│       ├── classes/[classId]/enroll/route.ts
│       ├── study-plans/route.ts
│       ├── study-plans/[templateId]/tasks/route.ts
│       └── study-plans/[templateId]/apply/route.ts
├── auth/
│   ├── login/page.tsx           (staff email+password)
│   ├── student-login/page.tsx   (phone + OTP)
│   └── mfa-setup/page.tsx       (admin TOTP setup)
├── classroom/
│   └── teacher/
│       ├── attendance/page.tsx  (new page)
│       ├── doubts/page.tsx      (new page)
│       └── grades/page.tsx      (new page)
lib/
├── supabase/
│   ├── client.ts
│   ├── server.ts
│   └── middleware.ts
└── auth/
    └── AuthService.ts
middleware.ts                    (root level)
supabase/
├── migrations/
│   └── 001_initial_schema.sql
└── seed.sql
```
