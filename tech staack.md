# 🛡️ Threat Intelligence Aggregator — Tech Stack (Without Docker)

## 📌 Overview

This document defines the **technology stack** for building a **Threat Intelligence Aggregator** without using Docker.
All components will run **directly on the host system (local machine or server)**.

---

# 🧱 Core Architecture Components

## 1. 🧾 Programming Language

* **Python 3.10+**

  * Primary language for ingestion, processing, and backend API

---

## 2. 📥 Data Ingestion Layer

* **Requests (Python library)** → API calls to threat intel sources
* **APScheduler / Celery Beat** → Scheduling periodic data collection

### Supported Sources

* AbuseIPDB
* AlienVault OTX
* VirusTotal (optional)

---

## 3. 🔄 Message Queue (Asynchronous Processing)

### Option A (Recommended - Advanced)

* **Apache Kafka**

  * High throughput
  * Scalable streaming

### Option B (Simpler Alternative)

* **RabbitMQ**

  * Easier to set up
  * Good for moderate workloads

---

## 4. ⚙️ Processing Layer

* **Python Workers**

  * Consume messages from queue
  * Perform:

    * Normalization
    * Deduplication
    * Correlation

### Optional

* **Celery** (task queue system using Redis/RabbitMQ)

---

## 5. 🗄️ Database Layer

## Primary Database

* **MongoDB**

  * Stores IOC data
  * Flexible schema
  * Supports TTL indexing

## Optional Time-Series Database

* **InfluxDB**

  * Stores metrics and time-based events

---

## 6. ⚡ Cache & Deduplication

* **Redis**

  * Caching hot data
  * Rate limiting
  * Bloom filter for deduplication

---

## 7. 🌐 Backend API

* **FastAPI**

  * High-performance async API
  * Built-in Swagger docs
  * WebSocket support for real-time alerts

## Required Libraries

* `motor` → async MongoDB driver
* `pydantic` → data validation

---

## 8. 🖥️ Frontend

* **React.js** (or Next.js)

### UI Features

* Dashboard
* IOC explorer
* Alerts panel
* Analytics view

### Visualization Libraries

* Chart.js / Recharts
* D3.js (optional for graph visualization)

---

## 9. 🚨 Real-Time Alerting

* **FastAPI WebSockets**
* **Redis Pub/Sub**

---

## 10. 🔐 Security Layer

* **JWT Authentication**
* **Passlib / bcrypt** → password hashing
* **Redis** → rate limiting

---

## 11. 📊 Monitoring & Logging

### Monitoring

* **Prometheus**
* **Grafana**

### Logging

* Python logging module
* Optional: ELK Stack (Elasticsearch + Logstash + Kibana)

---

## 12. 🧠 Advanced Features

* MITRE ATT&CK mapping
* Threat scoring engine
* Campaign clustering
* SIEM export (CEF / Syslog format)

---

# 🗂️ Project Structure

```id="projstruct01"
threat-intel-platform/
├── ingestion/
├── processing/
├── api/
├── frontend/
├── scripts/
└── shared/
```

---

# ⚙️ Local Setup Guide (Without Docker)

## 1. Install Dependencies

### Python

```bash id="pyinstall01"
pip install fastapi uvicorn motor redis celery requests apscheduler
```

### MongoDB

* Install from official MongoDB website
* Start service:

```bash id="mongostart01"
mongod
```

### Redis

```bash id="redisstart01"
redis-server
```

### Kafka / RabbitMQ

* Install manually
* Start services:

```bash id="kafkastart01"
# Kafka
zookeeper-server-start.sh config/zookeeper.properties
kafka-server-start.sh config/server.properties
```

OR

```bash id="rabbitstart01"
# RabbitMQ
rabbitmq-server
```

---

## 2. Run Backend API

```bash id="apirun01"
uvicorn main:app --reload
```

---

## 3. Run Workers

```bash id="workerrun01"
python worker.py
```

---

## 4. Run Frontend

```bash id="frontendrun01"
npm install
npm start
```

---

# 🗺️ Data Flow (Without Docker)

1. Ingestion scripts fetch threat data
2. Data sent to Kafka/RabbitMQ
3. Workers process & deduplicate
4. Data stored in MongoDB
5. API serves processed data
6. Frontend displays insights
7. Alerts pushed via WebSockets

---

# ⚖️ Pros of Non-Docker Setup

✅ Simpler for beginners
✅ Easier debugging
✅ No container overhead

---

# ⚠️ Cons

❌ Harder to scale
❌ Dependency conflicts possible
❌ Manual service management

---

# 💼 Final Outcome

You will have a **fully functional threat intelligence platform** with:

* Real-time ingestion
* IOC correlation
* Alerting system
* Scalable architecture (queue-based)

