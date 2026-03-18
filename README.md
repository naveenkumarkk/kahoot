# 🎮 Mini-Kahoot: Real-Time Quiz Platform

A production-grade, real-time multiplayer quiz platform inspired by platforms like Kahoot.
This system is designed to handle **low-latency interactions**, **high concurrency**, and **real-time analytics** using Redis as the core infrastructure.

---

## 🚀 Overview

Mini-Kahoot allows users to:

* Join live quiz sessions using a room code
* Receive questions in real-time
* Submit answers with minimal latency
* View live leaderboards
* Track quiz analytics (participation, accuracy, speed)

The system is built with a **distributed architecture mindset**, focusing on scalability, performance, and reliability.

---

## 🧠 Architecture

```
Clients (Web / Mobile)
        ↓
FastAPI (API Layer)
        ↓
Redis (Core Engine)
   ├── Strings (Sessions + TTL)
   ├── Hashes (Quiz & Player State)
   ├── Lists (Event Queue)
   ├── Sorted Sets (Leaderboards)
   ├── Sets (Room/Player Tracking)
   ├── Pub/Sub (Real-time updates)
   └── Streams (Event logs)
        ↓
Workers (Async Processing)
        ↓
Optional DB (PostgreSQL)
```

---

## 🧩 Features

### 1. 👤 User Sessions

* Session tokens stored in Redis with expiration
* Ensures automatic cleanup of inactive users

### 2. 🧪 Quiz Engine

* Real-time question delivery
* Per-player progress tracking

### 3. ⚡ Event Queue

* Answer submissions are queued and processed asynchronously
* Ensures scalability and fault tolerance

### 4. 🏆 Leaderboard

* Real-time ranking using Redis Sorted Sets
* Supports top-N queries efficiently

### 5. 📡 Real-Time Updates

* Uses Pub/Sub or Streams for broadcasting:

  * New questions
  * Score updates
  * Quiz completion

### 6. 🚫 Rate Limiting

* Prevents spam submissions using Redis counters + TTL

### 7. 📊 Analytics

* Tracks:

  * Answer counts
  * Fastest responses
  * Participation metrics

### 8. 🔒 Atomic Operations

* Uses Redis transactions (MULTI/EXEC) or Lua scripts
* Ensures consistency for score + leaderboard updates

### 9. 🧾 Event Logging

* Uses Redis Streams for replay/debugging

### 10. 💾 Persistence

* Snapshot (RDB-like) and append-only logging (AOF-like)

---

## 🛠️ Tech Stack

* **Backend:** FastAPI (Python)
* **Cache & Core Engine:** Redis
* **Worker System:** Python (async / multiprocessing)
* **Database (optional):** PostgreSQL
* **Containerization:** Docker
* **Orchestration:** Kubernetes (optional)
* **Monitoring:** Prometheus + Grafana

---

## 📂 Project Structure

```

mini-kahoot/
│
├── api/                # FastAPI application
│   ├── routes/
│   ├── schemas/
│   └── main.py
│
├── workers/            # Background workers
│   └── worker.py
│
├── redis_client/       # Redis connection & helpers
│
├── analytics/          # Aggregation logic
│
├── db/                 # Database integration (optional)
│
├── tests/              # Unit & integration tests
│
├── docker/             # Docker configuration
│
├── k8s/                # Kubernetes manifests
│
└── README.md
```

---

## 🧪 Development Roadmap

| Phase | Description                     |
| ----- | ------------------------------- |
| 1     | Session management & quiz rooms |
| 2     | Quiz state & player tracking    |
| 3     | Event queue & worker processing |
| 4     | Leaderboard system              |
| 5     | Real-time updates (Pub/Sub)     |
| 6     | Rate limiting                   |
| 7     | Analytics aggregation           |
| 8     | Transactions & atomic updates   |
| 9     | Event streaming (Streams)       |
| 10    | Persistence                     |
| 11    | Testing & load simulation       |
| 12    | Deployment & scaling            |

---

## ⚡ Redis Usage Summary

| Use Case          | Redis Feature   |
| ----------------- | --------------- |
| Sessions          | Strings + TTL   |
| Quiz State        | Hashes          |
| Event Queue       | Lists           |
| Leaderboard       | Sorted Sets     |
| Player Tracking   | Sets            |
| Rate Limiting     | INCR + TTL      |
| Real-time Updates | Pub/Sub         |
| Event Logging     | Streams         |
| Atomic Updates    | MULTI/EXEC, Lua |
| Persistence       | RDB / AOF       |

---

## 🧪 Testing Strategy

* **Unit Tests:** Validate individual services and Redis logic
* **Integration Tests:** API + Redis interaction
* **Load Tests:** Simulate thousands of concurrent users
* Tools: pytest, k6

---

## 🚀 Deployment

### Local Development

```bash
docker-compose up --build
```

### Production

* Deploy API and workers using Kubernetes
* Use Redis Cluster for scalability
* Configure load balancer (NGINX / Cloud LB)
* Enable monitoring (Prometheus + Grafana)

---

## 📈 Scalability Considerations

* Horizontal scaling of API servers
* Worker scaling for async processing
* Redis clustering for high throughput
* Event-driven architecture for decoupling

---

## ⚠️ Challenges & Learnings

* Handling race conditions in real-time scoring
* Designing efficient Redis key structures
* Managing high-throughput event queues
* Ensuring consistency in distributed systems

---

## 📌 Future Improvements

* WebSocket-based real-time UI
* Sharded Redis cluster
* Advanced analytics dashboard
* AI-based quiz recommendations

---

## 🤝 Contribution

Contributions are welcome! Please open an issue or submit a PR.

---

## 📜 License

Apache License
