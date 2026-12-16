# API Key Management Service

A multi-tenant service for issuing, verifying and revoking API keys. Every request that carries a key is authenticated, rate limited, checked against the key's scopes, and kept inside its own tenant's data.

Built with Python, FastAPI, PostgreSQL and Redis.

## Features

- **Tenants:** each organisation is isolated from every other.
- **Key issuance:** keys look like `sk_live_<prefix>.<secret>`. The full key is shown once. Only the prefix and an Argon2 hash of the secret are stored.
- **Scopes:** each key carries a list of permissions (for example `keys:read`, `keys:write`).
- **Tenant isolation:** queries are filtered by the tenant of the verified key, never by caller input.
- **Revocation:** a revoked key is rejected on its next use.
- **Rate limiting:** a per-key token bucket in Redis (10 requests per 60 seconds by default), with a `Retry-After` header on 429 responses.
- **Interactive docs:** FastAPI generates `/docs` with an Authorize button.

## How a request is handled

```mermaid
flowchart TD
    A["Request with Bearer key"] --> B{"Authenticate"}
    B -- "invalid or revoked" --> X1["401"]
    B -- "valid" --> C{"Rate limit"}
    C -- "bucket empty" --> X2["429 + Retry-After"]
    C -- "token available" --> D{"Check scope"}
    D -- "scope missing" --> X3["403"]
    D -- "allowed" --> E["Run endpoint, filtered to own tenant"]
```

## Tech stack

| Tool | Purpose |
|---|---|
| FastAPI and Uvicorn | Web framework and server |
| PostgreSQL | Permanent storage: tenants, hashed keys, usage logs |
| Redis | Rate limit buckets (caching is planned) |
| SQLAlchemy and psycopg2 | Database access |
| argon2-cffi | Hashing of key secrets |
| Docker Compose | Local Postgres and Redis |
| pytest and httpx | Testing |

## Getting started

**Prerequisites:** Python 3.10 or later (developed on 3.13), and Docker.

```bash
# 1. Configure credentials
cp .env.example .env        # then edit the password in .env

# 2. Start Postgres and Redis
docker compose up -d        # or: docker-compose up -d

# 3. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .venv\Scripts\Activate.ps1

# 4. Install dependencies and run
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open <http://localhost:8000/docs>.

The database schema in `db/schema.sql` loads automatically the first time Postgres starts. To reset the database completely, run `docker compose down -v` and start again.

## API overview

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | none | Liveness check |
| POST | `/tenants` | none (see limitations) | Create a tenant |
| POST | `/keys` | none (see limitations) | Issue a key. The full key is returned once |
| GET | `/keys` | scope `keys:read` | List the caller's own tenant's keys |
| DELETE | `/keys/{key_id}` | scope `keys:write` | Revoke a key in the caller's tenant |
| GET | `/protected/ping` | any valid key | Confirms authentication works |

Status codes: `401` bad, unknown or revoked key; `403` valid key without the needed scope; `404` not found (including another tenant's key); `429` rate limit exceeded.

Rate limit settings can be changed with the `RATE_LIMIT_REQUESTS` and `RATE_LIMIT_WINDOW_SECONDS` environment variables.

## Project structure

```
app/
  main.py            app setup and routers
  config.py          settings from .env
  database.py        Postgres connection and sessions
  models.py          table definitions as Python classes
  security.py        key generation, hashing, verification
  rate_limit.py      token bucket (Redis script)
  dependencies.py    authentication, rate limit and scope checks
  routers/           tenants and keys endpoints
db/schema.sql        tables and indexes
tests/               integration and unit tests
docker-compose.yml   local Postgres and Redis
```

## Key design decisions

### Hash only the secret, and keep the prefix searchable

Argon2 hash is deliberately slow so that it is difficult to crack. It is also salted, which means hashing the same secret twice provides different results. As a result, we are unable to hash the presented secret to find the matching row. The prefix is stored in plain test, which means that a simple tree search throughout the database is quicker to find the one row that matches and run the slow check on just that row. 

### Return 404, not 403, for another tenant's key

403 would reveal the fact that the key does exist, it just does not have the right scopes. 404 ensures that no information is revealed to another tenant, as it just indicates a non-existant key. 

### Token bucket instead of a fixed window

At a window boundary, the budget resets which means that a client could have a burst of requests accepted at the boundary. The bucket releases avaliable tokens at a certain rate, which resolves the possible scenario at having double the budget at a window boundary. The check runs as one script inside Redis so that simultaneous requests do not accidentally get accepted at the same time. It runs one request from start to finish, updates the token budget before continuing to the next request.

### Fail open when Redis is unavailable

The two options while Redis is down: 
1. Reject requests - strictly ensures the token budget is never exceeded, however results in the user not being able to use the service even though the rest of the app is working correctly. 
2. Accept requests - allows for a seamless experience for the user, can be problematic if Redis is down frequently as rate limiting will not be correctly doing its job. 

This implementation opted for "Accept Requests" as the limiter is a protective extra, authentication doesn't depend on Redis (it uses Postgres), and a warning is logged so the outage is visible.

### Identical 401 for every authentication failure (optional)

So that it is indistinguishable to an attacker whether the key or prefix exists. The idea is to not reveal that key exists at all, it should all look grey to an attacker. 
Limitation - even though the responses are identical for authentication failures, there is a timing difference as for a wrong prefix, the reponse is faster compared to an incorrect secret as the Argon2 hash is slow. The time difference can be used by an attacker to understand the context behind the error occurred. 

## Testing

```bash
pip install -r requirements-dev.txt
pytest -v
```

Postgres and Redis must be running. There are 19 tests in three groups:

- **Scopes, isolation and revocation (10):** authentication failures, scope enforcement, cross-tenant access, revoked keys.
- **Rate limiting through the API (3):** 429 with `Retry-After`, limits per key, bad keys never reaching the limiter.
- **Token bucket logic (6):** capacity, refill, the cap on stored tokens, no burst across a window boundary. Time is passed in, so these need no sleeping.

## Known limitations

- `POST /tenants` and `POST /keys` are unauthenticated. Anyone who knows a tenant id can issue themselves a key, which sidesteps scopes. A real deployment needs an admin credential for bootstrap, and key issuance by authenticated keys that cannot exceed their own scopes.
- Tenant isolation depends on every query remembering the tenant filter. Postgres row-level security would enforce it in the database.
- Every authenticated request pays for an Argon2 verification. Caching validated keys is planned.
- Failed key attempts are not rate limited, because the limiter runs after authentication.
- The rate limiter fails open if Redis is unreachable, and Redis is a single instance.
- The token bucket reads the application server's clock, so several servers would need synchronised clocks, or the script could use Redis's own time.
- The tests create `test-` tenants in the development database. A separate test database would be cleaner.
- The `request_logs` table exists but nothing writes to it yet.

## Roadmap

- Cache validated keys, with correct handling of revocation.
- Usage logging with time partitioning, plus before and after query timings.
- Load testing and a deployed instance.

## Performance

Results will be added after load testing.