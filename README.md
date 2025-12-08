# ScrapeTok-TikTok-Analytics-Microservices-Platform on AWS
ScrapeTok is a cloud-native platform that automates the **collection, storage and analysis of public TikTok metadata**.  
The backend is built as **six microservices** deployed in **Docker containers** across **two AWS EC2 instances**, exposed through an **Application Load Balancer (ALB)** for high availability.

---

## 1. Project overview

ScrapeTok helps creators, brands and analysts understand how their TikTok content performs against competitors, without manual data collection. The system:

- Scrapes public TikTok posts (via Apify).
- Stores users, histories and metrics across **PostgreSQL, MySQL and MongoDB**.
- Periodically ingests data into **Amazon S3**, catalogs it with **AWS Glue** and queries it with **Amazon Athena**.
- Exposes REST APIs consumed by a **React frontend** hosted on **AWS Amplify**.

---

## 2. Architecture

High-level components:

- **Backend (this repo)**  
  - 6 independently deployable microservices, each in its own container.
- **Data layer**
  - PostgreSQL (MS1, MS4), MySQL (MS2), MongoDB (MS3), Athena on S3 (MS6).
- **Ingestion VM**
  - EC2 instance running Python containers that **pull** data from MS1–MS4 DBs every 24h and write **NDJSON** files to S3.
- **Analytics**
  - Glue Data Catalog over S3; Athena SQL queries to generate KPIs and combined views.
- **Frontend**
  - React app in AWS Amplify, calling all backend services via REST.
- **Production deployment**
  - Docker Compose stack replicated on **two EC2 instances**.
  - **Application Load Balancer** distributes HTTP traffic between instances and performs health checks.

---

## 3. Microservices

| # | Service            | Responsibility                                                | Tech stack                     | Database          |
|---|--------------------|---------------------------------------------------------------|--------------------------------|-------------------|
| 1 | Users              | Sign-up/login, JWT auth, profiles, roles, account status      | Spring Boot (Java)             | PostgreSQL        |
| 2 | History & Filters  | Scraping history, saved filters, Q&A                          | Node.js (Express)              | MySQL             |
| 3 | TikTok Metrics     | Detailed post metrics (views, likes, comments, hashtags, …)   | FastAPI (Python) + Pydantic    | MongoDB           |
| 4 | Dashboard          | Admin dashboards and published campaigns                      | Spring Boot (Java)             | PostgreSQL        |
| 5 | Orchestrator       | Aggregates MS1 & MS4 responses for the frontend (no DB)       | FastAPI (Python)               | —                 |
| 6 | Analytics          | REST endpoints executing Athena queries over S3               | Python + boto3 + Athena        | Athena (S3+Glue)  |

Each service exposes its own Swagger / OpenAPI documentation

---

## 4. Local development

### 4.1 Prerequisites

- Docker & Docker Compose v2+
- Databases running locally or reachable from Docker:
  - PostgreSQL, MySQL, MongoDB
- Python/Java/Node.js only if you want to run services outside Docker (optional)

### 4.2 Environment variables

Each microservice uses its own `.env` file. Example for MS3 (TikTok Metrics):
### .env.ms3
- MONGODB_URI=mongodb+srv://user:password@cluster-url
- MONGODB_DB=scrapetok_metrics
- APIFY_TOKEN=your_apify_token
- PORT=8082

### 4.3 Run the stack
docker compose pull     
docker compose up -d

Main ports (by default):
- 8081 – MS4 Dashboard
- 8082 – MS3 TikTok Metrics
- 8083 – MS2 History & Filters
-8084 – MS1 Users
- 8085 – MS5 Orchestrator
- 8086 – MS6 Analytics


## 5. Production deployment (2× EC2 + ALB)

### 5.1 EC2 instances

- 2 EC2 instances for production microservices (same Docker Compose file).
- 1 EC2 instance for databases (or external managed DBs).
- 1 EC2 instance for data ingestion (Python containers).

On each production instance:
git clone <this-repo-url>
cd <repo>
docker compose pull
docker compose up -d
Use crontab to auto-start containers on reboot, as described in the report (section 7).

### 5.2 Load balancer
AWS Application Load Balancer:
Target group: the two production EC2 instances.
Health checks: /actuator/health (MS1) or a generic /health endpoint.
Listeners:
HTTP/HTTPS → target group

## 6. Data ingestion & analytics
Ingestion containers (Python) connect to the DBs of MS1–MS3 using private IPs / connection strings.
### Every 24 hours:
- Read latest records.
- Generate NDJSON files.
- Upload them to S3 under a date-partitioned folder structure.
- AWS Glue crawlers update the catalog.
- MS6 exposes REST endpoints that run Athena queries (joins, aggregations, rankings) over this catalog.
This enables analytical use cases such as:
Top viral posts by hashtag / timeframe.
Engagement comparison by account or region.
Time-series analysis of campaign performance.
