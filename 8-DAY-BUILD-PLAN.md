# 🚀 E-Classroom SaaS — 8-Day Build Plan
> **Project:** ThinkTarteeb E-Classroom SaaS  
> **Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Supabase  
> **Deadline:** 8 working days from start  
> **Status:** Frontend complete — Backend integration required

---

## Overview

This plan delivers a fully functional, production-deployed E-Classroom SaaS within 8 days. It is achievable **only because the frontend shell already exists** — all portal layouts, UI components, sidebar navigation, the admin table, and jsPDF integration are pre-built. Days 3–7 are wiring real Supabase data into components that already render.

### What ships on Day 8
- All 3 personas can authenticate and land on their correct portal
- Student complete daily workflow (tasks, doubts, Zoom, progress)
- Teacher complete daily workflow (pulse, attendance, doubts, grades, report cards)
- Admin full operations control (classes, teachers, students, study plans, KPIs)
- Live on Vercel production URL

---

## Day-by-Day Summary

| Day | Focus | Persona | End-of-Day Goal |
|-----|-------|---------|-----------------|
| 1 | Supabase schema + RLS + seed | Backend | DB live, RLS verified, seed data loaded |
| 2 | Auth flows + middleware + login pages | All | All 3 personas can log in and land on portal |
| 3 | Student tasks + study plan (live data) | Student | Student sees real tasks, can tick complete |
| 4 | Student doubts + classes + profile | Student | Full student workflow is production-ready |
| 5 | Teacher dashboard + attendance + students | Teacher | Teacher sees pulse, can mark attendance |
| 6 | Teacher doubts + grades + report cards | Teacher | Full teacher workflow + PDF reports live |
| 7 | Admin console — full operations | Admin | Admin can set up a center end-to-end |
| 8 | Bug fix + E2E test + Vercel deploy | All | App is live, client can log in today |

---

## Critical Rule: Daily Build Check

Run `npm run build` at the **end of every day**. TypeScript errors found on Day 8 at 11pm are avoidable. Never let errors accumulate.

## Critical Rule: Daily Gate Check

Before moving to the next day, ask:  
*"Can a user complete the core action for their role with real data?"*

- **End of Day 2:** Can all 3 users log in and land on their portal?
- **End of Day 4:** Can a student complete their full daily workflow?
- **End of Day 6:** Is the teacher workflow end-to-end with PDF?
- **End of Day 7:** Can admin set up a new class with a study plan?
- **Day 8 noon:** If tests aren't passing, cut bulk PDF export — ship individual reports only.

---

## Personas & Auth Summary

| Persona | Auth Method | MFA | Session | Route Prefix |
|---------|-------------|-----|---------|--------------|
| Student | Phone + 6-digit OTP | None | 7 days JWT | `/classroom/student/*` |
| Teacher | Email + Password | Optional TOTP | 24h JWT (7-day refresh) | `/classroom/teacher/*` |
| Admin | Email + Password | **Mandatory TOTP** | 8h JWT (no silent refresh) | `/admin/*` |

---

## Pre-Start Checklist (Before Day 1)

- [ ] Create Supabase project and note URL + keys
- [ ] **Send 1 test SMS via Twilio** — this is the only external dependency that can block you. Do this first.
  - If Twilio approval takes >2h, fall back to **Supabase email OTP** for launch and switch to phone OTP post-launch
- [ ] Add all env vars to `.env.local`: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `GOOGLE_VISION_API_KEY`
- [ ] Share scope decisions with client and get written sign-off before writing code
- [ ] Confirm Vercel account is ready for production deployment

---

## File References

| File | Contents |
|------|----------|
| `DAILY-TASKS.md` | Full task breakdown for each of the 8 days |
| `SCOPE-DECISIONS.md` | What ships day 8 vs post-launch vs V2 |
| `SECURITY-ARCHITECTURE.md` | Per-persona security design + RLS policies |
| `RISKS.md` | Top 5 risks with mitigation strategies |
