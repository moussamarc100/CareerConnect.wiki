Each feature links to its user story issue. Acceptance tests are numbered `AT-<story>.<n>` in the issue and in the test files under `server/tests/` and `pages/tests/`.

## User management

| Feature | Story | Where |
| --- | --- | --- |
| Registration and login for job seekers and recruiters, Argon2id hashing, sessions, logout | [#7](https://github.com/moussamarc100/CareerConnect/issues/7) US-01, [#18](https://github.com/moussamarc100/CareerConnect/issues/18) US-12, [#19](https://github.com/moussamarc100/CareerConnect/issues/19) US-13, [#21](https://github.com/moussamarc100/CareerConnect/issues/21) US-15 | `/signup`, `/login`, `/recruiter/register`; `routes/auth.js` |
| Job seeker and recruiter profiles | [#8](https://github.com/moussamarc100/CareerConnect/issues/8) US-02, [#17](https://github.com/moussamarc100/CareerConnect/issues/17) US-11 | `/profile`, `/recruiter/profile`; `routes/profile.js` |
| Resume upload, replace, delete; multiple named resumes with a primary | [#9](https://github.com/moussamarc100/CareerConnect/issues/9) US-03, [#27](https://github.com/moussamarc100/CareerConnect/issues/27) US-13 | `/profile`; `routes/resumes.js` |
| Recruiters only see and manage their own postings and applicants (403/401 everywhere) | [#74](https://github.com/moussamarc100/CareerConnect/issues/74) US-31 | `middleware/requireLogin.js`, ownership checks in `routes/jobs.js`; `tests/accessControl.test.js` |

## Job search and applications

| Feature | Story | Where |
| --- | --- | --- |
| Job search and filtering by keyword, location, category | [#11](https://github.com/moussamarc100/CareerConnect/issues/11) US-05 | `/jobs`; `GET /api/jobs` |
| Job details view | [#51](https://github.com/moussamarc100/CareerConnect/issues/51) | `/jobs/:id` |
| Apply with confirmation; duplicate application blocked | [#12](https://github.com/moussamarc100/CareerConnect/issues/12) US-06, [#52](https://github.com/moussamarc100/CareerConnect/issues/52) | `POST /api/applications/:jobId` |
| Withdraw an application | [#29](https://github.com/moussamarc100/CareerConnect/issues/29) US-15 | `PATCH /api/applications/:id/withdraw` |
| Track status: Applied, Under Review, Interview, Offered, Rejected | [#54](https://github.com/moussamarc100/CareerConnect/issues/54) US-04 | `/applications`; `PATCH /:id/status` |
| Application history dashboard and statistics | [#14](https://github.com/moussamarc100/CareerConnect/issues/14) US-08, [#67](https://github.com/moussamarc100/CareerConnect/issues/67) US-24 | `/applications`; `GET /api/applications/me/stats` |
| Applications submitted over time (weekly chart, 4 or 12 weeks) | [#68](https://github.com/moussamarc100/CareerConnect/issues/68) US-25 | `ApplicationActivity.jsx`, `utils/groupByWeek.js` |
| Saved jobs with deadline reminders; follow-up reminders | [#15](https://github.com/moussamarc100/CareerConnect/issues/15) US-09, [#26](https://github.com/moussamarc100/CareerConnect/issues/26) US-12 | `/saved-jobs`; `routes/savedJobs.js` |

## Recruiter features

| Feature | Story | Where |
| --- | --- | --- |
| Create, edit, close postings | [#10](https://github.com/moussamarc100/CareerConnect/issues/10) US-04 | `/recruiter/jobs/new`, `/recruiter/jobs/:id/edit` |
| Archive and reopen postings; archived tab | [#63](https://github.com/moussamarc100/CareerConnect/issues/63) US-20 | `PATCH /api/jobs/:id/archive`, `/reopen` |
| Application counts per posting | [#64](https://github.com/moussamarc100/CareerConnect/issues/64) US-21 | `GET /api/jobs/mine` |
| Review applicants, filter by status and date, update status | [#13](https://github.com/moussamarc100/CareerConnect/issues/13) US-07, [#65](https://github.com/moussamarc100/CareerConnect/issues/65) US-22 | `/recruiter/jobs/:id/applicants` |
| Candidate full application view, shortlist, private notes | [#66](https://github.com/moussamarc100/CareerConnect/issues/66) US-23, [#28](https://github.com/moussamarc100/CareerConnect/issues/28) US-14, [#25](https://github.com/moussamarc100/CareerConnect/issues/25) US-11 | `/recruiter/jobs/:id/applicants/:applicationId` |
| Schedule interviews, candidate response, .ics download | interviews (Sprint 3) | `routes/interviews.js` |

## Notifications

| Feature | Story | Where |
| --- | --- | --- |
| Recruiter notified of each new application (owner only) | [#69](https://github.com/moussamarc100/CareerConnect/issues/69) US-26 | `utils/notifications.js`, bell in `NotificationBell.jsx` |
| Mark one notification read; opening the bell does not clear all | [#70](https://github.com/moussamarc100/CareerConnect/issues/70) US-27 | `PATCH /api/notifications/:id/read` |
| Interview invitation notification; delete notifications | [#71](https://github.com/moussamarc100/CareerConnect/issues/71) US-28, [#72](https://github.com/moussamarc100/CareerConnect/issues/72) US-29 | `routes/notifications.js` |

## AI feature

| Feature | Story | Where |
| --- | --- | --- |
| AI resume feedback: extract text from PDF/DOCX, versioned prompt, Gemini call with timeout and 503 retry, validated JSON answer (content, formatting, keywords), labelled AI-generated, friendly errors with retry | [#73](https://github.com/moussamarc100/CareerConnect/issues/73) US-30, PR [#80](https://github.com/moussamarc100/CareerConnect/pull/80) | `/profile` "Get AI feedback"; `routes/resumeFeedback.js`, `utils/aiClient.js`; 13 tests in `tests/resumeFeedback.test.js` with the client mocked |
| Sprint 4: job-tailored feedback with saved history; AI job matching | [#91](https://github.com/moussamarc100/CareerConnect/issues/91), [#90](https://github.com/moussamarc100/CareerConnect/issues/90) | in progress |