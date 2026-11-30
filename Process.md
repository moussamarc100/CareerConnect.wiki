## Sprints

| Sprint | Milestone | Scope | Board |
| --- | --- | --- | --- |
| 1 | [Sprint 1](https://github.com/moussamarc100/CareerConnect/milestone/1) | Setup, auth, profiles, resume upload | [Board #1](https://github.com/users/moussamarc100/projects/1) |
| 2 | [Sprint 2](https://github.com/moussamarc100/CareerConnect/milestone/2) | Postings, search, applications, status tracking, reminders, CI pipeline | [Board #2](https://github.com/users/moussamarc100/projects/2) |
| 3 | [Sprint 3](https://github.com/moussamarc100/CareerConnect/milestone/3) | Recruiter dashboard, analytics, notifications, AI resume feedback, unit tests in CI | [Board #3](https://github.com/users/moussamarc100/projects/3) |
| 4 | [Sprint 4](https://github.com/moussamarc100/CareerConnect/milestone/4) | AI features v2, hardening, coverage, static analysis, final demo | Sprint 4 board |

Each board has Todo / In Progress / Done; user stories are linked issues, sprint process tasks (minutes, logs, CI, report) are draft cards. New issues are added to the current board automatically.

## Issues and labels

Every feature is a `user-story` issue: As a / I want / so that, context, acceptance criteria, acceptance tests `AT-x.n` as checkboxes, tasks as checkboxes, estimate and priority. Labels: `user-story`, `team-generated` (our own stories versus the AI-generated set required in Sprint 1), `high-priority` / `medium-priority` / `low-priority`, `bug`, `documentation`, `enhancement`.

## Branching and pull requests

- `main` holds reviewed, CI-green code only.
- One short-lived branch per story or fix, named `feature/us20-archive-reopen`, `feature/sprint3-notifications`, `fix/recruiter-nav`.
- Every change returns through a pull request that says what it adds and closes its issue (`Closes #63`). Dependent stories branch from each other and the PR states the merge order.
- CI must pass on the PR before merge. From Sprint 4, a second member reviews and approves on GitHub before merging.

## Continuous integration

`.github/workflows/ci.yml` runs on every push, pull request and on demand: install backend → backend tests → install frontend → oxlint static analysis → frontend tests → production build. Node 24, `npm ci` for reproducible installs, read-only repository permission, 10-minute cap. Results show in the Actions tab and on each PR.

## Testing

- Backend: `node:test` against the real Express app with a throwaway JSON store; one test per acceptance test (`AT-31.1 …`), plus access control, failure and edge cases.
- Frontend: pure-function unit tests (`groupByWeek`) and jsdom-simulated clicks (`dashboardInteractions.test.js`).
- AI: the Gemini client is replaced by a fake; tests assert the prompt content, the validated output shape, 400/401 paths, timeouts, 503 retry and missing-key handling. CI never calls the real API.
- Each member maps their acceptance tests to test files in `docs/Sprint3-<name>-tests.md`.

## Logs and documentation

- `Contribution_Logs/<Name>_Sprint<N>_Contribution_Log.md` per member per sprint.
- `AI_Log/<Name>/` holds each member's AI usage log PDF per sprint, with prompts, outputs, validation and decisions.
- `Meeting_Minutes/` holds the team meeting minutes.