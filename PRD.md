# 📄 Product Requirements Document (PRD): E-Classroom SaaS

> **Version:** 1.0
> **Status:** Draft
> **Target Audience:** Product, Design, and Business Stakeholders (Non-Technical)

---

## 1. Executive Summary
The **IIC Quran Competition Platform** is evolving into a full-service **SaaS for Islamic Centers by ThinkTarteeb**. 
While the "Competition App" (already built) handles annual events, the new **E-Classroom App** solves the day-to-day operational chaos of running Quran learning circles. 

This is not just software; it is an **Operating System for Islamic Centers**, digitizing the entire student lifecycle from enrollment to daily memorization tracking.

---

## 2. Problem Statement
Islamic Centers typically run their "Tahfeedh" (memorization) programs manually:
1.  **Fragmented Workflow:** Registration on paper, communication on WhatsApp, grading on Google Sheets.
2.  **Logbook Hassle:** Students carry physical logbooks that teachers must manually check and transcribe.
3.  **Communication Overload:** Admins spend hours answering "When is class?" and "What is the homework?" on WhatsApp.
4.  **Lack of Visibility:** No easy way to generate report cards or track center-wide progress.

---

## 3. The Solution: Two Apps, One Platform
The SaaS platform hosts two distinct applications. A center can use one or both.

### A. The Competition App (Existing)
*Frontend already built & verified.* Handles large-scale annual recitation competitions.
- **Key Features:** Registration, OCR verification, Audio recording, Judging portal with waveforms, Results board.

### B. The E-Classroom App (New)
*The daily driver.* A digital replacement for the physical logbook and classroom admin.
- **Key Features:** Digital Study Plan, Daily "Doubts" Logging, Automated WhatsApp Reminders, One-click Report Cards.

> **User Experience:** 
> - **Students** receive direct links to the specific app they need. To them, "Competition" and "Classroom" feel like separate, focused experiences.
> - **Admins/Teachers** control everything from a central management console.

---

## 4. User Personas & Journeys

### 👤 The Student
*Typically a new Muslim or Quran student.*
*   **Goal:** Memorize their assigned portion without confusion.
*   **Experience:**
    *   Gets a WhatsApp link to their **Student Portal**.
    *   Sees **"Today's To-Do"**: 5 clear tasks (e.g., Memorize Surah Taha 1-10, Review Juz 29).
    *   Ticks off tasks as they complete them.
    *   Adds a **"Doubt"** note if they struggle ("I found verse 5 hard") via in built messaging app.
    *   Sees who their **Accountability Partner** is for the day (name + WhatsApp link).

### 👤 The Teacher
*Manages 15-30 students.*
*   **Goal:** Spend time teaching, not doing admin.
*   **Experience:**
    *   Opens **Teacher Portal** to see their class list.
    *   Views a **"Daily Pulse"**: Who completed their tasks? Who has doubts?
    *   Replies to student doubts via in built messaging app.
    *   Starts the class via **Zoom Link**.
    *   Generates **Report Cards** with one click at the end of the month.

### 👤 The Admin
*Runs the center's operations.*
*   **Goal:** Efficiency and oversight.
*   **Experience:**
    *   Creates/Edits **Study Plan Templates** (e.g., "15 Juz Review Plan").
    *   Assigns teachers to classes.
    *   Views center-wide statistics (Enrollment, Attendance, Completion rates).

---

## 5. Functional Requirements (Scope)

### 5.1 The Digital Study Plan
*The heart of the E-Classroom.*
*   **Structure:** A robust day-by-day schedule supporting multiple parallel tracks
*   **Flexibility:** Admins create templates that act as the curriculum.
*   **Display:** Students see this as a simple daily checklist.

### 5.2 Progress Tracking & Logbook
*   **Check & Note:** Students tick boxes and add optional notes.
*   **Teacher Visibility:** Teachers see a dashboard of student progress. Notes appear as "Doubts" requiring attention.

### 5.3 Communication & Alerts
*   **Channel:** In-Built Messaging App (via 3rd party integration).
*   **Automated Outbound:**
    *   "Class starting in 1 hour" (with Zoom link).
    *   "Don't forget your logbook today!" (Nudge).
*   **Teacher Relay:** Teacher types a reply to a "Doubt" in the web portal → Student receives it in the messaging app.

### 5.4 Class Scheduling
*   **Platform:** Zoom.
*   **Logic:** Teacher/Admin pastes their recurring Zoom link into the class settings or handled via API.
*   **Access:** Student clicked "Join Class" in their portal → Opens Zoom.

### 5.5 Library
*   **Content:** PDFs, Audio files, Video links.
*   **Access:** Teachers manage a library for their specific class. Students view resources shared by their teacher.

### 5.6 Result Generation
*   **Feature:** One-click PDF Report Card generation.
*   **Scope:** Generates individual reports or bulk class reports. Includes attendance, task completion %, and teacher remarks.

---

## 6. Access & Security
*   **Multi-Tenancy:** Each Islamic Center's data is strictly isolated.
*   **Authentication:**
    *   **Students:** Phone Number + OTP (Passwordless).
    *   **Staff:** Email + Password.

---

## 7. Confirmed Non-Goals (V1)
*The following features are explicitly **excluded** from the initial release:*
1.  **AI Grading:** Recitation assessment is manual by the teacher.
2.  **Payments:** No collection of fees through the platform.
3.  **Gamification:** No points, badges, or leaderboards (only visual progress bars).
4.  **Mobile App:** The platform is a web application (mobile responsive), not a native iOS/Android app.
5.  **Offline Mode:** Internet connection is required.

---

## 8. Success Metrics
*   **Efficiency:** Reduction in time teachers spend on admin (attendance/logbooks).
*   **Engagement:** % of students taking off their daily tasks consistently.
*   **Clarity:** Reduction in "When is class?" WhatsApp messages.

