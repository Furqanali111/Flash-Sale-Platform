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

## D4. Load-test pass targets

- **Date:** 2026-11-30
- **Decided by:** me (accepted the AI's suggestion)
- **Decision:** a load-test level passes only if all of these hold:
  - zero double-sold seats
  - 95% of requests under 500 ms
  - fewer than 1% unexpected errors, not counting the mock payment's deliberate failures or "sold out" replies
- **Why:** no reason given.

## D5. "Users" means concurrent users

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** "10k users" means 10,000 virtual users active at once, not 10,000 orders over a run.
- **Why:** no reason given.
- **Still open:** whether the 1M level also runs truly concurrent, given the cost.

## D6. The 1M level is simulated or extrapolated

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** don't run 1M concurrent users for real. Load-test one component at a time within budget, then calculate what 1M would need. Settles the open point in D5.
- **Why:** no reason given.
- **In the write-up:** label the 1M result as an estimate.

## D7. `docs/` branch prefix

- **Date:** 2026-11-30
- **Decided by:** me (accepted the AI's suggestion)
- **Decision:** documentation-only changes go on `docs/<name>` branches. Adds to D3.
- **Why:** no reason given.

## D8. Open a pull request when a feature is complete

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** when the work on a feature is complete, open a pull request into `develop`. Adds to D3.
- **Why:** no reason given.
