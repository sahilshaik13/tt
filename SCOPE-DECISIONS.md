# 📦 Scope Decisions — What Ships vs What's Deferred

> 8 days forces ruthless prioritization. Every PRD feature is accounted for below — nothing is forgotten, only scheduled. Features deferred to post-launch are typically 3rd-party integrations or admin utilities that don't block the core user workflows.

---

## Your Biggest Advantage

The frontend already exists. All 3 portal shells, sidebar navigation, UI components, the admin table (`ParticipantsTable.tsx`), and the jsPDF integration are pre-built. **Days 3–7 are wiring real Supabase data into components that already render.** Without this, 8 days would not be achievable.

---

## In Scope — Ships on Day 8 ✅

### Authentication & Security
- [x] Student phone + OTP login (passwordless)
- [x] Teacher email + password login (invite-only)
- [x] Admin email + password + mandatory TOTP MFA
- [x] Role-based route guards via `middleware.ts`
- [x] Multi-tenant RLS — full data isolation per Islamic Center
- [x] Session expiry per role (student 7d / teacher 24h / admin 8h)
- [x] OTP rate limiting (3 attempts → 15-min lockout)

### Student Portal
- [x] Dashboard with today's assigned tasks (from study plan)
- [x] Tick tasks complete with optimistic UI update
- [x] Weekly progress bar (completed/total per day)
- [x] Add notes/doubts inline per task
- [x] Submit a doubt to teacher via Doubts page
- [x] View teacher responses on doubts (All / Pending / Resolved tabs)
- [x] My Classes — enrolled class cards with schedule
- [x] "Join Class" button — Zoom deep link
- [x] Accountability partner card (name + WhatsApp link)
- [x] Announcement banner (admin-seeded)
- [x] Edit profile (name, phone)
- [x] Logout

### Teacher Portal
- [x] Dashboard "Daily Pulse" — per-student completion %, pending doubts count
- [x] Student list with search and status indicators
- [x] Doubts inbox — read, reply inline, mark resolved, archive
- [x] Attendance calendar — mark present / absent / late per session
- [x] Monthly grades entry (score + remarks per student)
- [x] One-click individual PDF report card
- [x] Bulk class PDF export (ZIP download)
- [x] Set Zoom link for class in profile settings
- [x] Logout

### Admin Portal
- [x] Live KPI dashboard (enrollment, attendance %, task completion %)
- [x] Study plan template builder (day-by-day task editor)
- [x] "Apply template to class" — bulk assigns tasks to all enrolled students
- [x] Create / edit classes (name, teacher, Zoom link, capacity)
- [x] Invite teachers by email (Supabase invite email)
- [x] Add / deactivate students (soft-delete only — no hard deletes)
- [x] Enroll students into classes (bulk)
- [x] Logout

---

## Post-Launch — Week After Delivery (~Days 9–14) 🔄

These are not blocking the core workflows but are in the PRD. They ship the following week.

### WhatsApp Automation (Highest priority post-launch)
- [ ] Interakt or Twilio WhatsApp Business API integration
- [ ] "Class starts in 1 hour" automated reminder (with Zoom link)
- [ ] "Don't forget your logbook today!" daily nudge
- [ ] Teacher doubt reply → WhatsApp notification to student
- [ ] Message delivery status tracking
- [ ] Message templates manager in admin

> **Why deferred:** Interakt/Twilio WhatsApp Business API requires a separate approval process (24–72h) and sandbox testing. This is a full standalone integration day. It doesn't block any user workflow — students can still see everything in the app, they just won't get push notifications at launch.

### Content Library
- [ ] Teacher upload: PDFs, audio files, video links per class
- [ ] Student browse: class resources from teacher
- [ ] Supabase Storage bucket setup + file access RLS
- [ ] File size limits and type allowlist enforced server-side

### User Management Polish
- [ ] Bulk CSV student import (Admin → Students page)
- [ ] Forgot password / reset flow for teachers and admin
- [ ] New device login email alert for teachers ("wasn't me?" revoke link)
- [ ] Role reassignment UI (admin ↔ teacher)

### Communication Center
- [ ] Admin broadcast message to a class or entire center
- [ ] Scheduled announcements (publish at future date/time)
- [ ] Announcement banner admin UI (currently seeded manually)
- [ ] In-app notification bell

### Audit & Settings
- [ ] Audit log viewer UI in Admin Settings (logs are written from Day 1 — just needs a viewer)
- [ ] IP allowlist configuration in Admin Settings
- [ ] Organization profile settings page

---

## V2 — Explicitly Out of Scope (PRD Non-Goals) ❌

These are confirmed non-goals from the PRD. Do not build, do not promise.

| Feature | Reason |
|---------|--------|
| AI / automated recitation grading | Explicitly excluded in PRD v1 |
| Fee / payment collection | Explicitly excluded in PRD v1 |
| Gamification (badges, leaderboards, points) | Explicitly excluded in PRD v1 — progress bars only |
| Native iOS / Android app | Explicitly excluded — web app only, mobile responsive |
| Offline mode | Explicitly excluded — internet required |
| Arabic RTL layout | Post V2 — app launches in English |
| Multi-tenant self-service onboarding wizard | Post V2 — ThinkTarteeb manually onboards centers |
| Subscription & billing management | Post V2 — managed externally |

---

## PRD Coverage Map

Mapping every PRD section to where it's built:

| PRD Section | Ship Day | Where |
|-------------|----------|-------|
| 5.1 Digital Study Plan | Day 3 + Day 7 | Student tasks + Admin template builder |
| 5.2 Progress Tracking & Logbook | Day 3 | `task_completions` table + progress bar |
| 5.2 Doubts / Notes | Day 4 + Day 6 | Student submit + Teacher inbox + reply |
| 5.3 In-built Messaging (doubts relay) | Day 6 | Teacher reply → doubt_responses → student sees it |
| 5.3 Automated WhatsApp reminders | Post-launch | Interakt/Twilio integration |
| 5.4 Class Scheduling (Zoom) | Day 4 | Classes page "Join Class" → Zoom link |
| 5.5 Library | Post-launch | Supabase Storage + file management |
| 5.6 Report Card generation | Day 6 | jsPDF integration — individual + bulk |
| 6. Multi-tenancy | Day 1 | `tenant_id` on all tables + RLS policies |
| 6. Auth — Student OTP | Day 2 | Supabase Phone Auth |
| 6. Auth — Staff Email+Password | Day 2 | Supabase Email Auth |
