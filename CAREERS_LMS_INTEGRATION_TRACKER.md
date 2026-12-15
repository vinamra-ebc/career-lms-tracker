# PRAXIS Careers ↔ LMS: integration tracker

This file is shared by the Careers team and the LMS (EBC Learning / MyStudio) team. It tracks
the status of every API Careers needs from the LMS: what is already built, what is in
progress and what is still to be built.

**Last updated:** 15 Dec 2026 (Careers team)

## How to update this file

- When you start, finish or change an API, edit its row: add the date, the server it is
  on (nutmeg, staging, production) and its state in **Notes**.
- Add a line to the [Change log](#change-log) at the bottom with the date, your team and
  what changed.
- If an endpoint's shape differs from what is written here, write the actual shape in
  **Notes**, or link to the spec. Careers will adjust.
- Commit straight to `main` with a short message, e.g. `LMS tracker: L7 built on nutmeg`.

**Careers side** says whether Careers has the code that uses the API:
*Ready* (built, waiting for the LMS), *Partly* (some of it), *Not started*.

## Already built on the LMS side

These exist and Careers already calls them, or has code ready to call them.

| API | Where | Careers use | Notes |
|---|---|---|---|
| Webstore SSO sign-in (HS256 JWT: customers_id, name, email; 1-hour life) | EBC SSO server | Live: "Sign in with EBC Learning" | Careers blocks token reuse itself, so no extra claims are needed (old L2 dropped). |
| `POST /oauth2/access_token/` (client credentials) | nutmeg | Create User API and all MyStudio calls | On 14 Dec nutmeg returned `invalid_client` for the issued pair. See L5. |
| `POST /api/external/v1/create/user/` (Create User v1) | nutmeg | Every new Careers student gets an LMS learner account in the background | 409 `user_already_exists` is treated as success. |
| `GET /api/mystudio/v1/health` | nutmeg (30 Nov) | Connection check | |
| `GET /api/mystudio/v1/groups` | nutmeg (30 Nov) | Career-track groups; used as the track list until L7 exists | Needs `careerTrackId` and `programmeId` (L8). |
| `GET /api/mystudio/v1/courses?institutionId` | nutmeg (30 Nov) | Older live course read | Being replaced by the course feed (L12). Currently requires `institutionId`. |
| `POST /api/mystudio/v1/courses/resolve` | nutmeg (30 Nov) | Course badge state per group | Plans now work out badge state from the synced feed; see L13. |
| `GET /api/mystudio/v1/students?email` | nutmeg (30 Nov) | Find a student's LMS user and programme | Lookup by email only; a roster list is L11. |
| `GET /api/mystudio/v1/students/{id}/courses` | nutmeg (30 Nov) | Course progress | Fields still to confirm against L14. |
| `POST` / `DELETE /api/mystudio/v1/groups/{id}/members` | nutmeg (30 Nov) | Not used: track membership is managed in MyStudio | |
| Course status-change webhook | nutmeg | Careers receiver built (`/api/webhooks/mystudio`) | Today: sent once, no retry, different signing from staff webhooks. See L16. |
| Student API (`/api/me`, `/api/me/cv`) | nutmeg | Careers pushes profile and CV changes per student | Needs a per-student token (agreed 11 Dec: nutmeg to accept the webstore SSO token as Bearer). |

The MyStudio calls above are covered by Careers tests with a stubbed server. None has yet
been run against nutmeg end to end, because of the client credentials problem (L5).

## Still required from the LMS

### Sign-in and accounts

| # | Need | Endpoint and shape | Why Careers needs it | Careers side | Notes |
|---|---|---|---|---|---|
| L4 | Account change events | Webhooks `user.updated` (email, name), `user.deactivated`, `user.deleted`, keyed by `customers_id` | Keeps Careers accounts, suspension and the 1-year retention rule in step with EBC | Partly: webhook receiver exists | |

### Roster

| # | Need | Endpoint and shape | Why Careers needs it | Careers side | Notes |
|---|---|---|---|---|---|
| L5 | MyStudio access with our client ID and secret, plus a sandbox (R7, R8) | `POST /oauth2/access_token/` with the issued client ID and secret (`grant_type=client_credentials`); the token accepted on every `/api/mystudio/v1` call. A staging server seeded with one institution, programmes, track groups, students and staff | Careers calls MyStudio as itself, with no person signed in | Ready: `npm run mystudio:check` runs once it works | 14 Dec: nutmeg says `invalid_client`. Which server is the pair valid on, and is client credentials switched on for it? |
| L6 | Institution data | `GET /institutions` (paged, `updatedSince`) and `GET /institutions/{id}`: id (`inst_{college_id}`), name, short name, status (active, inactive), Careers enabled (yes/no), logo URL and brand colours (if Studio holds them), programmes `[{id (short_name), name, years, sections, status}]`, updatedAt. Webhooks `institution.created`, `institution.updated`, `institution.deactivated` | Careers creates and updates its institutions from Studio. Today Studio IDs and programmes are typed in by hand; no MyStudio endpoint lists programmes without an admin login | Not started | |
| L7 | Career-track list (C1) | `GET /career-tracks?institutionId`: careerTrackId (one of the 7 keys), name, status, updatedAt | Studio institutions show only Studio's tracks in Careers | Ready: falls back to groups while this returns 404 | |
| L8 | `careerTrackId` on groups (R1, C3) | Add `careerTrackId`, subtype `career-track` and `programmeId` to each group; filter `/groups` by `careerTrackId` | Matching on the group name breaks when faculty rename a group | Ready | |
| L9 | Group members (C2) | `members[]` on `GET /groups`, or `GET /groups/{id}/members` (paged): userId, email, addedAt, addedBy | A Studio student's career tracks in Careers come from group membership | Partly: membership sync built | Also needed to tell apart two groups of the same track in one programme. |
| L10 | Staff and roles | `GET /staff?institutionId` (paged) and `GET /staff/lookup?email`: userId, email, name, institutionId, roles (`institution_admin`, `placement_faculty`, `teaching_faculty`), placementAccess (`track_only`, `all_tracks`), status, updatedAt. Webhook `staff.changed` | MyStudio is the master record for staff. Careers mirrors roles at sign-in and nightly | Ready: client, sync and webhook receiver built 8 Dec | |
| L11 | Student roster | `GET /students?institutionId&programmeId&updatedSince` (paged): id, email, name, programmeId, year, section, status | Admins see the cohort before students first sign in; year moves up each academic year. MyStudio is the master record for students | Not started | Today only lookup by email exists. |

### Courses

| # | Need | Endpoint and shape | Why Careers needs it | Careers side | Notes |
|---|---|---|---|---|---|
| L12 | Course feed with tracks and skills (R2) | One `GET /courses` (paged, keyset cursor) returning every course, EBC and faculty-created, with all runs at every institution (each run has `institutionId`). Same call with `updatedSince` for the nightly sync. `GET /courses/{courseId}` in the same format. Fields: id, courseKey, title, level, careerTrackIds[], skills[], tags, status, visibility, runs[] (institutionId, status, assignedGroupIds, createdByUserId, courseTeamUserIds), updatedAt, version | Careers keeps its own copy; plan generation picks courses only from it and never calls Studio at plan time | Ready: sync built and deployed 14 Dec, switched off until the feed exists | Contract v0.3 (14 Dec) to be shared. Today `/courses` requires `institutionId`; the feed needs it optional. |
| L13 | Run state per group (R3) | Run data in the L12 feed (`assignedGroupIds`, run status), or `POST /courses/resolve` returning a state per course with runId and links | Plan course badges come only from this, never from the AI | Ready: Careers works out the badge from synced runs | May be covered by L12; confirm. |
| L14 | Progress and completion (R4) | `GET /students/{id}/courses`: status, progressPct, lastActivityAt, completedAt, certificateUrl | Plan completion, the 80% placement-ready rule, the Needs Attention panel | Partly | Endpoint exists; confirm these fields. |
| L15 | Enrol in a recommended course | `POST /enrolments {userId, courseId or runId, source: careers_plan}`, or a self-enrol link per course | Courses recommended in a plan should appear on the student's LMS dashboard | Not started | |

### Notifications

| # | Need | Endpoint and shape | Why Careers needs it | Careers side | Notes |
|---|---|---|---|---|---|
| L16 | Change webhooks (R9) | Events `course.*` (status changes), `course.run_assigned`, `group.members_changed`, `staff.changed`, `user.*`. HMAC of `timestamp.body`, event id, retries with backoff, one signing scheme for all | Badges, rosters and roles update without polling | Ready: receiver handles `course.*` and staff events | Course status webhooks are being built by the LMS team. Careers then calls `GET /courses/{courseId}`. |

### Sessions

| # | Need | Endpoint and shape | Why Careers needs it | Careers side | Notes |
|---|---|---|---|---|---|
| L18 | Institution session balance | `GET /institutions/{id}/sessions`: purchased, used, remaining, maxSessionsPerStudent, packs `[{packSize 25, 50 or 100, purchasedAt, expiresAt, poReference, invoiceId}]`. Webhooks `sessions.purchased`, `sessions.ceiling_changed` | Sessions are bought on the LMS side. Careers shares the pool out (group allocation, overrides, request approvals) and must not allocate or book past what was bought | Not started: Careers keeps its own pool today | Careers' own purchase screens go once this is live. |
| L19 | Session usage write-back | `POST /institutions/{id}/sessions/usage`: {sessionId, studentEmail or userId, counsellor, status (completed, cancelled, missed), consumedAt, idempotencyKey}; a reversal when a session is given back. Returns the new balance | Both sides show the same balance. Only usage is sent; allocations stay in Careers | Not started | |

## Change log

| Date | Team | Change |
|---|---|---|
| 15 Dec 2026 | Careers | File created from the Careers requirements doc (rev 85) and the endpoints Careers calls today. |
