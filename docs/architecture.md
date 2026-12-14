# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Replace each "Implementation pending" page with a fetch through the shared API client using relative `/api` paths (Vite proxy). Each page shows loading, data, and error states, with the error state using `role="alert"`. No business logic in components.
- Logic tier decision: Keep Express routes thin. Each route validates input, delegates to a service function, and returns deliberate status codes (201 on create, 400 invalid input, 404 unknown email or reference), never a 500 from a cast error. No authentication.
- Data tier decision: Add `required` fields to the Mongoose schemas. User needs `name`, `email`, `fitnessGoal`. Team needs `name`, `mascot`, and a `members` array of User refs. Activity needs `user`, `team`, `type`, `minutes`, `points`, `occurredAt`. Workout needs `title`, `focus`, `minutes`, `difficulty`.
- Activity tracking approach: POST accepts `userId`, `teamId`, `type`, `minutes`. Check each ID with `mongoose.isValidObjectId`, confirm the user and team exist, and return a 4xx otherwise. Compute `points` on the server from `type` and `minutes`, set `occurredAt` to now, and store `user` and `team`.
- Team management approach: POST returns 400 if `name` is missing, otherwise 201 with the submitted `name` and `mascot`. GET lists teams with members populated.
- Leaderboard approach: Use an aggregation that groups activities by team and sums `points`, sorts descending, joins the team name, and adds a 1-based `rank`. Each entry is `{ teamName, totalPoints, rank }`.
- Workout suggestions approach: Look up the user by `:userEmail`, returning 404 if there's no match. Rank workouts using the user's goal and recent activity types. Put the best match first, with a `reason` that mentions the activity or endurance.

## Test plan

Record the commands you run and what each failure means.

Run all commands from the repo root, in this order: data, API, frontend, then builds. Re-run the matching command after each change.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - A failure means a schema is missing required fields or refs. Baseline: 4 of 5 fail.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - A failure means a route returns the wrong status or body shape (the 501 on teams, an empty leaderboard, a missing `reason`). Baseline: 4 of 4 fail.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - A failure means a page isn't fetching or rendering data, or has no error alert. Baseline: 15 of 15 fail.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - A failure means a TypeScript error. Baseline: passes.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - A failure means a TypeScript or Vite error. Baseline: passes.
