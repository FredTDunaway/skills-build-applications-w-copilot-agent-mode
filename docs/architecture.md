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

- Presentation tier decision:
    React routes display API data with a shared fetch wrapper. Each screen handles loading, empty, and error states accessibly. The workouts screen requests `/api/workouts/suggestions/mona@example.com`.

- Logic tier decision:
  Express routes under `/api/*` validate requests, use Mongoose models, return deliberate `4xx` errors for invalid IDs or missing resources, and avoid Mongoose cast-error `500`s.

- Data tier decision:
  Mongoose schemas require valid linked IDs, names, goals, activity values, and workout fields. Seeded data must be idempotent and preserve unrelated existing records.

- Activity tracking approach:
  POST validates `userId` and `teamId`, verifies both records exist, computes positive `points` from `minutes`, and stores `occurredAt`. GET lists activities.

- Team management approach:
  POST rejects a missing name with `400`, creates the team with submitted `name`, `mascot`, and `members`, and GET returns teams with members.

- Leaderboard approach:
  Sum activity `points` by team, sort totals descending, assign a 1-based rank, and return `teamName`, `totalPoints`, and `rank`.

- Workout suggestions approach:
  Find the user by email and use their fitness goal or recent activity type to select the matching workout. Return `404` for an unknown email and include a reason tied to the goal or activity.
  
## Test plan

Run the smallest relevant suite after each implementation step. Use the following
expected outcomes to interpret failures before changing code:

- Data tier: `npm run test:data --prefix octofit-tracker/backend`
  - Validates required Mongoose fields and idempotent seed behavior.
  - A validation failure means a model contract is incomplete; a seed failure
    means fixtures or relationships are not being created or preserved correctly.
- API tier: `npm run test:api --prefix octofit-tracker/backend`
  - Validates activity, team, leaderboard, and workout-suggestion behavior.
  - A `501`, empty collection, wrong status, or incorrect ranking/suggestion
    means the corresponding route or route logic is incomplete.
- Presentation tier: `npm test --prefix octofit-tracker/frontend`
  - Validates route rendering, API requests, loading, empty, and error states.
  - A “Implementation pending” or missing UI text means the route view is
    incomplete; a fetch mismatch means the API client or URL is wrong.
- Backend build: `npm run build --prefix octofit-tracker/backend`
  - Checks the backend TypeScript implementation and type surfaces.
- Frontend build: `npm run build --prefix octofit-tracker/frontend`
  - Checks frontend TypeScript and produces the Vite production bundle.
