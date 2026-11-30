# Text-to-Learn: AI-Powered Course Generator

Type a topic and get a full course: modules, lessons with examples, a quiz, key topics, further reading, a YouTube video for each module, Hinglish audio and a PDF download.

[![CI](https://github.com/La-pinoz/AI-powered-Course-Generator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/La-pinoz/AI-powered-Course-Generator/actions/workflows/ci.yml)

| | |
| --- | --- |
| **Live app** | `TODO: https://your-app.vercel.app` |
| **API health** | `TODO: https://your-api.onrender.com/api/health` |
| **Demo video (5 min)** | `TODO: demo video link` |

> **The first request after a quiet spell can take up to a minute.** The API runs on Render's free tier, which sleeps after about 15 minutes without traffic. The app shows a loading state while the API wakes up. It isn't broken.

---

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Where we differ from the roadmap, and why](#where-we-differ-from-the-roadmap-and-why)
- [Key design decisions](#key-design-decisions)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Environment variables](#environment-variables)
- [Running locally](#running-locally)
- [API](#api)
- [Tests](#tests)
- [Deployment](#deployment)
- [CI/CD](#cicd)
- [Known limits](#known-limits)

---

## Features

Each feature is mapped to the hackathon roadmap milestone or problem-statement requirement it covers.

| Roadmap | Feature | Done | Where it is in the app |
| --- | --- | :-: | --- |
| M4 | Auth0 login and sign-up (email and Google), log out | ✓ | Landing page "Get started for free"; "Log out" in the top bar |
| M8, Core challenge | Prompt to course: a topic and a depth (quick, standard, in-depth) give 3–6 modules of 3–5 lessons each | ✓ | Dashboard → create form → "Generate course" opens the syllabus |
| M5, M8 | Course tags | ✓ | Course cards (3 tags plus "+n") and the syllabus page |
| Core challenge | Lesson objectives and key topics | ✓ | Syllabus (key topics for each lesson) and the lesson header |
| M6 | Rich lessons rendered from typed JSON blocks (heading, paragraph, code, list, example, callout) | ✓ | Lesson page |
| M6 | Quiz (multiple-choice questions with explanations) | ✓ | "Quiz" section of the lesson page |
| Core challenge | Further reading (articles, docs, videos) for each lesson | ✓ | "Further reading" at the end of the lesson page and the PDF |
| M9 | A YouTube video for each module, picked by Gemini from search results | ✓ | Sidebar and syllabus → "Module video" |
| M10 | Hinglish audio explanation (script by Gemini, voice by Gemini TTS), with a player and transcript | ✓ | "Listen in Hinglish" card on every lesson |
| M11 | Download a lesson as a PDF (html2canvas + jsPDF) | ✓ | "Download PDF" in the lesson header |
| M5, M7 | Saved courses with progress | ✓ | Dashboard cards with a progress bar; "Mark as completed" on a lesson; ✓ in the sidebar |
| M7 | Sidebar and top-bar layout, nested routes, deep links, loading and error states | ✓ | Every signed-in page |
| M12 | Hosting (Render + Vercel) and CI with GitHub Actions | ✓ | [Deployment](#deployment), [CI/CD](#cicd) |

---

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>(React SPA)"]

    subgraph Vercel
        W["Static web app<br/>Vite build"]
    end

    subgraph Render
        API["Express API<br/>one instance"]
    end

    subgraph Atlas["MongoDB Atlas"]
        DB[("users, courses,<br/>modules, lessons")]
        FS[("GridFS<br/>lessonAudio MP3s")]
    end

    A["Auth0<br/>Universal Login"]
    G["Google Gemini<br/>text + TTS"]
    Y["YouTube Data API v3"]

    U -- "loads the app" --> W
    U -- "sign in, get access token" --> A
    U -- "HTTPS /api/*<br/>Bearer JWT" --> API
    U -.->|"youtube-nocookie embed"| Y
    API -- "verify JWT, /userinfo" --> A
    API --> DB
    API --> FS
    API -- "outline, lessons, video ranking,<br/>Hinglish script, speech" --> G
    API -- "search.list, videos.list" --> Y
```

The browser downloads the app from Vercel, then calls the Render API directly with an Auth0 access token. Every secret (Gemini, YouTube, the database) lives only on the API.

### How a course is made

1. **Prompt.** The user enters a topic (2–200 characters) and picks a depth on the dashboard.
2. **Outline.** `POST /api/courses` asks Gemini for a JSON outline (modules, lessons, objectives, key topics, tags) that has to match a schema. The server validates it, saves the course, modules and lessons, and returns at once. The browser goes to the syllabus page.
3. **Background lesson writing.** An in-memory queue writes the lessons one at a time per course, at most two Gemini calls at once overall. Each lesson goes `pending → generating → ready | failed`. The syllabus polls every 3 seconds while any lesson is still being written. Opening a lesson moves it to the front of the queue.
4. **Lesson page.** It shows the objectives, key-topic chips, content blocks, the quiz, the Hinglish audio card, further reading, "Mark as completed" and Previous / Next. A failed lesson shows "Retry".
5. **Module video, made on first open.** The first visit to a module's video page starts a job: Gemini writes a search phrase, YouTube returns candidates, and Gemini approves and orders the ones that fit the module. The result is saved, so the module is never searched again unless the user asks. A saved video older than 7 days is re-checked in the background, without delaying the page.
6. **Hinglish audio, made on request.** "Listen in Hinglish" starts a job: Gemini writes a Hinglish script from the lesson, Gemini TTS speaks it in chunks, and the server encodes an MP3 and stores it in GridFS. Replays stream the stored file.
7. **PDF.** "Download PDF" draws the lesson off-screen, captures it with html2canvas and lays it out on A4 pages with jsPDF, entirely in the browser.

---

## Where we differ from the roadmap, and why

| Roadmap | What we built | Why |
| --- | --- | --- |
| A `video` block in every lesson (M6, M9) | One video for each **module**, chosen by Gemini from YouTube results | YouTube search is limited to about 100 calls a day for the whole app. A course has 9–30 lessons but only 3–6 modules, and Gemini's ranking keeps off-topic results out. |
| `GET /api/youtube?query=…` from the browser (M9) | Search runs on the server once and the result is saved in the module | No search runs again on replays, and the quota is protected by a daily limit for each user and a stop when the quota runs out. |
| `VITE_YOUTUBE_API_KEY` on Vercel (M12) | `YOUTUBE_API_KEY` on the server only | Every `VITE_` value is compiled into the public JavaScript bundle, so a key there is readable by anyone. |
| TTS returns a `.wav` buffer to the frontend (M10) | MP3 stored in MongoDB GridFS, cached by a hash of the lesson text | A replay or download never calls Gemini again, and a 64 kbps MP3 is about a sixth of the size of the raw audio. |
| Hinglish enabled by an `autoTranslateToHindi` flag (M10) | Hinglish **on request**: a "Listen in Hinglish" card on every lesson | The roadmap allows "flag or user request". The click is the request, so a course-level flag would be redundant, and nothing is spent until someone listens. |
| Lessons generated as they are opened | A **background lesson queue** that starts right after the outline is saved | Creating a course takes one Gemini call, so it returns in seconds. Lessons are usually ready before the user opens them. |
| Chakra UI or Tailwind (M3) | Tailwind CSS v4 only, no component library | Plain, small and easy to read. The palette is defined once as theme tokens. |
| PDF with dark-theme support and custom fonts (M11) | A plain light PDF of one lesson | It prints well, and html2canvas can't parse the `oklch` colours Tailwind uses, so the PDF view uses its own inline styles. |
| Lesson route `/courses/:courseId/module/:moduleIndex/lesson/:lessonIndex` (M7) | Routes nested under `/courses/:courseId/...` with database IDs, e.g. `/courses/:courseId/lessons/:lessonId` | A database ID points at exactly one lesson or module, so links can't drift to the wrong one. Nesting under the course lets every API route check that the caller owns the course first. |
| Env names `MONGO_URI`, `AUTH0_ISSUER`, `VITE_API_URL` (M12) | `MONGODB_URI`, `AUTH0_ISSUER_BASE_URL`, `VITE_API_BASE_URL` | These match the libraries' own names (`express-oauth2-jwt-bearer` uses `issuerBaseURL`). `VITE_API_BASE_URL` includes `/api`. See the [mapping](#roadmap-env-names). |
| "Side Quest" mode (our own early idea, not in the roadmap) | Removed | It was never built, and "Further reading" covers the "where do I go next" need. |

---

## Key design decisions

- **Every course query is filtered by its creator.** The course's `creator` is the Auth0 `sub`. A course that doesn't exist or belongs to someone else returns **404, never 403**, so the API never confirms that another user's course exists.
- **AI output is validated, never trusted.** Gemini is called with a JSON schema. The server then validates the result (structure, lengths, counts), makes up to 3 attempts in total, and falls back to a second model (`GEMINI_FALLBACK_MODEL`) when the first is busy. A bad output is a 502, a busy or rate-limited model is a 503, and a timeout is a 504.
- **Search links instead of AI-written URLs.** Gemini invents plausible URLs that often 404. For further reading it returns only a title, a kind and a *search phrase*. The server builds each link from one fixed Google search template and drops anything that looks like a URL.
- **Readings are a lesson field, not a content block.** The content blocks feed both the renderer and the Hinglish audio cache key. Keeping readings out of them means existing audio stays cached and the block renderer doesn't change.
- **One error shape.** Every error response is `{ "message": string }`, produced by a single error handler. The message is shown for 4xx and for 502/503/504; any other 5xx is a generic message.
- **Raw upstream errors are only logged.** Gemini, YouTube and Auth0 error text never reaches the client, and axios errors from YouTube are never logged because their URL contains the key.
- **Atomic claiming.** Lesson, audio and video jobs claim their work with a single `findOneAndUpdate`, so two requests can't start the same job twice.
- **Restart-safe.** At boot the server resets lessons stuck in `generating` for over 3 minutes back to `pending`, and marks interrupted audio jobs as `failed`. Nothing is queued at boot: pending lessons are queued again on the next outline or lesson request. A video search that a restart interrupted becomes `failed` the next time its module is opened, and can be retried. So a restart or a cold start never leaves a job stuck for good.

---

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, Tailwind CSS 4, `@auth0/auth0-react`, html2canvas, jsPDF |
| Backend | Node.js 22, Express 5, Mongoose 9, `express-oauth2-jwt-bearer`, `@google/genai`, axios, `@breezystack/lamejs` (MP3) |
| Data | MongoDB Atlas, GridFS for audio |
| AI and APIs | Google Gemini (text and TTS), YouTube Data API v3 |
| Auth | Auth0 (Universal Login, RS256 access tokens) |
| Tests and lint | Vitest, supertest, mongodb-memory-server, jsdom, oxlint |
| Hosting and CI | Vercel (web), Render (API), GitHub Actions |

---

## Project structure

Two independent npm packages, with no root `package.json`. Run npm commands inside each folder.

```
.
├── .github/workflows/ci.yml   CI: server tests; client lint, tests and build
├── client/                    React SPA (deployed to Vercel)
│   ├── public/                Static files, incl. project_working.html ("How it works")
│   ├── src/
│   │   ├── pages/             LandingPage, Dashboard, CoursePage, LessonPage, ModuleVideoPage
│   │   ├── layouts/           DashboardLayout (protected: sidebar + top bar + <Outlet />)
│   │   ├── components/        layout/, dashboard/, lesson/ (+ lesson/blocks/), shared UI
│   │   ├── context/           Auth0 provider, CoursesContext (course list + open outline)
│   │   ├── hooks/             useLesson, useLessonAudio, useModuleVideo, usePolling, ...
│   │   ├── utils/             api.js (fetch wrapper), pdfLayout, courseSteps, inlineText, ...
│   │   └── constants/         course.js (kept identical to the server's courseConstants.js)
│   ├── tests/                 Vitest tests
│   └── vercel.json            SPA rewrite to index.html
└── server/                    Express API (deployed to Render)
    ├── server.js              Connects to Mongo, runs start-up recovery, listens
    ├── app.js                 Builds the Express app (imported by tests)
    ├── routes/                URL → middleware → controller
    ├── controllers/           Read and check the request, call a service, send the response
    ├── services/              Business logic: Gemini, queues and jobs, YouTube, GridFS
    ├── models/                Mongoose schemas: User, Course, Module, Lesson
    ├── middlewares/           checkJwt, validateObjectId, errorHandler
    ├── utils/                 asyncHandler, courseConstants, readingUrl, MP3 worker, ...
    ├── config/                env loading and checks, DB connection, CLIENT_ORIGIN parsing
    └── tests/                 Vitest + supertest tests
```

The server is layered: **routes → controllers → services → models**. Controllers never call Gemini or YouTube directly, and services never touch `req` or `res`.

---

## Environment variables

Copy each `.env.example` to `.env` and fill in the values. `.env` files are git-ignored. The values below are placeholders.

### `server/.env`

The server refuses to start, and names the missing variable, if any required one is unset.

| Variable | Required | Holds | Local | Production (Render) |
| --- | :-: | --- | --- | --- |
| `PORT` | ✓ | Port to listen on | `5000` | Set by Render; don't add it |
| `MONGODB_URI` | ✓ | Atlas connection string, database `text-to-learn` | `mongodb+srv://<user>:<password>@<cluster>/text-to-learn` | Same format |
| `AUTH0_ISSUER_BASE_URL` | ✓ | `https://` + Auth0 tenant domain + trailing `/` | `https://your-tenant.auth0.com/` | Same |
| `AUTH0_AUDIENCE` | ✓ | Auth0 API identifier (same as `VITE_AUTH0_AUDIENCE`) | `https://your-api-identifier` | Same |
| `CLIENT_ORIGIN` | ✓ | Allowed browser origin(s) for CORS. A comma-separated list, matched exactly, with no trailing slash and no wildcards | `http://localhost:5173` | `https://your-app.vercel.app` (optionally `,http://localhost:5173`) |
| `GEMINI_API_KEY` | ✓ | Google AI Studio API key | your key | your key |
| `GEMINI_MODEL` | ✓ | Model for outlines, lessons, scripts and video ranking | e.g. `gemini-3.5-flash-lite` | Same |
| `GEMINI_FALLBACK_MODEL` | | Second model tried when the first is busy or slow | e.g. `gemini-3.5-flash` | Same |
| `LESSON_GEN_CONCURRENCY` | | Max lesson-writing Gemini calls at once | default `2` | default |
| `LESSON_ATTEMPT_TIMEOUT_MS` | | Timeout for one lesson attempt | default `60000` | default |
| `LESSON_TOTAL_TIMEOUT_MS` | | Timeout for one lesson across retries | default `120000` | default |
| `GEMINI_TTS_MODEL` | | Text-to-speech model | default `gemini-3.8-flash-tts` | default |
| `GEMINI_TTS_FALLBACK_MODEL` | | Second TTS model tried when the first is busy | e.g. `gemini-3.8-flash-lite-tts` | Same |
| `GEMINI_TTS_VOICE` | | Prebuilt TTS voice | default `Sulafat` | default |
| `AUDIO_GEN_CONCURRENCY` | | Max Hinglish audio jobs at once | default `1` | default |
| `AUDIO_DAILY_LIMIT_PER_USER` | | New audio jobs per user per UTC day (429 after that) | default `10` | default |
| `AUDIO_TOTAL_TIMEOUT_MS` | | Deadline for one audio job | default `300000` | default |
| `YOUTUBE_API_KEY` | | YouTube Data API v3 key. **Server only.** Without it, saved videos still show but new searches report that videos are unavailable | your key | your key |
| `YOUTUBE_REGION_CODE` | | Two-letter country whose viewable videos are searched | default `IN` | default |
| `VIDEO_GEN_CONCURRENCY` | | Max module video jobs at once | default `2` | default |
| `VIDEO_DAILY_LIMIT_PER_USER` | | New video searches per user per UTC day (429 after that) | default `20` | default |

### `client/.env`

These values are compiled into the public bundle, so **never put a secret in a `VITE_` variable**.

| Variable | Required | Holds | Local | Production (Vercel) |
| --- | :-: | --- | --- | --- |
| `VITE_AUTH0_DOMAIN` | ✓ | Auth0 tenant domain, without `https://` | `your-tenant.auth0.com` | Same |
| `VITE_AUTH0_CLIENT_ID` | ✓ | Client ID of the Auth0 single-page application | your client ID | Same |
| `VITE_AUTH0_AUDIENCE` | ✓ | Auth0 API identifier | `https://your-api-identifier` | Same |
| `VITE_API_BASE_URL` | | Base URL of the API, **including `/api`**. Defaults to `/api` | `/api` (Vite proxies it to `localhost:5000`) | `https://your-api.onrender.com/api` |

### Roadmap env names

The roadmap (Milestone 12) uses different names. Use ours:

| Roadmap | This project |
| --- | --- |
| `MONGO_URI` | `MONGODB_URI` |
| `AUTH0_ISSUER` | `AUTH0_ISSUER_BASE_URL` (with a trailing `/`) |
| `VITE_API_URL` | `VITE_API_BASE_URL` (ends in `/api`) |
| `VITE_YOUTUBE_API_KEY` | none: the key is `YOUTUBE_API_KEY` on the server only |

---

## Running locally

You need **Node.js 22** and accounts for Auth0, MongoDB Atlas, Google AI Studio and Google Cloud (the YouTube key is optional).

### 1. Auth0

1. Create an **API**. Its *Identifier* is the audience (`AUTH0_AUDIENCE` / `VITE_AUTH0_AUDIENCE`). Use RS256 and turn on *Allow Offline Access*.
2. Create a **Single Page Application**. Set *Allowed Callback URLs*, *Allowed Logout URLs* and *Allowed Web Origins* to `http://localhost:5173`, and turn on *Refresh Token Rotation*.
3. Enable the `Username-Password-Authentication` and `google-oauth2` connections for that application.

Login, sign-up and Google all use Auth0 Universal Login. The app has no login forms of its own.

### 2. MongoDB Atlas

Create a cluster, then a database user with access to the `text-to-learn` database. Under *Network Access*, allow your IP address. Copy the `mongodb+srv://` connection string into `MONGODB_URI`.

### 3. API keys

- **Gemini:** create a key in Google AI Studio → `GEMINI_API_KEY`.
- **YouTube (optional):** in Google Cloud, enable *YouTube Data API v3* and create an API key → `YOUTUBE_API_KEY`.

### 4. `.env` files and two terminals

```bash
cp server/.env.example server/.env   # then fill in the values
cp client/.env.example client/.env   # then fill in the values

# terminal 1: API on http://localhost:5000
cd server
npm install
npm run dev        # node --watch server.js

# terminal 2: web app on http://localhost:5173
cd client
npm install
npm run dev
```

The Vite dev server proxies `/api` to `http://localhost:5000`, so keep `VITE_API_BASE_URL=/api` locally. Check the API with `curl http://localhost:5000/api/health`, which should return `{"status":"ok"}`.

---

## API

Everything except `/api/health` needs an `Authorization: Bearer <Auth0 access token>` header. A missing or invalid token is a `401`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Liveness check, no auth. Returns `{ "status": "ok" }` |
| POST | `/api/users/sync` | Find or create the user by Auth0 `sub` and refresh their profile and `lastLoginAt` |
| GET | `/api/users/me` | The stored user (404 if never synced) |
| GET | `/api/courses` | The caller's courses, newest activity first, with progress counts and tags |
| POST | `/api/courses` | Generate and save a course from `{ topic, depth }`; other fields are ignored. 201. 409 if one is already generating, 502/503/504 on AI failure, busy model or timeout |
| GET | `/api/courses/:courseId/outline` | Modules and lessons (no lesson content) with status, key topics and completed flags; queues any pending lessons |
| DELETE | `/api/courses/:courseId` | Delete the course, its modules, lessons and audio files, and cancel its jobs (204) |
| PATCH | `/api/courses/:courseId/progress` | `{ lessonId, completed?, makeCurrent? }`: mark a lesson completed or not, and/or make it the current lesson |
| GET | `/api/courses/:courseId/lessons/:lessonId` | One lesson with its content, key topics and further reading; moves it to the front of the queue if it isn't written yet |
| POST | `/api/courses/:courseId/lessons/:lessonId/retry` | Re-queue a failed lesson (202; 409 if it's already ready) |
| GET | `/api/courses/:courseId/lessons/:lessonId/audio` | Hinglish audio status (and transcript when ready) |
| POST | `/api/courses/:courseId/lessons/:lessonId/audio` | Start or retry Hinglish audio, or return the cached result. 409 if the lesson isn't ready, 429 over the daily limit |
| GET | `/api/courses/:courseId/lessons/:lessonId/audio/file` | Stream the MP3 (`?download=1` to download it); ETag-revalidated |
| GET | `/api/courses/:courseId/modules/:moduleId/video` | Module video status; the first call starts the search |
| PATCH | `/api/courses/:courseId/modules/:moduleId/video` | `{ videoId }`: show another approved video |
| POST | `/api/courses/:courseId/modules/:moduleId/video/retry` | "Try again" after a failure, or "Search again" when nothing was found. 409 if the module was already searched again, 429 over the daily limit, 503 when the YouTube quota is used up or no YouTube key is set |
| POST | `/api/courses/:courseId/modules/:moduleId/video/report-unavailable` | `{ videoId }`: the player couldn't play it, so move to the next approved video |

**The 404 rule:** a course, lesson or module that doesn't exist, has a malformed ID, **or belongs to someone else** is a `404` on every `:courseId` route.

**Error shape:** every error response is `{ "message": string }`.

---

## Tests

```bash
cd server
npm test           # Vitest + supertest; Mongo in memory, Gemini/YouTube/Auth0 mocked

cd client
npm test           # Vitest (jsdom)
npm run lint       # oxlint
```

The first server run downloads a `mongod` binary for `mongodb-memory-server`, which takes a minute. Neither suite needs a `.env` file or any real key: `server/vitest.config.js` sets dummy values.

| Suite | Covers |
| --- | --- |
| `server/tests/courses.test.js` | Course list, create (validation, 409 lock, 502/503/504), outline, delete, progress, and the 404 rule |
| `server/tests/courseGeneration.test.js` | Outline validation, tag and key-topic cleaning, retries, fallback model, 40 s / 90 s timeouts, no upstream error text |
| `server/tests/lessons.test.js` | Lesson GET and retry routes, ownership, which fields reach the client, further-reading links |
| `server/tests/lessonGeneration.test.js` | Lesson content and readings validation, reading links, the lesson prompt, merging the quiz into content blocks |
| `server/tests/lessonQueue.test.js` | The real queue: ordering, prioritising, concurrency, failures, cancellation, stale-lesson recovery |
| `server/tests/audio.test.js` | Audio routes with real jobs and GridFS: caching, daily limit, failures, file streaming, clean-up |
| `server/tests/audioSource.test.js`, `hinglishScript.test.js`, `tts.test.js` | Audio source text and hash, Hinglish script output, TTS chunking and stitching |
| `server/tests/moduleVideo.test.js` | Module video jobs: search, ranking, resume, Search again, report-unavailable, limits and quota stops |
| `server/tests/youtubeClient.test.js` | YouTube API calls and quota or error mapping (axios mocked) |
| `server/tests/clientOrigins.test.js` | `CLIENT_ORIGIN` list parsing, refusing to start without an origin, CORS for allowed and other origins |
| `client/tests/pdfLayout.test.js` | Stacking captured blocks onto A4 PDF pages |
| `client/tests/courseSteps.test.js` | Previous / Next order (each module's video, then its lessons) |

How a PDF actually looks, and the Auth0 redirects, are checked by hand in a real browser.

---

## Deployment

The API is on **Render** and the web app on **Vercel**. Everything is set in the two dashboards: there is no `render.yaml`, and no workflow deploys anything.

### Render (API)

- **New Web Service** from this repository, root directory `server`.
- Build command `npm ci`, start command `npm start`. Node 22 comes from `engines` in `package.json`.
- Health check path: `/api/health`.
- **Exactly one instance, no autoscaling.** The lesson queue, audio and video jobs, daily limits and the 409 generation lock are all in memory.
- **Auto-deploy** `main`, set to deploy only after CI checks pass.
- Environment: every required variable from the [server table](#serverenv) except `PORT`, which Render sets, plus any optional ones you want. `CLIENT_ORIGIN` is the Vercel origin.

### Vercel (web app)

- **New Project** from the same repository, root directory `client`, Vite preset (build `npm run build`, output `dist`).
- Environment variables (Production and Preview): `VITE_AUTH0_DOMAIN`, `VITE_AUTH0_CLIENT_ID`, `VITE_AUTH0_AUDIENCE`, and `VITE_API_BASE_URL` set to the Render URL ending in `/api`.
- `client/vercel.json` rewrites every path that isn't a real file to `index.html`, so refreshing or deep-linking any page works. Real files such as `project_working.html` and the assets are served first.

### Auth0

In the single-page application, add the production Vercel origin next to `http://localhost:5173` in *Allowed Callback URLs*, *Allowed Logout URLs* and *Allowed Web Origins*. Nothing else changes.

### MongoDB Atlas

Render's free tier has no fixed outbound IP, so *Network Access* allows `0.0.0.0/0`. **That is a trade-off:** the database is reachable from any address, so security rests on the database user. That user can access only the `text-to-learn` database, has a long random password, and exists only in Render's environment and the owner's local `.env`.

### Order for a fresh deployment

1. Create the Render service and copy its URL.
2. Create the Vercel project with that URL (plus `/api`) in `VITE_API_BASE_URL`, and copy the Vercel URL.
3. Put the Vercel origin into Render's `CLIENT_ORIGIN` and into Auth0.
4. Allow Render in Atlas.
5. Run the checklist below.

### Rollback

- **Render:** service → *Events* (or *Deploys*) → pick the last good deploy → *Rollback* / *Redeploy*.
- **Vercel:** project → *Deployments* → pick the last good production deployment → *Promote to Production* (Instant Rollback).

Then revert the bad commit on `main` with a pull request, so the next deploy doesn't bring it back.

### Production checklist

Run this on the live URLs after a deploy:

1. The landing page loads, and "How it works" opens the static page.
2. Sign up, sign in (email and Google) and log out, ending on the live site each time.
3. Refresh on the dashboard, a course, a lesson and a module video page: no 404.
4. Create a course. The outline appears, then the lessons get written.
5. Answer a quiz, mark a lesson completed, and check the ✓ in the sidebar.
6. "Listen in Hinglish" on a lesson.
7. Open a module video, and download a lesson PDF.
8. Delete a course.
9. Let the API sleep, come back, and check that the first request waits and then works.
10. In the browser's network tab, check that no request goes to `localhost` and that the bundle contains no Gemini or YouTube key.

On a pull request's Vercel preview, refreshing a deep link should serve the app, not a 404. Sign-in isn't expected to work there.

---

## CI/CD

`.github/workflows/ci.yml` runs on every pull request into `main` and every push to `main`:

| Job | Steps |
| --- | --- |
| `server` | `npm ci`, `npm test` (with the `mongod` binary cached) |
| `client` | `npm ci`, `npm run lint`, `npm test`, `npm run build` (placeholder `VITE_` values) |

- It reads the Node version from each `package.json`, uses no secrets and does not deploy.
- A newer push to the same branch cancels the run it replaces.
- **Branch protection** on `main` requires the `server` and `client` checks to pass before a pull request can be merged. That's why a pull request is blocked while CI is running or red. Don't rename the jobs, because the protection rule refers to them by name.
- **Deploys follow CI:** Render auto-deploys `main` only after the checks pass, and Vercel deploys `main` to production.
- **Vercel previews:** every pull request gets a preview build for looking at the UI. Preview origins aren't in `CLIENT_ORIGIN` or Auth0, so sign-in and API calls don't work there.

---

## Known limits

- **One API instance only.** The lesson queue, audio and video jobs, daily limits and the "one course generating at a time" lock live in memory, so the API can't be scaled to more than one copy.
- **Cold starts.** The free Render instance sleeps after about 15 minutes idle and takes up to a minute to wake. Lessons interrupted by a sleep are written again once the course or lesson is next opened. Interrupted audio becomes `failed` and can be retried.
- **Daily limits reset on restart,** because they are counted in memory.
- **YouTube quota.** Search is limited to about 100 calls a day for the whole app. When the quota runs out, new searches stop until midnight Pacific time. Saved videos keep working.
- **Google sign-in uses Auth0's development keys,** so Auth0 shows a warning on its login page.
- **Older courses:** courses made before key topics, tags and further reading existed show those sections empty. They are not back-filled.
