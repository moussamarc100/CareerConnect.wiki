# CareerConnect

SOEN 341 — Software Process, Fall 2026. Team: Marc Moussa, Wiame Essalahia, Harsh Shewraj, Yasmeen Shelkh, Chaymae Yartaoui.

CareerConnect is a job search and application tracking platform. Job seekers manage a profile and resumes, search and apply to postings, track every application through its statuses, and get in-app notifications and a weekly activity chart. Recruiters create, edit, archive and reopen postings, review applicants, update statuses, schedule interviews and get notified of new applications. One Generative AI feature, AI resume feedback powered by Gemini, is live; AI job matching is the Sprint 4 extension.

## Pages

- [[Architecture]] — stack, folders, data flow, API map
- [[Setup]] — run the app and the tests locally
- [[Features]] — every feature with the user story, the page and the endpoint
- [[Process]] — sprints, boards, milestones, branching, reviews, CI, logs

## Repository map

| Folder | Holds |
| --- | --- |
| `pages/` | React + Vite frontend (`src/` pages and components, `tests/` unit and simulated UI tests) |
| `server/` | Express backend (`routes/`, `utils/`, `middleware/`, `tests/`, JSON data files) |
| `.github/workflows/ci.yml` | CareerConnect CI pipeline |
| `docs/` | Per-member acceptance-test to test-file maps for Sprint 3 |
| `AI_Log/<member>/` | Each member's AI usage log PDF per sprint |
| `Contribution_Logs/` | Each member's contribution log per sprint |
| `Meeting_Minutes/` | Team meeting minutes |

Links: [Issues](https://github.com/moussamarc100/CareerConnect/issues) · [Milestones](https://github.com/moussamarc100/CareerConnect/milestones) · [Project boards](https://github.com/moussamarc100/CareerConnect/projects) · [Actions](https://github.com/moussamarc100/CareerConnect/actions) · [Pull requests](https://github.com/moussamarc100/CareerConnect/pulls)