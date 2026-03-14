# 🎨 Application Wireframe & Information Architecture

> **Version:** 1.0  
> **Document Purpose:** Visual representation of UI/UX structure, user flows, and feature connectivity  
> **Audience:** UX/UI Designers, Frontend Developers, Product Managers

---

## Table of Contents

1. [Information Architecture (Sitemap)](#information-architecture-sitemap)
2. [User Flows](#user-flows)
3. [Screen Wireframes](#screen-wireframes)
4. [Component Library](#component-library)
5. [Navigation Patterns](#navigation-patterns)
6. [Feature Connectivity Map](#feature-connectivity-map)
7. [Responsive Design Strategy](#responsive-design-strategy)
8. [Accessibility Guidelines](#accessibility-guidelines)

---

## Information Architecture (Sitemap)

### Full Application Sitemap

```
ThinkTarteeb E-Classroom
│
├── 🔓 PUBLIC (Unauthenticated)
│   ├── Landing Page
│   │   └── CTAs: Register / Login
│   ├── Register (Multi-step)
│   │   ├── Step 1: Personal Info
│   │   ├── Step 2: Contact & Transport
│   │   └── Step 3: Islamic Journey & Level
│   └── Login
│       ├── Staff Login (Email + Password)
│       └── Student Login (OTP)
│
├── 🔒 AUTHENTICATED
│   │
│   ├── 👨‍🎓 STUDENT PORTAL
│   │   ├── Dashboard
│   │   │   ├── Today's Highlights (5 tasks)
│   │   │   ├── Weekly Progress Chart
│   │   │   ├── Accountability Partner
│   │   │   └── Announcement Banner
│   │   ├── My Classes
│   │   │   ├── Class List (Cards)
│   │   │   ├── Class Details Modal
│   │   │   └── Join Class (Zoom)
│   │   ├── Study Plan
│   │   │   ├── Weekly View
│   │   │   ├── Task Detail (Expand/Collapse)
│   │   │   ├── Mark Complete
│   │   │   └── Add Notes
│   │   ├── Doubts / Q&A
│   │   │   ├── Ask New Doubt (Modal)
│   │   │   ├── Doubts List (Tabs: All/Pending/Resolved)
│   │   │   ├── Doubt Detail View
│   │   │   └── View Teacher Response
│   │   ├── Profile
│   │   │   ├── Edit Profile
│   │   │   ├── Change Password
│   │   │   └── Logout
│   │   └── Messages (built-in chat)
│   │       ├── Conversations List
│   │       ├── Chat with Teacher
│   │       └── Notifications
│   │
│   ├── 👨‍🏫 TEACHER PORTAL
│   │   ├── Dashboard
│   │   │   ├── Class Stats Cards
│   │   │   ├── Daily Attendance Summary
│   │   │   ├── Pending Reviews
│   │   │   ├── Recent Grades
│   │   │   └── Quick Actions
│   │   ├── My Classes
│   │   │   ├── Classes List (Tabs by Level)
│   │   │   ├── Class Overview
│   │   │   ├── Add Class (Modal)
│   │   │   └── Edit Class Settings
│   │   ├── Students
│   │   │   ├── Students List (Searchable, Filterable)
│   │   │   ├── Student Detail Card
│   │   │   ├── Record Attendance
│   │   │   ├── Submit Grades
│   │   │   └── Add Notes
│   │   ├── Attendance
│   │   │   ├── Calendar View
│   │   │   ├── Session-wise Attendance
│   │   │   ├── Mark Attendance
│   │   │   └── Export Attendance Report
│   │   ├── Doubts / Q&A
│   │   │   ├── Pending Doubts (Inbox)
│   │   │   ├── Doubt Detail
│   │   │   ├── Reply with Resources
│   │   │   ├── Mark Resolved
│   │   │   └── Archive
│   │   ├── Grading
│   │   │   ├── Monthly Grade Sheet
│   │   │   ├── Grade Entry Form
│   │   │   ├── Comments Management
│   │   │   └── Bulk Export Grades
│   │   ├── Reports
│   │   │   ├── Class Performance Report
│   │   │   ├── Individual Student Report
│   │   │   ├── Attendance Summary
│   │   │   └── Export (PDF/CSV)
│   │   ├── Messages
│   │   │   ├── Conversations
│   │   │   ├── Direct Message Student
│   │   │   └── Broadcast Message to Class
│   │   └── Profile
│   │       ├── Edit Profile
│   │       ├── Management Calendar (Zoom links, Office hours)
│   │       └── Logout
│   │
│   └── 🏛️ ADMIN PORTAL (Tenant Admin)
│       ├── Dashboard
│       │   ├── KPI Cards (Enrollment, Classes, Teachers, Completion Rate)
│       │   ├── Charts (Registrations Trend, Levels, Gender, Nationality)
│       │   ├── Recent Activity Feed
│       │   ├── Quick Stats
│       │   └── Export Dashboard Report
│       ├── Students
│       │   ├── All Students List (Advanced Filters)
│       │   ├── Student Detail Page
│       │   ├── Bulk Actions (Assign to Class, Export)
│       │   ├── Add New Student
│       │   └── Deactivate/Reactivate Student
│       ├── Teachers
│       │   ├── Teachers List
│       │   ├── Teacher Detail View
│       │   ├── Assign Teachers to Classes
│       │   ├── Add New Teacher
│       │   └── Teacher Performance Metrics
│       ├── Classes
│       │   ├── Classes List (By Level)
│       │   ├── Class Detail
│       │   ├── Create New Class
│       │   ├── Edit Class Details
│       │   ├── Manage Class Capacity
│       │   └── Archive Class
│       ├── Study Plans
│       │   ├── Templates List
│       │   ├── Create Template
│       │   ├── Edit Template
│       │   ├── View Template Tasks (Day-by-day)
│       │   ├── Duplicate Template
│       │   ├── Apply Template to Class
│       │   └── Template Performance Analytics
│       ├── Reports & Analytics
│       │   ├── Enrollment Report
│       │   ├── Attendance Report (Center-wide)
│       │   ├── Performance Report
│       │   ├── Study Plan Completion Rate
│       │   ├── Advanced Filters
│       │   └── Scheduled Reports (Email)
│       ├── Communication
│       │   ├── Broadcast Messages (Classes/Groups)
│       │   ├── Scheduled Announcements
│       │   ├── Message Templates
│       │   ├── Notification Settings
│       │   └── Delivery Status Tracking
│       ├── Settings
│       │   ├── Organization Profile
│       │   ├── User Management (Add/Remove/Edit roles)
│       │   ├── System Configuration (Levels, Settings)
│       │   ├── Subscription & Billing
│       │   ├── Integrations (Zoom, WhatsApp, Email)
│       │   └── Audit Logs
│       └── Profile
│           ├── Account Settings
│           └── Logout
```

---

## User Flows

### 1. Student Signup & Login Flow

```mermaid
graph TD
    A["🏠 Landing Page"] -->|Click Register| B["📝 Registration Wizard"]
    B -->|Step 1| C["Personal Info Form"]
    C -->|Next| D["Contact & Transport"]
    D -->|Next| E["Islamic Journey & Level"]
    E -->|Submit| F["✅ Registration Complete"]
    F -->|Confirm| G["🔐 OTP Verification"]
    G -->|Verify OTP| H["✅ Login Success"]
    H -->|Redirect| I["👨‍🎓 Student Dashboard"]
    
    I -->|Return Later| J["🔓 Login Page"]
    J -->|Enter Phone + OTP| K["✅ Verified"]
    K -->|Redirect| I
```

### 2. Teacher Daily Workflow

```mermaid
graph TD
    A["👨‍🏫 Teacher Dashboard"] -->|Morning| B["📋 Review Today's Classes"]
    B -->|Check| C["👥 Students List"]
    C -->|During Class| D["📊 Record Attendance"]
    D -->|After Class| E["✍️ Chat with Students\n(Respond to Doubts)"]
    E -->|End of Month| F["📈 Submit Grades"]
    F -->|Review| G["📄 Generate Report Card"]
    G -->|Send| H["📬 Notify Parents/Students"]
    H -->|Analyze| I["📊 View Performance Metrics"]
```

### 3. Admin Center Management Flow

```mermaid
graph TD
    A["🏛️ Admin Dashboard"] -->|Manage| B["👥 Students"]
    A -->|Manage| C["👨‍🏫 Teachers"]
    A -->|Manage| D["📚 Classes"]
    B -->|Bulk Actions| E["📋 Assign to Classes"]
    C -->|Configure| F["⚙️ Assign Teacher to Class"]
    D -->|Create| G["📖 New Class"]
    G -->|Choose| H["📝 Select Study Plan Template"]
    H -->|Apply| I["✅ Class Ready"]
    I -->|Monitor| J["📊 Analytics & Reports"]
    J -->|Send| K["📢 Broadcast Announcements"]
```

### 4. Student Study & Learning Flow

```mermaid
graph TD
    A["👨‍🎓 Student Dashboard"] -->|Today| B["📋 Today's Tasks"]
    B -->|Click Task| C["📖 Task Details"]
    C -->|While Studying| D["📝 Add Notes/Questions"]
    D -->|Complete Task| E["✅ Mark Complete"]
    E -->|Update| F["📊 Daily Progress Updates"]
    F -->|Stuck| G["❓ Ask Doubt/Question"]
    G -->|Teacher Responds| H["💬 View Response"]
    H -->|Next Day| A
```

### 5. Quality Assurance: Doubts Resolution Flow

```mermaid
graph TD
    A["👨‍🎓 Student"] -->|"Encounters Issue"| B["❓ Submit Doubt"]
    B -->|"Routed to"| C["👨‍🏫 Teacher Dashboard"]
    C -->|"Review in"| D["📬 Doubts Inbox"]
    D -->|"Read & Analyze"| E["📖 Doubt Detail"]
    E -->|"Compose Response"| F["✍️ Reply with Resources"]
    F -->|"Send"| G["👨‍🎓 Student Notification"]
    G -->|"View in"| H["💬 Doubt Response"]
    H -->|"Issue Clear?"| I{Decision}
    I -->|Yes| J["✅ Mark Resolved"]
    I -->|No| K["❓ Follow-up Question"]
    K -->|Loop| E
    J -->|Archive| L["📁 Resolved Doubts"]
```

---

## Screen Wireframes

### 1. Student Dashboard (Mobile-First Design)

```
┌─────────────────────────────────────┐
│  📍 ThinkTarteeb | ⚙️ Profile ☰     │  ← Header with branding & menu
├─────────────────────────────────────┤
│                                     │
│  👋 As-salamu Alaikum, Fatima!     │  ← Greeting
│                                     │
├─────────────────────────────────────┤
│  📅 Friday, 13 Mar 2026             │
│  ┌─────────────────────────────────┐│
│  │ 📊 Daily Progress: 60%          ││
│  │ ████████░░░░░░░ (3/5 tasks)     ││  ← Progress bar
│  └─────────────────────────────────┘│
├─────────────────────────────────────┤
│  🎯 TODAY'S HIGHLIGHTS              │
│                                     │
│  ☐ 1️⃣ Memorize Surah Al-Fatiha   │
│     Verse 1-7 | Est. 20 min       │
│                                     │
│  ✓ 2️⃣ Review Juz 29                │
│     Completed at 8:30 AM          │
│                                     │
│  ☐ 3️⃣ Practice Tajweed Rules       │
│     Focus: Ghunna | Est. 15 min    │
│                                     │
│  ☐ 4️⃣ Revision: Last Week's Juz   │
│     20 verses | Est. 25 min        │
│                                     │
│  ☐ 5️⃣ Class Prep: Review Notes     │
│     Class at 6:00 PM | Est. 10 min │
├─────────────────────────────────────┤
│  👥 ACCOUNTABILITY PARTNER TODAY    │
│  ┌─────────────────────────────────┐│
│  │ 📱 Ummah Ahmed                  ││
│  │ 📞 +971 50 1234567              ││  ← WhatsApp link
│  └─────────────────────────────────┘│
├─────────────────────────────────────┤
│  📱 MOBILE BOTTOM NAV               │
│  [🏠Dashboard] [📚Classes] [📋Plan] │
│  [❓Doubts] [👤Profile]            │
└─────────────────────────────────────┘
```

### 2. Teacher Dashboard (Desktop View)

```
┌─────────────────────────────────────────────────────────────────────┐
│ 🏛️ ThinkTarteeb | 👨‍🏫 Teacher Portal | ⚙️ | 🔔 | 👤 | ☰           │
├─────────────────────┬───────────────────────────────────────────────┤
│ SIDEBAR             │ MAIN CONTENT                                  │
│                     │                                               │
│ 🏠 Dashboard        │  Dashboard > Today                            │
│ 📚 My Classes       │  ┌──────────────────────────────────────┐    │
│ 👥 Students        │  │ 📊 TODAY'S CLASS STATS               │    │
│ 📋 Attendance      │  ├──────────────────────────────────────┤    │
│ ❓ Doubts          │  │ Classes Today: 2    Students: 45     │    │
│ 📈 Grades          │  │ Pending Reviews: 5  Attendance: 92%  │    │
│ 📄 Reports         │  └──────────────────────────────────────┘    │
│ 💬 Messages        │                                               │
│ ⚙️ Settings        │  ┌──────────────────────────────────────┐    │
│                     │  │ 📬 PENDING REVIEWS                   │    │
│ ─────────────────   │  ├──────────────────────────────────────┤    │
│ [Logout]            │  │ 1. Ask difficulty with Tajweed      │    │
│                     │  │    → [View] [Respond]               │    │
│                     │  │                                      │    │
│                     │  │ 2. Question about homework          │    │
│                     │  │    → [View] [Respond]               │    │
│                     │  │                                      │    │
│                     │  │ 3 more pending...                   │    │
│                     │  └──────────────────────────────────────┘    │
│                     │                                               │
│                     │  ┌──────────────────────────────────────┐    │
│                     │  │ 👥 TODAY'S CLASSES                   │    │
│                     │  ├──────────────────────────────────────┤    │
│                     │  │ 10:00 AM - Quran Basics (Level 1)   │    │
│                     │  │ Students: 15/15 | Zoom: [Join]     │    │
│                     │  │                                      │    │
│                     │  │ 2:00 PM - Advanced Tajweed (L3)    │    │
│                     │  │ Students: 12/20 | Zoom: [Join]     │    │
│                     │  └──────────────────────────────────────┘    │
└─────────────────────┴───────────────────────────────────────────────┘
```

### 3. Admin Dashboard (Desktop - Analytics Focus)

```
┌─────────────────────────────────────────────────────────────────────┐
│ 🏛️ IIC Center Admin | Dashboard | ⚙️ | 🔔 | 👤 | ☰               │
├─────────────────────────────────────────────────────────────────────┤
│ [Export PDF] [Refresh]                                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  📊 KPI CARDS (Row 1)                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────┐
│  │ Total        │  │ Active       │  │ Classes      │  │ Teachers │
│  │ Students     │  │ Classes      │  │              │  │          │
│  │     245      │  │     12       │  │      8       │  │    6     │
│  │ ↑ 5% MoM     │  │ ↑ 2         │  │ ↑ 1         │  │ ↔ 0     │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────┘
│
│  📈 CHARTS (Row 2)                                                  │
│  ┌────────────────────────┐  ┌────────────────────────┐            │
│  │ Registrations Trend    │  │ Level Distribution     │            │
│  │ (Last 30 days)         │  │                        │            │
│  │ 📉 Line Chart          │  │ 📊 Pie Chart           │            │
│  └────────────────────────┘  └────────────────────────┘            │
│
│  📊 ADDITIONAL METRICS (Row 3)                                      │
│  ┌────────────────────────┐  ┌────────────────────────┐            │
│  │ Gender Distribution    │  │ Completion Rate        │            │
│  │ 60% Female, 40% Male   │  │ 78% tasks completed    │            │
│  │ 📊 Donut Chart         │  │ 📊 Gauge Chart         │            │
│  └────────────────────────┘  └────────────────────────┘            │
│
├─────────────────────────────────────────────────────────────────────┤
│ 🔗 SIDEBAR QUICK LINKS                                              │
│ [Students] [Teachers] [Classes] [Reports] [Settings]                │
└─────────────────────────────────────────────────────────────────────┘
```

### 4. Study Plan / Daily Tasks Screen

```
┌─────────────────────────────────────────────────────────────────────┐
│  📚 Study Plan | Week View | 📖 | 👤 | ☰                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  CURRENT PLAN: "30-Day Quran Basics Review"                        │
│  👨‍🏫 Teacher: Muhammad Ali  |  Level: 1  |  Progress: 45%         │
│                                                                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  WEEK VIEW: March 9-15                                              │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ MON 9        TUE 10       WED 11      THU 12               │   │
│  │ ☐ 1. Mem...  ☐ 1. Mem..  ✓ 1. Mem..  ☐ 1. Mem...        │   │
│  │ ☐ 2. Rev...  ☐ 2. Rev..  ✓ 2. Rev..  ☐ 2. Rev...        │   │
│  │ ☐ 3. Taj...  ✓ 3. Taj..  ✓ 3. Taj..  ☐ 3. Taj...        │   │
│  │ ☐ 4. Prac.  ☐ 4. Prac.   ☐ 4. Prac.   ☐ 4. Prac.        │   │
│  │ ☐ 5. Prep.  ☐ 5. Prep.   ☐ 5. Prep.   ☐ 5. Prep.        │   │
│  │ Progress: 0%  Progress: 60%   Progress: 100%  Progress: 0%  │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ FRI 13 (TODAY)   SAT 14         SUN 15                      │   │
│  │ ✓ 1. Mem...     ☐ 1. Mem...    ☐ 1. Mem...               │   │
│  │ ☐ 2. Rev...     ☐ 2. Rev...    ☐ 2. Rev...               │   │
│  │ ☐ 3. Taj...     ☐ 3. Taj...    ☐ 3. Taj...               │   │
│  │ ☐ 4. Prac.      ☐ 4. Prac.     ☐ 4. Prac.                │   │
│  │ ☐ 5. Prep.      ☐ 5. Prep.     ☐ 5. Prep.                │   │
│  │ Progress: 20%    Progress: 0%    Progress: 0%              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
├─────────────────────────────────────────────────────────────────────┤
│ TODAY'S TASK DETAILS (Click to expand)                              │
│                                                                       │
│ ✓ Task 1: Memorize Surah Al-Fatiha                                 │
│   └─ Verses: 1-7 | Type: Memorize | Time: 20 min                   │
│   └─ Status: ✅ COMPLETED at 8:30 AM                               │
│   └─ Notes: I memorized this very easily                           │
│                                                                       │
│ ☐ Task 2: Review Juz 29 (Last 10 verses)                          │
│   └─ Verses: 1-10 | Type: Review | Time: 30 min                    │
│   └─ Status: ⏳ NOT STARTED                                         │
│   └─ [Start Task] [Add Notes]                                      │
│                                                                       │
│ ☐ Task 3: Learn Tajweed: Idgham Rules                             │
│   └─ Topic: Tajweed | Difficulty: Medium | Time: 25 min            │
│   └─ Status: ⏳ NOT STARTED                                         │
│   └─ Resources: 📹 Video | 📄 Handout | 🔗 Link                   │
│   └─ [Start Task] [Ask Doubt] [View Resources]                    │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 5. Doubts/Q&A Management Screen

```
┌─────────────────────────────────────────────────────────────────────┐
│  ❓ Doubts & Questions | 🔔 New questions | 👤 | ☰                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  [Ask New Doubt] [Filters: All | Pending | Resolved]               │
│                                                                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  PENDING (3)                                                        │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 🔴 HIGH PRIORITY                                            │   │
│  │ Q: How to pronounce 'Ain correctly?                         │   │
│  │ Category: Tajweed | Asked: Today 10:30 AM                  │   │
│  │ Your question: I struggle with the guttural sound...       │   │
│  │ Response: ⏳ Awaiting teacher response                     │   │
│  │ [View] [Add Follow-up]                                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ 🟠 MEDIUM PRIORITY                                          │   │
│  │ Q: What is the difference between Iqlab and Idgham?        │   │
│  │ Category: Tajweed | Asked: Yesterday 3:15 PM               │   │
│  │ Your question: I'm confused about when to use these...    │   │
│  │ Response: ⏳ Awaiting teacher response                     │   │
│  │ [View] [Add Follow-up]                                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  RESOLVED (5)                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ ✅ Q: How many verses in Surah Al-Fatiha?                 │   │
│  │ Category: General | Asked: 5 days ago                      │   │
│  │ Response: Surah Al-Fatiha has 7 verses. These are...       │   │
│  │ Resolved: Yes  |  Resolved on: 5 days ago                 │   │
│  │ [View Response]                                             │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  [Load More...]                                                     │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 6. Class Scheduling & Attendance Screen (Teacher)

```
┌─────────────────────────────────────────────────────────────────────┐
│  📋 Attendance | Class: Quran Basics (Level 1) | 👤 | ☰             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  📅 March 13, 2026 (Friday 10:00 AM)                               │
│  Zoom Link: [zoom.us/j/XXXX] [Copy Link]                           │
│                                                                       │
├─────────────────────────────────────────────────────────────────────┤
│ ATTENDANCE TRACKING (15 students in this class)                     │
│                                                                       │
│ Search Students: [_________________]  [Mark All Present] [📊 Export]│
│                                                                       │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │ # │ Student Name       │ Status      │ Notes          │ Action │ │
│ ├─────────────────────────────────────────────────────────────────┤ │
│ │ 1 │ Fatima Khan        │ ✅ Present  │ On time        │ [Edit] │ │
│ │ 2 │ Ahmed Ali          │ ⏰ Late     │ 10 min late    │ [Edit] │ │
│ │ 3 │ Zainab Hassan      │ ❌ Absent   │ Excused        │ [Edit] │ │
│ │ 4 │ Muhammad Ibrahim   │ ✅ Present  │ -              │ [Edit] │ │
│ │ 5 │ Aisha Mohammed     │ ⏳ Unknown  │ -              │ [Mark] │ │
│ │ 6 │ Omar Rashid        │ ⏳ Unknown  │ -              │ [Mark] │ │
│ │ 7 │ Layla Nour         │ ✅ Present  │ -              │ [Edit] │ │
│ │ 8 │ Hassan Khalil      │ ⏰ Late     │ 5 min late     │ [Edit] │ │
│ │ 9 │ Maryam Saif        │ ✅ Present  │ -              │ [Edit] │ │
│ │...│ ...                │ ...         │ ...            │ ...    │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                                                       │
│ Summary: Present: 9 | Late: 2 | Absent: 1 | Unknown: 3             │
│ Attendance Rate: 73.3%                                              │
│                                                                       │
│ [📊 Save Attendance] [📄 Generate Report] [Cancel]                 │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 7. Grading Interface (Teacher)

```
┌─────────────────────────────────────────────────────────────────────┐
│  📈 Grades | Monthly Entry for Level 1 | 👤 | ☰                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  Month/Year: [March 2026] | Class: [All Classes ▼]               │
│  [📄 View Template] [💾 Auto-Save ON]                              │
│                                                                       │
├─────────────────────────────────────────────────────────────────────┤
│ GRADE ENTRY SHEET (12 students in Level 1)                         │
│                                                                       │
│ ┌────────────────────────────────────────────────────────────────┐  │
│ │ Student  │ Memory │ Recit │ Attend │ Behavior │ Remarks │ Res │  │
│ │ Name     │ (0-100)│(0-100)│(0-100)│ (0-100) │ (Text)  │ (0) │  │
│ ├────────────────────────────────────────────────────────────────┤  │
│ │ Fatima   │  [95 ] │ [92 ] │ [100 ]│  [98 ]  │ Excellen│ [0] │  │
│ │ Ahmed    │  [87 ] │ [85 ] │  [80 ]│  [90 ]  │ Good    │ [0] │  │
│ │ Zainab   │  [ ●  ] │ [ ●  ] │  [ ●  ]│  [ ●  ] │ [_____]│ [0] │  │
│ │          │        │       │       │        │ (Click to edit)    │  │
│ │ Muhammad │  [92 ] │ [90 ] │  [95 ]│  [94 ]  │ Excellent │ [0] │  │
│ │ Aisha    │  [78 ] │ [75 ] │  [70 ]│  [85 ]  │ Needs    │ [0] │  │
│ │          │        │       │       │        │ improvement       │  │
│ │...       │  ...   │ ...   │  ...  │  ...   │  ...    │ ... │  │
│ └────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│ 📝 BULK COMMENTS TEMPLATE:                                         │
│ [Excellent] [Good] [Needs Improvement] [Custom Comment]            │
│                                                                       │
│ [💾 Save All Grades] [📊 Preview] [📤 Export/Print]               │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 8. Report Card Generation (Admin)

```
┌─────────────────────────────────────────────────────────────────────┐
│  📄 Report Cards | March 2026 | 👤 | ☰                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  SELECT REPORT TYPE:                                                │
│  [○ Individual Student] [● Class Report] [○ Center Wide (All)]     │
│                                                                       │
│  Class: [Quran Basics - Level 1 ▼]                                │
│  Month: [March 2026]                                               │
│                                                                       │
│  PREVIEW:                                                           │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │ Student Rank: 1 of 15                                        │  │
│  │ ┌────────────────────────────────────────────────────────┐ │  │
│  │ │ Student Name: Fatima Khan                              │ │  │
│  │ │ Class: Quran Basics (Level 1)                          │ │  │
│  │ │ Teacher: Muhammad Ali                                 │ │  │
│  │ │ Month: March 2026                                      │ │  │
│  │ │                                                         │ │  │
│  │ │ PERFORMANCE SCORES:                                    │ │  │
│  │ │ Memorization: 95/100 ████████████████████░             │ │  │
│  │ │ Recitation: 92/100   █████████████████░                │ │  │
│  │ │ Attendance: 100/100  ████████████████████              │ │  │
│  │ │ Behavior: 98/100     ████████████████████░             │ │  │
│  │ │ OVERALL GRADE: A+ (96/100)                            │ │  │
│  │ │                                                         │ │  │
│  │ │ TEACHER'S REMARKS:                                     │ │  │
│  │ │ "Excellent progress this month. Fatima shows          │ │  │
│  │ │ great dedication and is mastering Tajweed rules.     │ │  │
│  │ │ Keep up the wonderful effort!"                        │ │  │
│  │ │                                                         │ │  │
│  │ │ GOALS FOR NEXT MONTH:                                 │ │  │
│  │ │ • Master Ghunna pronunciation                         │ │  │
│  │ │ • Complete review of Juz 29                          │ │  │
│  │ └────────────────────────────────────────────────────────┘ │  │
│  │                                                             │  │
│  │ ◄ Previous Student | Next Student ►                        │  │
│  │                                                             │  │
│  │ [🖨️ Print] [📧 Email to Student] [⬇️ Download PDF]       │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  BULK ACTIONS:                                                      │
│  [Generate All Reports] [📧 Email All] [📥 Download All as ZIP]  │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Component Library

### UI Components Used Throughout

#### 1. Navigation Components
```
✓ Desktop Sidebar (Persistent)
✓ Mobile Bottom Navigation (Sticky)
✓ Mobile Top Bar (Header)
✓ Breadcrumb Navigation
✓ Tab Navigation (All/Pending/Resolved)
✓ Dropdown Menus (Role-based links)
```

#### 2. Data Display Components
```
✓ Data Tables (Searchable, Filterable, Sortable)
✓ Cards (Info cards, Metric cards, Student cards)
✓ Progress Bars (Daily progress, Study completion)
✓ Charts (Line, Pie, Bar, Gauge)
✓ Stat Blocks (KPI display)
✓ Timeline (Activity feed)
✓ Calendar (Attendance, Scheduling)
```

#### 3. Form Components
```
✓ Text Input (Single-line)
✓ Textarea (Multi-line, Comments)
✓ Dropdown/Select (With search, Multi-select)
✓ Radio Buttons (Single choice)
✓ Checkboxes (Multi-choice)
✓ Date Picker
✓ Time Picker
✓ File Upload (Drag & drop)
✓ Number Input (Grades, ages)
```

#### 4. Feedback Components
```
✓ Modal Dialogs (Confirmation, Forms)
✓ Toast Notification (Success, Error, Info)
✓ Alerts (Warning, Error, Success)
✓ Loading Spinner
✓ Skeleton Loader
✓ Empty State (No data message)
✓ Error Boundary (Graceful error handling)
```

#### 5. Action Components
```
✓ Primary Button (Main actions)
✓ Secondary Button (Alternative actions)
✓ Tertiary Button (Subtle actions)
✓ Icon Buttons (Compact actions)
✓ Split Button (Multiple options)
✓ Floating Action Button (FAB - Mobile)
✓ Link Button (Text styled as link)
```

#### 6. Status Indicators
```
✓ Badge (Status label: Present, Absent, Pending)
✓ Status Dot (Color-coded: Green/Red/Yellow)
✓ Progress Ring (Circular progress)
✓ Linear Progress (Bar progress)
✓ Tag (Category labels)
```

---

## Navigation Patterns

### Desktop Navigation (Sidebar + Content)

```
┌────────────────┬──────────────────────────┐
│   SIDEBAR      │    MAIN CONTENT          │
│  (200-250px)   │  (Remaining space)       │
│                │                          │
│ ✓ Logo/Title   │ • Persistent           │
│ ✓ Menu Items   │ • Left alignment        │
│ ✓ Profile      │ • Sticky header on      │
│ ✓ Logout       │   scroll                │
│                │ • Content scrolls       │
└────────────────┴──────────────────────────┘
```

### Mobile Navigation Pattern

```
┌──────────────────────┐
│      TOP BAR         │  Height: 56px
│  Logo | Title | ☰   │
├──────────────────────┤
│                      │
│   MAIN CONTENT       │
│   (Scrollable)       │
│                      │
│                      │
├──────────────────────┤
│   BOTTOM NAV BAR     │  Height: 56px
│ [Home] [Classes] [..] │  5 items max
└──────────────────────┘
```

### Breadcrumb Navigation

```
Admin > Students > [Search Results] > Detail View

or

Dashboard > My Classes > Class Name > Attendance
```

---

## Feature Connectivity Map

### Feature Integration Matrix

```
                          FRONTEND    DATABASE    EXTERNAL    NOTIFICATION
FEATURE                   PAGE        TABLES      SERVICES    CHANNELS
────────────────────────────────────────────────────────────────────────
Student Registration      Register    Students    Google OCR  Email/SMS
                          Login       Auth Users  Twilio

Student Dashboard         Dashboard   Study Plans            In-app
                                     Tasks              WhatsApp
                                     Progress

Class Management          Classes     Classes     Zoom API    In-app
(Join/Schedule)          Detail      Schedule    Email       WhatsApp

Daily Study Tasks         Study Plan  Tasks       None        In-app
                         Task View   Completions             WhatsApp

Doubts/Q&A               Doubts      Doubts      None        In-app
                         Response    Responses              WhatsApp
                                     Notifications

Attendance               Attendance   Attendance  None        Email
                         Calendar     Records               (Monthly)

Grading                 Grades       Grades      jsPDF       Email
                        Entry Form   Students    (Export)    (Report Card)

Reports                 Reports      All Tables  jsPDF       Email
                        Dashboard    Aggregation SendGrid    (Export)

Communication           Messages     Doubts      Twilio      WhatsApp
                        Broadcast    Messaging   SendGrid    Email

Admin Settings          Settings     Tenants     Stripe      Email
                        Config       Users       (Future)
```

---

## Responsive Design Strategy

### Breakpoints

```
Mobile:    < 640px    (Phone)
Tablet:    640px-1024px (iPad)
Desktop:   > 1024px   (MacBook, Windows)
```

### Responsive Adjustments

| Component | Mobile | Tablet | Desktop |
|-----------|--------|--------|---------|
| Sidebar | Bottom Nav (56px) | Sidebar (200px) | Sidebar (250px) |
| Cards | Full width, 1 col | 2 cols | 3-4 cols |
| Tables | Scrollable, compact | Scrollable | Full |
| Modals | Full screen | 90% width | 600-800px |
| Typography | 14-16px | 16px | 16-18px |
| Spacing | 12px base | 16px base | 24px base |
| Buttons | Full width stacked | Inline | Inline |

### Mobile-First CSS Example

```css
/* Mobile first */
.dashboard { display: flex; flex-direction: column; }
.card { margin: 12px; width: 100%; }
.sidebar { position: fixed; bottom: 0; width: 100%; height: 56px; }

/* Tablet */
@media (min-width: 640px) {
  .sidebar { position: fixed; left: 0; width: 200px; height: 100vh; }
  .card { width: calc(50% - 12px); }
}

/* Desktop */
@media (min-width: 1024px) {
  .card { width: calc(33.33% - 16px); }
  .sidebar { width: 250px; }
}
```

---

## Accessibility Guidelines

### WCAG 2.1 Level AA Compliance

#### 1. Color & Contrast
```
✓ Minimum contrast ratio: 4.5:1 (normal text)
✓ Minimum contrast ratio: 3:1 (large text)
✓ Don't rely on color alone to convey info
  - Use status icons: ✅❌⏳
  - Use text labels: "Present", "Absent"
✓ Color palette tested for colorblindness
```

#### 2. Keyboard Navigation
```
✓ All interactive elements keyboard accessible
✓ Logical tab order (left-to-right, top-to-bottom)
✓ Focus visible (outline or highlight)
✓ Keyboard shortcuts documented

Example: Tab through form fields
Tab → Name field → Email field → Dropdown → Radio → Button
Shift+Tab → Reverse order
```

#### 3. Semantic HTML
```html
<!-- Use semantic elements -->
<nav> - Navigation
<main> - Main content
<article> - Article/Post
<aside> - Sidebar
<header> - Header
<footer> - Footer
<button> - Buttons (not <div>)
<label for="inputId"> - Form labels
```

#### 4. ARIA Labels
```html
<!-- Add ARIA for screen readers -->
<button aria-label="Close dialog">×</button>
<div role="alert" aria-live="polite">✅ Saved successfully</div>
<table aria-label="Student grades for March 2026">

<!-- Status indicators -->
<span aria-label="Status: Present">✅</span>
```

#### 5. Form Accessibility
```html
<!-- Every input has associated label -->
<label for="student-name">Student Name</label>
<input id="student-name" type="text" required>

<!-- Error messages linked to fields -->
<input id="email" aria-invalid="true" aria-describedby="email-error">
<span id="email-error" role="alert">Invalid email format</span>
```

#### 6. Motion & Animation
```
✓ Respect prefers-reduced-motion
✓ No auto-playing videos
✓ Animations < 3 seconds duration
✓ No flashing content > 3 times/sec

@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; }
}
```

#### 7. Content Hierarchy
```
✓ Single H1 per page (page title)
✓ Proper H2-H6 hierarchy (no skipping)
✓ Descriptive link text ("Learn More" ❌ → "Learn about study plans" ✅)
✓ Image alt text descriptive (not "image.jpg")
```

---

## Design System Tokens

### Color Palette

```
Primary Colors (Gold Theme):
  - Primary: #D4AF37 (Gold - CTAs, Active states)
  - Primary Dark: #AA8C2E (Hover/Focus)
  - Primary Light: #E8D4A8 (Background)

Status Colors:
  - Success: #10B981 (Green - Completed, Present)
  - Error: #EF4444 (Red - Failed, Absent)
  - Warning: #F59E0B (Amber - Pending, Late)
  - Info: #3B82F6 (Blue - Information)

Neutral Colors:
  - Dark: #1F2937 (Text primary)
  - Gray: #6B7280 (Text secondary)
  - Light: #F3F4F6 (Backgrounds)
  - White: #FFFFFF (Cards, modals)
```

### Typography

```
Headings:
  - H1: 32px, Bold (600), Primary color
  - H2: 24px, Bold (600), Dark
  - H3: 20px, Semibold (500), Dark

Body:
  - Body Large: 18px, Regular (400)
  - Body Normal: 16px, Regular (400)
  - Body Small: 14px, Regular (400)
  - Caption: 12px, Regular (400), Gray

Font Family: Inter (Sans-serif)
Line Height: 1.5
```

### Spacing

```
Base unit: 4px

Spacing scale:
  - xs: 4px
  - sm: 8px
  - md: 12px
  - lg: 16px
  - xl: 24px
  - 2xl: 32px
  - 3xl: 48px
```

---

## Page Flow Summary

```
LOGIN ENTRY POINTS:
  ├─ Student: Phone → OTP → Dashboard
  ├─ Teacher: Email/Password → Dashboard
  └─ Admin: Email/Password → Dashboard

STUDENT JOURNEY:
  Dashboard → Classes → Study Plan → Tasks
           ↓        ↓           ↓
       Progress  Schedule    Doubts/Q&A
           ↓                    ↓
       Profile ← ← ← ← ← ← Chat & Messages

TEACHER JOURNEY:
  Dashboard → Classes → Students → Attendance
           ↓                ↓         ↓
       Doubts → Grades → Reports ← ← ←
           ↓       ↓
       Respond  Grade Entry

ADMIN JOURNEY:
  Dashboard → Students → Classes → Study Plans
           ↓        ↓         ↓         ↓
      Teachers  Detail     Create   Templates
           ↓        ↓         ↓         ↓
      Reports ← ← ← Settings/Config
```

---

## Summary

This wireframe document provides:

1. **Complete Information Architecture** - All pages, sections, and navigation paths
2. **User Flow Diagrams** - Step-by-step journey for each user type
3. **Screen Mockups** - Visual representation of 8 key screens
4. **Component Library** - Reusable UI elements throughout
5. **Responsive Strategy** - Mobile-first design breakpoints
6. **Accessibility Standards** - WCAG 2.1 AA compliance
7. **Design System** - Colors, typography, spacing tokens
8. **Navigation Patterns** - Desktop and mobile patterns

**Next Steps:**
- Use this wireframe as basis for high-fidelity mockups in Figma
- Create component storybook in Storybook.js
- Develop accessibility audit checklist
- Build responsive CSS grid system
- Implement design tokens in Tailwind config
