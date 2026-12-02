# Digital Banking & FinTech Platform

> [!NOTE]
> **Educational Project**: This is a local full-stack digital banking simulation built for learning and demonstration. It is not deployed and is not intended for real financial transactions.

A full-stack digital banking platform built with **Java 21**, **Spring Boot 3.2**, **PostgreSQL 16**, **Redis 7**, **Apache Kafka 3.7 (KRaft)**, and **React 18 + TypeScript**. It simulates core banking transfers using a double-entry ledger, idempotency protection, transactional outbox events, rule-based fraud alerts, notifications, and audit logging.

---

## How It Works

```mermaid
flowchart LR
    UI["React Portal (Customer & Admin)"] --> API["Spring Boot API :8080"]
    API -->|"ACID Double-Entry Ledger + Outbox"| PG[(PostgreSQL 16)]
    API -->|"Cache-Aside"| Redis[(Redis 7)]
    PG -->|"Outbox Poller (every 2s)"| Kafka[[Apache Kafka]]
    Kafka --> Fraud["Fraud Detection Consumer"]
    Kafka --> Notify["Notification Consumer"]
    Kafka --> Audit["Audit Log Consumer"]
    API -->|"Metrics"| Prom["Prometheus :9095"] --> Graf["Grafana :3001"]
```

1. **Authentication & Access Control**: Users log in with email/password to receive a JWT access token (15 min) and refresh token (7 days). Customers access their own accounts, transfers, beneficiaries, and notifications; admins access fraud reviews, account freeze controls, and audit logs.
2. **Double-Entry Transfers & Concurrency**: Every transfer creates balanced `DEBIT` and `CREDIT` legs (`NUMERIC(19, 4)` precision) in PostgreSQL. Account rows are locked in sorted UUID order (`min(id)`, `max(id)`) to prevent deadlocks, and `X-Idempotency-Key` prevents duplicate charges on retries.
3. **Transactional Outbox & Kafka Events**: Transfer records and `outbox_events` rows are saved in the same database transaction. A background scheduler polls pending outbox events and publishes them to Kafka (`banking.transactions.completed`).
4. **Async Consumers**:
   - **Fraud Detection** scores transactions using rules for large amounts (`> 50,000`), round-amount structuring (multiples of `10,000`), and rapid velocity (`>= 3` transfers in 5 minutes), creating alerts when the score reaches the threshold (`60`).
   - **Notifications** saves in-app alerts for completed transfers and fraud events.
   - **Audit Logging** appends immutable audit records for transfers, account status changes, and admin actions.

---

## Features

- **Customer Portal**: Dashboard, Checking/Savings account creation, P2P funds transfers, saved beneficiaries with account verification, paginated transaction history, statements, in-app notifications, and profile view.
- **Admin Portal**: Admin overview, fraud alert queue (confirm/dismiss alerts), account status management (`ACTIVE` / `FROZEN`), and filterable audit logs.
- **Local Observability & Admin UIs**: Swagger API docs, Spring Boot Actuator, Prometheus metrics, pre-configured Grafana dashboard, pgAdmin, RedisInsight, and Kafka UI.

---

## Tech Stack

- **Backend**: Java 21, Spring Boot 3.2.4, Spring Security 6, Spring Data JPA, Flyway, Spring Kafka
- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, Axios
- **Data & Messaging**: PostgreSQL 16, Redis 7, Apache Kafka 3.7.0 (KRaft mode)
- **Monitoring & Testing**: Actuator, Micrometer, Prometheus, Grafana, JUnit 5, Mockito, JaCoCo

---

## How to Run Locally

### Option 1: Run Everything with Docker Compose (Recommended)

**Prerequisites**: Docker Desktop (or Docker Engine + Docker Compose v2).

1. Clone the repository and enter the project folder:
   ```bash
   git clone https://github.com/Mallukodanda/Digital-banking-Fintech-Platform.git
   cd Digital-banking-Fintech-Platform
   ```

2. Create `.env` from the template:
   ```bash
   # Linux / macOS / Git Bash
   cp .env.example .env

   # Windows PowerShell
   Copy-Item .env.example .env
   ```

3. Build and start all containers:
   ```bash
   docker compose up --build -d
   ```

4. Check container status:
   ```bash
   docker compose ps
   ```

5. Stop everything when done:
   ```bash
   docker compose down
   ```
   *(Add `-v` if you also want to clear database/cache volumes and reset seed data.)*

### Option 2: Run Backend & Frontend Directly (Dev Mode)

**Prerequisites**: Java 21, Maven 3.9+, Node.js 20+, and Docker (for Postgres, Redis, Kafka).

1. Start the supporting services in Docker:
   ```bash
   docker compose up -d postgres redis kafka
   ```

2. Run the Spring Boot backend (`dev` profile connects to Postgres on `localhost:5433`, Redis on `6379`, Kafka on `9092`):
   ```bash
   mvn spring-boot:run -Dspring-boot.run.profiles=dev
   ```

3. In a second terminal, start the React frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   The dev UI will be available at `http://localhost:5173`.

---

## How to Use

### Service URLs

| Service | URL | Credentials / Notes |
| :--- | :--- | :--- |
| **Banking Web App (Docker)** | `http://localhost:3002` | Use demo accounts below or register a new user |
| **Banking Web App (Vite Dev)** | `http://localhost:5173` | Only when running `npm run dev` locally |
| **Swagger API Docs** | `http://localhost:8080/swagger-ui.html` | Interactive REST API explorer |
| **Backend Health Check** | `http://localhost:8080/actuator/health` | Also `GET /api/v1/health` |
| **Grafana** | `http://localhost:3001` | `admin` / `admin_observability_2026` |
| **Prometheus** | `http://localhost:9095` | Metrics query UI |
| **Kafka UI** | `http://localhost:8085` | Inspect Kafka topics & messages |
| **pgAdmin** | `http://localhost:5050` | `admin@bank.com` / `admin` |
| **RedisInsight** | `http://localhost:5540` | Inspect cached keys |

### Pre-Seeded Demo Accounts

The database automatically seeds these accounts on startup:

| Role | Email | Password | Details |
| :--- | :--- | :--- | :--- |
| **Customer** | `customer@bank.com` | `Customer@123` | Alex Mercer — Checking account `100000000001` (`₹50,000.00 INR`), Sarah saved as beneficiary |
| **Customer** | `sarah@bank.com` | `Sarah@123` | Sarah Connor — Checking account `100000000002` (`₹10,000.00 INR`) |
| **Admin** | `admin@bank.com` | `Admin@123` | Access to `/admin` portal (Fraud Alerts, Audit Logs, Account Controls) |

### Quick Walkthrough

1. **Sign in as a Customer**: Open `http://localhost:3002` (or `http://localhost:5173` in dev mode) and log in with `customer@bank.com` / `Customer@123`.
2. **Make a Transfer**: Go to **Transfer Money**, select your account (`100000000001`), send money to Sarah (`100000000002`), and watch balances update.
3. **Check Statements & Notifications**: Open **Transactions**, **Statements**, and **Notifications** to see ledger entries and transfer alerts.
4. **Test Fraud & Admin Controls**: Make 3 quick round-amount transfers (e.g., `₹10,000` each) to trigger a fraud alert, then log in as `admin@bank.com` / `Admin@123` to review **Fraud Alerts**, filter **Audit Logs**, or freeze/unfreeze accounts.

---

## Running Tests

### Backend Tests & Coverage
```bash
# Run all 35 JUnit test suites
mvn clean test

# Generate JaCoCo report and check >= 80% instruction coverage
mvn jacoco:report jacoco:check
```
Coverage reports are generated at `target/site/jacoco/index.html`.

### Frontend Type Check & Build
```bash
cd frontend
npx tsc --noEmit
npm run build
```

---

## Project Structure

```text
.
├── .github/workflows/ci.yml   # GitHub Actions CI (backend tests, JaCoCo, frontend build)
├── docker/                    # Prometheus & Grafana provisioning and dashboard JSON
├── docs/                      # Detailed architecture, DB, API, Kafka, security & setup notes
├── frontend/                  # React 18 + TypeScript + Vite SPA + Nginx config
├── src/
│   ├── main/java/com/fintech/bank/  # Controllers, services, entities, security, Kafka consumers
│   ├── main/resources/              # application*.yml, Flyway migrations (V1-V4), logback config
│   └── test/java/com/fintech/bank/  # Unit, controller, security, concurrency & integration tests
├── .env.example               # Local environment variables template
├── Dockerfile                 # Backend multi-stage container build
├── docker-compose.yml         # Local Docker stack (app + DB/cache/Kafka + monitoring & admin UIs)
└── pom.xml                    # Maven dependencies and JaCoCo configuration
```

---

## More Documentation

For deeper technical details, see the `docs/` folder:
- [Architecture](docs/ARCHITECTURE.md)
- [Database Schema](docs/DATABASE.md)
- [REST API Reference](docs/API.md)
- [Kafka Events](docs/KAFKA.md)
- [Security Design](docs/SECURITY.md)
- [Development Setup](docs/DEVELOPMENT_SETUP.md)
- [Testing Strategy](docs/TESTING.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
