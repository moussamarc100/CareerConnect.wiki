## Stack

| Layer | Technology | Why |
| --- | --- | --- |
| Frontend | React 18 with Vite, React Router | Fast dev server, one page per route, simple component model |
| Backend | Node.js 24, Express | Small REST API the whole team could read and test |
| Storage | JSON files under `server/` (users, jobs, applications, resumes, notifications) | Zero setup on five machines; trivially replaced by a fake store in tests |
| Auth | Session cookie; passwords hashed with Argon2id; `requireLogin` middleware | Secure defaults without an external auth service |
| AI | Google Gemini `generateContent` through `server/utils/aiClient.js` | Resume feedback; key in `server/.env` (`GEMINI_API_KEY`), never committed |
| Tests | `node:test` + `node:assert` on both sides; jsdom for simulated UI | No extra framework; discovered automatically by `npm test` |
| CI | GitHub Actions (`.github/workflows/ci.yml`) | Backend tests, static analysis (oxlint), frontend tests, production build on every push and PR |

## Request flow

1. The browser loads the React app from `pages/` (Vite dev server on port 5173 in development).
2. Pages call the API under `/api/...` with `fetch`; the session cookie identifies the user.
3. Express routes in `server/routes/` validate the request, check `requireLogin` and ownership, and read or write the JSON store through helpers in `server/utils/`.
4. For AI feedback, `routes/resumeFeedback.js` extracts text from the stored PDF or DOCX, builds the versioned prompt, calls `utils/aiClient.js` (timeout, retry on 503), validates the JSON answer and returns it labelled `aiGenerated: true`.

## API map

| Mount | Route file | Main endpoints |
| --- | --- | --- |
| `/api/auth` | `auth.js` | `POST /signup`, `POST /login`, `POST /logout`, `GET /me` |
| `/api/profile` | `profile.js` | `GET/PUT /` profile, `POST/GET/DELETE /resume` |
| `/api/profile/resumes` | `resumes.js` | multiple named resumes: `POST /`, `GET /`, `GET /:id/file`, `PATCH /:id/primary`, `DELETE /:id` |
| `/api/profile/resume/feedback` | `resumeFeedback.js` | `POST /` AI resume feedback (job seeker, 400 without resume, 401 logged out) |
| `/api/jobs` | `jobs.js` | `GET /`, `GET /:id`, `GET /mine`, `POST /`, `PUT /:id`, `PATCH /:id/close`, `/archive`, `/reopen`, `GET /:id/applications`, `GET /:id/applications/:applicationId` |
| `/api/applications` | `applications.js`, `interviews.js` | `POST /:jobId` apply, `GET /me`, `GET /me/stats`, `PATCH /:id/status`, `/withdraw`, `/shortlist`, `/notes`, `/recruiter-notes`, `/interview`, `/interview/response`, `GET /:id/interview.ics`, `GET /:id/resume` |
| `/api/saved-jobs` | `savedJobs.js` | `GET /`, `POST /:jobId`, `DELETE /:jobId` |
| `/api/notifications` | `notifications.js` | `GET /`, `PATCH /:id/read`, `PATCH /read-all`, `DELETE /:id`, `DELETE /read` |

## Frontend routes

| Path | Page |
| --- | --- |
| `/`, `/login`, `/signup` | Landing, job seeker login and signup |
| `/recruiter/login`, `/recruiter/register` | Recruiter login and registration |
| `/profile` | Job seeker profile, resumes, AI feedback button |
| `/jobs`, `/jobs/:id` | Job search with filters; job details and apply |
| `/saved-jobs` | Saved jobs with deadline reminders |
| `/applications` | My Applications: status tracking, statistics, weekly activity chart |
| `/recruiter/profile` | Recruiter profile with notification bell |
| `/recruiter/jobs`, `/recruiter/jobs/new`, `/recruiter/jobs/:id/edit` | Postings list with counts and archive tab; create and edit |
| `/recruiter/jobs/:id/applicants`, `/recruiter/jobs/:id/applicants/:applicationId` | Applicants with filters; candidate detail, status, notes, interview |