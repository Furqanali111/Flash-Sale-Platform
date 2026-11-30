# Decision Log

Every decision made on the Flash-Sale Platform, and why. Add new entries at the bottom. If a decision changes, add a new entry that says which one it replaces.

## D1. Go for the API service and Temporal workers

- **Date:** 2026-11-30
- **Decided by:** me
- **Replaces:** the project plan's "Java or Python, not Go"

**Why Go**

- Small memory use.
- Quick startup.
- Simple concurrency.
- The goal is to test the project at 10k and 100k users, so these matter.

**Why not the others**

- **Java:** higher memory use per pod.
- **Python:** slow, and async mistakes (one blocking call can stall a worker).

**Starting point:** I have worked with Python and Java before. Go is new to me.

**Trade-offs I am accepting**

- Go is one more thing to learn, alongside Temporal, Postgres, Kubernetes and scaling.
- Error handling is repetitive.
- Temporal workflow code has its own rules (for example `workflow.Go` instead of goroutines).

**To check in load tests:** the database and worker settings will probably be the bottleneck before language speed is. Record what actually breaks first.

## D2. How the AI works with me

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** every decision goes through me. Explanations are short; I ask when I want detail. The rules are in `CLAUDE.md`.
- **Why:** this project is for learning, so I should know everything in it.

## D3. Branching

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** `develop` is the default branch. Each feature or bug gets its own branch: `feature/<name>`, `defect/<name>`, and so on.
- **Why:** no reason given.
