# Hi, I'm Juan Camilo Vallejos 👋

**Backend Engineer** specialized in **Google Cloud Platform**, with 5+ years of experience building high-traffic microservices that process millions of daily transactions for users across Latin America, Europe, and the US. MSc in Software Engineering.

## 🔧 What I do

- Design and operate **microservices architectures** on GCP (Cloud Run, Cloud Run Jobs, Pub/Sub, Eventarc, Cloud Tasks, App Engine)
- Build **event-driven systems** — migrating legacy Cloud Functions to Eventarc-triggered services reacting to Firestore/Datastore changes
- Work with **SQL and NoSQL at scale**: Firestore, Datastore, Cloud SQL, Cloud Spanner, PostgreSQL, MySQL, Redis
- Ship reliable code: **>70% test coverage** (PHPUnit, Mocha, Chai, Sinon), CI/CD pipelines, SonarQube, idempotent design patterns
- Integrate third-party APIs: **Stripe, PayPal, Twilio, QuickBooks**, webhooks and async processing

## 🛠️ Tech Stack

**Languages:** PHP (Laravel, Lumen) · Node.js · Python · TypeScript · Go · Java

**Cloud (GCP):** Cloud Run · Pub/Sub · Eventarc · Cloud Tasks · Cloud Scheduler · Dataflow · BigQuery · API Gateway · Secret Manager

**Practices:** Microservices · Event-Driven Architecture · REST APIs · OpenAPI/Swagger 2.0 & 3.0 · SOLID · GoF/GRASP patterns · Agile/Scrum

## 💼 Highlights

- Architected and maintain **15 microservices** for a loyalty platform serving millions of users 24/7
- Migrated critical batch processes from Cloud Functions to **Cloud Run Jobs**, eliminating timeout failures in production
- Contributed to **Audiomack.com**, a music streaming platform with millions of concurrent users
- 🏆 **DATOS a la U Award** — Best web software, Colombia's first national open data contest (MinTIC)

## 🚀 Projects

- [linkguard](https://github.com/jcamilovallejos/linkguard) — a URL shortener protected by a distributed rate limiter. Implements a Sliding Window Counter over Redis (atomic via a Lua script, so the limit holds correctly across multiple replicas) behind a hexagonal architecture (`domain` / `usecase` / `adapter`) in Go, with Postgres storage, an OpenAPI 3.0 spec + Swagger UI, and unit tests run with `-race`.
- [owaspdemo](https://github.com/jcamilovallejos/owaspdemo) — an OWASP Top 10:2025 vulnerability lab: a fullstack app (Go/Gin backend + React/TypeScript frontend) exposing the same endpoints in two live-switchable modes, vulnerable and fixed, covering SQL injection, stored XSS, broken authentication, IDOR, mass assignment, CSRF and missing rate limiting. Each vulnerability ships a red/green test pair proving the exploit and the fix, plus an OpenAPI 3.0 spec + Swagger UI.
- [csvworker](https://github.com/jcamilovallejos/csvworker) — a bulk CSV user importer that decouples upload from processing: a Flask API publishes one message per row to RabbitMQ, and a Python worker processes each row idempotently into Postgres, with exponential-backoff retries and a dead-letter queue for rows that keep failing. Supports mid-import cancellation via an in-memory cache the worker checks per message (no queue purge, no per-row DB read), plus a downloadable CSV of failed rows. Layered/DI architecture (`Protocol` interfaces, Unit of Work) with mypy --strict, ruff, black, and unit/integration tests (testcontainers for real Postgres/RabbitMQ), behind a React/TypeScript frontend.
- [cryptoquote](https://github.com/jcamilovallejos/cryptoquote) — a real-time crypto price aggregator that queries Binance, Coinbase, and Kraken concurrently instead of sequentially: a Go backend fans a request out to all three exchanges via goroutines, fans the results back in over a channel with an individual per-exchange timeout, and streams each price to the frontend over Server-Sent Events the moment it arrives — a slow or failing exchange never blocks the others. Layered architecture (`handlers` / `service` / `clients` / `models`) behind an `ExchangeClient` interface, unit tests with mocked clients run under `-race` (fast/slow/error/all-fail cases) plus build-tagged integration tests against the real APIs, a React/TypeScript frontend with an explicitly typed `PriceEvent` (no `any`, `unknown` + type guard for the SSE payload), and Docker Compose for both services.

## 📌 Note

Most of my production work lives in private repositories (client and company projects under confidentiality agreements). My contribution graph reflects that daily activity.

## 📫 Get in touch

- LinkedIn: [linkedin.com/in/jcamilovallejos](https://linkedin.com/in/jcamilovallejos)
- Email: Juancavdev@gmail.com
- 📍 Colombia
