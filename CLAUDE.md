# Flash-Sale Platform

A learning project: Temporal, Postgres, Kubernetes and scaling, load-tested at 1k, 10k, 100k and 1M users.

- Project plan: `DOC/Flash-Sale Platform Learn Temporal, Postgres, Kubernetes and Scaling.md`
- Decisions and reasons: `DOC/Decision Log.md`

## How to work with me

- **This project is for learning.** I should know and understand everything in it. Tell me what you are doing and why.
- **Every decision goes through me.** Give me the options and your pick, then wait for my answer. This includes libraries, tools, schema, structure and design.
- **Log every decision** I make in `DOC/Decision Log.md`, with my reason and why not the others. If I give no reason, say so; don't invent one. Mark reasons that come from your comparison and not from me.
- **I hand-write the booking logic and the locking strategy** (from the project plan). AI can generate Kubernetes YAML, k6 scripts and boilerplate.

## Language

- The API service and Temporal workers are written in **Go** (replaces the plan's "Java or Python, not Go").
- Why: small memory use, quick startup, simple concurrency, for testing at 10k and 100k users. Java uses more memory per pod; Python is slow and async mistakes can stall a worker.
- Go is new to me (I know Python and Java), so explain Go-specific ideas when they first appear.

## Branches

- `develop` is the default branch.
- Each piece of work gets its own branch, cut from `develop`:
  - `feature/<feature-name>` for features
  - `defect/<bug-name>` for bugs
  - `docs/<name>` for documentation-only changes
- Use the same pattern for other kinds of work, but ask me before adding a new prefix.
- Don't commit feature or bug work directly to `develop`.
- When the work on a feature is complete, open a pull request into `develop`. I decide when it merges.
