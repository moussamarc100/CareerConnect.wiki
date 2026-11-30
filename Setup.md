Requires Node.js 24 and npm. Two terminals: one for the backend, one for the frontend.

## Backend

```bash
cd server
npm ci
node index.js
```

The API listens on the port printed at startup. Data is stored in JSON files inside `server/`.

For the AI resume feedback feature, create `server/.env` (git-ignored):

```
GEMINI_API_KEY=your_key_here
# optional
GEMINI_MODEL=gemini-2.5-flash
```

Without a key the feature returns a clear "not configured" error; everything else works.

## Frontend

```bash
cd pages
npm ci
npm run dev
```

Open the URL Vite prints (normally `http://localhost:5173`).

## Tests, static analysis and build

Run from the repository root; these are exactly the steps CI runs:

```bash
npm ci --prefix server
npm test --prefix server        # 15 backend test files, real Express app with a fake JSON store
npm ci --prefix pages
npm run lint --prefix pages     # oxlint static analysis
npm test --prefix pages         # 6 frontend test files (unit + jsdom simulated UI)
npm run build --prefix pages    # production build
```

The AI client is mocked in tests; no network call and no key are needed.

## Demo accounts

Create one job seeker at `/signup` and one recruiter at `/recruiter/register`. As the recruiter, post a job; as the seeker, upload a resume and apply. The recruiter's bell then shows the new-application notification.