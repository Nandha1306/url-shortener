# URL Shortener

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-brightgreen)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)
![Redis](https://img.shields.io/badge/Redis-7-red)
![Flyway](https://img.shields.io/badge/Flyway-migrations-CC0200)
![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939)

A REST API that turns a long URL into a short code and redirects anyone who visits that code to the original address. It is built with Spring Boot, stores links in MySQL, and uses Redis to cache redirects and rate-limit link creation.

**In one minute:**

- `POST /api/urls` with a long URL returns a short code such as `F`.
- `GET /r/F` replies `302 Found` and sends the browser to the original URL.
- Each redirect increments a click counter in the background, and `GET /api/urls/F` reports it.
- Links can expire after 1 to 365 days. After that, the redirect returns `410 Gone`.
- Each client IP can create 3 links per 60-second window. Beyond that, the API returns `429 Too Many Requests`.

---

## Contents

- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Data design](#data-design)
- [Engineering decisions](#engineering-decisions)
- [Known limitations](#known-limitations)
- [Run it locally](#run-it-locally)
- [API reference](#api-reference)
- [Repository structure](#repository-structure)
- [Testing](#testing)
- [Docker and CI/CD](#docker-and-cicd)
- [Verification status](#verification-status)

---

## How it works

### Creating a short link

1. `UrlController` receives `POST /api/urls`. Bean Validation checks the body: `originalUrl` must be a non-blank, well-formed URL, and the optional `expiresInDays` must be between 1 and 365. Invalid requests return `400` before anything else runs.
2. `IpUtil` takes the client IP from the first entry of `X-Forwarded-For`, or from the socket address if that header is absent. `RateLimiterService` increments the Redis counter `ratelimit:{ip}`. A 4th request inside the window returns `429`.
3. Inside one transaction, `UrlServiceImpl.shorten` does the following:
   - inserts a row with no short code, so MySQL assigns an auto-increment `id`
   - Base62-encodes that `id` (`Base62Encoder`) to produce the short code
   - updates the row with the code
4. The response is `201 Created` with the code and a relative `shortUrl` (`/r/{code}`). Nothing is written to Redis at creation time.

```http
POST /api/urls
Content-Type: application/json

{ "originalUrl": "https://spring.io/projects/spring-boot", "expiresInDays": 30 }
```

```http
HTTP/1.1 201
Content-Type: application/json

{
  "shortCode": "E",
  "shortUrl": "/r/E",
  "originalUrl": "https://spring.io/projects/spring-boot",
  "createdAt": "2026-12-01T12:16:17.5038125",
  "expiresAt": "2026-12-31T12:16:17.4960591"
}
```

### Following a short link

1. `RedirectController` receives `GET /r/{shortCode}` and calls `UrlServiceImpl.resolve`.
2. **Cache hit:** if Redis holds `url:{shortCode}`, the cached `{id, originalUrl, expiresAt}` is used. If the link has expired, the key is evicted and the response is `410`.
3. **Cache miss:** MySQL is queried by `short_code`. An unknown code returns `404`, and an expired link returns `410`. Otherwise the entry is written to Redis with a 20-hour TTL.
4. The click count is incremented **asynchronously** (`AnalyticsService`, `@Async`) with a single `UPDATE ... SET click_count = click_count + 1`.
5. The response is `302 Found` with a `Location` header.

```http
GET /r/F
```

```http
HTTP/1.1 302
Location: https://example.com/docs
```

An unknown code returns an RFC 7807 problem response:

```http
HTTP/1.1 404
Content-Type: application/problem+json

{"detail":"URL with short code doesNotExist was not found","instance":"/r/doesNotExist","status":404,"title":"URL Not Found"}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant RC as RedirectController
    participant S as UrlServiceImpl
    participant R as Redis
    participant DB as MySQL
    participant A as AnalyticsService (async)

    C->>RC: GET /r/{shortCode}
    RC->>S: resolve(shortCode)
    S->>R: GET url:{shortCode}
    alt cache hit
        R-->>S: {id, originalUrl, expiresAt}
        Note over S: expired → evict key, 410 Gone
    else cache miss
        S->>DB: SELECT ... WHERE short_code = ?
        Note over S: not found → 404, expired → 410
        S->>R: SET url:{shortCode} (TTL 20h)
    end
    S--)A: incrementClickCount(id)
    A->>DB: UPDATE click_count = click_count + 1
    S-->>RC: originalUrl
    RC-->>C: 302 Found, Location: originalUrl
```

---

## Architecture

```mermaid
flowchart LR
    Client([Client])
    Client -->|"POST/GET/DELETE /api/urls"| UC[UrlController]
    Client -->|"GET /r/{code}"| RC[RedirectController]

    UC --> RL[RateLimiterService]
    UC --> S[UrlServiceImpl]
    RC --> S

    S --> CS[RedisCacheService]
    S --> Repo[UrlRepository]
    S -. "@Async" .-> AS[AnalyticsService]
    AS --> Repo

    RL --> Redis[(Redis)]
    CS --> Redis
    Repo --> MySQL[(MySQL)]
    FW[Flyway V1–V3] --> MySQL

    EH[GlobalExceptionHandler] -. "ProblemDetail errors" .-> Client
```

| Component | Responsibility |
|---|---|
| `UrlController` | Create, stats, delete, and list endpoints under `/api/urls`. Applies the rate limit to `POST` only. |
| `RedirectController` | `GET /r/{shortCode}` → `302`. |
| `UrlServiceImpl` | Business logic: code generation, cache-aside lookup, expiry checks, delete with cache eviction, pagination. |
| `RedisCacheService` | Stores `CachedUrl` as JSON under `url:{shortCode}` with a configurable TTL. |
| `RateLimiterService` | Fixed-window counter in Redis (`INCR` plus `EXPIRE` on the first hit). |
| `AnalyticsService` | Increments click counts on the `analytics-` thread pool (4 core threads, 8 maximum, queue of 100; see `AsyncConfig`). |
| `UrlRepository` | Spring Data JPA, with a JPQL `UPDATE` for atomic click increments. |
| `GlobalExceptionHandler` | Maps not found, expired, rate-limit, and validation errors to `ProblemDetail` responses. |
| `UrlMapper` | Converts the `Url` entity into response records. |

### Technology stack

| | Technology |
|---|---|
| **Runtime** | Java 21, Spring Boot 4.1.0 (Web MVC, Data JPA, Validation, Data Redis) |
| **Storage** | MySQL 8.0 (`mysql-connector-j`), schema managed by Flyway (`flyway-mysql`) |
| **Cache / counters** | Redis 7 through `StringRedisTemplate` (Lettuce) |
| **API docs** | springdoc-openapi 2.8.9 (Swagger UI) |
| **Supporting libraries** | Lombok, Jackson JSR-310, `spring-dotenv` (loads `.env`) |
| **Testing** | JUnit 5, Mockito, Spring MockMvc (`spring-boot-starter-test`, `-webmvc-test`, `-data-jpa-test`) |
| **Build** | Maven Wrapper (Maven 3.9.16) |
| **Delivery tooling** | Docker (multi-stage `Dockerfile`), Docker Compose, Jenkins (`Jenkinsfile`), SonarQube |

---

## Data design

**MySQL is the source of truth.** It has one table, `urls`, created by three Flyway migrations. Hibernate runs with `ddl-auto=validate`, so the app refuses to start if the entity and the schema disagree.

| Column | Type | Notes | Added in |
|---|---|---|---|
| `id` | `BIGINT AUTO_INCREMENT` PK | Source of the short code | V1 |
| `original_url` | `TEXT NOT NULL` | Destination | V1 |
| `short_code` | `VARCHAR(20) UNIQUE` | Nullable, because it is set after the insert. Also indexed by `idx_short_code` | V1 |
| `created_at` | `DATETIME NOT NULL` | Set by `@PrePersist` | V1 |
| `click_count` | `BIGINT NOT NULL DEFAULT 0` | Incremented on every successful redirect | V2 |
| `expires_at` | `DATETIME NULL` | `NULL` means the link never expires | V3 |

**Lifetime:** rows are kept until someone deletes them with `DELETE /api/urls/{code}`. There is no cleanup job, so expired links stay in the table and keep returning `410`.

**Redis keeps two kinds of short-lived data.** It is not a durable store.

| Key | Value | TTL | Purpose |
|---|---|---|---|
| `url:{shortCode}` | JSON `{"id":15,"originalUrl":"…","expiresAt":null}` | 20 h (`app.cache.url-ttl-hours`) | Redirect cache, written on first lookup and evicted on delete or expiry |
| `ratelimit:{clientIp}` | Integer | 60 s from the first request | Creation rate limit |

**Validation** happens only on the create request (`ShortenRequest`): `@NotBlank`, Hibernate `@URL`, and `@Min(1) @Max(365)`. When several fields are invalid, only the first error is returned.

**Analytics** are a single total click count per link. Per-click timestamps, referrers, and user agents are not recorded.

---

## Engineering decisions

| Decision | Implementation | Trade-off |
|---|---|---|
| **Short codes derived from the database ID** | The row is inserted first, then `Base62Encoder.encode(id)` produces the code inside the same `@Transactional` method. | No random generation and no retry loop. Codes are short (`E`, `1a`, …) but sequential, so they can be guessed. Every create costs an insert plus an update. It also requires a case-sensitive `short_code` column, which the current schema does not provide (see [Known limitations](#known-limitations)). |
| **Cache-aside that stores metadata, not just the URL** | `CachedUrl` holds `id` and `expiresAt` alongside the destination. | A cache hit can still enforce expiry and record a click without touching MySQL. The cache TTL (20 h) is independent of link expiry, so expiry is re-checked on every hit. |
| **Asynchronous, atomic click counting** | `@Async("taskExecutor")` plus a JPQL `UPDATE … click_count + 1`. | The redirect does not wait for the write, and concurrent clicks are not lost. The executor's queue is bounded (100). Under the default abort policy, a full queue raises an error on the redirect request itself (inferred from the code, not load-tested). |
| **Fixed-window rate limit in Redis** | `INCR ratelimit:{ip}`, plus `EXPIRE` on the first increment, with limits from `RateLimitProperties`. | Simple and shared across instances. A client can burst at window boundaries. `INCR` and `EXPIRE` are separate calls rather than one atomic operation. |
| **Rate limiting after validation** | `@Valid` runs during argument binding, before `checkLimit` is called. | Malformed requests do not use up a client's quota (verified). |
| **Flyway owns the schema** | Versioned SQL in `db/migration`, with `ddl-auto=validate`. | Schema changes are reviewable and repeatable. Entity drift fails fast at startup. |
| **Standard error bodies** | `ProblemDetail` (`application/problem+json`) for 400, 404, 410, and 429. | Clients get a consistent shape. Framework errors outside these handlers (for example malformed JSON or a 500) still use Spring's default error JSON. |

---

## Known limitations

These come from the current code. The verified items were reproduced against a running instance.

- **Codes that differ only in letter case collide (verified).** MySQL's default collation, `utf8mb4_0900_ai_ci`, is case-insensitive, but Base62 is not. As a result:
  - creating the link whose code is `e` fails with `500 Duplicate entry 'e'` when `E` already exists;
  - `GET /r/e` redirects to the link stored as `E`.

  A migration that makes `short_code` binary (for example `COLLATE ascii_bin`) would fix both problems.
- **Redis is required for redirects and creation (verified).** With Redis stopped, `GET /r/{code}` waited about 60 s and then returned `500`. The stats and list endpoints, which use MySQL only, kept working.
- **The rate limit trusts `X-Forwarded-For` (verified).** Sending a different header value gets a fresh allowance.
- **There is no authentication.** Anyone can list or delete any link.
- **`customAlias` is not supported.** Unknown JSON fields are ignored, and the request still returns `201` with a generated code.
- **`shortUrl` is a relative path (`/r/{code}`).** The application has no base-URL setting.

---

## Run it locally

### Prerequisites

- JDK 21
- Docker with Compose v2, to run MySQL and Redis
- Maven is **not** required, because the wrapper (`mvnw` / `mvnw.cmd`) downloads it

### 1. Configure the environment

```bash
git clone https://github.com/Nandha1306/url-shortener.git
cd url-shortener
cp .env.example .env        # then set DB_PASS to a password of your choice
```

Both Docker Compose and the application read this `.env` file. The application loads it from the directory you start it in, through `spring.config.import` and `spring-dotenv`. Real environment variables take precedence over values in `.env`.

| Variable | Required | Example (`.env.example`) | Used by |
|---|---|---|---|
| `DB_HOST` | Yes | `localhost` | App |
| `DB_PORT` | Yes | `3306` | App, Compose (host port) |
| `DB_NAME` | Yes | `url_shortener` | App, Compose (creates the database) |
| `DB_USER` | Yes | `root` | App. Compose only provisions `root`. |
| `DB_PASS` | Yes | `<your_database_password>` | App, Compose (root password) |
| `REDIS_HOST` | Yes | `localhost` | App |
| `REDIS_PORT` | Yes | `6379` | App, Compose (host port) |

`application.properties` gives these variables no defaults, so the app fails to start if any of them is missing.

These settings are fixed in `application.properties`. Standard Spring Boot environment-variable mapping should let you override them, but this was not exercised.

| Property | Value | Env override |
|---|---|---|
| `server.port` | `8081` | `SERVER_PORT` |
| `app.rate-limit.max-requests` | `3` | `APP_RATE_LIMIT_MAX_REQUESTS` |
| `app.rate-limit.window-seconds` | `60` | `APP_RATE_LIMIT_WINDOW_SECONDS` |
| `app.cache.url-ttl-hours` | `20` | `APP_CACHE_URL_TTL_HOURS` |

### 2. Start MySQL and Redis

```bash
docker compose up -d        # starts the mysql and redis services (the app is not containerised here)
docker compose ps           # wait until both show (healthy)
```

If ports `3306` or `6379` are already in use, change `DB_PORT` and `REDIS_PORT` in `.env`. Compose and the app both pick up the new values.

### 3. Run the application

```bash
./mvnw spring-boot:run      # Windows: .\mvnw.cmd spring-boot:run
```

On first start, Flyway applies V1 to V3. The API listens on **http://localhost:8081**, and Swagger UI is at **http://localhost:8081/swagger-ui/index.html**.

### 4. Quick check

```bash
# Create a link (on Windows PowerShell, use curl.exe)
curl -s -X POST http://localhost:8081/api/urls \
  -H "Content-Type: application/json" \
  -d '{"originalUrl":"https://example.com/docs"}'
# → {"shortCode":"F","shortUrl":"/r/F",...}

# Follow it (replace F with your shortCode)
curl -i http://localhost:8081/r/F
# → HTTP/1.1 302, Location: https://example.com/docs

# See the click
curl -s http://localhost:8081/api/urls/F
# → {"shortCode":"F",...,"clickCount":1,...}
```

---

## API reference

Base URL: `http://localhost:8081`. Error responses are `application/problem+json` with `title`, `status`, `detail`, and `instance`.

| Method | Path | Success | Errors |
|---|---|---|---|
| `POST` | `/api/urls` | `201` `ShortenResponse` | `400` validation, `429` rate limit |
| `GET` | `/r/{shortCode}` | `302` + `Location` | `404` unknown, `410` expired |
| `GET` | `/api/urls/{shortCode}` | `200` `UrlStatsResponse` | `404` unknown |
| `DELETE` | `/api/urls/{shortCode}` | `204` (row deleted, cache evicted) | `404` unknown |
| `GET` | `/api/urls?page=&size=&sort=` | `200` Spring `Page` of `UrlStatsResponse` | n/a |
| `GET` | `/swagger-ui/index.html`, `/v3/api-docs` | `200` | n/a |

**Request body for `POST /api/urls`**

| Field | Type | Rules |
|---|---|---|
| `originalUrl` | string | Required, must be a valid URL (`@URL`) |
| `expiresInDays` | integer | Optional, 1–365. If omitted, the link never expires. |

**`ShortenResponse`:** `shortCode`, `shortUrl` (relative), `originalUrl`, `createdAt`, `expiresAt`

**`UrlStatsResponse`:** `shortCode`, `originalUrl`, `clickCount`, `createdAt`, `expireAt` (spelled exactly this way in the response)

Timestamps are ISO-8601 local date-times with no time zone. The list endpoint uses standard Spring Data paging: the default page size is 20, and `sort` takes an entity field such as `id,desc`.

<details>
<summary>Error examples</summary>

```text
400 — POST /api/urls {"originalUrl":"not-a-url"}
{"detail":"originalUrl: Invalid URL format","instance":"/api/urls","status":400,"title":"Validation Failed"}

429 — 4th POST from the same IP within 60 s
{"detail":"Too many requests. Try again later.","instance":"/api/urls","status":429,"title":"Rate Limit Exceeded"}

410 — GET /r/expired for a link past its expiry (shape from GlobalExceptionHandler)
{"detail":"URL has expired: expired","instance":"/r/expired","status":410,"title":"URL Expired"}
```

</details>

---

## Repository structure

```
.
├── src/main/java/com/nandha/urlshortener/
│   ├── controller/      UrlController (/api/urls), RedirectController (/r/{code})
│   ├── service/         UrlService(Impl), RateLimiterService, AnalyticsService
│   │   └── cache/       RedisCacheService
│   ├── repository/      UrlRepository (JPA + atomic click UPDATE)
│   ├── entity/          Url
│   ├── dto/             ShortenRequest, ShortenResponse, UrlStatsResponse, CachedUrl
│   ├── mapper/          UrlMapper
│   ├── exception/       GlobalExceptionHandler + domain exceptions
│   ├── config/          AsyncConfig, CacheProperties, RateLimitProperties, JacksonConfig, OpenApiConfig
│   └── util/            Base62Encoder, IpUtil, RedisKeys
├── src/main/resources/
│   ├── application.properties
│   └── db/migration/    V1__create_urls_table.sql, V2__add_click_count.sql, V3__add_expiry_support.sql
├── src/test/java/…      Base62EncoderTest, UrlServiceImplTest, UrlControllerIntegrationTest, UrlshortenerApplicationTests
├── docker-compose.yml           MySQL + Redis for local development
├── docker-compose.staging.yml   MySQL + Redis + app image for staging
├── Dockerfile                   Multi-stage build (Temurin 21)
├── Jenkinsfile                  CI/CD pipeline
├── .env.example
└── pom.xml
```

---

## Testing

The tests need **running MySQL and Redis**: complete step 1 and step 2 of [Run it locally](#run-it-locally) first. There is no in-memory database or Testcontainers setup.

```bash
./mvnw clean test           # Windows: .\mvnw.cmd clean test
```

| Test class | Type | Tests | Covers |
|---|---|---|---|
| `Base62EncoderTest` | Unit | 6 | 0, 1, 61 → `z`, 62 → `10`, large values, negative input |
| `UrlServiceImplTest` | Unit (Mockito) | 4 | Create (insert plus update), cache hit skips the DB, cache miss populates the cache, unknown code → exception |
| `UrlControllerIntegrationTest` | `@SpringBootTest` + MockMvc | 9 | 201 create, 400 invalid, 302 redirect, 404, 410, stats, delete then 404, pagination, 429 after 3 requests |
| `UrlshortenerApplicationTests` | Context | 1 | Application context starts |

The integration tests roll back their MySQL changes. Redis writes are not rolled back, so the cache key `url:abc123` is left behind with a 20-hour TTL. Run the tests against a development Redis.

The tests do not cover case-variant collisions, Redis outages, `X-Forwarded-For` handling, or whether the asynchronous click increment actually runs.

---

## Docker and CI/CD

These files are in the repository. Only the local Compose file was exercised (see [Verification status](#verification-status)). The repository does not show whether a staging deployment is currently running.

- **`Dockerfile`:** two stages. Stage 1 runs `./mvnw clean package -DskipTests` on `eclipse-temurin:21-jdk`, and stage 2 runs the JAR on `eclipse-temurin:21-jre`. It declares `EXPOSE 8080`, but the app listens on `8081`, so publish `8081`.
- **`docker-compose.staging.yml`:** MySQL, Redis, and a prebuilt app image from Docker Hub. It waits for both services' health checks and maps host port `80` to container port `8081`. It needs `DB_NAME` and `DB_PASS` in an `.env` file on the host.
- **`Jenkinsfile`:** a pipeline for a Windows agent (`bat`) that uses Jenkins credentials for the database password, Docker Hub, and EC2 SSH. Its stages:
  1. Checkout
  2. Start MySQL and Redis (`docker compose`)
  3. `mvnw clean test`
  4. SonarQube analysis and quality gate
  5. Package
  6. Docker build and push
  7. Deploy to an EC2 staging host over SSH (`docker compose -f docker-compose.staging.yml pull && up -d`)
  8. Poll `GET /api/urls` until it responds

  The stages have no branch conditions. [CI-CD-Implementation.md](CI-CD-Implementation.md) covers the Jenkins, SonarQube, and webhook setup.

---

## Verification status

Checked on 2026-12-01 on Windows 11 with JDK 21.0.10, using MySQL 8.0 and Redis 7 started from `docker-compose.yml`.

| Item | Status |
|---|---|
| `docker compose up -d` (MySQL + Redis healthy) | ✅ Run |
| `./mvnw clean test`: 20 tests, 0 failures | ✅ Run |
| `./mvnw spring-boot:run`: Flyway migration, start on port 8081 | ✅ Run |
| All API examples above (201, 302, 200, 204, 400, 404, 429), Swagger UI, `/v3/api-docs` | ✅ Run |
| Redis key formats and TTLs, invalid requests not counted by the rate limiter | ✅ Run |
| Case-collision `500`, case-insensitive redirect, Redis-down `500`, `X-Forwarded-For` bypass | ✅ Run |
| `410` on expired links | ✅ Integration test only (the API cannot create a link that is already expired) |
| Async click count | ✅ Observed `clickCount` going from 0 to 1 after a redirect |
| `docker build` | ⚠️ Not completed: stopped because the host ran out of disk space |
| Staging Compose, Jenkins pipeline, SonarQube, EC2 deployment | 📖 Code reading only |
| Environment-variable overrides for `app.*` / `server.port`, executor saturation behaviour | 📖 Code reading only |
