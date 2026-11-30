# Decision Log

Every decision made on the Flash-Sale Platform, why, and why not the others. Add new entries at the bottom. If a decision changes, add a new entry that says which one it replaces.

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

**Why not the others:** no other option was compared.

## D3. Branching

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** `develop` is the default branch. Each feature or bug gets its own branch: `feature/<name>`, `defect/<name>`, and so on.
- **Why:** no reason given.

**Why not the others:** no other option was compared.

## D4. Load-test pass targets

- **Date:** 2026-11-30
- **Decided by:** me (accepted the AI's suggestion)
- **Decision:** a load-test level passes only if all of these hold:
  - zero double-sold seats
  - 95% of requests under 500 ms
  - fewer than 1% unexpected errors, not counting the mock payment's deliberate failures or "sold out" replies
- **Why:** no reason given.

**Why not the others:** no other option was compared.

## D5. "Users" means concurrent users

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** "10k users" means 10,000 virtual users active at once, not 10,000 orders over a run.
- **Why:** no reason given.
- **Still open:** whether the 1M level also runs truly concurrent, given the cost.

**Why not the others** (from the AI's comparison):

- **Total orders:** cheaper and easier, but says little about peak load.

## D6. The 1M level is simulated or extrapolated

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** don't run 1M concurrent users for real. Load-test one component at a time within budget, then calculate what 1M would need. Settles the open point in D5.
- **Why:** no reason given.
- **In the write-up:** label the 1M result as an estimate.

**Why not the others** (from the AI's comparison):

- **Real 1M concurrent:** a real result, but expensive and hard to set up.

## D7. `docs/` branch prefix

- **Date:** 2026-11-30
- **Decided by:** me (accepted the AI's suggestion)
- **Decision:** documentation-only changes go on `docs/<name>` branches. Adds to D3.
- **Why:** no reason given.

**Why not the others:** no other option was compared.

## D8. Open a pull request when a feature is complete

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** when the work on a feature is complete, open a pull request into `develop`. Adds to D3.
- **Why:** no reason given.

**Why not the others:** no other option was compared.

## D9. Microservices in one monorepo

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** microservice architecture, with all services in one repository. Which services is not decided yet.
- **Why:** no reason given.

**Why not the others:** no other option, such as a single service, was compared before deciding.

## D10. `net/http` + chi for HTTP

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** the services use Go's standard `net/http` with the chi router, not Gin.
- **Why:** it has more of a learning curve, and I will understand what is underneath the Gin framework. I will be using Gin in my office.

**Why not the others** (from the AI's comparison):

- **Gin:** its own `gin.Context` hides details I want to learn (see my reason above).
- **`net/http` alone:** route groups and middleware chaining are manual.
- **Echo:** its own context type, smaller community than Gin.
- **Fiber:** built on `fasthttp`, so not directly compatible with much of the `net/http` ecosystem.
- **go-kit, go-zero, Kratos:** hide things I'm here to learn.

## D11. Four services

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** `gateway`, `booking`, `payment` and `notification`. The gateway is mostly for authentication and authorization. Settles the open point in D9.
- **Why:** no reason given for the split.
- **New scope:** authentication and authorization were not in the project plan.

**Why not the others** (from the AI's comparison):

- **Three services** (without a gateway): the AI's pick, less to run, but no separate place for sign-in.
- **Five services** (inventory and order split out): more network calls and deployments, and data to keep consistent.

## D12. Our own JWT login in the gateway

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** the gateway has its own user/password login and issues JWTs. Not Keycloak or sessions.
- **Why:** we get a proper user/password login, and the token identifies which user is making the call.

**Why not the others** (from the AI's comparison):

- **Keycloak:** another heavy service to run and learn.
- **Sessions:** every request needs a lookup.

## D13. Remove the short-explanations rule

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** remove the "keep explanations short" rule from `CLAUDE.md`. Replaces that part of D2; the rest of D2 stands.
- **Why:** no reason given.

**Why not the others:** no other option was compared.

## D14. PostgreSQL

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** PostgreSQL is the database.
- **Why:** it has partial unique indexes.

**Why not the others** (from the AI's comparison):

- **MySQL:** no partial indexes, different locking behaviour.
- **CockroachDB:** transactions often need retrying, heavier to run, hides the sharding I want to learn.
- **NoSQL:** not compared before deciding. Discussed afterwards: double-sale protection is possible but has to be designed around.

## D15. One Postgres server, a separate database per service

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** the services share one Postgres server, each with its own database.
- **Why:** hosting a separate database server for each service is expensive.

**Why not the others** (from the AI's comparison):

- **A server per service:** more to run and more expensive.
- **One shared database:** services become tied to each other's tables.

## D16. Add Redis later

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** start without Redis or other caching, and add Redis later.
- **Why:** to see what improved after we added caching.

**Why not the others** (from the AI's comparison):

- **Redis from the start:** can't show what it fixed.
- **In-memory cache:** each copy has different data and rate limits.
- **Valkey:** works much the same, fewer tutorials use its name.

## D17. One Go module per service

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** each service is its own Go module, in one monorepo.
- **Why:** we can update each service separately, and there is less dependency.

**Why not the others** (from the AI's comparison):

- **One module for all:** simpler sharing, but all services upgrade together.

## D18. Booking API and worker are two programs

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** the booking API and the Temporal worker are separate programs in one codebase.
- **Why:** so we can scale them separately.

**Why not the others** (from the AI's comparison):

- **One program for both:** simpler, but they scale together.

## D19. Monorepo folder layout

- **Date:** 2026-11-30
- **Decided by:** me (accepted the AI's suggestion)
- **Decision:** create folders only when there is something to put in them. `shared/` is created only when two services need the same code.
- **Why:** no reason given.

```text
Flash-Sale-Platform/
├── go.work
├── services/
│   ├── gateway/        # go.mod, cmd/gateway, internal, migrations
│   ├── booking/        # go.mod, cmd/api, cmd/worker, internal, migrations
│   ├── payment/        # own go.mod
│   └── notification/   # own go.mod
├── shared/             # own go.mod, only if needed
├── deploy/
├── loadtest/
└── DOC/
```

**Why not the others** (from the AI's comparison):

- **All `cmd/` and `internal/` at the root:** shorter, but weaker service boundaries.

## D20. Record why not the others

- **Date:** 2026-11-30
- **Decided by:** me
- **Decision:** every decision, past and future, records why the other options were not chosen.
- **Why:** no reason given.

**Why not the others:** no other option was compared.
