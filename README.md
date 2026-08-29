# candid-sql

A natural-language-to-SQL analyst agent that shows its work — every failed query, every self-correction, every capped result — instead of just handing back a confident final answer.

## Why this exists

Most text-to-SQL demos show the happy path: user asks a question, agent writes perfect SQL, done. That's not what actually happens against a real schema. Column names get guessed wrong. Joins are ambiguous. "All the products" can mean a million rows. A model that silently recovers — or silently fails — is more dangerous than one that shows its seams.

`candid-sql` is built around one rule: **the agent never claims more certainty than the data supports.** Concretely, that means:

- If a query fails, the agent doesn't hide the failure — it feeds the database's own error back to itself, retries (bounded), and the full attempt trail is visible, not just the final result.
- If a result set is large, the agent never silently truncates and pretends it saw everything. It always reports the true row count alongside a capped sample.
- The agent has no path to destructive statements. Not "instructed not to" — it connects to Postgres as a role that structurally cannot write, so this isn't a prompt-level promise.

## Status

Early / in progress. This is a scoped bridge build, not a production system — see **Non-goals** below for what's deliberately left out and why.

## Architecture

```
natural language question
        │
        ▼
   LLM generates SQL  ──────────────┐
        │                            │ (on error)
        ▼                            │
  executed as read-only role         │
        │                            │
   ┌────┴────┐                       │
success     error ───────────────────┘
   │        (fed back verbatim, retried up to a cap)
   ▼
row count + capped sample returned to the model
        │
        ▼
   final answer, honest about what was and wasn't shown
```

## Guardrails

| Risk | Enforcement | Where |
|---|---|---|
| Destructive writes (DROP/DELETE/UPDATE/INSERT) | Dedicated Postgres role with SELECT-only grants | Database layer, not prompt |
| Unbounded result size | Every row-listing query wrapped with a hard cap; true count always surfaced separately | Application layer |
| Retry loop never converging | Bounded retry count; on exhaustion, agent reports the failure honestly instead of fabricating an answer | Application layer |
| Runaway query cost (bad joins, full scans) | Statement timeout on the read-only role | Database layer |

## Schema

A small e-commerce schema, deliberately not perfectly clean — mismatched naming (`cust_id` vs. `customer_id`), a free-text `status` column, and prices stored in cents — so that self-correction has real failure modes to recover from, not a scripted demo.

```
customers ──> orders ──> order_items ──> products
```

## Non-goals (for now)

- **No destructive actions.** Authorization for writes needs an out-of-band, authenticated path outside the chat context — not something a model should ever infer from conversation text. That's a separate build with its own confirmation-gate pattern, not an extension of this one.
- **No column-level access control.** The read-only role prevents *writes*; it doesn't prevent exposing sensitive columns to anyone who can query. Fine for this dataset (synthetic/Faker-generated), not fine as-is for a real production schema.
- **No general intent classification** ("did they want a list, a summary, a CSV export"). The count-plus-sample pattern covers the common case honestly without trying to guess intent.

## Stack

Python · Anthropic API (tool/function calling) · PostgreSQL · a dedicated read-only DB role

## Roadmap

- [ ] Core generate → execute → self-correct loop
- [ ] Visible attempt trace (query, error, retry number) for every request
- [ ] Row-count + capped-sample enforcement for listing queries
- [ ] Guardrail tests (attempted destructive/injection queries fail at the DB layer)
- [ ] Write up what actually broke and recovered, not just what was intended
