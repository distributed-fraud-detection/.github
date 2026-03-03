# .github
Main overview and README for our full-stack fraud detection project
# Real-Time Fraud Detection Platform
**Complete Technical Documentation**

---

## SECTION 1: Project Overview

### Project Name
**Real-Time Fraud Detection Platform**

### Problem it Solves
Financial institutions and e-commerce platforms lose billions to fraud annually. Identifying fraudulent transactions in real-time while maintaining low latency requires a highly resilient, scalable, and automated system. This platform evaluates incoming transactions instantly against a robust risk-engine and isolates suspicious cases for human or automated review. 

### Target Users
- **System Administrators/DevOps**: Maintain infrastructure, deployments, and scalability mechanisms.
- **Enterprise Clients & Data Scientists**: Consume risk scoring APIs and evaluate fraud data points.
- **Risk & Compliance Analysts**: Investigate flagged transactions through the UI dashboard and approve/reject cases.
- **Developers/Engineers**: Integrate new services, build custom risk factors, and consume downstream event streams.

### Key Features
- **Real-Time Evaluation**: Processes transaction streams instantly via Apache Kafka.
- **Event-Driven Microservices**: Highly decoupled architecture ensuring fault tolerance.
- **AI-Driven Risk Insights**: Modular scoring rules (e.g., Merchant Risk, Velocity, Geo-location).
- **Service-Isolated Persistence**: Dedicated PostgreSQL instances per service (Database-per-service pattern).
- **Instant Alerts**: Triggered notifications for elevated fraud scores.

### Business Value
Reduces chargebacks and financial loss by blocking high-risk transactions before fulfillment. Unlocks high availability allowing business operations during traffic surges without system bottlenecks.

---

## SECTION 2: System Architecture

### Architecture Overview
The platform utilizes a **Microservices Architecture** organized using the **Backend-for-Frontend (BFF) / API Gateway** pattern. Communication happens synchronously via REST APIs for client-facing requests, and asynchronously via event-driven messaging (Kafka) for background processing and risk evaluation.

### Microservices Breakdown
1. **API Gateway (`api-gateway`)**: The centralized entry point handling routing, rate limiting, and token validation (JWT/OAuth2). Runs on port `8080`.
2. **Transaction Service (`transaction-service`)**: Ingests new transaction requests, validates them, persists to its own DB, and publishes events to Kafka.
3. **Risk Engine Service (`risk-engine-service`)**: Consumes transaction events from Kafka, runs them against risk scoring models (like `MerchantScoringFactor`), calculates an overall risk score, and emits a secondary event.
4. **Fraud Decision Service (`fraud-decision-service`)**: Evaluates the computed risk score against thresholds. Triggers "Fraud Case" generation for manual review if rules dictate. Exposes Review APIs.
5. **Notification Service (`notification-service`)**: Dispatches email/SMS/push alerts to end-users or internal teams regarding suspicious activities.
6. **Analytics Service (`analytics-service`)**: Subscribes to fraud actions and aggregates analytical data. Also handles scheduled batch jobs to produce daily risk reports.

### Communication Flow
- **Synchronous**: UI -> API Gateway -> specific microservice over HTTP/REST.
- **Asynchronous**: Service A -> Kafka Topic -> Service B (e.g., `transaction-service` -> `transactions.created` -> `risk-engine-service`).

### Database Design Overview
Follows the **Database-per-Service** pattern utilizing **PostgreSQL 16**.
- `transactions_db` (Port 5432): Stores historical and raw transaction requests.
- `risk_db` (Port 5433): Stores computed risk profiles and intermediate scoring results.
- `fraud_db` (Port 5434): Stores actionable Fraud Cases and analyst resolution statuses.
- `notification_db` (Port 5435): Audit trail of triggered alerts.
- `analytics_db` (Port 5436): Pre-aggregated models and daily summary tables.

### Event-Driven Components (Kafka)
- **Apache Kafka (Confluent Platform 7.6.0)** acts as the central nervous system.
- **Zookeeper** handles broker coordination.
- **Topics**: Pre-provisioned topics disable auto-creation to prevent data-loss due to typos.

### Caching Layer (Redis)
- **Redis 7.2** is utilized for caching frequent API lookups, rate limiting at the API Gateway, and fast lookup of user session states.

### Security Layer
- **JWT / OAuth2**: All incoming requests to microservices are guarded. The API Gateway orchestrates token validation. Once validated, requests are forwarded with downstream headers.

### Deployment Architecture
- **Docker & Docker Compose**: Each service runs in its own isolated container. Dependencies (Kafka, Redis, 5x Postgres) are orchestrated through a unified `docker-compose.yml` for local and intermediate deployments.
- **React UI**: Runs on port `3000` via Vite, strictly interacting with the `api-gateway`.

---

### Request Flow Diagram
```text
[Client/React UI] ──(REST/HTTPS)──> [API Gateway] ─┬─> [Transaction Service]
                                                   ├─> [Fraud Decision Service]
                                                   └─> [Analytics Service]

[Transaction Service] ──(Kafka Topic: txn-events)──> [Risk Engine Service]
[Risk Engine Service] ──(Kafka Topic: risk-events)─> [Fraud Decision Service]
[Fraud Decision Service] ──(Kafka Topic: alerts)───> [Notification Service]
```

---

## SECTION 3: Installation & Setup Guide

### Local Development Setup & Required Tools
1. **Java 17+** (Corretto or OpenJDK).
2. **Maven 3.8+** for building microservices.
3. **Docker Engine & Docker Compose** (v2+).
4. **Node.js 18+** for frontend UI testing.

### Environment Configuration
Copy the default `.env` template:
```bash
cp .env.example .env
# Set KAFKA_BOOTSTRAP_SERVERS, REDIS_PASSWORD, DB_USER, DB_PASS
```

### Starting the Infrastructure (Docker Setup)
To start databases, cache, and messaging layers independently for local dev:
```bash
# Bring up DBs, Kafka, and Redis
docker-compose up -d zookeeper kafka redis postgres-transactions postgres-risk postgres-fraud postgres-notification postgres-analytics
```

### Running the Services
To run the entire stack (Infrastructure + Microservices + UI):
```bash
docker-compose up --build -d
```
*Wait ~60 seconds for health checks to pass.*

### Common Startup Issues
- **Ports In Use**: If Postgres ports (`5432-5436`) or API Gateway (`8080`) are taken, stop local instances before running Docker Compose.
- **Kafka Connectivity**: Ensure `KAFKA_ADVERTISED_LISTENERS` inside Docker Compose aligns with your local Docker network setup (`PLAINTEXT_HOST://localhost:29092`).

---

## SECTION 4: Configuration Guide

### `application.yml` Properties
Configurations are injected via Spring Profiles (`application-${profile}.yml`).
- **Dev**: Lightweight logging, embedded H2 databases (in test scope), localhost Kafka/Redis.
- **Test**: Leverages **Testcontainers** to spin up isolated Postgres and Kafka instances dynamically.
- **Prod**: Aggressive connection pooling, strict JWT validation, mapped Docker/Kubernetes networking.

### Environment Variables
Key variables provided via Docker/Kubernetes:
- `SPRING_PROFILES_ACTIVE=prod`
- `DB_HOST`, `DB_USER`, `DB_PASS`
- `REDIS_HOST`, `REDIS_PASSWORD`
- `KAFKA_BOOTSTRAP_SERVERS`

### Logging Configuration
Uses `Logback`. 
- **Dev:** `DEBUG` for application packages, `INFO` for framework layers. Console output.
- **Prod:** `INFO` baseline. JSON-formatted layout output to stdout for scraping by ELK/Splunk.

---

## SECTION 5: API Documentation

**Base API URL**: `http://localhost:8080/api`
*Note: Include an `Authorization: Bearer <token>` header on all requests.*

### 1. Submit a Transaction
- **Endpoint**: `/api/transactions`
- **HTTP Method**: `POST`
- **Request Body (JSON)**:
  ```json
  {
    "userId": "user-9281",
    "amount": 299.99,
    "currency": "USD",
    "merchantId": "merch-44",
    "paymentMethodId": "pm-192"
  }
  ```
- **Response Body (201 Created)**:
  ```json
  {
    "transactionId": "txn-5512",
    "status": "PENDING_REVIEW",
    "timestamp": "2026-03-03T01:14:00Z"
  }
  ```

### 2. Retrieve a Transaction
- **Endpoint**: `/api/transactions/{id}`
- **HTTP Method**: `GET`
- **Example cURL**:
  ```bash
  curl -X GET http://localhost:8080/api/transactions/txn-5512 \
       -H "Authorization: Bearer YOUR_TOKEN"
  ```
- **Response (200 OK)** Returns `TransactionDTO`.

### 3. Review a Fraud Case
- **Endpoint**: `/api/fraud-cases/{id}/review`
- **HTTP Method**: `PUT`
- **Request Body**:
  ```json
  {
    "action": "APPROVE"  // or "REJECT"
  }
  ```
- **Response**: `200 OK` Returns updated `FraudCaseDTO`.
- **Errors**: `400 Bad Request` if action string is invalid. `404 Not Found` if case ID doesn't exist.

### 4. Fetch Analytics Summary
- **Endpoint**: `/api/analytics/daily-summary?days=14`
- **HTTP Method**: `GET`
- **Response**: Returns array of `AggregatedMetric` objects.

---

## SECTION 6: User Guide

### How to Register & Login
1. Navigate to `http://localhost:3000` (React UI).
2. Click **Login/Register** (handled by Identity Provider/Auth Service).
3. Upon success, the UI stores the JWT securely and attaches it to subsequent API calls.

### How to Use Major Features
- **Dashboard**: View the aggregated metrics from `/api/analytics/daily-summary`.
- **Review Queue**: Navigate to the "Alerts" tab. Click on a pending Fraud Case to review its matched Risk Factors (e.g., Merchant velocity trigger).
- **Resolving Cases**: Click `Approve` or `Reject`. The UI hits the PUT review API, which subsequently fires events to the Notification Service to email the customer.

### Common Issues
- **Metrics show as zero**: The daily analytics batch job may not have run. Admins can manually trigger `POST /api/analytics/run-batch`.
- **401 Unauthorized**: JWT token has expired. Log out and log back in.

---

## SECTION 7: Admin Guide

### Monitoring & Health Checks
- **Health Checks**: Available via Spring Boot Actuator at `http://localhost:808x/actuator/health`.
- **Kafka Topics**: Accessible via **Kafka UI** at `http://localhost:8090`. Use this to inspect consumer lag or replay failed events.
- **Metrics**: Actuator exposes `/actuator/prometheus` endpoints for scraping.

### Scaling Services
Services are stateless (except databases). You can horizontally scale microservices via Docker Compose (`docker-compose up --scale transaction-service=3`) or Kubernetes ReplicaSets.

### Managing Databases
Initial database schemas are seeded via `init-scripts/` directory when Postgres containers initialize. 
- **Backups**: Run `pg_dump -U fraud_user -d transactions_db > backup.sql`.

---

## SECTION 8: Security Overview

### Authentication & Authorization
- Uses stateless **JWT (JSON Web Tokens)**.
- **Authorization**: API Gateway validates token signatures. Internal service-to-service communication either trusts network traffic or forwards the JWT for downstream Role-Based Access Control (RBAC).
- `ROLE_USER` can read their own transactions. `ROLE_ANALYST` can review and approve fraud cases.

### Data Protection
- Passwords (if stored natively) are hashed using `Bcrypt`.
- Secrets (`REDIS_PASSWORD`, DB passwords) are never committed (excluded via `.gitignore`) and must be injected via secure CI/CD pipelines as environment variables.

---

## SECTION 9: Performance & Scaling

### Caching Strategy
`redis-server` holds configuration data and ephemeral states to prevent database thrashing. API Gateway relies on Redis Token Store and Spring Cloud Gateway RateLimiter (Redis-based token bucket algorithm) to prevent DDoS.

### Optimization
- **Database**: Indexes on frequently queried columns (`userId`, `timestamp`, `caseId`).
- **Kafka**: Tuned partitions. Increasing Kafka partitions allows parallelizing the `risk-engine-service` processing via Consumer Groups.

---

## SECTION 10: Troubleshooting

### Debug Steps & Logs
1. Find the failing container name (`docker ps`).
2. Run `docker logs -f <container_name>` (e.g., `docker logs -f fraud-decision-service`).

### Common Errors
- **Exception in thread "main" java.net.ConnectException: Connection refused**
  - *Cause*: A service booted before its database was fully ready.
  - *Fix*: The platform uses Docker Compose `healthcheck` conditions to ensure DB connectivity prior to app launch. Ensure you're deploying with `docker-compose up`.
- **Kafka Unrecognized Topic Error**
  - *Cause*: `KAFKA_AUTO_CREATE_TOPICS_ENABLE` is `false`.
  - *Fix*: Pre-create topics within Kafka UI (`localhost:8090`) or initialization scripts.

---

## SECTION 11: Deployment Guide

### CI/CD Flow
1. Developer pushes to GitHub.
2. Actions trigger `mvn test --fail-at-end` spinning up Testcontainers for integration tests.
3. On success, `Dockerfile` inside each directory is built into images.
4. Images pushed to Docker Registry (e.g., ECR/DockerHub).

### Production Deployment Checklist
- [ ] Provide explicit `.env` file with highly randomized passwords.
- [ ] Implement TLS/SSL termination at a Reverse Proxy (Nginx/ALB) sitting in front of the `api-gateway`.
- [ ] Point `SPRING_PROFILES_ACTIVE` to `prod`.
- [ ] Allocate sufficient RAM for JVM bounds (`-Xmx`/`-Xms`) to avoid OOMKills in orchestration.

---

## SECTION 12: FAQs

**Q: Can I add a new Risk Factor?**
A: Yes. In `risk-engine-service`, implement the risk interface (similar to `MerchantScoringFactor.java`) and register it as a Spring `@Component`. The engine will map it asynchronously to incoming events.

**Q: Will the API drop transactions if Kafka is down?**
A: No, the `transaction-service` utilizes the **Outbox Pattern** or local DB commit prior to Kafka dispatch. It will retry event publishing once brokers are healthy.

**Q: How do I test the backend easily?**
A: Open Kafka UI and simulate messages into `txn-events`, or utilize Postman against the `api-gateway` port `8080`.

---

## SECTION 13: Future Improvements
- **Scalability**: Migrate from Docker Compose to Kubernetes (Helm Charts) for dynamic auto-scaling and self-healing.
- **Observability**: Integrate OpenTelemetry for distributed tracing so a single transaction can be charted linearly across all 5 services.
- **Security**: Implement mTLS (Mutual TLS) between the internal Docker containers to stop sideways movement in case of a perimeter breach.
- **Features**: Implement Graph Database linkages into the Risk Engine to spot coordinated fraud rings.
