# ⚠️ Risks & Mitigations — 8-Day Build

> These are the 5 things most likely to blow your timeline. Plan for each before writing a single line of code. Read this on Day 0 — not when the problem has already hit you.

---

## Risk 1 — WhatsApp OTP Provider Approval Delay
**Severity:** 🔴 High  
**Probability:** 🔴 High (Twilio accounts commonly take 12–72h to approve for new signups)

### What happens
You plan to use Twilio SMS for the student phone + OTP login. You start coding Day 1, discover on Day 2 afternoon that your Twilio account is still "pending approval," and the student login flow is completely blocked. You've lost a day.

### Mitigation
**On Day 1 morning, before writing any code:**
1. Create a Twilio account at `twilio.com`
2. Purchase a phone number
3. Send 1 test SMS to your own number via the Twilio console
4. If the SMS arrives: you're cleared, proceed with the plan
5. If the account is pending approval: **immediately switch to Supabase's built-in email OTP** for student login

**Fallback plan (email OTP):**
- Change student login to: Phone number input (just for ID) + email on record → OTP sent to email
- Students get OTP via email at launch, WhatsApp OTP added post-launch when Twilio is approved
- This is a 30-minute change to the login page — not a day lost

**Never let this discovery happen on Day 2 afternoon.**

---

## Risk 2 — TypeScript Build Errors Blocking Day 8 Deploy
**Severity:** 🔴 High  
**Probability:** 🟡 Medium (the codebase already has some TypeScript in it — new API integrations will add more)

### What happens
You spend 7 days building and testing in dev mode (`npm run dev`). TypeScript errors are warnings in dev. You run `npm run build` on Day 8 evening and discover 14 type errors. Each one takes 15–30 minutes to fix when you don't know the context anymore. You miss the client demo.

### Mitigation
**Run `npm run build` at the end of every single day.**

```bash
# End of day routine (takes 2 minutes)
npm run build
npm run lint
```

Fix errors the same day they appear — you still have context. Never let errors accumulate. A TypeScript error found on Day 3 takes 5 minutes. The same error found on Day 8 at 11pm takes 45 minutes.

**Specific files to keep typed:**
- All API route handlers: `request: NextRequest`, typed return types
- All Supabase query results: use the generated types from `supabase gen types typescript`
- Hook return types: define the interface before writing the hook

---

## Risk 3 — RLS Policies Are Wrong and Data Leaks Across Tenants
**Severity:** 🔴 High (security incident)  
**Probability:** 🟡 Medium (RLS is easy to get subtly wrong — a missing condition silently returns too much data)

### What happens
You write RLS policies quickly on Day 1, assume they work, and build 6 more days of features on top. On Day 8 testing you discover that a student from Center A can query and see students from Center B. You have a multi-tenant data leak. This is not a deploy-and-fix problem — it requires careful re-examination of every policy.

### Mitigation
**On Day 1 afternoon, before seeding or moving to Day 2: write and run a dedicated RLS test script.**

```sql
-- Test file: supabase/tests/rls_verification.sql
-- Run as each role and verify the row counts match expectations

-- Test 1: Student from Tenant A sees only their own tasks
SET request.jwt.claims TO '{"sub": "student-a-id", "role": "student", "tenant_id": "tenant-a-id"}';
SELECT COUNT(*) FROM task_completions;
-- Expected: only rows where student_id = student-a-id AND tenant_id = tenant-a-id

-- Test 2: Teacher from Tenant A sees only their class's students
SET request.jwt.claims TO '{"sub": "teacher-a-id", "role": "teacher", "tenant_id": "tenant-a-id"}';
SELECT COUNT(*) FROM students;
-- Expected: only students in classes where teacher_id = teacher-a-id

-- Test 3: Admin from Tenant A cannot see Tenant B's students
SET request.jwt.claims TO '{"sub": "admin-a-id", "role": "admin", "tenant_id": "tenant-a-id"}';
SELECT COUNT(*) FROM students WHERE tenant_id = 'tenant-b-id';
-- Expected: 0 rows

-- Test 4: Student cannot query grades table
SET request.jwt.claims TO '{"sub": "student-a-id", "role": "student", "tenant_id": "tenant-a-id"}';
SELECT COUNT(*) FROM grades;
-- Expected: 0 rows (no student RLS policy on grades = deny by default)
```

**Do not start Day 2 until all 4 tests pass.**

Use Supabase's built-in "SQL Editor" with role impersonation to run these tests — no extra tooling needed.

---

## Risk 4 — Admin TOTP MFA Setup Is Unfamiliar
**Severity:** 🟡 Medium  
**Probability:** 🟡 Medium (Supabase MFA API has multiple steps that aren't obvious from a quick read)

### What happens
You allocate 1 hour for admin MFA on Day 2, discover the Supabase MFA API has 3 separate calls (`enroll`, `challenge`, `verify`), the QR code generation requires a library, and TOTP state needs to persist between steps. You spend 3 hours on it and fall behind on the teacher portal.

### Mitigation
**Allocate 2h specifically for MFA on Day 2 morning.** Read the Supabase MFA docs in full before writing code.

The 3-step flow:

```typescript
// Step 1: Enroll — generates QR code URI
const { data: { totp }, error } = await supabase.auth.mfa.enroll({
  factorType: 'totp',
  friendlyName: 'Authenticator App'
})
// totp.qr_code is a data URI — render as <img src={totp.qr_code} />
// totp.secret is the text key for manual entry
// Store totp.id in state — needed for Step 2

// Step 2: Challenge — initiates verification
const { data: { id: challengeId } } = await supabase.auth.mfa.challenge({
  factorId: totp.id  // from Step 1
})

// Step 3: Verify — user enters 6-digit code from authenticator app
const { data, error } = await supabase.auth.mfa.verify({
  factorId: totp.id,
  challengeId,       // from Step 2
  code: userInput    // 6-digit TOTP from the app
})
// On success: session is updated with mfa_verified=true
```

Use `qrcode.react` npm package to render the QR code from the `totp.uri` field — it's simpler than using the raw data URI.

---

## Risk 5 — Client Requests Scope Changes Mid-Build
**Severity:** 🟡 Medium  
**Probability:** 🟡 Medium (very common on 8-day builds — client sees partial progress and "just wants one more thing")

### What happens
You share progress with the client on Day 4. They see the student portal and say "oh, can you also add a parent portal?" or "can the report card include the student's photo?" Each small request is 4 hours. You're now 2 days behind.

### Mitigation
**Before Day 1: share this plan with the client and get written sign-off (email is fine).**

The sign-off email should confirm:
1. What ships on Day 8 (link to `SCOPE-DECISIONS.md`)
2. What ships the following week (post-launch list)
3. What is V2 (not in this engagement)
4. Any new request during the 8-day build goes on the post-launch list — no exceptions

**If the client requests a change mid-build:**  
"That's a great idea — I've added it to the post-launch list and we'll build it the week after delivery. It's not in scope for Day 8."  

Say it once. Don't debate it. Keep building.

---

## Daily Health Checklist

Run this at the end of each day before closing your laptop:

```
[ ] npm run build — 0 errors?
[ ] npm run lint — 0 errors?
[ ] Can the target persona complete their core action with real DB data?
[ ] Did I commit and push to git?
[ ] Any new blockers discovered today that need to be handled tomorrow morning?
```

If the answer to any of the first 3 is "no" — fix it before the next day starts. Do not carry broken state forward.

---

## Emergency Scope Cuts (Day 8 Noon Decision Points)

If you're behind on Day 8 noon, make these cuts in order — each one saves 1–2 hours without removing a core user workflow:

1. **Cut bulk PDF ZIP export** — ship individual report cards only. Bulk export ships post-launch.
2. **Cut attendance calendar view** — ship a simpler list-based attendance input instead of the calendar grid.
3. **Cut study plan template builder polish** — ship a functional but basic editor (add/delete tasks), defer drag-to-reorder to post-launch.
4. **Cut admin stats charts** — replace charts with plain numbers. The data is still there, charts ship post-launch.
5. **Defer admin teacher management** — ship "invite teacher" by email only (no edit/deactivate UI). Admin can use Supabase dashboard as a workaround on day 1.

None of these cuts break the core PRD workflow. They are polish and admin conveniences, not user-facing core features.
