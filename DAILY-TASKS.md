# 📅 Daily Task Breakdown — 8-Day Build Plan

> Each day is ~8 hours. Tasks are split into morning and afternoon blocks.  
> Expand each day and work top to bottom within each block.

---

## Day 1 — Supabase Setup + Full Schema + RLS Policies
**Focus:** Backend foundation  
**End-of-day goal:** Database is live with all tables, RLS enforced, seed data loaded. You can query it from a Next.js client and get back exactly the right rows for each role.

### Morning (4h) — DB Schema

- [ ] Create Supabase project, set region closest to users (e.g. `ap-southeast-1` for UAE/Gulf)
- [ ] Write migration: `tenants` table (id, name, slug, created_at)
- [ ] Write migration: `users` table (id, tenant_id, role ENUM['student','teacher','admin'], email, phone, created_at)
- [ ] Write migration: `students` table (id, user_id, tenant_id, name, phone, accountability_partner_id)
- [ ] Write migration: `classes` table (id, tenant_id, teacher_id, name, zoom_link, schedule_json)
- [ ] Write migration: `class_enrollments` table (student_id, class_id, tenant_id, enrolled_at)
- [ ] Write migration: `study_plan_templates` table (id, tenant_id, name, description, total_days)
- [ ] Write migration: `study_plan_tasks` table (id, template_id, tenant_id, day_number, title, description, task_type)
- [ ] Write migration: `task_completions` table (id, student_id, task_id, tenant_id, completed_at, notes)
- [ ] Write migration: `doubts` table (id, student_id, class_id, tenant_id, title, body, status ENUM['pending','resolved'], created_at)
- [ ] Write migration: `doubt_responses` table (id, doubt_id, teacher_id, tenant_id, body, created_at)
- [ ] Write migration: `attendance` table (id, student_id, class_id, tenant_id, session_date, status ENUM['present','absent','late'])
- [ ] Write migration: `grades` table (id, student_id, class_id, teacher_id, tenant_id, month, score, remarks)
- [ ] Write migration: `announcements` table (id, tenant_id, body, created_by, created_at)
- [ ] **Verify:** Every table has a `tenant_id` column — this is the multi-tenant fence

### Afternoon (4h) — RLS + Auth Config + Seed

- [ ] Enable Row Level Security on all tables in Supabase dashboard
- [ ] Write RLS policy: students read only their own tenant's data + only their own rows
- [ ] Write RLS policy: teachers read students/doubts/attendance only for their assigned classes
- [ ] Write RLS policy: admins read/write all data scoped to their tenant_id only
- [ ] Configure Supabase Auth: enable Phone + OTP provider (connect Twilio)
- [ ] Configure Supabase Auth: enable Email + Password provider
- [ ] Enable TOTP MFA option in Supabase Auth settings
- [ ] Set OTP expiry to 5 minutes, max attempts to 3 in Auth config
- [ ] Write `supabase/seed.sql`: 1 demo Islamic Center tenant
- [ ] Seed: 2 classes, 5 students, 2 teachers, 1 admin
- [ ] Seed: 1 study plan template with 14 days of tasks (e.g. "Juz 30 Review Plan")
- [ ] **Test (critical):** Run 3 SQL queries as student/teacher/admin role tokens — verify RLS blocks cross-role reads. **Do not proceed to Day 2 until this test passes.**

---

## Day 2 — Auth Flows + Middleware + All 3 Login Pages
**Focus:** Authentication system  
**End-of-day goal:** All 3 personas can log in from their correct entry point and land on their portal shell. Role mismatches return 403. Admin is blocked at the portal without TOTP.

### Morning (4h) — Middleware + Auth Library

- [ ] Install `@supabase/ssr`: `npm install @supabase/ssr`
- [ ] Create `lib/supabase/client.ts` — browser Supabase client
- [ ] Create `lib/supabase/server.ts` — server-side Supabase client (uses cookies)
- [ ] Create `lib/supabase/middleware.ts` — Supabase middleware helper
- [ ] Create `middleware.ts` at project root with the following stack:
  1. CORS check — reject unapproved origins
  2. JWT verify via Supabase — extract `role` and `tenant_id` from token
  3. Route guard: `/classroom/student/*` → role must be `student` | `/classroom/teacher/*` → `teacher` | `/admin/*` → `admin` — else return 403
  4. Tenant injection — attach `tenant_id` to request headers for downstream DB queries
  5. Admin MFA gate — if `role=admin` and `mfa_verified=false` → redirect to `/auth/mfa-setup`
  6. Rate limiting — 10 req/min on `/auth/*` routes per IP
- [ ] Create `lib/auth/AuthService.ts` with methods:
  - `generateOTP(phone, tenantId)`
  - `verifyOTP(phone, otp, tenantId)`
  - `createSession(userId)`
  - `validateToken(token)`
  - `logout(sessionId)`
  - `revokeAllSessions(userId)`

### Afternoon (4h) — Login Pages UI

- [ ] **Landing page:** Wire "Student Login" CTA → `/auth/student-login`, "Staff Login" CTA → `/auth/login`
- [ ] **`/auth/student-login`:**
  - Phone number input with country code selector
  - "Send OTP" button → calls `generateOTP`
  - 6-digit OTP input (auto-focus, numeric keyboard)
  - "Verify" button → calls `verifyOTP`
  - Show attempt count (1/3, 2/3) and 15-minute lockout message on 3rd fail
  - On success: detect role → redirect to correct portal
- [ ] **`/auth/login`:**
  - Email + password form for teachers and admins
  - Standard Supabase `signInWithPassword`
  - On success: detect role → redirect to correct portal
- [ ] **`/auth/mfa-setup`:**
  - Display TOTP QR code via `supabase.auth.mfa.enroll()`
  - 6-digit TOTP input for verification
  - On verify: call `supabase.auth.mfa.challengeAndVerify()`
  - On success: redirect to `/admin`
- [ ] Wire "Logout" button on all 3 portal shells → calls `supabase.auth.signOut()` → redirect to landing
- [ ] **Test:** Log in as each persona, verify correct landing page. Try accessing wrong portal as wrong role — confirm 403 redirect.

---

## Day 3 — Student Portal: Today's Tasks + Study Plan (Live Data)
**Focus:** Student core workflow  
**End-of-day goal:** A logged-in student sees real tasks from the DB for today's date, can tick them complete (persisted instantly), and sees their weekly progress bar updating live.

### Morning (4h) — API Routes + Hooks

- [ ] Create `app/api/classroom/tasks/today/route.ts` (GET)
  - Auth check: must be `role=student`
  - Query `task_completions` joined with `study_plan_tasks` for today's date + student's enrolled class
  - Return: array of tasks with `{ id, title, description, completed, completed_at, notes }`
- [ ] Create `app/api/classroom/tasks/[taskId]/complete/route.ts` (POST)
  - Auth check: validate student owns this task (via class_enrollment)
  - Upsert into `task_completions` with `completed_at = NOW()`
  - Return: updated task object
- [ ] Create `app/api/classroom/tasks/[taskId]/complete/route.ts` (DELETE) — for un-ticking
- [ ] Create `app/api/classroom/tasks/week/route.ts` (GET)
  - Return: 7-day array with `{ date, completed_count, total_count }` for progress bar
- [ ] Create `hooks/useTodayTasks.ts` — fetches tasks, handles optimistic tick/untick, revalidates on error

### Afternoon (4h) — Wire Existing UI

- [ ] Replace mock data in `app/classroom/student/page.tsx` with `useTodayTasks()` hook
- [ ] Checkbox tick → optimistic UI update (immediate) → POST to API → revalidate on response
- [ ] Show loading skeleton while tasks fetch (use existing Tailwind skeleton classes)
- [ ] Wire weekly progress bar to `/tasks/week` data (percentage calculation: completed/total × 100)
- [ ] Wire accountability partner card:
  - Query `class_enrollments` for partner's student record via `accountability_partner_id`
  - Display name + WhatsApp deep link (`https://wa.me/{phone}`)
- [ ] `app/classroom/student/study-plan/page.tsx`:
  - Fetch all tasks for current week grouped by day_number
  - Show each day as a collapsible section with task list + completion state
  - "Add note" inline text input per task → saves to `doubts` table with `category='task_note'`
- [ ] Wire announcement banner to `GET /api/announcements/latest` (simple query, no UI editor yet)

---

## Day 4 — Student Portal: Doubts + Classes + Zoom + Profile
**Focus:** Complete student workflow  
**End-of-day goal:** Student portal fully functional — doubts submitted and visible, class Zoom link works, profile editable. Student workflow is production-ready.

### Morning (4h) — Doubts API

- [ ] Create `app/api/doubts/route.ts` (POST) — create new doubt
  - Body: `{ title, body, class_id, task_id? }`
  - Insert into `doubts` table with `status='pending'`
  - Return created doubt with id
- [ ] Create `app/api/doubts/route.ts` (GET) — list student's own doubts
  - Query `doubts` joined with `doubt_responses` for response body + teacher name
  - Supports `?status=pending|resolved|all` query param
  - Return: array sorted by created_at DESC
- [ ] Wire `app/classroom/student/doubts/page.tsx`:
  - Replace mock data with real API calls
  - "Ask New Doubt" modal: title input + body textarea + submit → POST /api/doubts
  - Tabs: All / Pending / Resolved — filter via query param
  - Each doubt card: title, body, status badge (amber=pending, green=resolved), teacher response if exists
  - Empty state for "No doubts yet" with prompt to add one

### Afternoon (4h) — Classes + Profile

- [ ] Create `app/api/classroom/classes/my/route.ts` (GET)
  - Query `class_enrollments` joined with `classes` for student's enrolled classes
  - Include: class name, schedule JSON, zoom_link, teacher name
- [ ] Wire My Classes page:
  - Class cards with name, teacher, schedule display
  - "Join Class" button → `window.open(zoom_link)` — opens Zoom in new tab
  - Class detail: next session date calculated from schedule JSON
- [ ] Profile page — wire to real data:
  - Load name + phone from Supabase user session
  - Edit name: input → `supabase.auth.updateUser({ data: { name } })`
  - Edit phone: input → `supabase.auth.updateUser({ phone })` → OTP re-verify
  - Save button with loading state
- [ ] **Full end-to-end test:** Sign in as demo student → complete full daily workflow:
  - See today's tasks → tick 2 complete → add a note → submit a doubt → view My Classes → click Join Zoom → check profile — all with real DB data

---

## Day 5 — Teacher Portal: Daily Pulse + Students + Attendance
**Focus:** Teacher core workflow  
**End-of-day goal:** Teacher can log in, see which students completed today's tasks, who has unread doubts, view student list, and record attendance — all with live data.

### Morning (4h) — Teacher API Routes

- [ ] Create `app/api/teacher/pulse/today/route.ts` (GET)
  - Auth: `role=teacher`
  - For each student in teacher's classes: task completion % today, pending doubts count, last activity timestamp
  - Return: array of `{ student_id, name, completion_pct, pending_doubts, last_seen }`
- [ ] Create `app/api/teacher/students/route.ts` (GET)
  - Full student list for teacher's classes
  - Supports `?search=name` and `?class_id=x` query params
  - Return: students with enrollment date, completion stats, attendance rate
- [ ] Create `app/api/teacher/attendance/route.ts` (POST)
  - Body: `{ class_id, session_date, records: [{student_id, status}] }`
  - Upserts into `attendance` table — idempotent on (student_id, session_date)
- [ ] Create `app/api/teacher/attendance/[classId]/route.ts` (GET)
  - Returns calendar-style grid: 30 days × students with status per cell
  - Used to render the attendance calendar view
- [ ] Create `app/api/teacher/classes/route.ts` (GET) — teacher's assigned classes with Zoom link

### Afternoon (4h) — Wire Teacher UI

- [ ] Wire `app/classroom/teacher/page.tsx` Daily Pulse:
  - Replace mock cards with real student data from `/teacher/pulse/today`
  - Show completion % as a small progress bar per student
  - Pending doubts count badge — highlight students with `pending_doubts > 0` in amber
  - "Start Class" button → opens `zoom_link` in new tab
- [ ] Wire `app/classroom/teacher/students/page.tsx`:
  - Real student list with search input (debounced, hits API)
  - Status indicator: completed today (green dot), has pending doubt (amber dot), inactive (grey dot)
  - Click student → drawer/modal with their recent activity
- [ ] Attendance page (new route `app/classroom/teacher/attendance/page.tsx`):
  - Calendar grid — columns=dates, rows=students
  - Click any cell → cycle through Present / Absent / Late → POST to attendance API
  - Color codes: Present=green, Absent=red, Late=amber, Empty=grey
- [ ] Teacher profile: edit Zoom link for their class (saves to `classes.zoom_link`)

---

## Day 6 — Teacher Portal: Doubts Inbox + Grades + Report Cards
**Focus:** Complete teacher workflow  
**End-of-day goal:** Teacher can reply to student doubts, enter monthly grades, and generate PDF report cards. Teacher workflow is fully production-ready.

### Morning (4h) — Doubts + Grades API

- [ ] Create `app/api/teacher/doubts/route.ts` (GET)
  - All doubts from students in teacher's classes
  - Supports `?status=pending|resolved|all` query param
  - Returns: doubts with student name, class name, task reference if linked, existing responses
- [ ] Create `app/api/teacher/doubts/[doubtId]/reply/route.ts` (POST)
  - Body: `{ body }`
  - Insert into `doubt_responses`, update `doubts.status='resolved'`
  - Returns: updated doubt with response
- [ ] Create `app/api/teacher/grades/route.ts` (POST)
  - Body: `{ class_id, month, grades: [{student_id, score, remarks}] }`
  - Upserts into `grades` table per student
- [ ] Create `app/api/teacher/reports/[studentId]/route.ts` (GET)
  - Aggregates for a student: attendance % (present/total), task completion % (completed/assigned), latest grade + remarks
  - Returns combined object for PDF generation

### Afternoon (4h) — Wire UI + PDF Generation

- [ ] Wire doubts inbox `app/classroom/teacher/doubts/page.tsx` (new page):
  - Tabs: All / Pending / Resolved
  - Each doubt card: student name, class, title, body, timestamp
  - Inline reply textarea + "Send Reply" button → POST to `/teacher/doubts/[id]/reply`
  - "Mark Resolved" button (no reply needed)
  - "Archive" — moves to resolved tab
- [ ] Grades page `app/classroom/teacher/grades/page.tsx` (new page):
  - Month selector (current month default)
  - Table: one row per student, score input (0–100), remarks textarea
  - "Save All Grades" button → bulk POST to `/teacher/grades`
- [ ] Wire jsPDF report card to real API data:
  - "Generate Report" button on student row → fetches `/teacher/reports/[studentId]` → calls existing jsPDF template
  - Report includes: student name, month, attendance %, task completion %, grade, teacher remarks, center branding
  - "Export All (ZIP)" button → loop all students → generate PDFs → zip via `jszip` → download
- [ ] **End-to-end test:** Log in as demo teacher → view pulse → reply to a doubt → mark attendance → enter grades → generate PDF

---

## Day 7 — Admin Console: Full Center Management
**Focus:** Admin operations  
**End-of-day goal:** Admin can create study plan templates, apply them to classes, manage students and teachers, and view center-wide KPIs. Platform can fully onboard a real Islamic Center.

### Morning (4h) — Admin API Routes

- [ ] Create `app/api/admin/students/route.ts` (GET + POST)
  - GET: all students for tenant with search, filter by class, pagination
  - POST: create new student `{ name, phone, class_id }`
- [ ] Create `app/api/admin/students/[studentId]/route.ts` (PATCH + DELETE)
  - PATCH: update details
  - DELETE: **soft-delete only** — set `deactivated_at = NOW()`, never hard delete
- [ ] Create `app/api/admin/teachers/route.ts` (GET + POST)
  - POST invite: calls `supabase.auth.admin.inviteUserByEmail()` — sends Supabase invite email with set-password link
- [ ] Create `app/api/admin/classes/route.ts` (GET + POST)
  - POST: `{ name, teacher_id, zoom_link, schedule_json, capacity }`
- [ ] Create `app/api/admin/classes/[classId]/route.ts` (PATCH)
  - Update teacher assignment, Zoom link, schedule
- [ ] Create `app/api/admin/classes/[classId]/enroll/route.ts` (POST)
  - Body: `{ student_ids: [] }` — bulk enroll students into a class
- [ ] Create `app/api/admin/study-plans/route.ts` (GET + POST) — list/create templates
- [ ] Create `app/api/admin/study-plans/[templateId]/tasks/route.ts` (GET + POST + DELETE) — manage tasks
- [ ] Create `app/api/admin/study-plans/[templateId]/apply/route.ts` (POST)
  - Body: `{ class_id }` — bulk creates `task_completions` rows (as pending) for all enrolled students
- [ ] Create `app/api/admin/stats/route.ts` (GET)
  - Returns: total enrolled students, total classes, avg attendance %, avg task completion %, recent activity log

### Afternoon (4h) — Wire Admin UI

- [ ] Wire existing admin dashboard widgets to live `/api/admin/stats` data (replace all mock numbers)
- [ ] Study plan template builder `app/admin/study-plans/page.tsx`:
  - Templates list with "Create New Template" button
  - Template detail: day-by-day editor — add/edit/delete tasks per day number
  - "Apply to Class" dropdown → POST to `/apply` endpoint → success toast
- [ ] Students management `app/admin/students/page.tsx`:
  - Reuse existing `ParticipantsTable.tsx` component — wire to `/api/admin/students`
  - "Add Student" modal: name + phone + assign to class
  - "Deactivate" button (soft-delete) with confirmation dialog
- [ ] Teachers management `app/admin/teachers/page.tsx` (new):
  - Teachers list table
  - "Invite Teacher" modal: enter email → POST to `/api/admin/teachers` → "Invite sent" confirmation
- [ ] Classes management `app/admin/classes/page.tsx`:
  - Classes list with teacher name, student count, schedule
  - "Create Class" modal: name, assign teacher dropdown, Zoom link, schedule picker
  - "Enroll Students" action: multi-select students → POST to `/enroll`

---

## Day 8 — Bug Fix + End-to-End Testing + Vercel Deploy
**Focus:** Quality assurance and production deployment  
**End-of-day goal:** App is live on Vercel production URL. All 3 personas tested end-to-end with real demo data. Client can log in and use the app today.

### Morning (4h) — End-to-End Testing

**Student flow (test in order):**
- [ ] OTP login with demo student phone number
- [ ] See today's tasks from seed data (verify correct day's tasks appear)
- [ ] Tick 3 tasks complete — verify DB rows created in `task_completions`
- [ ] Un-tick 1 task — verify DB row deleted/nulled
- [ ] Add a doubt note to a task
- [ ] Go to Doubts page — submit a new doubt
- [ ] Go to My Classes — verify Zoom link opens correctly
- [ ] Check accountability partner card shows correct name + WA link
- [ ] Edit profile name — verify it persists on page refresh
- [ ] Logout — verify redirect to landing page

**Teacher flow (test in order):**
- [ ] Email + password login, then TOTP verification
- [ ] See Daily Pulse with demo student completion data
- [ ] Open doubts inbox — reply to the student's doubt submitted above
- [ ] Mark attendance for today's session (3 present, 1 absent)
- [ ] Enter monthly grades for all students with remarks
- [ ] Generate individual PDF report card — verify it downloads correctly
- [ ] Generate bulk class ZIP — verify all student PDFs inside
- [ ] Logout

**Admin flow (test in order):**
- [ ] Email + password + TOTP login
- [ ] View KPI dashboard — verify live numbers (not mock)
- [ ] Create a new study plan template with 3 days of tasks
- [ ] Create a new class and assign a teacher
- [ ] Enroll students into the new class
- [ ] Apply the study plan template to the class
- [ ] Verify students now see the new tasks in their study plan
- [ ] Deactivate a student — verify they can no longer log in
- [ ] Logout

**Security tests:**
- [ ] Take a student JWT and manually hit `/classroom/teacher/` — confirm 403 returned
- [ ] Take a teacher JWT and hit `/admin/` — confirm 403 returned
- [ ] Try accessing `/classroom/student/` without any JWT — confirm redirect to login

**Mobile responsive check:**
- [ ] Test student portal on 375px viewport (iPhone SE)
- [ ] Test teacher portal on 375px viewport
- [ ] Test admin portal on 768px viewport (tablet)

### Afternoon (4h) — Production Deploy

- [ ] Fix all bugs found in morning testing
- [ ] Run `npm run build` — fix any remaining TypeScript or build errors
- [ ] Add all environment variables to Vercel project settings:
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
  - `SUPABASE_SERVICE_ROLE_KEY`
  - `GOOGLE_VISION_API_KEY`
  - `NEXTAUTH_SECRET` (if using)
- [ ] Deploy to Vercel production: `vercel --prod`
- [ ] Run database migrations against production Supabase project
- [ ] Seed production DB with 1 real demo center account for client handoff
- [ ] Connect custom domain in Vercel (if client has one)
- [ ] Test the live production URL — full login flow for all 3 personas
- [ ] Write client handoff doc: how to add a teacher, create a class, apply a study plan
- [ ] Send client login credentials for their admin account
