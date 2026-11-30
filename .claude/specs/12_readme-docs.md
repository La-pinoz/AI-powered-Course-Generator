# Spec 12 — README and Project Docs

Nov 26, 2026

Branch 4 of 4 (suggested name `docs/readme`). Comes last, after Specs 9 (content gaps), 10 (CI) and 11 (deployment), so it can describe the final app and include the real live URLs, the CI badge and the demo video link.

Problem statement deliverables: *"a GitHub repository with detailed commit history and a **clear README**"* and *"a 5-minute video demonstrating the prompt input, course generation flow, and an overview of the code architecture"*. Roadmap Milestone 13, "Project Showcase and Documentation": communicate the project's impact, technical depth and real-world relevance.

## Problem Statement

The README describes an early version of the app:

- Its environment table is missing the lesson, Hinglish audio and YouTube variables.
- Its API table is missing the lesson, retry, audio and module video routes.
- There is no architecture overview, no live link, no demo video and no CI badge.
- It doesn't say where the app deliberately differs from the roadmap. A judge comparing the two could read those differences as gaps: videos per module instead of per lesson, MP3 in GridFS instead of a `.wav` buffer, Tailwind instead of Chakra, a background lesson queue, a server-only YouTube key, and Hinglish on request instead of a course setting.

`client/README.md` is still the Vite template text, so the repository has two READMEs that disagree. A judge gets a few minutes with the repository, and right now the README doesn't show what the project does or how well it is built.

## Solution

- The root README is rewritten as the project's front page. A judge can see what it does, open it live, watch the demo, check roadmap coverage, understand the architecture and see why it differs from the roadmap, all within a few minutes.
- A developer can set it up, run it, test it and deploy it from the README alone.
- `client/README.md` becomes a two-line pointer to the root README.
- CLAUDE.md gets any final touches so it matches the README and the code.

## User Stories

1. As a judge, I want the README to start with a one-line description, the live link and the demo video, so that I can evaluate the project within a minute.
2. As a judge, I want a CI badge at the top, so that I can see the project is tested automatically and `main` is passing.
3. As a judge, I want a feature table mapped to roadmap milestones, with where each feature appears in the app, so that I can check coverage quickly.
4. As a judge, I want an architecture diagram showing the browser, the Vercel web app, the Render API, MongoDB Atlas (with GridFS for audio), Gemini, the YouTube Data API and Auth0, so that I understand the system without reading code.
5. As a judge, I want the course flow described step by step (prompt → outline → background lesson writing → lesson page → video, audio and PDF), so that I understand how a course is made.
6. As a judge, I want a "Where we differ from the roadmap, and why" section, so that deliberate changes read as decisions, not omissions.
7. As a judge, I want a short "Why we built it this way" note on the key decisions (search links instead of AI-written URLs, readings as a field, the lesson queue, error handling), so that I can see the reasoning behind the code.
8. As a judge, I want the tech stack listed, so that I know what the project uses at a glance.
9. As a judge, I want a warning that the first request after idle can take up to a minute, so that I don't think the live site is broken.
10. As a developer, I want complete environment variable tables for `server` and `client`, with required vs optional and local vs production values, so that I can run the project without reading the config code.
11. As a developer, I want the roadmap's env names mapped to ours (`MONGO_URI` → `MONGODB_URI`, `AUTH0_ISSUER` → `AUTH0_ISSUER_BASE_URL`), so that following the roadmap's deployment steps doesn't confuse me.
12. As a developer, I want step-by-step local setup (Auth0, Atlas, Gemini and YouTube keys, both `.env` files, two terminals), so that I can get it running on my machine.
13. As a developer, I want the full API table, including every lesson, audio and module video route, so that the README matches the server.
14. As a developer, I want the folder structure of both packages explained briefly, so that I know where to find routes, services, models, pages and components.
15. As a developer, I want the test commands for both packages and what each suite covers, so that I can run and trust them.
16. As a developer, I want the deployment steps for Render, Vercel, Auth0 and Atlas written down, so that I can redeploy or fork the project.
17. As a developer, I want the CI workflow and branch protection explained, so that I understand why a pull request is blocked.
18. As a developer, I want the rollback steps for both hosts, so that I can undo a bad deploy.
19. As a developer, I want a "Known limits" section (one API instance, cold starts, daily limits reset on restart, YouTube quota, Google sign-in using Auth0 development keys), so that I know what the deployment can't do.
20. As a developer, I want the manual production checklist from Spec 11 in the README, so that I can re-check the live site after a deploy.
21. As a developer, I want `client/README.md` to point to the root README, so that there is one source of truth.
22. As the project owner, I want the README to contain no secrets, real keys, tenant IDs or personal data, so that the public repository leaks nothing.
23. As the project owner, I want the demo video link to have a clear placeholder until it's recorded, so that I don't forget to add it.

## Implementation Decisions

- **Root README sections, in order:**
  1. Title, one-line pitch and CI badge.
  2. Live app URL, API health URL and demo video link (a clear placeholder until it's recorded), plus the cold-start note.
  3. Features mapped to roadmap milestones: a table with the milestone, the feature, ✓, and where it lives in the UI. Covers prompt to course, rich lessons, key topics, further reading, tags, quiz, module videos, Hinglish audio, lesson PDF, Auth0 login and saved courses with progress.
  4. Architecture: a Mermaid diagram (GitHub renders it) of browser → Vercel SPA → Render API → MongoDB Atlas / GridFS, with Gemini, the YouTube Data API and Auth0. Below it, the course flow in a short numbered list.
  5. Where we differ from the roadmap, and why: one row per difference, with the reason:
     - videos per module, ranked by Gemini, to protect the YouTube quota
     - MP3 in GridFS with caching, so replays never call Gemini
     - Tailwind instead of Chakra
     - a background lesson queue, so course creation stays fast
     - the YouTube key only on the server
     - Hinglish on request instead of a course flag
     - Side Quest removed
     - routes nested under `/courses/:courseId/...`
     - our env names.
  6. Key design decisions, briefly: every course query filtered by its creator (404, never 403); validated, schema-constrained AI output with retries and a fallback model; search links instead of AI-written URLs; the `{ message }` error shape; raw upstream errors only logged.
  7. Tech stack.
  8. Project structure: the two packages, and the layered `server` folders (routes → controllers → services → models).
  9. Environment variables: one table per package. Each row has the variable, whether it's required, what it holds, the local value and the production value. Plus the roadmap name mapping.
  10. Running locally: Auth0, Atlas and key setup, both `.env` files, two terminals.
  11. API: every route with method, path, auth and purpose, plus the 404 rule and the error shape.
  12. Tests: commands for both packages and what each suite covers. Note that the first run downloads `mongod`.
  13. Deployment: Render, Vercel, Auth0 and Atlas settings from Spec 11, the Atlas `0.0.0.0/0` trade-off, rollback steps and the manual production checklist.
  14. CI/CD: the workflow from Spec 10, branch protection, auto-deploy after CI, Vercel previews.
  15. Known limits.
- **No secrets:** placeholders like `your-tenant.auth0.com` are used for every value that isn't public. The Auth0 client ID and domain are not written in the README, even though they are public in the bundle.
- **`client/README.md`** is replaced by a short pointer to the root README.
- **CLAUDE.md:** a final pass so Status, Layout and Commands match the code after Specs 9–11, and the live URLs are added.
- **`docs/dashboard-spec.md`** and the earlier specs are historical records and are not edited, even where Spec 9 superseded them (Side Quest, the Hinglish checkbox).
- No application code changes in this branch.

## Testing Decisions

- No automated tests; this branch changes only documentation. CI (Spec 10) still runs on its pull request and must pass.
- **Manual review before merging:**
  - Every env variable in both `.env.example` files appears in the README, and every variable in the README exists in the config.
  - Every route registered in the server's route files appears in the API table, and nothing extra.
  - The live link, health URL and badge work, and the Mermaid diagram renders on GitHub (check it in the pull request's file view).
  - Follow the local setup steps on a fresh clone and get the app running.
  - Search the diff for anything that looks like a key, connection string or email address.

## Out of Scope

- Recording or editing the demo video (only its link goes in the README).
- A documentation site, generated API docs (OpenAPI or Swagger), or JSDoc across the code.
- Resume text, blog posts or social posts from Milestone 13.
- Editing historical specs or `docs/dashboard-spec.md`.
- Screenshots or GIFs. Optional, and can be added later without a spec.

## Further Notes

- Write the README after the live deploy has passed the manual checklist (Spec 11), so every URL and instruction is checked against the real thing.
- Keep the "differs from the roadmap" section factual and short. Its job is to show judges each difference was a choice with a reason.
