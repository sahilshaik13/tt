# 🕌 ThinkTarteeb Quran Competition — SaaS Platform

> **A full-stack web platform for the Islamic Information Center (IIC) annual Quran Competition for new Muslims.**
> Built with **Next.js 16**, **React 19**, **Tailwind CSS 4**, and **TypeScript 5**, designed for Supabase integration. Now includes **E-Classroom SaaS** for schools.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Overview](#overview)
- [Current Status](#current-status)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Pages & Routes](#pages--routes)
  - [Landing Page](#landing-page)
  - [Registration](#registration)
  - [Student Portal](#student-portal)
  - [Teacher's Portal (Judge)](#teachers-portal-judge)
  - [E-Classroom: Student Portal](#e-classroom-student-portal)
  - [E-Classroom: Teacher Portal](#e-classroom-teacher-portal)
  - [Admin Portal](#admin-portal)
- [Button Logic & Page Interactions](#button-logic--page-interactions)
  - [Landing Page Buttons](#landing-page-buttons)
  - [Registration Form Buttons](#registration-form-buttons)
  - [Student Portal Buttons](#student-portal-buttons)
  - [Teacher's Portal Buttons](#teachers-portal-buttons)
  - [E-Classroom Interactions](#e-classroom-interactions)
  - [Admin Dashboard Buttons](#admin-dashboard-buttons)
  - [Admin Participants Page Buttons](#admin-participants-page-buttons)
  - [Admin Sidebar Navigation](#admin-sidebar-navigation)
  - [Participant Modal Buttons](#participant-modal-buttons)
- [API Endpoints](#api-endpoints)
- [Client-Side API Stubs](#client-side-api-stubs)
- [Data Models](#data-models)
- [Library Modules](#library-modules)
- [UI Components](#ui-components)
- [Admin Components](#admin-components)
- [Design System](#design-system)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Backend Integration Roadmap](#backend-integration-roadmap)
- [License](#license)

---

## Executive Summary

The **ThinkTarteeb Quran Competition SaaS** platform manages the full lifecycle of the IIC Quran recitation competition for new Muslims. The platform currently operates with a complete front-end powered by mock data, and is architected for seamless Supabase backend integration. It features **four portals**: a public registration system, a student recording/submission portal, a teacher's (judge) grading system, and a comprehensive admin dashboard with data visualization, participant management, and export capabilities.

**Key numbers:** 15+ pages/routes, 20+ UI components, 4 admin components, 8 library modules, 2 API endpoints, 3 export functions, 28 mock students, and 12+ interactive charts/widgets.

---

## Overview

The **ThinkTarteeb Quran Competition SaaS** platform manages the full lifecycle of a Quran recitation competition for new Muslims (converts), spanning:

1. **Registration** — Multi-step form with Emirates ID OCR, NMC certificate upload, auto-level detection based on Shahada date, and level-mismatch flagging.
2. **Student Portal** — Dashboard for recording/uploading recitations, selecting audio submissions, and tracking round progress (Qualifiers → Semi-Finals → Finals).
3. **Teacher's Portal (Judge)** — Dashboard listing students pending grading, with an audio player, waveform visualizer, and a 3-criteria grading system (Tajweed, Memorization, Voice & Melody).
4. **E-Classroom SaaS** — Dedicated portals for schools:
    - **Student Classroom**: Dashboard, My Classes, Study Plan, Doubts (Q&A), and Profile.
    - **Teacher Classroom**: Dashboard (Class Stats), My Students, Attendance, and Grading.
5. **Admin Portal** — Full administration dashboard with data visualization widgets, participant management table with filters/search/export, participant detail modal with verify/reject workflow, and communication & settings modules.

### Competition Levels

| Level | Eligibility (since Shahada) | Syllabus |
|-------|----------------------------|----------|
| 1 | Up to 6 months | Surah Al-Fatiha + Surah An-Nas to Surah An-Nasr |
| 2 | Up to 1 year | Surah Al-Fatiha + last 10 Surahs |
| 3 | Up to 2 years | Surah Al-Fatiha + Surah Az-Zilzal to Surah An-Nas |
| 4 | Up to 5 years | Surah Al-Fatiha + Surah Ash-Shams to Surah An-Nas |

### Competition Rounds

Each level progresses through: **Qualifiers** → **Semi-Finals** → **Finals**

---

## Current Status

> **Phase: Front-End Complete — Awaiting Supabase Integration**

| Module | Status | Notes |
|--------|--------|-------|
| Landing Page | ✅ Complete | ThinkTarteeb logos, Register CTA, teacher login link |
| Registration Form | ✅ Complete | 3-step wizard with validation, OCR, Emirates ID formatting, NMC upload |
| Student Portal | ✅ Complete | Recording, playback, upload, submission flow, delete modal |
| Student Content Library | 🟡 Planned | Placeholder "Coming Soon" page — will house learning materials |
| Teacher Dashboard | ✅ Complete | Student list with scrollable view (60vh), optimistic locking |
| Teacher Grading Page | ✅ Complete | Audio player, waveform, 3 sliders, total score, submit grade |
| Admin Dashboard | ✅ Complete | 7 widget cards: trend, levels, status, gender, nationality, transport, activity |
| Admin Participants | ✅ Complete | Searchable table, 3 filters, column visibility, row-click modal, CSV/PDF export |
| Admin Communication | 🟡 Planned | Placeholder — will manage WhatsApp & email automation |
| Admin Settings | 🟡 Planned | Placeholder — will manage global configuration & access control |
| API: `/api/register` | ⚠️ Stubbed | Validates payload, returns mock ID. Supabase insert code is pre-written (commented out) |
| API: `/api/ocr` | ✅ Complete | Google Vision integration ready (needs API key in `.env.local`) |
| Supabase Auth | ❌ Not started | Student/Teacher login, session management |
| Supabase Database | ❌ Not started | Tables: registrations, students, judges, recordings, grades |
| Supabase Storage | ❌ Not started | Buckets: passport-photos, emirates-ids, nmc, recordings |

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------| 
| Framework | Next.js (App Router) | 16.1.6 |
| UI Library | React | 19.2.3 |
| Language | TypeScript | 5.x |
| Styling | Tailwind CSS | 4.x |
| Charts | Recharts | 2.x |
| PDF Generation | jsPDF + jsPDF-AutoTable | Latest |
| Animations | tailwindcss-animate | 1.0.7 |
| Icons | lucide-react | 0.563.0 |
| CSS Utilities | clsx + tailwind-merge + class-variance-authority | Latest |
| Backend (planned) | Supabase (Auth + DB + Storage) | — |
| OCR | Google Cloud Vision API | v1 |

---

## Project Structure

```
quran-competition-saas/
├── app/
│   ├── page.tsx                          # Landing page (/)
│   ├── layout.tsx                        # Root layout (fonts, metadata)
│   ├── globals.css                       # Design system (Halo theme)
│   ├── favicon.ico
│   ├── register/
│   │   └── page.tsx                      # Multi-step registration form (1,231 lines)
│   ├── student/
│   │   ├── page.tsx                      # Student dashboard (506 lines)
│   │   └── content/
│   │       └── page.tsx                  # Content library (coming soon)
│   ├── judge/
│   │   ├── dashboard/
│   │   │   └── page.tsx                  # Teacher dashboard (student list)
│   │   └── grade/
│   │       └── [studentId]/
│   │           └── page.tsx              # Grading interface (316 lines)
│   ├── classroom/
│   │   ├── student/
│   │   │   ├── page.tsx                  # Student dashboard (progress & targets)
│   │   │   └── doubts/
│   │   │       └── page.tsx              # Q&A system
│   │   ├── teacher/
│   │   │   ├── page.tsx                  # Teacher dashboard (class stats)
│   │   │   └── students/
│   │   │       └── page.tsx              # Student list & management
│   ├── admin/
│   │   ├── layout.tsx                    # Admin layout (sidebar + main content)
│   │   ├── page.tsx                      # Dashboard home
│   │   ├── participants/
│   │   │   └── page.tsx                  # Participants management
│   │   ├── communication/
│   │   │   └── page.tsx                  # Communication center (planned)
│   │   └── settings/
│   │       └── page.tsx                  # System settings (planned)
│   └── api/
│       ├── register/
│       │   └── route.ts                  # POST /api/register
│       └── ocr/
│           └── route.ts                  # POST /api/ocr
├── components/
│   ├── admin/
│   │   ├── DashboardWidgets.tsx          # 7-widget dashboard (339 lines)
│   │   ├── ParticipantsTable.tsx         # Filterable participants table (370 lines)
│   │   ├── ParticipantModal.tsx          # Detail/edit modal (257 lines)
│   │   └── Sidebar.tsx                   # Navigation sidebar (100 lines)
│   ├── classroom/
│   │   └── shared/
│   │       ├── DesktopSidebar.tsx        # Persistent desktop navigation
│   │       └── MobileBottomNav.tsx       # Mobile navigation
│   └── ui/
│       ├── badge.tsx                     # Status badges
│       ├── button.tsx                    # Button (pill, outline, ghost, xl)
│       ├── card.tsx                      # Card + CardContent
│       ├── dialog.tsx                    # Modal dialog
│       ├── dropdown-menu.tsx             # Dropdown with checkbox items
│       ├── input.tsx                     # Form input
│       ├── label.tsx                     # Form label
│       ├── select.tsx                    # Custom select with smart placeholder
│       ├── slider.tsx                    # Custom slider (grading)
│       ├── table.tsx                     # Table components
│       └── textarea.tsx                  # Multiline text input
├── lib/
│   ├── types.ts                          # TypeScript interfaces
│   ├── api.ts                            # Client-side API stubs (mock)
│   ├── audio.ts                          # Audio utilities
│   ├── countries.ts                      # Full country list (250+)
│   ├── export-utils.ts                   # PDF/CSV export functions
│   ├── levels.ts                         # Level criteria + mismatch logic
│   ├── mock-data.ts                      # 28 students, 2 judges, 3 recordings
│   └── utils.ts                          # cn() utility
├── public/
│   └── assets/
│       └── ThinkTarteeb Logo.png
├── package.json
├── tsconfig.json
├── next.config.ts
├── postcss.config.mjs
└── eslint.config.mjs
```

---

## Pages & Routes

### Landing Page

| Route | File | Description |
|-------|------|-------------|
| `/` | `app/page.tsx` | Landing page — dual ThinkTarteeb logos (header left & right), "Register" CTA pill button, "Are you a judge?" link |

### Registration

| Route | File | Description |
|-------|------|-------------|
| `/register` | `app/register/page.tsx` | 3-step registration wizard (1,231 lines) with Emirates ID OCR, file uploads, and level selection |

**Registration Steps:**
1. **Step 1 — Personal Information:** First name, last name, Islamic name, gender, date of birth (triple `ScrollSelect`), nationality (`ScrollSelect` with search), Emirates ID (auto-formatted `784-XXXX-XXXXXXX-X`), passport photo upload
2. **Step 2 — Contact & Transport:** Mobile (country code + number), WhatsApp (country code + number, "same as mobile" toggle), email, city, transportation request (conditional address field)
3. **Step 3 — Islamic Journey & Level:** Shahada date, NMC certificate upload (optional), cert issue date, cert number, level selection (auto-calculated from Shahada date, manual override available), level mismatch warning

### Student Portal

| Route | File | Description |
|-------|------|-------------|
| `/student` | `app/student/page.tsx` | Dashboard — welcome, round progress, recording library, mic/upload, submission flow |
| `/student/content` | `app/student/content/page.tsx` | Content library — **Under Development** (Coming Soon placeholder). Will house learning materials, Surah guides, and practice resources for participants |

### Teacher's Portal (Judge)

| Route | File | Description |
|-------|------|-------------|
| `/judge/dashboard` | `app/judge/dashboard/page.tsx` | Student list with Grade buttons, scrollable (60vh), teacher profile below card |
| `/judge/grade/[studentId]` | `app/judge/grade/[studentId]/page.tsx` | Audio player with waveform, seekable progress, 3-criteria grading sliders |

### E-Classroom: Student Portal

| Route | File | Description |
|-------|------|-------------|
| `/classroom/student` | `app/(classroom)/classroom/student/page.tsx` | Dashboard — "My Progress", "Today's Target", and navigation to other tabs |
| `/classroom/student/doubts` | `app/(classroom)/classroom/student/doubts/page.tsx` | Q&A System — Tabs for All/Pending/Resolved, "Ask Doubt" button, status badges |

### E-Classroom: Teacher Portal

| Route | File | Description |
|-------|------|-------------|
| `/classroom/teacher` | `app/(classroom)/classroom/teacher/page.tsx` | Dashboard — Class stats, pending reviews, schedule |
| `/classroom/teacher/students` | `app/(classroom)/classroom/teacher/students/page.tsx` | Student List — Filterable list, Student Detail Modal (Notes, Attendance, Quick Actions) |

### Admin Portal

| Route | File | Description |
|-------|------|-------------|
| `/admin` | `app/admin/page.tsx` | Dashboard home — 7 widget cards, Export PDF button, Refresh button |
| `/admin/participants` | `app/admin/participants/page.tsx` | Participants management — searchable table, 3 filter dropdowns, CSV + PDF export |
| `/admin/communication` | `app/admin/communication/page.tsx` | **Under Development** — Will manage automated WhatsApp & email notifications to participants |
| `/admin/settings` | `app/admin/settings/page.tsx` | **Under Development** — Will manage global system configuration and access control |

---

## Button Logic & Page Interactions

### Landing Page Buttons

| Button | Location | Action |
|--------|----------|--------|
| **Register** | Center CTA (pill, xl size) | `<Link href="/register">` → navigates to the 3-step registration form. Has hover scale animation (`hover:scale-105`) and shadow glow |
| **Are you a judge?** | Below CTA (link variant) | `<Link href="/judge/login">` → navigates to teacher login (auth not yet implemented) |

### Registration Form Buttons

| Button | Location | Step | Action |
|--------|----------|------|--------|
| **Next** | Bottom-right of form | Steps 1 & 2 | Calls `validateStep(currentStep)` → checks all required fields for the current step. If validation passes, increments `step` state. If fails, highlights error fields with red borders |
| **Previous** | Bottom-left of form | Steps 2 & 3 | Decrements `step` state, returning to prior form step. No validation on back navigation |
| **Submit Registration** | Bottom-right of form | Step 3 | Calls `handleSubmit()` → (1) validates Step 3 fields → (2) constructs `RegistrationPayload` object → (3) converts uploaded files to base64 → (4) sends `POST /api/register` → (5) on success: shows confirmation with registration ID → (6) on error: displays error messages |
| **Scan Emirates ID** | Step 1, Emirates ID section | Step 1 | Opens device camera or file picker → captures image → converts to base64 → sends `POST /api/ocr` → auto-fills Emirates ID, name, DOB, and nationality fields from OCR result |
| **Same as Mobile** | Step 2, WhatsApp section | Step 2 | Copies mobile country code and number into WhatsApp fields |
| **Upload** (FileUploadBox) | Steps 1 & 3 | Various | Opens file picker with accept filter → shows preview for images, filename for PDFs → sets file in form state → shows processing spinner during file read |

### Student Portal Buttons

| Button | Location | Action |
|--------|----------|--------|
| **Record** (🎤) | Bottom action bar | Calls `startRecording()` → requests microphone via `navigator.mediaDevices.getUserMedia()` → creates `MediaRecorder` → begins capturing audio chunks → updates UI to show recording timer and waveform |
| **Stop Recording** | Bottom action bar (replaces Record when active) | Calls `stopRecording()` → stops `MediaRecorder` → assembles `Blob` from chunks → calls `generateWaveformData(blob)` via `AudioContext.decodeAudioData()` → calls `getBlobDuration(blob)` → saves recording via `saveRecording()` API stub (800ms simulated delay) |
| **Upload Audio** | Bottom action bar | Calls `handleFileUpload()` → opens file picker (accept: `audio/*`) → reads file as blob → generates waveform data → saves via `saveRecording()` API stub |
| **Select Audio** | Recording library | Calls `handleSelectAudioClick()` → toggles checkbox selection mode on recordings list → enables multi-select for bulk operations |
| **Play/Pause** | Each recording row | Calls `togglePlayback(recording)` → creates `Audio` element from blob URL → plays or pauses → updates `playingId` state → auto-resets on `onended` event |
| **Delete** | Each recording row (trash icon) | Calls `confirmDelete()` → opens confirmation modal → on confirm: calls `deleteRecording(id)` API stub (400ms delay) → removes from recordings list |
| **Submit for Judging** | Recording detail | Calls `handleSubmit()` → validates a recording is selected → calls `submitRecitation(studentId, recordingId)` API stub (600ms delay) → marks recording as submitted → shows success state |
| **Content Library** | Navigation link | `<Link href="/student/content">` → navigates to Coming Soon placeholder page |

### Teacher's Portal Buttons

| Button | Location | Action |
|--------|----------|--------|
| **Grade** | Each student row | Calls `handleGradeClick(studentId)` → (1) sets `claimingId` state (shows loading spinner on button) → (2) calls `claimStudentForGrading(judgeId, studentId)` API stub (200ms delay) with optimistic locking → (3) if claim succeeds: `router.push(/judge/grade/${studentId})` → (4) if claim fails (student already claimed by another teacher): shows alert "This student is currently being graded by another judge." and resets button |
| **Play/Pause** | Grading page, audio player | Calls `togglePlay()` → creates `Audio` element → plays from blob URL → updates seekable progress bar via `ontimeupdate` → auto-resets via `onended` |
| **Seek** | Grading page, progress bar | Calls `handleSeek(event)` → calculates click position relative to bar width → sets `audio.currentTime` to corresponding position → updates progress state |
| **Replay** | Grading page | Calls `handleReplay()` → resets `audio.currentTime = 0` → calls `audio.play()` → resets progress bar to start |
| **Tajweed Slider** | Grading page | Range 0–10 → updates `scores.tajweed` state → `totalScore` auto-calculates as sum of all 3 criteria |
| **Memorization Slider** | Grading page | Range 0–10 → updates `scores.memorization` state → `totalScore` auto-calculates |
| **Voice & Melody Slider** | Grading page | Range 0–10 → updates `scores.voice` state → `totalScore` auto-calculates |
| **Submit Grade** | Grading page, bottom | Calls `handleSubmitGrade()` → calls `submitGrade(judgeId, studentId, recitationId, scores)` API stub (600ms delay) → inserts into `MOCK_GRADES` array → navigates back to `/judge/dashboard` |

### E-Classroom Interactions

| Button | Location | Action |
|--------|----------|--------|
| **Ask a New Doubt** | Student Doubts Page | Opens form to submit a new question to the teacher |
| **View Response** | Student Doubts Page | Expands resolved doubt to show teacher's answer |
| **Message/Call** | Teacher Student Modal | Quick actions to contact student/parent (UI simulation) |
| **Add Note** | Teacher Student Modal | Adds a behavioral/academic note to student profile |

### Admin Dashboard Buttons

| Button | Location | Action |
|--------|----------|--------|
| **Export PDF** | Top-right header, outline variant | Calls `exportDashboardPDF()` from `lib/export-utils.ts` → (1) creates new `jsPDF` document → (2) adds title "QC26 Dashboard Report" with bold font → (3) adds generation timestamp → (4) draws horizontal separator line → (5) inserts **Summary table** (Total Registrations, Verified, Pending, Rejected, Incomplete, Male, Female, Require Transportation counts) via `autoTable()` with navy header → (6) inserts **Registrations by Level table** (Level 1–4 counts) with indigo header → (7) inserts **Nationality Distribution table** (sorted by count, descending) with gold header → (8) triggers browser download as `QC26_Dashboard_Report.pdf` |
| **Refresh** | Top-right header, outline variant | Currently a UI placeholder — no onClick handler wired. Will refresh dashboard data from Supabase when backend is connected |

### Admin Participants Page Buttons

| Button | Location | Action |
|--------|----------|--------|
| **CSV** | Top-right header, outline variant | Calls `exportParticipantsCSV(MOCK_STUDENTS)` → (1) builds CSV header row: `ID, Name, Email, Gender, Level, Status, Nationality, Round` → (2) maps each student to a CSV row with quoted fields → (3) joins all rows with newlines → (4) creates `Blob` with MIME type `text/csv` → (5) creates temporary `<a>` element with `download` attribute → (6) triggers download as `QC26_Participants_YYYY-MM-DD.csv` → (7) revokes object URL |
| **PDF** | Top-right header, outline variant | Calls `exportParticipantsPDF(MOCK_STUDENTS)` → (1) creates `jsPDF` in **landscape** orientation → (2) adds title "QC26 Participants List" → (3) adds participant count and date → (4) inserts full participant table via `autoTable()` with columns: ID, Name, Gender, Level, Nationality, Status, Round → (5) uses navy header, alternating row colors (`#F8FAFC`) → (6) triggers download as `QC26_Participants_YYYY-MM-DD.pdf` |
| **Search** | Filter toolbar, left side | Text input with search icon → on every keystroke: updates `globalFilter` state → filters table rows by matching against student `name`, `id`, or `email` (case-insensitive) |
| **Levels** (filter) | Filter toolbar | `<Select>` dropdown → options: All Levels, Level 1–4 → updates `filterLevel` state → re-filters table. Shows placeholder "Levels" when set to "all" |
| **Gender** (filter) | Filter toolbar | `<Select>` dropdown → options: All Genders, Male, Female → updates `filterGender` state → re-filters table. Shows placeholder "Gender" when set to "all" |
| **Status** (filter) | Filter toolbar | `<Select>` dropdown → options: All Statuses, Verified, Pending, Rejected, Incomplete → updates `filterStatus` state → re-filters table. Shows placeholder "Status" when set to "all" |
| **Reset** | Filter toolbar, after filters | Calls reset handler → sets all 3 filters to "all" and clears `globalFilter` → restores full table view |
| **Columns** | Filter toolbar, right side | `<DropdownMenu>` with `<DropdownMenuCheckboxItem>` for each column → toggles `visibleColumns[key]` state → shows/hides columns dynamically. Default visible: ID, Name, Gender, Nationality, Level, Time Since Muslim, Status, Grades, ID Card. Default hidden: Transport |
| **Table Row** (click) | Any participant row | Calls `handleRowClick(student)` → sets `selectedStudent` state → sets `modalOpen = true` → opens `<ParticipantModal>` with student data |

### Admin Sidebar Navigation

| Nav Item | Route | Icon | Active State |
|----------|-------|------|-------------|
| **Dashboard** | `/admin` | `LayoutDashboard` | Gold text + gold left border inset (`shadow-[inset_4px_0_0_0_#D4AF37]`) + `bg-white/10` |
| **Participants** | `/admin/participants` | `Users` | Same active style |
| **Communication** | `/admin/communication` | `MessageSquare` | Same active style |
| **Settings** | `/admin/settings` | `Settings` | Same active style |
| **Logout** | — | `LogOut` | Footer icon button — currently no handler (auth not implemented) |

### Participant Modal Buttons

| Button | Location | Action |
|--------|----------|--------|
| **Verified** | Competition Status section | Calls `handleVerify()` → sets `formData.verified = true` → button turns solid emerald green. When student is newly verified on save, triggers `sendWhatsAppNotification()` stub and `generateIDCard()` stub |
| **Rejected** | Competition Status section | Calls `handleReject()` → sets `formData.verified = false` → button turns solid red (destructive variant) |
| **Generate Manually** | ID Card section | Calls `generateIDCard(student.id)` stub → logs to console (future PDF/image generation). Only shown when card is not yet generated. Shows "Generated" (disabled) when already generated |
| **Cancel** | Footer, left | Closes modal without saving changes (`setIsOpen(false)`) |
| **Save Changes** | Footer, right (gold bg `#D4AF37`) | Calls `handleSave()` → (1) sets loading state → (2) simulates 800ms API delay → (3) if student was newly verified: triggers WhatsApp notification stub + ID card generation stub → (4) calls `onSave(formData)` callback → (5) closes modal |

**Modal Form Fields (Editable):**
- Full Name (text input)
- Gender (select: Male/Female)
- Mobile Number (display-only, disabled)
- Level (select: Level 1–4 with month ranges)
- Shahada Date, NMC Date, Time Since Muslim (display-only info card)
- Admin Notes (textarea)

---

## API Endpoints

### `POST /api/register`

Registration endpoint. Currently validates and returns a mock registration ID. Supabase integration code is pre-written and commented out.

**Request Body:**
```json
{
  "firstName": "string (required)",
  "lastName": "string (required)",
  "islamicName": "string (optional)",
  "gender": "male | female (required)",
  "dateOfBirth": "ISO date string (required)",
  "nationality": "string (required)",
  "emiratesId": "string (optional, format: 784-XXXX-XXXXXXX-X)",
  "mobileCountryCode": "string (required, e.g. +971)",
  "mobileNumber": "string (required)",
  "whatsappCountryCode": "string (required)",
  "whatsappNumber": "string (required)",
  "email": "string (required)",
  "city": "string (required)",
  "needsTransport": "boolean (required)",
  "address": "string (required if needsTransport=true)",
  "shahadaDate": "ISO date string (required)",
  "certIssueDate": "ISO date string (optional)",
  "certNumber": "string (optional)",
  "hasNMC": "boolean (required)",
  "selectedLevel": "number 1-4 (required)",
  "passportPhotoBase64": "string (optional, base64)",
  "emiratesIdFileBase64": "string (optional, base64)",
  "nmcFileBase64": "string (optional, base64)"
}
```

**Response (200):**
```json
{
  "success": true,
  "registrationId": "QC-1707123456789",
  "status": "complete | incomplete",
  "flagged": false,
  "flagReason": "string | undefined",
  "message": "Registration received successfully."
}
```

**Response (400):**
```json
{
  "success": false,
  "errors": ["First name is required", "..."]
}
```

**Validation Rules:**
- Required fields: firstName, lastName, gender, dateOfBirth, nationality, mobileNumber, whatsappNumber, email, city, shahadaDate, selectedLevel (1–4)
- Conditional: address required when `needsTransport = true`
- Status: `"complete"` if `hasNMC = true`, else `"incomplete"`

**Level Mismatch Flagging Logic:**
1. Calculates `monthsSinceShahadah` from Shahada date to now
2. Determines `eligibleLevel` by comparing months against level thresholds: `{1: 6mo, 2: 12mo, 3: 24mo, 4: 60mo}`
3. If `|selectedLevel - eligibleLevel| >= 2`, registration is flagged with reason: `"Selected Level X but Shahada date suggests Level Y. Substantial gap — requires IIC database verification."`

**Supabase Integration (commented out, ready to enable):**
- Uploads files to Supabase Storage buckets: `passport-photos/`, `emirates-ids/`, `nmc/`
- Inserts into `registrations` table with 25+ columns
- Requires `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`

---

### `POST /api/ocr`

Google Cloud Vision OCR endpoint for extracting text from Emirates ID images.

**Request Body:**
```json
{
  "image": "base64-encoded image (data URL or raw base64)"
}
```

**Response (200):**
```json
{
  "rawText": "Full OCR text output",
  "parsed": {
    "emiratesId": "784-1234-5678901-2",
    "name": "JOHN DOE",
    "dob": "1990-01-15",
    "nationality": "Indian"
  }
}
```

**Parsing Logic (step-by-step):**
1. Strips `data:image/xxx;base64,` prefix from input if present
2. Sends to Google Cloud Vision `TEXT_DETECTION` API
3. Extracts `fullTextAnnotation.text` from response
4. **Emirates ID extraction:** Regex `784-XXXX-XXXXXXX-X` → formats to `784-XXXX-XXXXXXX-X` pattern
5. **Name extraction:** Finds line matching `/^[A-Z\s]{4,}$/` (uppercase English, 4+ chars, no digits)
6. **DOB extraction:** Regex `DD/MM/YYYY` or `DD-MM-YYYY` → converts to `YYYY-MM-DD` ISO format
7. **Nationality extraction:** Matches against 15 keywords: Indian, Pakistani, Bangladeshi, Filipino, Egyptian, Jordanian, British, American, Nigerian, Indonesian, Emirati, Syrian, Yemeni, Sudanese, Somali

**Requires:** `GOOGLE_VISION_API_KEY` in `.env.local`

---

## Client-Side API Stubs

These functions in `lib/api.ts` use mock data with simulated delays. They are designed to be replaced with Supabase client calls:

| Function | Delay | Description | Supabase Replacement |
|----------|-------|-------------|---------------------|
| `getStudentById(id)` | 300ms | Fetch student by ID | `supabase.from('students').select().eq('id', id).single()` |
| `getRecordings(studentId)` | 300ms | List student's recordings | `supabase.from('recordings').select().eq('student_id', id)` |
| `saveRecording(studentId, blob, duration, waveform)` | 800ms | Upload + save recording | Upload to Storage → insert row |
| `deleteRecording(id)` | 400ms | Delete a recording | `supabase.from('recordings').delete().eq('id', id)` |
| `submitRecitation(studentId, recordingId)` | 600ms | Submit for judging | Update `submissions` table |
| `getJudgeById(id)` | 200ms | Fetch judge by ID | `supabase.from('judges').select().eq('id', id).single()` |
| `getStudentsForJudge(judgeId)` | 500ms | List pending students | Query with gender filter + ungraded |
| `claimStudentForGrading(judgeId, studentId)` | 200ms | Optimistic lock | Postgres advisory lock or `claimed_by` column |
| `getStudentSubmission(studentId)` | 300ms | Get submitted recording | `supabase.from('submissions').select()` |
| `submitGrade(judgeId, studentId, recitationId, scores)` | 600ms | Submit grade | Insert into `grades` table |

---

## Data Models

### `Student`
```typescript
interface Student {
  id: string;                // Format: "QC26-XXX"
  name: string;
  email: string;
  gender: "Male" | "Female";
  level: "1" | "2" | "3" | "4";
  verified: boolean;
  status: "verified" | "pending" | "rejected" | "incomplete_data";
  currentRound: "qualifiers" | "semi_finals" | "finals";
  nationality?: string;
  profileImage?: string;
}
```

### `Judge`
```typescript
interface Judge {
  id: string;
  name: string;
  email: string;
  gender: "Male" | "Female";
  assignedLevel?: "1" | "2" | "3" | "4";
}
```

### `Recording`
```typescript
interface Recording {
  id: string;
  studentId: string;
  blobUrl: string;
  duration: number;           // seconds
  timestamp: number;          // Date.now()
  waveformData: number[];     // 50 normalized values (0-1)
  title?: string;
}
```

### `Grade`
```typescript
interface Grade {
  id: string;
  judgeId: string;
  studentId: string;
  recitationId: string;
  scores: GradeCriteria;
  totalScore: number;         // 0-30
  timestamp: number;
  comments?: string;
}

interface GradeCriteria {
  tajweed: number;            // 0-10
  memorization: number;       // 0-10
  voice: number;              // 0-10
}
```

### `RegistrationPayload` (API-only)
```typescript
interface RegistrationPayload {
  firstName: string;
  lastName: string;
  islamicName?: string;
  gender: "male" | "female";
  dateOfBirth: string;
  nationality: string;
  emiratesId?: string;
  mobileCountryCode: string;
  mobileNumber: string;
  whatsappCountryCode: string;
  whatsappNumber: string;
  email: string;
  city: string;
  needsTransport: boolean;
  address?: string;
  shahadaDate: string;
  certIssueDate?: string;
  certNumber?: string;
  hasNMC: boolean;
  selectedLevel: number;
  passportPhotoBase64?: string;
  emiratesIdFileBase64?: string;
  nmcFileBase64?: string;
}
```

---

## Library Modules

### `lib/types.ts`
Core TypeScript interfaces (`Student`, `Judge`, `Recording`, `Grade`, `GradeCriteria`). Type aliases for `Level`, `Gender`, `RoundStatus`.

### `lib/api.ts`
10 async client-side API stubs with simulated network latency (200–800ms). Each function has a JSDoc comment indicating the future Supabase call. Includes optimistic locking via in-memory `Set` for teacher student claims (auto-releases after 5 minutes).

### `lib/audio.ts`
3 utility functions:
- **`formatDuration(seconds)`** — Converts seconds to `M:SS` format
- **`generateWaveformData(blob, samples=50)`** — Uses `AudioContext.decodeAudioData()` to extract peak amplitudes and normalize to 0–1 range
- **`getBlobDuration(blob)`** — Creates a temporary `<audio>` element to read `duration` from metadata

### `lib/countries.ts`
Full list of 250+ countries with ISO codes, names, dial codes, and flag emojis. Used by the registration form's nationality dropdown and phone country code selector. Sorted alphabetically with UAE pre-selected as default.

### `lib/export-utils.ts`
3 export functions for data downloads:
- **`exportDashboardPDF()`** — Generates a full dashboard summary PDF with Summary, Level Distribution, and Nationality Distribution tables. Uses `jsPDF` + `autoTable`.
- **`exportParticipantsCSV(data)`** — Generates a CSV file with headers: ID, Name, Email, Gender, Level, Status, Nationality, Round. Creates blob, triggers download via temporary anchor element.
- **`exportParticipantsPDF(data)`** — Generates a landscape PDF table of all participants with alternating row colors.

### `lib/levels.ts`
Competition level logic:
- **`levels[]`** — Array of 4 level objects with `id`, `name`, `maxMonths`, `label`, `syllabus`
- **`monthsSinceShahadah(date)`** — Calculates elapsed months
- **`getEligibleLevel(date)`** — Returns the highest level student qualifies for
- **`checkLevelMismatch(claimedDate, nmcDate, selectedLevel)`** — Flags registrations where NMC date and Shahada date imply ≥2 level difference

### `lib/mock-data.ts`
Pre-populated test data:
- **28 students** (14 male, 14 female, across levels 1–4, various verification states, 13 nationalities: Pakistani, Nigerian, Indian, Filipino, British, Bangladeshi, American, Syrian, Senegalese, Ghanaian, Somali, Chinese, Brazilian)
- **2 judges** (1 male: Amir Al-Qari, 1 female: Sarah Al-Hafiz)
- **3 recordings** (2 for student `QC26-001`, 1 for student `QC26-004`, with random waveform data)
- **0 grades** (empty array, populated at runtime via `submitGrade()`)

### `lib/utils.ts`
Single `cn()` utility combining `clsx` and `tailwind-merge` for conditional class names.

---

## UI Components

All components are in `components/ui/` and follow the Shadcn UI pattern:

| Component | File | Variants / Notes |
|-----------|------|-----------------|
| **Badge** | `badge.tsx` | `default`, `secondary`, `destructive`, `outline` variants |
| **Button** | `button.tsx` | `default`, `destructive`, `outline`, `secondary`, `ghost`, `link`, `pill`; sizes: `default`, `sm`, `lg`, `xl`, `icon` |
| **Card** | `card.tsx` | `Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, `CardFooter` |
| **Dialog** | `dialog.tsx` | `Dialog`, `DialogTrigger`, `DialogContent`, `DialogHeader`, `DialogTitle`, `DialogFooter` — uses portal overlay |
| **DropdownMenu** | `dropdown-menu.tsx` | `DropdownMenu`, `DropdownMenuTrigger`, `DropdownMenuContent`, `DropdownMenuCheckboxItem` — click-outside-to-close |
| **Input** | `input.tsx` | Standard form input with focus ring |
| **Label** | `label.tsx` | Form label with peer-disabled styling |
| **Select** | `select.tsx` | Custom `<Select>`, `<SelectTrigger>`, `<SelectValue>`, `<SelectContent>`, `<SelectItem>` — smart placeholder shows muted text when value is "all" or empty |
| **Slider** | `slider.tsx` | Custom range slider with label, numeric input, min/max display |
| **Table** | `table.tsx` | `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell` |
| **Textarea** | `textarea.tsx` | Multiline text input with focus ring |

### Registration-Specific Components (inline in `register/page.tsx`)

| Component | Description |
|-----------|-------------|
| **CountryCodeSelect** | Flag + dial code dropdown with search (250+ countries) |
| **ScrollSelect** | Apple-style compact dropdown showing ~7 items with scroll |
| **DateSelector** | Day/Month/Year triple dropdown using ScrollSelect |
| **FileUploadBox** | Drag-and-drop file upload with preview and processing state |

---

## Admin Components

All components are in `components/admin/`:

### `DashboardWidgets.tsx` (339 lines)

Renders a 3-row widget grid layout with 7 cards:

**Row 1 (200px height):**
| Widget | Span | Content |
|--------|------|---------|
| Registration Trend | `col-span-4` | Total count (bold 3xl), "+X this week" badge (emerald), sparkline area chart (last 7 days: Sat–Fri), indigo gradient fill |
| Level Distribution | `col-span-8` | Grouped bar chart (Levels 1–4), each bar color-coded (indigo/teal/orange/gold), rounded top corners, vertical label inside bars |

**Row 2 (220px height):**
| Widget | Span | Content |
|--------|------|---------|
| Application Status | `col-span-4` | Donut pie chart (verified=green, pending=amber, rejected=red, incomplete=slate) + status legend with counts |
| Gender Distribution | `col-span-4` | Donut pie chart (male=blue, female=pink) with **total student count displayed in center** (custom `CenterLabel` component) + bottom legend |
| Nationality Distribution | `col-span-4` | Full pie chart (13 nationalities, 13-color palette), top 6 nationalities listed with percentages, "+N more" indicator |

**Row 3 (160px height):**
| Widget | Span | Content |
|--------|------|---------|
| Transport Required | `col-span-4` | Bus icon (amber), count (bold 3xl), "of X registrations" subtitle, amber gradient background |
| Recent Activity | `col-span-8` | Scrollable activity feed with 4 mock events (registered, verified, submitted recording), avatar initials, timestamp, "Live" indicator |

### `ParticipantsTable.tsx` (370 lines)

Full-featured participant management table:
- **10 configurable columns:** Student ID, Name, Gender, Nationality, Level (with badge), Time Since Muslim, Status (with icon+color: verified=emerald, pending=amber, rejected=red, incomplete=slate), Grades (avg), ID Card (green/red dot), Transport (bus icon)
- **Column visibility toggle:** Dropdown with checkboxes, 9 columns visible by default, Transport hidden
- **3 filter dropdowns:** Level (1–4), Gender (Male/Female), Status (Verified/Pending/Rejected/Incomplete)
- **Free text search:** Searches across name, ID, and email
- **Reset button:** Clears all filters and search
- **Scrollable body:** All filtered results display in scrollable container (no pagination)
- **Row click:** Opens `ParticipantModal` with student data
- **Footer:** Shows "Showing X of Y participants"

### `ParticipantModal.tsx` (257 lines)

Two-column dialog for viewing/editing participant details:
- **Left column:** Personal Info — Full Name (editable), Gender (select), Mobile Number (display-only)
- **Right column:** Competition Status — Level (select 1–4), Shahada/NMC dates and Time Muslim (info card), Verification toggle (Verify/Reject buttons)
- **Full-width section:** Admin Notes (textarea), Digital ID Card status with manual generation button
- **Footer:** Cancel and Save Changes (gold #D4AF37 background)
- **Side effects on save:** If student newly verified → triggers `sendWhatsAppNotification()` stub + `generateIDCard()` stub

### `Sidebar.tsx` (100 lines)

Fixed navy sidebar (`#0F172A`) with:
- **Logo:** ThinkTarteeb logo with configurable scale, offset X/Y, and base dimensions
- **Navigation:** 4 items (Dashboard, Participants, Communication, Settings) with active state detection via `usePathname()`
│   ├── user profile                                # Admin avatar (initials "AD"), name "Admin", email "admin@iic.ae", logout icon button

### E-Classroom Components

All components are in `components/classroom/`:

### `DesktopSidebar.tsx`
Persistent sidebar for desktop views (>768px):
- **Branding:** "Markaz" logo with "E-CLASSROOM" subtitle
- **Navigation:** Configurable items based on user role (Student/Teacher)
- **Footer:** "Powered by ThinkTarteeb" branding
- **Responsive:** Hidden on mobile, utilizes empty layout space on desktop

### `MobileBottomNav.tsx`
Bottom navigation bar for mobile views (<768px):
- **Layout:** Fixed bottom position, grid layout for equal spacing
- **Interaction:** Active state highlighting, simplified icons


---

## Design System

The design system is defined in `app/globals.css` using Tailwind CSS 4's `@theme` directive (code name: **Halo**).

### Color Palette

| Token | Value |
|-------|-------|
| `--color-primary` | `#5749F4` (indigo) |
| `--color-background` | `#FFFFFF` (white) |
| `--color-foreground` | `#2A2933` |
| `--color-card` | `#FFFFFF` |
| `--color-muted` | `#F5F5F5` |
| `--color-destructive` | `#CC3314` |
| `--color-success` | `#A1E5A1` |
| `--color-sidebar` | `#0F172A` (navy) |

### Admin Color Accents

| Purpose | Color |
|---------|-------|
| Active nav / CTA | `#D4AF37` (gold) |
| Level 1 bars | `#5749F4` (indigo) |
| Level 2 bars | `#2A9D8F` (teal) |
| Level 3 bars | `#E76E50` (orange) |
| Level 4 bars | `#E9C46A` (gold) |
| Male chart | `#3B82F6` (blue) |
| Female chart | `#EC4899` (pink) |

### Border Radius

| Token | Value |
|-------|-------|
| `--radius` | `1.5rem` (base) |
| `--radius-xl` | `40px` |
| `--radius-pill` | `9999px` |

### Branding

The ThinkTarteeb logo is displayed across all pages. Logo sizes are controlled by `LOGO_SCALE` constants (default: `2.0x` for public pages, `1.0x` for admin sidebar).

---

## Environment Variables

Create a `.env.local` file in the project root:

```bash
# ── Google Cloud Vision (OCR for Emirates ID) ──
GOOGLE_VISION_API_KEY=your_google_vision_api_key

# ── Supabase (not yet connected) ──
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 18.x
- **npm** ≥ 9.x
- Google Cloud Vision API key (for OCR feature)

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd quran-competition-saas

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
# Edit .env.local with your API keys
```

### Development

```bash
# Start development server
npm run dev
# → http://localhost:3000
```

### Production Build

```bash
# Build for production
npm run build

# Start production server
npm start
```

### Linting

```bash
npm run lint
```

---

## Backend Integration Roadmap

### Phase 1: Supabase Setup
- [ ] Create Supabase project
- [ ] Define database schema (tables: `registrations`, `students`, `judges`, `recordings`, `grades`, `submissions`)
- [ ] Create Storage buckets (`passport-photos`, `emirates-ids`, `nmc`, `recordings`)
- [ ] Configure Row Level Security (RLS) policies

### Phase 2: Authentication
- [ ] Implement Supabase Auth for students (email/password or magic link)
- [ ] Implement Supabase Auth for teachers (invite-only)
- [ ] Implement Supabase Auth for admin (role-based)
- [ ] Add auth middleware to protected routes (`/student/*`, `/judge/*`, `/admin/*`)
- [ ] Add session management and logout

### Phase 3: Registration Integration
- [ ] Uncomment Supabase code in `/api/register`
- [ ] Wire file uploads to Supabase Storage
- [ ] Store registration records in database
- [ ] Implement duplicate detection (email, Emirates ID)

### Phase 4: Student Portal Integration
- [ ] Replace `lib/api.ts` stubs with Supabase client calls
- [ ] Upload recordings to Supabase Storage
- [ ] Store recording metadata in database
- [ ] Implement real submission flow (one recording per round)

### Phase 5: Teacher Portal Integration
- [ ] Replace mock data with Supabase queries
- [ ] Implement real optimistic locking via Postgres
- [ ] Stream audio from Supabase Storage
- [ ] Store grades and compute rankings

### Phase 6: Admin Portal Completion
- [ ] Connect dashboard widgets to live Supabase data
- [ ] Wire participants table to database queries
- [ ] Implement participant verification workflow with real persistence
- [ ] Build Communication Center (WhatsApp + email automation via Interakt/Twilio)
- [ ] Build Settings page (registration window, competition dates, access roles)
- [ ] Wire Refresh button to re-fetch dashboard data
- [ ] Wire Logout button to Supabase Auth signout

### Phase 7: Additional Features
- [ ] Messaging App
- [ ] ID card PDF generation
- [ ] Content library population
- [ ] Multi-language support (English + Arabic)

---

## License

This project is proprietary software built by **ThinkTarteeb**.

All rights reserved © 2026.
