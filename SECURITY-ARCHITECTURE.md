# 🔐 Security Architecture — E-Classroom SaaS

> **Stack:** Supabase Auth + Next.js middleware + PostgreSQL RLS  
> **Principle:** Security is not bolted on — it is baked into the database itself via RLS. Even if a bug passes a request through middleware, the database will refuse to return data that doesn't belong to that user's role and tenant.

---

## Persona Security Profiles

### 👨‍🎓 Student — Low Trust · High Volume · Passwordless

**Threat model:** Students are often non-technical, may share devices, and have no credentials to steal. Primary risk is session sharing or a student accessing another student's data.

| Setting | Value |
|---------|-------|
| Auth method | Phone number + 6-digit OTP |
| OTP expiry | 5 minutes |
| Max OTP attempts | 3 — then 15-minute lockout |
| Session JWT validity | 7 days |
| Refresh token | 30 days |
| MFA | None (passwordless by design) |
| Route access | `/classroom/student/*` only |

**RLS scope:** Student can only read rows where `student_id = auth.uid()` AND `tenant_id = their tenant`. No access to other students, other classes, or any teacher/admin data.

**Additional controls:**
- Phone number pre-checked against enrolled students list before OTP is sent (unknown numbers get no OTP)
- Cannot access `/classroom/teacher/*` or `/admin/*` — middleware returns 403
- No write access to `grades`, `doubts_responses`, `classes`, or any admin tables

---

### 👨‍🏫 Teacher — Medium Trust · Invite-Only · Optional MFA

**Threat model:** Teachers hold data on 15–30 students. Primary risk is account takeover (phishing of email/password). No self-registration prevents unauthorized accounts.

| Setting | Value |
|---------|-------|
| Auth method | Email + Password (invite-only) |
| Password policy | Min 8 chars, 1 uppercase, 1 number |
| Self-registration | Disabled — admin sends invite via Supabase `inviteUserByEmail()` |
| MFA | Optional TOTP (encouraged, not enforced) |
| Session JWT validity | 24 hours |
| Auto-refresh | Up to 7 days of continuous activity |
| Route access | `/classroom/teacher/*` only |

**RLS scope:** Teacher can only read students who are enrolled in a class where `teacher_id = auth.uid()`. Cannot read students from other teachers' classes, even within the same tenant.

**Additional controls:**
- New device login sends email notification with "this wasn't me?" revoke link (post-launch)
- Cannot access `/admin/*` routes — middleware returns 403
- Cannot modify another teacher's class data or student records outside their classes
- Can only write to: `attendance`, `grades`, `doubt_responses` (for their own class students)

---

### 🏛️ Admin — High Trust · Mandatory MFA · Strict Session

**Threat model:** Admin has full write access to all center data — student records, teacher accounts, class configurations. A compromised admin account is the highest-severity incident.

| Setting | Value |
|---------|-------|
| Auth method | Email + Password + **Mandatory TOTP** |
| Password policy | Min 12 chars, uppercase + number + symbol required |
| MFA | Mandatory TOTP — no bypass allowed. Login fails without it. |
| Session JWT validity | 8 hours |
| Auto-refresh | **Disabled** — admin must re-authenticate after 8h |
| Route access | `/admin/*` only |

**Middleware MFA gate:** If `role=admin` and `mfa_verified=false` in JWT claims → redirect to `/auth/mfa-setup`. The admin portal is completely inaccessible without TOTP completion.

**Additional controls:**
- Optional IP allowlist in Settings (office/home IP) — add in V2
- **All admin actions write to audit log** — every create/update/delete stored with `timestamp`, `admin_id`, `IP address`, and `action_type`
- **No hard deletes anywhere** — all removals are soft-delete with `deactivated_at` timestamp. Data is never permanently deleted.
- RLS scoped to `tenant_id` — cannot read or modify other Islamic Centers' data even with a valid admin JWT

---

## Cross-Cutting Security (All Roles)

### Multi-Tenancy
Every database table has a `tenant_id` column. All RLS policies enforce `tenant_id = get_tenant_id()` as a second condition alongside the role-based check. Even a valid admin JWT from Center A cannot return data from Center B.

```sql
-- Example: get_tenant_id() helper function
CREATE OR REPLACE FUNCTION get_tenant_id()
RETURNS uuid AS $$
  SELECT (auth.jwt() ->> 'tenant_id')::uuid;
$$ LANGUAGE sql STABLE;
```

### HTTPS & Transport Security
- All traffic TLS 1.3 minimum (enforced by Vercel + Supabase)
- `Strict-Transport-Security` header set (HSTS, 1-year max-age)
- No HTTP fallback — HTTP requests redirected to HTTPS

### JWT Signing
- RS256 asymmetric signing via Supabase — no symmetric secrets exposed to the client
- JWT payload contains: `sub` (user_id), `role`, `tenant_id`, `mfa_verified`, `exp`

### Data at Rest
- Supabase encrypts PostgreSQL database at rest (AES-256)
- Supabase Storage (for future file uploads) encrypted at rest
- Backups encrypted with the same key

### CSRF Protection
- Next.js App Router uses `SameSite=Strict` cookie policy
- All state-modifying operations are POST/PATCH/DELETE — never GET
- Supabase Auth tokens stored in `httpOnly` cookies (not localStorage)

### Rate Limiting
| Endpoint | Limit |
|----------|-------|
| `/auth/*` (all auth routes) | 10 req/min per IP |
| `/api/*` (general API) | 100 req/min per IP |
| `/auth/student-login` (OTP send) | 3 OTP sends per phone per hour |

### Input Validation
- All API route handlers validate request body with Zod schemas before DB queries
- No raw user input passed to SQL — all queries use Supabase client's parameterized calls
- File uploads (post-launch library feature): type allowlist, max size enforced server-side

---

## RLS Policy Reference

```sql
-- ══════════════════════════════════════
-- STUDENT POLICIES
-- ══════════════════════════════════════

-- Students read only their own task completions
CREATE POLICY "student_own_task_completions"
ON task_completions FOR ALL
USING (
  student_id = auth.uid()
  AND tenant_id = get_tenant_id()
);

-- Students read only their own doubts
CREATE POLICY "student_own_doubts"
ON doubts FOR ALL
USING (
  student_id = auth.uid()
  AND tenant_id = get_tenant_id()
);

-- Students read doubt_responses only for their own doubts
CREATE POLICY "student_own_doubt_responses"
ON doubt_responses FOR SELECT
USING (
  doubt_id IN (
    SELECT id FROM doubts WHERE student_id = auth.uid()
  )
  AND tenant_id = get_tenant_id()
);

-- Students read classes they are enrolled in (no write)
CREATE POLICY "student_enrolled_classes"
ON classes FOR SELECT
USING (
  id IN (
    SELECT class_id FROM class_enrollments WHERE student_id = auth.uid()
  )
  AND tenant_id = get_tenant_id()
);

-- ══════════════════════════════════════
-- TEACHER POLICIES
-- ══════════════════════════════════════

-- Teachers read students in their assigned classes only
CREATE POLICY "teacher_class_students"
ON students FOR SELECT
USING (
  id IN (
    SELECT student_id FROM class_enrollments
    WHERE class_id IN (
      SELECT id FROM classes WHERE teacher_id = auth.uid()
    )
  )
  AND tenant_id = get_tenant_id()
);

-- Teachers write attendance for their class students only
CREATE POLICY "teacher_attendance_write"
ON attendance FOR ALL
USING (
  class_id IN (
    SELECT id FROM classes WHERE teacher_id = auth.uid()
  )
  AND tenant_id = get_tenant_id()
);

-- Teachers write grades for their class students only
CREATE POLICY "teacher_grades_write"
ON grades FOR ALL
USING (
  teacher_id = auth.uid()
  AND tenant_id = get_tenant_id()
);

-- Teachers read/write doubts for their class students
CREATE POLICY "teacher_class_doubts"
ON doubts FOR SELECT
USING (
  class_id IN (
    SELECT id FROM classes WHERE teacher_id = auth.uid()
  )
  AND tenant_id = get_tenant_id()
);

CREATE POLICY "teacher_doubt_responses_write"
ON doubt_responses FOR INSERT
WITH CHECK (
  teacher_id = auth.uid()
  AND tenant_id = get_tenant_id()
);

-- ══════════════════════════════════════
-- ADMIN POLICIES
-- ══════════════════════════════════════

-- Admins can read/write all data — scoped to their tenant only
CREATE POLICY "admin_tenant_full_access"
ON students FOR ALL
USING (
  tenant_id = get_tenant_id()
  AND (SELECT role FROM users WHERE id = auth.uid()) = 'admin'
);

-- Same pattern applies to: classes, teachers, study_plan_templates,
-- study_plan_tasks, announcements, grades, attendance, doubts
```

---

## Middleware Implementation

```typescript
// middleware.ts (Next.js root)
import { createServerClient } from '@supabase/ssr'
import { NextRequest, NextResponse } from 'next/server'

export async function middleware(request: NextRequest) {
  const response = NextResponse.next()
  
  // 1. Create Supabase client for this request
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { /* cookie helpers */ } }
  )

  // 2. Get session — validates JWT
  const { data: { session } } = await supabase.auth.getSession()
  const { pathname } = request.nextUrl

  // 3. Redirect unauthenticated users to login
  if (!session) {
    if (pathname.startsWith('/classroom') || pathname.startsWith('/admin')) {
      return NextResponse.redirect(new URL('/auth/login', request.url))
    }
    return response
  }

  const role = session.user.user_metadata?.role
  const mfaVerified = session.user.user_metadata?.mfa_verified

  // 4. Route guards — role must match route prefix
  if (pathname.startsWith('/classroom/student') && role !== 'student') {
    return NextResponse.json({ error: 'UNAUTHORIZED' }, { status: 403 })
  }
  if (pathname.startsWith('/classroom/teacher') && role !== 'teacher') {
    return NextResponse.json({ error: 'UNAUTHORIZED' }, { status: 403 })
  }
  if (pathname.startsWith('/admin') && role !== 'admin') {
    return NextResponse.json({ error: 'UNAUTHORIZED' }, { status: 403 })
  }

  // 5. Admin MFA gate
  if (pathname.startsWith('/admin') && !mfaVerified) {
    return NextResponse.redirect(new URL('/auth/mfa-setup', request.url))
  }

  // 6. Inject tenant_id for downstream API handlers
  const tenantId = session.user.user_metadata?.tenant_id
  response.headers.set('x-tenant-id', tenantId)
  response.headers.set('x-user-role', role)

  return response
}

export const config = {
  matcher: ['/classroom/:path*', '/admin/:path*', '/api/:path*'],
}
```

---

## Audit Log Schema

All admin actions are automatically logged for compliance and incident investigation.

```sql
CREATE TABLE audit_logs (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  tenant_id   uuid NOT NULL REFERENCES tenants(id),
  admin_id    uuid NOT NULL REFERENCES users(id),
  action_type text NOT NULL, -- 'CREATE', 'UPDATE', 'DELETE', 'DEACTIVATE', 'INVITE'
  target_table text NOT NULL, -- 'students', 'teachers', 'classes', etc.
  target_id   uuid,
  payload     jsonb,          -- before/after state
  ip_address  inet,
  user_agent  text,
  created_at  timestamptz DEFAULT NOW()
);

-- RLS: admins can read their own tenant's audit logs (read-only)
CREATE POLICY "admin_audit_read"
ON audit_logs FOR SELECT
USING (tenant_id = get_tenant_id());

-- No UPDATE or DELETE on audit_logs — append-only by design
```
