# Flash-Sale Platform: Learn Temporal, Postgres, Kubernetes and Scaling

A hands-on project plan for learning Temporal, databases, Kubernetes and scalable system design, with load tests at 1k, 10k, 100k and 1M virtual users. Built with AI assistance, designed so you still learn.

## Why Temporal

Use **Temporal**, not Cadence. Temporal raised a $300M Series D in Feb 2026, and OpenAI, Replit and Lovable run on it. Cadence is its predecessor, and the concepts carry over almost one-to-one, so nothing you learn is lost.

## The project: a flash-sale ticket and checkout platform

Imagine 10,000 people clicking Buy on 500 tickets at the same moment. It forces every skill you listed.

### The flow

1. A user reserves a ticket. The seat is held for 10 minutes.
2. They pay, using a mock payment service that fails and times out on purpose.
3. The order is confirmed and a notification goes out.
4. If payment fails or the hold expires, the system rolls back the reservation.

Each order is one Temporal workflow with a saga. Holds use durable timers, and payment retries are idempotent.

### Stack

- Postgres for the data
- Redis for caching and rate limiting
- An API service (Java or Python, not Go)
- Temporal workers
- Kubernetes for deployment
- k6 for load tests
- Prometheus and Grafana for metrics

## What you learn, by area

| Area | What you do yourself |
| --- | --- |
| Temporal | Sagas, signals, timers, retries, idempotency, workflow versioning, worker scaling, task queues |
| Database | Schema design, indexes, preventing double-selling a seat (row locks vs optimistic locking), connection pooling, read replicas, partitioning |
| Kubernetes | Deployments, Services, HPA autoscaling, resource limits, probes, running Temporal and Postgres on it |
| Scalability | Finding the bottleneck at each load level and fixing it |

## The load-test ladder

You can't run 1M simultaneous connections from a laptop, and you don't need to. Define "users" as virtual users or orders per run, and scale the test setup up gradually.

| Level | Where it runs | What usually breaks | What you fix |
| --- | --- | --- | --- |
| 1k users | Laptop with kind or minikube | Slow queries, missing indexes | Indexing, query tuning |
| 10k users | Laptop, or one cloud VM | DB connection exhaustion, hot rows (double-sell bugs) | PgBouncer, locking strategy, Redis caching |
| 100k users | Small cloud cluster (a few hours) | Temporal history size, worker lag, DB write throughput | Scale workers, batch work, queue and rate-limit, read replicas |
| 1M users | Cloud, short and budgeted, or a simulated or extrapolated test | The single Postgres, Temporal's own persistence | Sharding or partitioning, backpressure, load shedding |

For the 1M run, cap the spend. Run a short burst, or test one component at a time and extrapolate.

Keep a results log. For each level record the numbers, the bottleneck you found, the fix, and the numbers after. That log is the real portfolio piece.

## How to use AI so you still learn

- Before each level, predict where it will break, then run the test. Being wrong teaches you the most.
- Let AI generate the Kubernetes YAML, k6 scripts and boilerplate. Hand-write the booking logic and the locking strategy.
- Don't paste metrics to AI and ask what's wrong straight away. Read the Grafana panels first and form your own hypothesis.
- Break things on purpose: kill pods, add latency, stop Postgres mid-run.
- Before accepting any AI change, explain it back in your own words. Review every diff for security flaws.

## Plan (about 8 weeks)

1. **Weeks 1-2:** the happy-path workflow, the schema, the API, and a docker-compose setup. Pass the 1k test.
2. **Week 3:** saga and failure handling, with the flaky mock payment service.
3. **Weeks 4-5:** move to Kubernetes, add autoscaling and metrics. Pass 10k.
4. **Weeks 6-7:** 100k, with bottleneck hunting and fixes.
5. **Week 8:** the 1M run and the write-up.

## Sources

- [Temporal AI partner ecosystem](https://temporal.io/blog/temporal-ai-partner-ecosystem)
- [Temporal for AI agents: durable execution guide 2026](https://dev.to/jangwook_kim_e31e7291ad98/temporal-for-ai-agents-durable-execution-guide-2026-9hf)
- [Backend developer skills in the AI era (Full Scale)](https://fullscale.io/blog/backend-developer-skills/)
