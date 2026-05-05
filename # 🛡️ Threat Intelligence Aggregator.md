# 🛡️ Threat Intelligence Aggregator — MongoDB-Based Build Plan

## 📌 Overview

This document outlines a **step-by-step implementation plan** for building a production-style **Threat Intelligence Aggregator** using:

* **MongoDB** (primary database)
* **Kafka / RabbitMQ** (message queue)
* **Redis** (cache + deduplication)
* **FastAPI** (backend)
* **React** (frontend)

---

# 🧱 Final Architecture

### Core Components

* **Ingestion Layer** → Python API collectors
* **Queue Layer** → Kafka / RabbitMQ
* **Processing Layer** → Python workers
* **Database**

  * MongoDB → IOC storage
  * InfluxDB (optional) → time-series
* **Cache** → Redis
* **Backend** → FastAPI
* **Frontend** → React
* **Monitoring** → Prometheus + Grafana

---

# ⚙️ PHASE 1 — Environment Setup

## Project Structure

```
threat-intel-platform/
├── ingestion/
├── processing/
├── api/
├── frontend/
├── infra/
└── shared/
```

## Setup (Mongo Example)

```yaml
mongodb:
  image: mongo:6
  ports:
    - "27017:27017"
  volumes:
    - mongo_data:/data/db
```

---

# 📥 PHASE 2 — Data Ingestion

## Step 1: Data Sources

* AbuseIPDB
* AlienVault OTX
* VirusTotal (optional)

## Step 2: Normalize Data

```json
{
  "type": "ip",
  "value": "1.2.3.4",
  "source": "abuseipdb",
  "confidence": 85,
  "timestamp": "...",
  "tags": ["botnet"]
}
```

## Step 3: Send to Queue

```python
producer.send("ioc-topic", data)
```

---

# 🗂️ PHASE 3 — MongoDB Data Model

## Collection: `iocs`

```json
{
  "_id": "sha256_hash",
  "type": "ip",
  "value": "1.2.3.4",

  "sources": [
    {
      "name": "abuseipdb",
      "confidence": 85,
      "first_seen": "2026-03-20",
      "last_seen": "2026-03-20"
    }
  ],

  "tags": ["botnet", "malware"],
  "global_confidence": 90,

  "first_seen": "2026-03-18",
  "last_seen": "2026-03-20",
  "decay_score": 0.87,

  "relationships": [
    {
      "type": "domain",
      "value": "malicious.com"
    }
  ]
}
```

---

# ⚡ PHASE 4 — Indexing Strategy

```python
db.iocs.create_index("value")
db.iocs.create_index("type")
db.iocs.create_index("global_confidence")
db.iocs.create_index("tags")
```

## TTL Index (Auto IOC Expiry)

```python
db.iocs.create_index(
    {"last_seen": 1},
    expireAfterSeconds=2592000
)
```

---

# 🔄 PHASE 5 — Processing & Deduplication

## Deduplication

```python
db.iocs.update_one(
    {"_id": hash},
    {"$setOnInsert": new_doc},
    upsert=True
)
```

## Update Existing IOC

```python
db.iocs.update_one(
    {"_id": hash},
    {
        "$set": {"last_seen": now},
        "$push": {"sources": source_data},
        "$addToSet": {"tags": {"$each": tags}}
    }
)
```

---

# 🧠 PHASE 6 — Correlation Engine

## Confidence Scoring

```
score = source_weight + recency + frequency
```

## IOC Aging (Decay)

```
new_score = old_score * e^(-λt)
```

---

# 🚨 PHASE 7 — Alerting System

## Alert Rule Example

* Confidence > 80
* Appears in multiple sources

## Query

```python
db.iocs.find({
  "global_confidence": {"$gt": 80}
})
```

## Real-Time Alerts

* WebSockets (FastAPI)
* Redis Pub/Sub

---

# 🌐 PHASE 8 — Backend API (FastAPI)

## Setup

```python
from motor.motor_asyncio import AsyncIOMotorClient

client = AsyncIOMotorClient("mongodb://mongodb:27017")
db = client.threatintel
```

## Endpoint Example

```python
@app.get("/iocs")
async def get_iocs():
    return await db.iocs.find().to_list(100)
```

---

# 🖥️ PHASE 9 — Frontend (React)

## Pages

* Dashboard
* IOC Explorer
* Alerts
* Analytics

## Visualizations

* Threat trends
* Geo-IP map
* IOC graph relationships

---

# 🔐 PHASE 10 — Security

## MongoDB Auth

```yaml
MONGO_INITDB_ROOT_USERNAME: admin
MONGO_INITDB_ROOT_PASSWORD: securepassword
```

## Add:

* JWT Authentication
* Rate limiting (Redis)
* Input validation

---

## Services

* MongoDB
* Redis
* Kafka/RabbitMQ
* Backend
* Frontend

---

# 📊 PHASE 12 — Monitoring

## Metrics (Prometheus)

* Ingestion rate
* Alert rate
* Processing latency

## Dashboard (Grafana)

* System health
* Threat trends

---

# 🧠 PHASE 13 — Advanced Features

* MITRE ATT&CK mapping
* Campaign clustering
* SIEM export (CEF format)
* Threat scoring dashboard

---

# 🗺️ FINAL BUILD ORDER

1. MongoDB schema + indexes
2. Basic ingestion
3. Add queue
4. Processing + dedup
5. Correlation engine
7. API
8. Alerting
9. Frontend
10. Security
11. Monitoring
12. Advanced features

---

# ⏱️ Timeline

| Week | Goal                  |
| ---- | --------------------- |
| 1    | Setup + ingestion     |
| 2    | Processing + DB       |
| 3    | API + alerts          |
| 4    | Frontend              |
| 5    | Security + monitoring |
| 6    | Advanced features     |

---

# 💼 Final Outcome

A **production-style Threat Intelligence Platform** with:

* Real-time ingestion
* IOC correlation
* Automated aging (TTL)
* Scalable architecture

Comparable to:

* Splunk (lite)
* MISP (lite)
* Elastic SIEM (lite)

---

# 🚀 Next Steps

You can now extend this by:

* Adding ML-based anomaly detection
* Integrating with real SIEM tools
* Deploying on AWS / GCP

---
