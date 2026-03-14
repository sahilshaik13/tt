# 🏗️ System Architecture: ThinkTarteeb E-Classroom SaaS

> **Version:** 1.0  
> **Last Updated:** March 2026  
> **Audience:** Technical Team, DevOps, Architects

---

## Table of Contents

1. [Executive Overview](#executive-overview)
2. [High-Level Architecture](#high-level-architecture)
3. [Application Layers](#application-layers)
4. [Data Architecture](#data-architecture)
5. [API Design](#api-design)
6. [Authentication & Authorization](#authentication--authorization)
7. [Infrastructure & Deployment](#infrastructure--deployment)
8. [Integration Points](#integration-points)
9. [Security Considerations](#security-considerations)
10. [Scalability & Performance](#scalability--performance)
11. [Monitoring & Observability](#monitoring--observability)
12. [Disaster Recovery & Backup](#disaster-recovery--backup)

---

## Executive Overview

**ThinkTarteeb E-Classroom** is a **multi-tenant SaaS platform** delivering a digital operating system for Islamic Centers. It replaces manual paper-based processes (logbooks, WhatsApp communication, spreadsheets) with an integrated digital environment.

### Key Architectural Principles

| Principle | Implementation |
|-----------|-----------------|
| **Multi-Tenancy** | Full data isolation per Islamic Center (tenant_id in all tables) |
| **Scalability** | Stateless backend, horizontal scaling via containerization |
| **Security** | Role-based access control (RBAC), encrypted data at rest & in transit |
| **Reliability** | Event-driven async tasks, automatic backups, health monitoring |
| **Performance** | Caching layer, optimized DB queries, lazy loading on frontend |
| **Maintainability** | Clear separation of concerns, modular components, comprehensive logging |

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                │
│  ┌──────────────────────┐  ┌──────────────────────┐                │
│  │   Web Browser        │  │   Mobile Browser     │                │
│  │  (Next.js + React)   │  │  (Responsive UI)     │                │
│  └──────────────────────┘  └──────────────────────┘                │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                         ┌──────────┴──────────┐
                         │                     │
┌─────────────────────────────────────────────────────────────────────┐
│                      API GATEWAY LAYER                               │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Next.js API Routes + Middleware (Auth, Logging, Rate Limit)│  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                ┌───────────────────┼───────────────────┐
                │                   │                   │
┌────────────────────────────┐  ┌───────────────────────────────┐
│   AUTHENTICATION SERVICE   │  │   BUSINESS LOGIC LAYER        │
│  (Supabase Auth)           │  │  (API Routes + Services)      │
│  • OTP verification        │  │  • Classroom management      │
│  • Session management      │  │  • Study plans               │
│  • Multi-factor auth       │  │  • Student doubts (Q&A)      │
└────────────────────────────┘  │  • Progress tracking         │
                                 │  • Report generation         │
                                 │  • Notifications             │
                                 └───────────────────────────────┘
                                           │
                ┌──────────────────────────┼──────────────────────────┐
                │                          │                          │
┌──────────────────────────┐  ┌────────────────────────┐  ┌──────────────────┐
│   DATA ACCESS LAYER      │  │  EXTERNAL SERVICES    │  │  CACHE LAYER    │
│  (Database Queries)      │  │  • WhatsApp API       │  │  • Redis        │
│  • ORM abstraction       │  │  • Zoom Integration   │  │  • Session cache│
│  • Query optimization    │  │  • Google Cloud OCR   │  │  • Asset cache  │
│  • Connection pooling    │  │  • PDF Generation     │  └──────────────────┘
└──────────────────────────┘  │  • Email Service      │
                              │  • SMS/OTP Provider   │
                              └────────────────────────┘
                                           │
┌─────────────────────────────────────────────────────────────────────┐
│                      DATABASE LAYER                                  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Supabase PostgreSQL                                         │  │
│  │  • Multi-tenant database (tenant_id on every table)         │  │
│  │  • Row-level security (RLS) policies                        │  │
│  │  • Real-time subscriptions capability                       │  │
│  │  • Automatic backups & versioning                           │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Supabase Storage (S3-compatible)                            │  │
│  │  • Student photos, documents, recordings                    │  │
│  │  • NMC certificates, ID cards                              │  │
│  │  • PDF reports, exports                                    │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Application Layers

### Layer 1: Presentation Layer (Frontend)

**Technology:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS

**Responsibilities:**
- Render UI components for three personas (Student, Teacher, Admin)
- Handle client-side validation & state management
- Manage authentication context & session persistence
- Optimize for responsive design (mobile-first)

**Structure:**
```
app/
├── (auth)/
│   ├── login/page.tsx              # Staff login portal
│   ├── otp-verify/page.tsx         # Student OTP verification
│   └── register/page.tsx           # Staff registration
├── (classroom)/
│   ├── student/
│   │   ├── page.tsx                # Dashboard
│   │   ├── classes/page.tsx        # My Classes
│   │   ├── study-plan/page.tsx     # Today's Tasks
│   │   └── doubts/page.tsx         # Q&A System
│   ├── teacher/
│   │   ├── page.tsx                # Dashboard (Class Stats)
│   │   ├── students/page.tsx       # Student Management
│   │   ├── attendance/page.tsx     # Attendance Tracking
│   │   └── grades/page.tsx         # Grading Interface
│   └── school-admin/
│       ├── page.tsx                # Admin Dashboard
│       ├── students/page.tsx       # Student Management
│       ├── teachers/page.tsx       # Teacher Management
│       ├── classes/page.tsx        # Class Management
│       └── study-plans/page.tsx    # Study Plan Templates
└── api/                            # Backend API routes
    ├── auth/[...auth]
    ├── classroom/
    ├── doubts/
    ├── reports/
    └── webhooks/
```

**Key Components:**
- Role-based layout wrapping (`DesktopSidebar`, `MobileBottomNav`)
- Shared UI components library (`card`, `button`, `table`, `modal`)
- Custom hooks for data fetching & caching

---

### Layer 2: API Gateway & Middleware Layer

**Technology:** Next.js API Routes with custom middleware

**Responsibilities:**
- Route incoming requests to appropriate handlers
- Execute cross-cutting concerns (authentication, logging, rate limiting)
- Transform requests/responses for consistency
- Handle errors gracefully with standardized error codes

**Middleware Stack:**
```
Request
  ↓
[CORS Handler]
  ↓
[Authentication Middleware] → Verify JWT/Session
  ↓
[Tenant Injection] → Add tenant_id from JWT
  ↓
[Rate Limiting] → Check request quota per user
  ↓
[Request Logging] → Log incoming request
  ↓
[Route Handler]
  ↓
[Response Logging] → Log outgoing response
  ↓
Response
```

**Standard Response Format:**
```typescript
{
  success: boolean;
  data?: T;
  error?: {
    code: string;             // e.g., "VALIDATION_ERROR", "UNAUTHORIZED"
    message: string;
    details?: Record<string, any>;
  };
  timestamp: ISO8601;
  requestId: string;          // For tracing
}
```

**Error Codes:**
- `INVALID_CREDENTIALS` (401)
- `UNAUTHORIZED` (403)
- `NOT_FOUND` (404)
- `VALIDATION_ERROR` (422)
- `RATE_LIMIT_EXCEEDED` (429)
- `INTERNAL_ERROR` (500)

---

### Layer 3: Business Logic Layer

**Technology:** TypeScript services with dependency injection

**Core Services:**

#### A. Authentication Service
```typescript
// Handles both OTP (students) and email+password (staff)
class AuthService {
  async generateOTP(phoneNumber, tenantId)
  async verifyOTP(phoneNumber, otp, tenantId)
  async createSession(userId, deviceInfo)
  async validateToken(token)
  async refreshToken(refreshToken)
  async logout(sessionId)
  async revokeAllSessions(userId)
}
```

#### B. Classroom Service
```typescript
class ClassroomService {
  // Student operations
  async getStudentDashboard(studentId, tenantId)
  async getTodaysStudyPlan(studentId, tenantId)
  async markTaskComplete(studentId, taskId, notes)
  async getClasses(studentId, tenantId)
  
  // Teacher operations
  async getTeacherDashboard(teacherId, tenantId)
  async getClassStudents(classId, teacherId, tenantId)
  async recordAttendance(classId, studentId, attendance)
  async submitGrades(classId, gradeData)
  
  // Admin operations
  async createClass(classData, tenantId)
  async updateStudyPlan(planId, planData, tenantId)
  async assignTeacher(classId, teacherId, tenantId)
}
```

#### C. Study Plan Service
```typescript
class StudyPlanService {
  async createTemplate(templateData, tenantId)
  async applyTemplate(classId, templateId, tenantId)
  async getTodaysHighlights(studentId, tenantId)      // 5 key tasks
  async getWeeklyProgress(studentId, tenantId)        // % completion
  async generateStudyPlanPDF(classId, tenantId)
}
```

#### D. Doubts (Q&A) Service
```typescript
class DoubtsService {
  async submitDoubt(studentId, classId, doubt, tenantId)
  async getStudentDoubts(studentId, tenantId, status?)
  async getTeacherDoubts(teacherId, classId?, tenantId)
  async replyToDoubt(doubtId, reply, teacherId, tenantId)
  async markResolved(doubtId, studentId, tenantId)
}
```

#### E. Reports Service
```typescript
class ReportsService {
  async generateReportCard(studentId, monthYear, tenantId)
  async generateClassReport(classId, monthYear, tenantId)
  async generateAttendanceReport(classId, tenantId)
  async generateProgressMetrics(tenantId)
  async exportAsCSV(reportType, filters, tenantId)
  async exportAsPDF(reportType, filters, tenantId)
}
```

#### F. Notification Service
```typescript
class NotificationService {
  async sendWhatsAppMessage(userId, message, tenantId)
  async sendClassReminder(classId, message, tenantId)
  async sendHomeowrkReminder(studentId, homework, tenantId)
  async scheduleNotification(userId, message, datetime, tenantId)
  async trackDeliveryStatus(notificationId)
}
```

---

### Layer 4: Data Access Layer (DAL)

**Technology:** Supabase Client SDK with repository pattern

**Repositories:**
```
repositories/
├── StudentRepository
│   └── getById(), list(), create(), update(), delete()
├── TeacherRepository
│   └── getById(), list(), create(), update(), delete()
├── ClassRepository
│   └── getById(), list(), create(), update(), delete()
├── StudyPlanRepository
│   └── getById(), getTemplate(), list(), create(), update()
├── DoubtsRepository
│   └── create(), list(), update(), markResolved()
├── AttendanceRepository
│   └── record(), list(), getStats()
├── GradeRepository
│   └── submit(), list(), update()
└── ReportRepository
    └── getMetrics(), list(), create()
```

**Key Implementation Pattern:**
```typescript
// Repository with multi-tenant filtering
class StudentRepository {
  private supabase;
  
  async getById(id: string, tenantId: string) {
    const { data, error } = await this.supabase
      .from('students')
      .select('*')
      .eq('id', id)
      .eq('tenant_id', tenantId)    // Multi-tenancy
      .single();
    
    if (error) throw new DatabaseError(error);
    return data;
  }
}
```

---

## Data Architecture

### Database Schema Overview

#### Core Tables

**1. Tenants**
```sql
CREATE TABLE tenants (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE,        -- e.g., "iic-center-1"
  plan VARCHAR(50) DEFAULT 'basic',
  max_users INT DEFAULT 100,
  max_students INT DEFAULT 500,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  deleted_at TIMESTAMP
);
```

**2. Users (Staff/Teachers/Admins)**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  email VARCHAR(255) UNIQUE NOT NULL,
  auth_id UUID REFERENCES auth.users(id),
  role VARCHAR(50),                -- 'admin', 'teacher', 'school_admin'
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  phone VARCHAR(20),
  avatar_url VARCHAR,
  status VARCHAR(20) DEFAULT 'active',
  last_login TIMESTAMP,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, email)
);

CREATE INDEX idx_users_tenant_id ON users(tenant_id);
CREATE INDEX idx_users_auth_id ON users(auth_id);
```

**3. Students**
```sql
CREATE TABLE students (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  phone_number VARCHAR(20) NOT NULL,
  auth_id UUID REFERENCES auth.users(id),
  islamic_name VARCHAR(100),
  native_name VARCHAR(100),
  gender VARCHAR(20),
  date_of_birth DATE,
  country VARCHAR(100),
  city_town VARCHAR(100),
  avatar_url VARCHAR,
  shahada_date DATE,
  level INT,                       -- 1-4
  status VARCHAR(20) DEFAULT 'active',
  joined_at TIMESTAMP,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, phone_number)
);

CREATE INDEX idx_students_tenant_id ON students(tenant_id);
CREATE INDEX idx_students_auth_id ON students(auth_id);
```

**4. Teachers**
```sql
CREATE TABLE teachers (
  id UUID REFERENCES users(id) PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  specialization VARCHAR(100),     -- e.g., "Tajweed", "Quran Basics"
  bio TEXT,
  availability_hours_per_week INT,
  zoom_link VARCHAR,               -- Recurring Zoom URL
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

**5. Classes**
```sql
CREATE TABLE classes (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  name VARCHAR(100) NOT NULL,
  description TEXT,
  teacher_id UUID REFERENCES teachers(id),
  level INT,                       -- 1-4
  schedule_day VARCHAR(20),        -- e.g., "Monday", "Wednesday"
  schedule_time TIME,
  max_students INT DEFAULT 30,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  deleted_at TIMESTAMP,
  UNIQUE(tenant_id, name)
);

CREATE INDEX idx_classes_tenant_id ON classes(tenant_id);
CREATE INDEX idx_classes_teacher_id ON classes(teacher_id);
```

**6. Class Enrollments**
```sql
CREATE TABLE class_enrollments (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  student_id UUID REFERENCES students(id),
  class_id UUID REFERENCES classes(id),
  enrolled_at TIMESTAMP,
  status VARCHAR(20) DEFAULT 'active',  -- 'active', 'paused', 'completed'
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, student_id, class_id)
);

CREATE INDEX idx_enrollments_student_id ON class_enrollments(student_id);
CREATE INDEX idx_enrollments_class_id ON class_enrollments(class_id);
```

**7. Study Plan Templates**
```sql
CREATE TABLE study_plan_templates (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  name VARCHAR(100) NOT NULL,
  description TEXT,
  level INT,                       -- 1-4 or NULL for all levels
  category VARCHAR(50),            -- 'review', 'memorization', 'mixed'
  duration_days INT,               -- e.g., 30 days
  is_default BOOLEAN DEFAULT FALSE,
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  deleted_at TIMESTAMP,
  UNIQUE(tenant_id, name)
);

CREATE INDEX idx_templates_tenant_id ON study_plan_templates(tenant_id);
CREATE INDEX idx_templates_level ON study_plan_templates(level);
```

**8. Study Plan Tasks (Daily Tasks)**
```sql
CREATE TABLE study_plan_tasks (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  template_id UUID REFERENCES study_plan_templates(id),
  day_number INT,                  -- 1-30
  task_order INT,                  -- 1-5 (5 tasks per day)
  title VARCHAR(100) NOT NULL,
  description TEXT,
  surah_name VARCHAR(50),
  verse_range VARCHAR(50),         -- e.g., "1-10"
  task_type VARCHAR(50),           -- 'memorize', 'review', 'practice'
  difficulty_level INT,            -- 1-5
  estimated_time_minutes INT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, template_id, day_number, task_order)
);

CREATE INDEX idx_tasks_template_id ON study_plan_tasks(template_id);
```

**9. Student Study Plans (Active for Student)**
```sql
CREATE TABLE student_study_plans (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  student_id UUID REFERENCES students(id),
  class_id UUID REFERENCES classes(id),
  template_id UUID REFERENCES study_plan_templates(id),
  start_date DATE,
  end_date DATE,
  status VARCHAR(20) DEFAULT 'active',   -- 'active', 'paused', 'completed'
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, student_id, class_id)
);

CREATE INDEX idx_student_plans_student_id ON student_study_plans(student_id);
CREATE INDEX idx_student_plans_class_id ON student_study_plans(class_id);
```

**10. Task Completions (Student Progress)**
```sql
CREATE TABLE task_completions (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  student_id UUID REFERENCES students(id),
  task_id UUID REFERENCES study_plan_tasks(id),
  completion_date DATE,
  is_completed BOOLEAN DEFAULT FALSE,
  notes TEXT,                      -- Student's notes
  difficulty_rating INT,           -- 1-5 (5=very difficult)
  completed_at TIMESTAMP,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, student_id, task_id, completion_date)
);

CREATE INDEX idx_completions_student_id ON task_completions(student_id);
CREATE INDEX idx_completions_task_id ON task_completions(task_id);
CREATE INDEX idx_completions_date ON task_completions(completion_date);
```

**11. Doubts / Q&A**
```sql
CREATE TABLE doubts (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  student_id UUID REFERENCES students(id),
  teacher_id UUID REFERENCES teachers(id),
  class_id UUID REFERENCES classes(id),
  title VARCHAR(200) NOT NULL,
  description TEXT NOT NULL,
  category VARCHAR(50),            -- 'tajweed', 'memorization', 'general'
  status VARCHAR(20) DEFAULT 'pending',  -- 'pending', 'responded', 'resolved'
  priority VARCHAR(20) DEFAULT 'normal', -- 'low', 'normal', 'high'
  created_at TIMESTAMP,
  responded_at TIMESTAMP,
  resolved_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_doubts_student_id ON doubts(student_id);
CREATE INDEX idx_doubts_teacher_id ON doubts(teacher_id);
CREATE INDEX idx_doubts_class_id ON doubts(class_id);
CREATE INDEX idx_doubts_status ON doubts(status);
```

**12. Doubt Responses**
```sql
CREATE TABLE doubt_responses (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  doubt_id UUID REFERENCES doubts(id),
  teacher_id UUID REFERENCES teachers(id),
  response_text TEXT NOT NULL,
  resources_link VARCHAR,          -- Optional: link to resource
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE INDEX idx_responses_doubt_id ON doubt_responses(doubt_id);
```

**13. Attendance**
```sql
CREATE TABLE attendance (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  student_id UUID REFERENCES students(id),
  class_id UUID REFERENCES classes(id),
  session_date DATE,
  status VARCHAR(20),              -- 'present', 'absent', 'late', 'excused'
  notes TEXT,
  recorded_by UUID REFERENCES users(id),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, student_id, class_id, session_date)
);

CREATE INDEX idx_attendance_student_id ON attendance(student_id);
CREATE INDEX idx_attendance_class_id ON attendance(class_id);
CREATE INDEX idx_attendance_date ON attendance(session_date);
```

**14. Grades**
```sql
CREATE TABLE grades (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  student_id UUID REFERENCES students(id),
  class_id UUID REFERENCES classes(id),
  teacher_id UUID REFERENCES teachers(id),
  month_year DATE,                 -- First day of month
  memorization_score INT,          -- 0-100
  recitation_score INT,
  attendance_score INT,
  behavior_score INT,
  teacher_comments TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  UNIQUE(tenant_id, student_id, class_id, month_year)
);

CREATE INDEX idx_grades_student_id ON grades(student_id);
CREATE INDEX idx_grades_class_id ON grades(class_id);
CREATE INDEX idx_grades_month ON grades(month_year);
```

**15. Notifications**
```sql
CREATE TABLE notifications (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id),
  recipient_user_id UUID REFERENCES users(id),
  type VARCHAR(50),                -- 'class_reminder', 'homework', 'response', 'system'
  title VARCHAR(100),
  message TEXT,
  related_entity_type VARCHAR(50),
  related_entity_id UUID,
  channel VARCHAR(50),             -- 'in_app', 'whatsapp', 'email', 'sms'
  is_read BOOLEAN DEFAULT FALSE,
  scheduled_at TIMESTAMP,
  sent_at TIMESTAMP,
  created_at TIMESTAMP
);

CREATE INDEX idx_notifications_recipient ON notifications(recipient_user_id);
CREATE INDEX idx_notifications_type ON notifications(type);
```

#### Row-Level Security (RLS) Policies

```sql
-- Example: Students can only see their own data
ALTER TABLE students ENABLE ROW LEVEL SECURITY;

CREATE POLICY "students_see_own_data" ON students
  FOR SELECT USING (tenant_id = current_setting('app.tenant_id')::uuid
                    AND auth.uid() = auth_id);

-- Example: Teachers can see students in their classes
CREATE POLICY "teachers_see_class_students" ON students
  FOR SELECT USING (
    tenant_id = current_setting('app.tenant_id')::uuid
    AND id IN (
      SELECT student_id FROM class_enrollments
      WHERE class_id IN (
        SELECT id FROM classes WHERE teacher_id = current_user_id()
      )
    )
  );
```

---

## API Design

### Endpoint Taxonomy

#### Authentication Endpoints
```
POST   /api/auth/otp/request        # Request OTP for student
POST   /api/auth/otp/verify         # Verify OTP & create session
POST   /api/auth/login              # Staff login (email + password)
POST   /api/auth/logout             # Logout & invalidate session
GET    /api/auth/me                 # Get current user profile
POST   /api/auth/refresh            # Refresh access token
```

#### Classroom Endpoints
```
GET    /api/classroom/student/dashboard
GET    /api/classroom/student/today-plan
GET    /api/classroom/student/classes
POST   /api/classroom/tasks/:taskId/complete

GET    /api/classroom/teacher/dashboard
GET    /api/classroom/teacher/classes/:classId/students
POST   /api/classroom/teacher/attendance
GET    /api/classroom/teacher/doubts/:classId?

GET    /api/classroom/admin/dashboard
POST   /api/classroom/admin/classes
PUT    /api/classroom/admin/classes/:classId
DELETE /api/classroom/admin/classes/:classId
```

#### Study Plan Endpoints
```
GET    /api/study-plans/templates
POST   /api/study-plans/templates
PUT    /api/study-plans/templates/:id
DELETE /api/study-plans/templates/:id
GET    /api/study-plans/templates/:id/tasks
POST   /api/study-plans/:planId/apply-to-class
```

#### Doubts (Q&A) Endpoints
```
GET    /api/doubts                  # List user's doubts
POST   /api/doubts                  # Submit new doubt
GET    /api/doubts/:id              # Get doubt details
POST   /api/doubts/:id/respond      # Teacher responds
PUT    /api/doubts/:id/resolve      # Mark resolved
DELETE /api/doubts/:id              # Delete doubt
```

#### Reports Endpoints
```
GET    /api/reports/student/:studentId
GET    /api/reports/class/:classId
GET    /api/reports/attendance/:classId
POST   /api/reports/export          # CSV or PDF export
```

#### Notifications Endpoints
```
GET    /api/notifications
POST   /api/notifications/mark-read
POST   /api/notifications/schedule
DELETE /api/notifications/:id
```

### Request/Response Examples

**Example 1: Get Today's Study Plan**
```json
GET /api/classroom/student/today-plan

Response (200):
{
  "success": true,
  "data": {
    "date": "2026-03-13",
    "tasks": [
      {
        "id": "task-1",
        "order": 1,
        "title": "Memorize Surah Al-Fatiha",
        "surah": "Al-Fatiha",
        "verses": "1-7",
        "estimatedTime": 20,
        "type": "memorize",
        "isCompleted": true,
        "completedAt": "2026-03-13T08:30:00Z"
      },
      {
        "id": "task-2",
        "order": 2,
        "title": "Review Juz 29",
        "surah": "Juz 29",
        "verses": "1-10",
        "estimatedTime": 30,
        "type": "review",
        "isCompleted": false,
        "notes": null
      }
    ],
    "progressPercent": 50,
    "accountability_partner": {
      "name": "Ummah Ahmed",
      "phone": "+971501234567"
    }
  },
  "timestamp": "2026-03-13T10:15:00Z",
  "requestId": "req-abc123xyz"
}
```

**Example 2: Submit a Doubt**
```json
POST /api/doubts

Request:
{
  "title": "How to pronounce 'Ain correctly?",
  "description": "I struggle with the guttural sound...",
  "category": "tajweed",
  "priority": "high"
}

Response (201):
{
  "success": true,
  "data": {
    "id": "doubt-456",
    "status": "pending",
    "createdAt": "2026-03-13T10:20:00Z",
    "respondedAt": null
  },
  "timestamp": "2026-03-13T10:20:00Z",
  "requestId": "req-def456uvw"
}
```

---

## Authentication & Authorization

### Authentication Flow

#### Student (OTP-based)
```
┌─────────────┐
│  Student    │
│   Enters    │
│ Phone #     │
└──────┬──────┘
       │
       ├─→ POST /api/auth/otp/request
       │   └─→ Generate 6-digit OTP
       │   └─→ Send via SMS/WhatsApp via 3rd party
       │   └─→ Store in Redis {phone: otp} TTL=10min
       │
       ├─→ Student receives OTP
       │
       ├─→ POST /api/auth/otp/verify + OTP
       │   └─→ Verify code (max 3 attempts)
       │   └─→ Create/update student record in DB
       │   └─→ Create Supabase Auth user
       │   └─→ Generate JWT tokens (access + refresh)
       │   └─→ Set secure HTTP-only cookie
       │
       └─→ Logged in → Redirect to /classroom/student

SESSION STORAGE:
  - Access Token (JWT): 15 minutes, in memory + cookie
  - Refresh Token: 7 days, in secure HTTP-only cookie
  - Session: Redis {sessionId: {userId, tenantId, loginTime, lastActivity}} TTL=7d
```

#### Staff (Email + Password)
```
┌─────────────────┐
│  Staff          │
│  Enters Email   │
│  & Password     │
└────────┬────────┘
         │
         ├─→ POST /api/auth/login
         │   └─→ Validate email format
         │   └─→ Hash password with bcrypt
         │   └─→ Verify against DB
         │   └─→ Check MFA if enabled
         │   └─→ Generate JWT + refresh token
         │
         └─→ Logged in → Redirect to role dashboard
              (/admin, /classroom/teacher, etc)
```

### Authorization Model (RBAC)

#### Role Hierarchy
```
┌─────────────────────────────────────┐
│         TENANT ADMIN                │ ← Can manage all
│  (Full system access for center)    │
└────────────┬────────────────────────┘
             ├─ Create/Edit classes
             ├─ Manage teachers & students
             ├─ Create study plans
             ├─ View all reports
             ├─ Access billing
             └─ System settings

┌─────────────────────────────────────┐
│         TEACHER                     │ ← Can manage class
│  (Class-specific access)            │
└────────────┬────────────────────────┘
             ├─ View assigned class students
             ├─ Record attendance
             ├─ Submit grades
             ├─ Respond to doubts
             ├─ View class reports
             └─ NOT: Delete class, manage other classes

┌─────────────────────────────────────┐
│         STUDENT                     │ ← Limited to self
│  (Self-access only)                 │
└────────────┬────────────────────────┘
             ├─ View own study plan
             ├─ Mark tasks complete
             ├─ Submit doubts / questions
             ├─ View own grades
             ├─ View own attendance
             └─ NOT: View other students, grades
```

#### Permission Matrix

| Resource | Student | Teacher | Admin |
|----------|---------|---------|-------|
| ViewOwnDashboard | ✅ | ✅ | ✅ |
| ViewOwnClasses | ✅ | ✅ | ✅ |
| EditOwnProfile | ✅ | ✅ | ✅ |
| ViewStudents (all) | ❌ | ✅* | ✅ |
| CreateClass | ❌ | ❌ | ✅ |
| DeleteClass | ❌ | ❌ | ✅ |
| RecordAttendance | ❌ | ✅ | ✅ |
| SubmitGrades | ❌ | ✅ | ✅ |
| ViewReports | ❌ | ✅ | ✅ |
| ManageTeachers | ❌ | ❌ | ✅ |
| ManageUsers | ❌ | ❌ | ✅ |

\* Teachers view only students in their classes

#### Tenant Isolation (Multi-Tenancy)

```typescript
// Middleware: Inject tenant_id into all requests
export async function tenantMiddleware(req, res, next) {
  const user = req.auth;
  const tenantId = user.tenant_id;
  
  // Store in request context
  req.tenantId = tenantId;
  
  // Set for Supabase RLS
  const supabase = createClient(options);
  supabase.auth.session().user.user_metadata.tenant_id = tenantId;
  
  next();
}

// Database: Every query filtered by tenant_id
const students = await db.from('students')
  .select('*')
  .eq('tenant_id', req.tenantId);  // ← Always enforced
```

---

## Infrastructure & Deployment

### Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Hosting** | Vercel | Optimized for Next.js, auto-scaling, global CDN |
| **Database** | Supabase PostgreSQL | Managed, RLS, real-time capabilities, S3-compatible storage |
| **Auth** | Supabase Auth | Built-in, supports OTP, magic links, MFA |
| **Storage** | Supabase Storage (S3) | Built-in bucket management, CDN integration |
| **Cache** | Redis (Upstash) | Session cache, rate limiting, temporary OTP storage |
| **File Processing** | Cloud Functions (Supabase Edge Functions) | Server-less for heavy tasks (PDF gen, emails, OCR) |
| **Monitoring** | Datadog / New Relic | APM, logging, error tracking |
| **Email** | SendGrid / Resend | Transactional emails & notifications |
| **SMS/WhatsApp** | Twilio / MessageBird | OTP, classroom reminders |

### Infrastructure Diagram

```
┌──────────────────────────────────────────────────────┐
│              VERCEL (Edge Network)                   │
│  ┌────────────────────────────────────────────────┐ │
│  │    Next.js App (auto-scaled)                   │ │
│  │    Regions: US, EU, APAC                       │ │
│  └────────────────────────────────────────────────┘ │
└────────────────────┬─────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
┌───────▼────────┐ ┌─────▼────────────────┐ ┌────────▼───────────┐
│ Supabase       │ │  Upstash Redis      │ │  External Services │
│ ┌────────────┐ │ │  ┌──────────────┐   │ │ ┌────────────────┐ │
│ │ PostgreSQL │ │ │  │ Session      │   │ │ │ Twilio (SMS)   │ │
│ │ ┌────────┐ │ │ │  │ Rate Limits  │   │ │ │ SendGrid (Email) │ │
│ │ │Auth    │ │ │ │  │ OTP Cache    │   │ │ │ Google OCR     │ │
│ │ │Tables  │ │ │ │  └──────────────┘   │ │ │ Zoom API       │ │
│ │ │Storage │ │ │ │                     │ │ └────────────────┘ │
│ │ └────────┘ │ │ │                     │ │                    │
│ │ Auto-backup│ │ │                     │ │                    │
│ └────────────┘ │ │                     │ │                    │
└────────────────┘ └─────────────────────┘ └────────────────────┘
       │                   │                          │
       └───────────────────┴──────────────────────────┘
                          ▲
            ┌─────────────┴──────────┐
            │                        │
      ┌─────▼──────┐          ┌──────▼──────┐
      │   Datadog  │          │  Error      │
      │ Monitoring │          │ Tracking    │
      └────────────┘          │ (Sentry)    │
                              └─────────────┘
```

### Deployment Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm run test
      - name: Lint & type check
        run: npm run lint && npm run type-check

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Vercel
        run: |
          npx vercel deploy --prod --token=${{ secrets.VERCEL_TOKEN }}
      - name: Run migrations
        run: |
          npx supabase migration up --db-url ${{ secrets.DATABASE_URL }}
      - name: Seed data (if needed)
        run: npm run db:seed -- --env=production
      - name: Smoke tests
        run: npm run test:smoke -- --url=https://think-tarteeb.vercel.app

  notify:
    if: failure()
    needs: [test, deploy]
    runs-on: ubuntu-latest
    steps:
      - name: Send Slack notification
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d '{"text": "E-Classroom deployment failed"}'
```

---

## Integration Points

### External Service Integrations

#### 1. WhatsApp Integration (Twilio)
```typescript
// sending class reminders
async sendWhatsAppReminder(studentId, classId, tenantId) {
  const student = await studentRepo.getById(studentId, tenantId);
  const classInfo = await classRepo.getById(classId, tenantId);
  
  const message = `Assalamu alaikum ${student.name}! 
Your class "${classInfo.name}" starts in 1 hour.
Join here: ${classInfo.zoom_link}`;
  
  const response = await twilio.messages.create({
    from: 'whatsapp:+1234567890',
    to: `whatsapp:${student.phone_number}`,
    body: message
  });
  
  // Log in notifications table
  await notificationRepo.create({...}, tenantId);
}
```

#### 2. Zoom Integration
```typescript
// Student joins class → Opens Zoom meeting
// Flow: Click "Join Class" → Opens Zoom app / browser with JWT token

// Generate Zoom meeting JWT
function generateZoomJWT(meetingId, userId, role) {
  const payload = {
    iss: ZOOM_CLIENT_ID,
    exp: Math.floor(Date.now() / 1000) + 3600,
    iat: Math.floor(Date.now() / 1000),
  };
  
  return jwt.sign(payload, ZOOM_CLIENT_SECRET);
}

// Redirect to Zoom
window.location.href = `zoommtg://zoom.us/join?confno=${MEETING_ID}&jwt=${token}`;
```

#### 3. PDF Report Generation (jsPDF)
```typescript
async function generateReportCard(studentId, monthYear, tenantId) {
  const doc = new jsPDF();
  
  // Header
  doc.setFontSize(16);
  doc.text('Monthly Report Card', 20, 20);
  
  // Student info
  const student = await studentRepo.getById(studentId, tenantId);
  doc.setFontSize(12);
  doc.text(`Name: ${student.name}`, 20, 35);
  doc.text(`Level: ${student.level}`, 20, 45);
  
  // Grades table
  const grades = await gradeRepo.getByStudentMonth(studentId, monthYear);
  doc.autoTable({
    head: [['Category', 'Score']],
    body: [
      ['Memorization', grades.memorization_score],
      ['Recitation', grades.recitation_score],
      ['Attendance', grades.attendance_score],
    ],
    startY: 60,
  });
  
  // Save & upload to storage
  const pdfBlob = doc.output('blob');
  await supabase.storage
    .from('reports')
    .upload(`${tenantId}/${studentId}/${monthYear}.pdf`, pdfBlob);
  
  return `${tenantId}/${studentId}/${monthYear}.pdf`;
}
```

---

## Security Considerations

### 1. Data Protection

**At Rest:**
- Database encryption: Supabase handles via AES-256
- Storage encryption: Supabase Storage (S3) default encryption
- Sensitive fields encrypted at application level (phone numbers)
  ```typescript
  const encrypted = encrypt(phoneNumber, ENCRYPTION_KEY);
  ```

**In Transit:**
- All APIs use HTTPS/TLS 1.2+
- API responses include `Strict-Transport-Security` header
- CORS restricted to approved domains

```typescript
// middleware/securityHeaders.ts
export function setSecurityHeaders(req, res, next) {
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('Referrer-Policy', 'no-referrer');
  res.setHeader('Content-Security-Policy', "default-src 'self'");
  next();
}
```

### 2. Authentication Security

**OTP:**
- 6-digit random code, 10-minute TTL
- Max 3 retry attempts before locking (15-min cooldown)
- Sent via SMS/WhatsApp (never email)
- Rate limited: 1 OTP request per phone/5 min

**JWT Tokens:**
- Access token: 15 minutes
- Refresh token: 7 days (rotated on use)
- Include `tenant_id` and `role` in claims (verified on every request)

```typescript
// Refresh token rotation
if (req.cookies.refreshToken) {
  const { userId, tenantId } = jwt.verify(token, REFRESH_KEY);
  
  const newAccessToken = jwt.sign(
    { sub: userId, tenant_id: tenantId, role: user.role },
    ACCESS_KEY,
    { expiresIn: '15m' }
  );
  
  const newRefreshToken = jwt.sign(
    { sub: userId },
    REFRESH_KEY,
    { expiresIn: '7d' }
  );
  
  // Invalidate old refresh token
  await redis.del(`refresh:${oldToken}`);
  
  // Store new so it can't be reused
  await redis.set(`refresh:${newRefreshToken}`, userId, 'EX', 7 * 24 * 60 * 60);
}
```

### 3. Authorization & Row-Level Security

**Application Level:**
```typescript
async function getStudentDashboard(userId, tenantId) {
  // Verify user belongs to tenant
  const user = await userRepo.getById(userId);
  if (user.tenant_id !== tenantId) {
    throw new UnauthorizedError('Tenant mismatch');
  }
  
  // Students can only see their own dashboard
  if (user.role === 'STUDENT') {
    const student = await studentRepo.getByAuthId(userId, tenantId);
    if (!student) throw new NotFoundError();
    return generateDashboard(student.id);
  }
}
```

**Database Level (Supabase RLS):**
```sql
-- Row Level Security on students table
CREATE POLICY "Students see own data"
  ON students FOR SELECT
  USING (
    auth.uid() = auth_id 
    AND tenant_id = current_setting('app.tenant_id')::uuid
  );

CREATE POLICY "Teachers see enrolled students"
  ON students FOR SELECT
  USING (
    tenant_id = current_setting('app.tenant_id')::uuid
    AND id IN (
      SELECT student_id FROM class_enrollments
      WHERE class_id IN (
        SELECT id FROM classes 
        WHERE teacher_id = (
          SELECT id FROM teachers WHERE user_id = auth.uid()
        )
      )
    )
  );
```

### 4. Input Validation & Sanitization

```typescript
// Use zod for schema validation
import { z } from 'zod';

const createDoubtSchema = z.object({
  title: z.string().min(5).max(200),
  description: z.string().min(10).max(5000),
  category: z.enum(['tajweed', 'memorization', 'general']),
  priority: z.enum(['low', 'normal', 'high']).default('normal'),
});

// POST /api/doubts
export async function POST(req: Request) {
  const data = createDoubtSchema.parse(await req.json());
  // Further processing...
}
```

### 5. Rate Limiting

```typescript
// Rate limit middleware
import Ratelimit from "@upstash/ratelimit";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, "1 h"), // 10 requests per hour
});

export async function rateLimitMiddleware(req, res, next) {
  const identifier = `${req.userId}:${req.path}`;
  const { success } = await ratelimit.limit(identifier);
  
  if (!success) {
    return res.status(429).json({
      error: 'Rate limit exceeded'
    });
  }
  next();
}
```

### 6. CSRF Protection

```typescript
// Add CSRF token to all state-changing requests
import { generateToken, verifyToken } from '@/lib/csrf';

export async function POST(req: Request) {
  const csrfToken = req.headers.get('x-csrf-token');
  
  if (!verifyToken(csrfToken, req.session.csrfSecret)) {
    throw new ForbiddenError('Invalid CSRF token');
  }
  // Process request...
}
```

---

## Scalability & Performance

### Performance Optimization Strategies

#### 1. Frontend Caching
```typescript
// Next.js App Router - static generation + ISR
// Build-time: Static study plan templates (change rarely)
export const revalidate = 3600; // Revalidate every hour

// API response caching
const cache = new Map();
async function getCachedStudyPlan(studentId) {
  const cacheKey = `study-plan:${studentId}`;
  
  if (cache.has(cacheKey)) {
    return cache.get(cacheKey);
  }
  
  const plan = await fetchStudyPlan(studentId);
  cache.set(cacheKey, plan);
  
  // Clear cache after 5 minutes
  setTimeout(() => cache.delete(cacheKey), 5 * 60 * 1000);
  
  return plan;
}
```

#### 2. Database Query Optimization
```typescript
// N+1 query problem fix: Use JOIN instead of loop
// ❌ Bad:
for (const student of students) {
  const grades = await db.grades.where({ student_id: student.id });
  // N+1 queries
}

// ✅ Good:
const gradesMap = await db.grades
  .select('*')
  .whereIn('student_id', studentIds);
  // Single query with batch

// Use indexes on frequently filtered columns
CREATE INDEX idx_task_completions_student_date 
  ON task_completions(student_id, completion_date);
```

#### 3. API Response Pagination
```typescript
// All list endpoints paginate by default
GET /api/doubts?page=1&limit=20

interface PaginationMeta {
  page: number;
  limit: number;
  total: number;
  totalPages: number;
  hasMore: boolean;
}

response: {
  success: true,
  data: [...items],
  meta: { page: 1, limit: 20, total: 250, totalPages: 13, hasMore: true }
}
```

#### 4. Image Optimization
```typescript
// Use Next.js Image component with optimization
import Image from 'next/image';

<Image
  src={student.avatar_url}
  alt={student.name}
  width={100}
  height={100}
  quality={75}
  placeholder="blur"
  blurDataURL="data:image/..."
/>
```

### Horizontal Scaling Architecture

```
PRIMARY REGION (US-East)
  ├─ Vercel Deployment (Auto-scales 1-10 instances)
  ├─ Supabase Master DB (Replication enabled)
  └─ Redis primary (Upstash)

SECONDARY REGIONS
  ├─ EU-West: Edge function cache for GDPR
  ├─ APAC: Regional CDN caching
  └─ Auto-failover on primary outage
```

### Load Testing Results (Target)

| Metric | Target | Strategy |
|--------|--------|----------|
| Concurrent Users | 1,000+ | Auto-scaling + caching |
| P95 Latency | < 200ms | Query optimization + CDN |
| Database Connections | Max 100 | Connection pooling (PgBouncer) |
| Throughput | 10,000 req/s | Load balancing across regions |

---

## Monitoring & Observability

### Logging Strategy

```typescript
// Structured logging with context
import { logger } from '@/lib/logger';

logger.info('Student submitted doubt', {
  studentId: '123',
  doubtId: 'doubt-456',
  tenantId: 'tenant-789',
  category: 'tajweed',
  timestamp: new Date().toISOString(),
  userId: jwt.userId,
  requestId: req.id,
});

// Log aggregation in Datadog
logger.error('Database query failed', {
  query: 'SELECT * FROM students WHERE tenant_id = ?',
  duration: 5000, // ms
  error: err.message,
  severity: 'high',
});
```

### Metrics to Monitor

| Metric | Alert Threshold | Action |
|--------|-----------------|--------|
| API Error Rate | > 1% | Page on-call |
| P95 Latency | > 500ms | Scale up instances |
| Database CPU | > 80% | Query optimization + scale |
| Redis Memory | > 90% | Increase capacity |
| OTP Verify Failures | > 10% (hourly) | Check SMS provider |
| Disk Usage | > 85% | Cleanup old files |

### Alerting Rules

```yaml
# Datadog alerts
- name: "High API Error Rate"
  query: "avg:trace.web.request.errors{env:prod} > 0.01"
  alert_threshold: 5  # minutes
  notify: "pagerduty, slack"

- name: "Database Connection Pool Exhausted"
  query: "max:postgresql.connections{state:active} > 90"
  alert_threshold: 2  # minutes
  notify: "oncall, slack"
```

---

## Disaster Recovery & Backup

### Backup Strategy

| Component | Frequency | Retention | Type |
|-----------|-----------|-----------|------|
| PostgreSQL | Hourly | 30 days | Full + incremental |
| Storage (S3) | Daily | 90 days | Versioned snapshots |
| Configuration | Per deployment | 1 year | Git history |
| Secrets | On rotation | Latest 5 | Vault backup |

### Recovery Procedures

**Database Failure:**
```
1. Check Supabase dashboard for replication lag
2. If replicas available: Manual failover to replica
3. If corrupted: Restore from latest backup (1 hour RPO)
4. Run data validation checks
5. Notify customers via status page
```

**Storage Failure:**
```
1. Check Upstash CDN for cache hits (5-10% of requests served)
2. Failover to secondary S3 region
3. Sync missing files from backup
4. Monitor recovery progress
```

**Application Failure:**
```
1. Vercel auto-deploys to healthy region
2. Edge functions continue serving cached responses
3. Manual investigation of root cause
4. Deploy hotfix if needed
```

### High Availability Components

```
┌──────────────────────────────────────┐
│   Multi-Region Deployment            │
│   ┌────────────┬────────────┐        │
│   │ US (Primary)│EU (Standby)│        │
│   │ App + DB   │DB Replica  │        │
│   └────────────┴────────────┘        │
└──────────────────────────────────────┘
         Auto-failover via DNS
         (health checks every 30s)
```

---

## Schema Visualization

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "has"
    TENANTS ||--o{ STUDENTS : "has"
    TENANTS ||--o{ CLASSES : "has"
    TENANTS ||--o{ STUDY_PLAN_TEMPLATES : "has"
    
    USERS ||--o{ TEACHERS : "is"
    STUDENTS ||--o{ CLASS_ENROLLMENTS : "joins"
    CLASSES ||--o{ CLASS_ENROLLMENTS : "contains"
    CLASSES ||--o{ TEACHERS : "has"
    
    STUDY_PLAN_TEMPLATES ||--o{ STUDY_PLAN_TASKS : "contains"
    STUDENTS ||--o{ STUDENT_STUDY_PLANS : "has"
    STUDY_PLAN_TEMPLATES ||--o{ STUDENT_STUDY_PLANS : "applies"
    STUDY_PLAN_TASKS ||--o{ TASK_COMPLETIONS : "tracks"
    
    STUDENTS ||--o{ DOUBTS : "creates"
    TEACHERS ||--o{ DOUBTS : "responds"
    DOUBTS ||--o{ DOUBT_RESPONSES : "has"
    
    CLASSES ||--o{ ATTENDANCE : "tracks"
    STUDENTS ||--o{ ATTENDANCE : "records"
    
    STUDENTS ||--o{ GRADES : "receives"
    TEACHERS ||--o{ GRADES : "assigns"
    CLASSES ||--o{ GRADES : "for"
```

---

## Development Roadmap

### Phase 1 (Weeks 1-4): MVP Foundation
- [x] User authentication (OTP + Email/Password)
- [x] Database schema & migrations
- [x] Role-based access control
- [ ] Student dashboard (today's tasks)
- [ ] Teacher dashboard (class overview)
- [ ] Admin dashboard (basic analytics)

### Phase 2 (Weeks 5-8): Core Features
- [ ] Study plan template creation & application
- [ ] Attendance tracking
- [ ] Doubts/Q&A system
- [ ] Real-time notifications (WhatsApp integration)
- [ ] Report card generation

### Phase 3 (Weeks 9-12): Polish & Scale
- [ ] Performance optimization
- [ ] Mobile app (React Native / Flutter)
- [ ] Advanced analytics & insights
- [ ] Billing & subscription management
- [ ] Production deployment & monitoring

---

## Conclusion

This system architecture is designed to be:
- **Scalable:** Handle 10,000+ students per tenant, thousands of concurrent users
- **Secure:** Multi-tenant isolation, RLS, encrypted data, RBAC
- **Maintainable:** Modular services, clear separation of concerns
- **Reliable:** Automated backups, monitoring, disaster recovery

The architecture leverages Supabase for rapid backend development and Vercel for global deployment, enabling the ThinkTarteeb team to move from MVP to production quickly while maintaining enterprise-grade security and performance.
