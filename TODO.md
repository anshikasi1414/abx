# 🛡️ Threat Intelligence Aggregator - Master To-Do List

This checklist consolidates the architecture and build plans from both your `tech staack.md` and `# 🛡️ Threat Intelligence Aggregator.md` files. 

## Phase 1: Environment & Project Setup
- [ ] Create the project directory structure (`ingestion/`, `processing/`, `api/`, `frontend/`, `scripts/`, `shared/`, `infra/`).
- [ ] Install core Python backend dependencies (`fastapi`, `uvicorn`, `motor`, `redis`, `celery`, `requests`, `apscheduler`).
- [ ] Setup and start primary datastores:
  - [ ] MongoDB (Local installation or Docker).
  - [ ] Redis (Local installation or Docker).
- [ ] Setup and start the Message Queue:
  - [ ] Apache Kafka OR RabbitMQ.

## Phase 2: Data Ingestion Layer
- [ ] Develop Python API collectors for target sources:
  - [ ] AbuseIPDB
  - [ ] AlienVault OTX
  - [ ] VirusTotal (Optional)
- [ ] Implement data normalization to a standardized JSON schema.
- [ ] Configure producers to send the normalized IOC data to the message queue.
- [ ] Schedule periodic data fetching using APScheduler or Celery Beat.

## Phase 3: Database Model & Indexing (MongoDB)
- [ ] Finalize the MongoDB JSON document schema for IOCs.
- [ ] Create standard indexes (e.g., on `value`, `type`, `global_confidence`, `tags`).
- [ ] Create TTL (Time-To-Live) index on `last_seen` for automatic IOC expiration (e.g., 30 days).

## Phase 4: Processing & Correlation Engine
- [ ] Create Python worker scripts to consume messages from Kafka/RabbitMQ.
- [ ] Implement logical deduplication (using `$setOnInsert` and array `upsert` operations).
- [ ] Build the Confidence Scoring logic (`score = source_weight + recency + frequency`).
- [ ] Build the IOC Aging/Decay logic (`new_score = old_score * e^(-λt)`).

## Phase 5: Backend API (FastAPI)
- [ ] Initialize the FastAPI application and configure the `motor` async MongoDB client.
- [ ] Build REST endpoints:
  - [ ] `GET /iocs` (List and search IOCs)
  - [ ] `GET /alerts` (Fetch recent alerts)
  - [ ] `GET /analytics` (Fetch aggregated data for dashboards)

## Phase 6: Real-Time Alerting
- [ ] Define alerting threshold rules (e.g., Confidence > 80).
- [ ] Set up Redis Pub/Sub for internal event broadcasting.
- [ ] Implement FastAPI WebSockets to push real-time alerts to the frontend.

## Phase 7: Frontend Application (React.js)
- [ ] Initialize the React/Next.js frontend app.
- [ ] Build the core pages:
  - [ ] Dashboard
  - [ ] IOC Explorer
  - [ ] Alerts Panel
  - [ ] Analytics View
- [ ] Integrate charting libraries (Chart.js / Recharts / D3.js) for threat trends and geographical maps.

## Phase 8: Security Layer
- [ ] Implement JWT (JSON Web Token) Authentication for the API.
- [ ] Add password hashing integration using `passlib` and `bcrypt`.
- [ ] Implement rate limiting middleware via Redis.
- [ ] Secure MongoDB with proper authentication credentials.

## Phase 9: Monitoring & Logging
- [ ] Integrate standard Python logging.
- [ ] Expose application metrics for Prometheus (ingestion rates, processing latency).
- [ ] Build out Grafana dashboards for system health and threat trends.

## Phase 10: Advanced Features (Optional)
- [ ] Implement MITRE ATT&CK mapping for ingested threats.
- [ ] Add threat campaign clustering algorithms.
- [ ] Develop SIEM export capability (CEF / Syslog formatting).
- [ ] Dockerize the entire stack using `docker-compose.yaml` (if migrating away from bare-metal).
