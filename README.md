# 🎮 QuizRush: Real-Time Quiz Platform

A production-grade, real-time multiplayer quiz platform inspired by Kahoot.

QuizRush is built to handle low-latency interactions, high concurrency, and live leaderboard updates while using Redis as a core infrastructure component. The goal is not just to build a demo that works once, but a system that behaves like a real backend under load.

---

## 🚀 Overview

QuizRush allows users to:

- Join live quiz sessions using a room code
- Receive questions in real time
- Submit answers with minimal latency
- View live leaderboard updates
- Track quiz analytics such as participation, accuracy, and response speed

The system is designed with a distributed systems mindset, focusing on scalability, performance, reliability, and observability.

---

## 📌 Project Brief

### Project Name

**QuizRush**  
*A production-grade Kahoot-like real-time quiz platform*

### Problem Statement

Many quiz platforms work well for casual small-scale use, but building one properly as a real-time distributed system is a different challenge. A host needs to run a live quiz, players need to join instantly using a room code, questions and timers must stay synchronized, scores must be calculated correctly, and leaderboards must update live without glitches or duplicate scoring.

This project solves the problem of designing and building a reliable, scalable, real-time quiz platform that behaves like a production system, not just a demo.

### What the Product Is

QuizRush is a real-time multiplayer quiz platform where one host runs a quiz session and many players join using a room code. The host controls the flow of the game. Questions are shown live to all players, answers are collected in real time, scores are calculated automatically, and the leaderboard updates after each round.

The system is meant to simulate real backend and infrastructure challenges such as concurrency, state synchronization, live communication, fairness, scaling, observability, and deployment.

### Who Uses It

#### Host
The host creates and starts a quiz session, controls question flow, and views overall results.

#### Players
Players join a live room using a code, answer questions within a time limit, and see their score and leaderboard position update live.

### Target Users

- **Primary users:** hosts running live quizzes and players participating in them
- **Secondary user:** the builder, using this project to learn system design, backend architecture, real-time systems, scalability, and production practices

### Success Criteria

The project is considered successful if it:

- Supports **500+ concurrent players in one room**
- Allows players to join quickly using a room code
- Delivers questions live to all connected players
- Updates the leaderboard in near real time
- Ensures scoring is correct and **duplicate scoring does not happen**
- Prevents one player from submitting multiple valid answers for the same question
- Keeps room state consistent during gameplay
- Is deployable using **Docker**
- Provides basic logging and monitoring for debugging and visibility
- Has a clean enough architecture to extend later

---

## 🧠 What “Production-Grade” Means Here

For this project, “production-grade” does **not** mean matching the full scale of Kahoot. It means building with engineering discipline instead of hackathon shortcuts.

That includes:

- Clear requirements before coding
- Modular architecture
- Reliable real-time communication
- Correct scoring with no duplicate answer processing
- Support for concurrency and scale
- Proper error handling
- Logging and monitoring
- Containerized deployment with Docker
- Testable services and APIs
- Graceful failure and recovery where possible

In simple terms: not just “it works on my laptop,” but “it works predictably, can be tested, deployed, monitored, and scaled.”

---

## 🧠 Architecture

```text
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
````

---

## 🧩 Core Features

### 1. User Sessions

- Session tokens stored in Redis with expiration
- Automatic cleanup of inactive users

### 2. Quiz Engine

- Real-time question delivery
- Per-player progress tracking
- Reliable room and session state handling

### 3. Event Queue

- Answer submissions queued and processed asynchronously
- Better scalability and fault tolerance

### 4. Leaderboard

- Real-time ranking using Redis Sorted Sets
- Efficient top-N queries

### 5. Real-Time Updates

- Pub/Sub or Streams used for broadcasting:

  - New questions
  - Score updates
  - Quiz completion events

### 6. Rate Limiting

- Prevents spam submissions using Redis counters and TTL

### 7. Analytics

Tracks:

- Answer counts
- Fastest responses
- Participation metrics
- Accuracy and score trends

### 8. Atomic Operations

- Redis transactions (`MULTI/EXEC`) or Lua scripts
- Ensures consistency for scoring and leaderboard updates

### 9. Event Logging

- Redis Streams used for replay, debugging, and auditability

### 10. Persistence

- Snapshot-style persistence (RDB-like)
- Append-only logging (AOF-like)

---

## ✅ Functional Requirements

This section defines **what the system should do**, not how it should be implemented.

### FR-1: Host can create a quiz

- The system shall allow a host to create a quiz.
- A quiz shall contain one or more questions.
- Each question shall include question text, answer options, and the correct answer.
- The system shall store the quiz so it can be used in a live session.

### FR-2: Player can join a quiz using a code

- The system shall allow a player to join an active quiz session using a room code.
- The room code shall identify one live quiz session.
- The system shall reject invalid or expired room codes.
- The system shall confirm successful join before the player enters the session.

### FR-3: Host can start a quiz

- The system shall allow the host to start a quiz session.
- Once started, the session shall move from waiting state to active state.
- Players in the room shall be notified that the quiz has started.

### FR-4: Players receive questions live

- The system shall deliver each question to all connected players in the active session.
- Players in the same room shall receive the same question for the same round.
- The system shall include the answer time limit with each question.

### FR-5: Player can submit one answer per question

- The system shall allow each player to submit one answer for the current question.
- The system shall accept only one valid submission per player per question.
- The system shall reject duplicate submissions for the same question.
- The system shall reject answers submitted after the time limit expires.

### FR-6: System scores answers

- The system shall evaluate each submitted answer against the correct answer.
- The system shall assign points based on quiz scoring rules.
- Each valid answer shall be scored only once.
- Scoring results shall be stored for each player and each question.

### FR-7: Leaderboard updates after every question

- The system shall calculate updated player rankings after each question ends.
- The system shall broadcast the updated leaderboard to the host and all connected players.
- The leaderboard shall reflect the latest valid scores.

### FR-8: Quiz ends and final results are shown

- The system shall end the quiz after the final question is completed.
- The system shall calculate final rankings.
- The system shall display final results to the host and players.
- Final results shall include at least total score and player rank.

---

## ✨ Optional Features

### OF-1: Reconnect support

- Disconnected players may reconnect to an active quiz session
- A reconnected player may resume with the same identity if the session is still active

### OF-2: Rate limiting

- The system may limit repeated join attempts, answer submissions, or other abusive actions
- Suspicious client behavior may be blocked or throttled

### OF-3: Analytics dashboard

- The system may provide host analytics such as player count, answer distribution, question difficulty, and average score

### OF-4: Answer history

- The system may store and display a player’s submitted answers and outcomes for previous questions

### OF-5: Event replay

- The system may store quiz events so completed sessions can be replayed later for debugging, analytics, or review

---

## 📏 Non-Functional Requirements

### 1. Performance

- Player join should complete within 2 seconds under normal load
- Question broadcast should reach connected players within 1 second
- Leaderboard updates should be visible within 2 seconds after a question ends
- Answer submission should respond within 500 ms under normal conditions

### 2. Scalability

- The system should support 500+ concurrent players in one room
- The system should support multiple active quiz rooms simultaneously
- The backend should be horizontally scalable

### 3. Reliability

- A player answer must be scored at most once
- Duplicate submissions for the same question must not affect scoring
- Quiz state must remain consistent during gameplay

### 4. Availability

- The platform should remain usable during active quiz sessions
- Stateless backend instances should be restartable without losing overall availability

### 5. Consistency

- All players in the same room should see the same current question
- Leaderboards must reflect only valid scored answers
- Final results must match stored scoring data

### 6. Security

- Host actions must require authentication
- Input validation must be applied to all APIs
- Abuse protection and rate limiting should exist for key endpoints

### 7. Observability

- The system should generate structured logs
- The system should expose metrics for rooms, players, submissions, and errors
- Failures should be traceable for debugging

### 8. Maintainability

- The codebase should be modular and testable
- Core business logic should be separated from transport and infrastructure layers

### 9. Deployability

- The system should be containerized using Docker
- Local development and deployment should be reproducible

### 10. Usability

- Joining a room should be simple and fast
- Players should receive clear feedback when answers are submitted
- Hosts should clearly see quiz progress and final results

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
| Real-Time Updates | Pub/Sub         |
| Event Logging     | Streams         |
| Atomic Updates    | MULTI/EXEC, Lua |
| Persistence       | RDB / AOF       |

---

## 🛠️ Tech Stack

- **Backend:** FastAPI (Python)
- **Core Engine / Cache:** Redis
- **Worker System:** Python (async / multiprocessing)
- **Database (optional):** PostgreSQL
- **Containerization:** Docker
- **Orchestration (optional):** Kubernetes
- **Monitoring:** Prometheus + Grafana

---

## 📂 Project Structure

```text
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
├── redis_client/       # Redis connection and helpers
│
├── analytics/          # Aggregation logic
│
├── db/                 # Database integration (optional)
│
├── tests/              # Unit and integration tests
│
├── docker/             # Docker configuration
│
├── k8s/                # Kubernetes manifests
│
└── README.md
```

---

## 🧪 Development Roadmap

| Phase | Description                       |
| ----- | --------------------------------- |
| 1     | Session management and quiz rooms |
| 2     | Quiz state and player tracking    |
| 3     | Event queue and worker processing |
| 4     | Leaderboard system                |
| 5     | Real-time updates                 |
| 6     | Rate limiting                     |
| 7     | Analytics aggregation             |
| 8     | Transactions and atomic updates   |
| 9     | Event streaming                   |
| 10    | Persistence                       |
| 11    | Testing and load simulation       |
| 12    | Deployment and scaling            |

---

## 🧪 Testing Strategy

- **Unit Tests:** validate individual services and Redis logic
- **Integration Tests:** verify API and Redis interaction
- **Load Tests:** simulate hundreds or thousands of concurrent users

**Tools:** `pytest`, `k6`

---

## 🚀 Deployment

### Local Development

```bash
docker-compose up --build
```

### Production

- Deploy API and workers using Kubernetes
- Use Redis Cluster for scalability
- Configure a load balancer such as NGINX or a cloud load balancer
- Enable monitoring with Prometheus and Grafana

---

## 📈 Scalability Considerations

- Horizontal scaling of API servers
- Worker scaling for asynchronous processing
- Redis clustering for high throughput
- Event-driven architecture for decoupling

---

## ⚠️ Challenges and Learnings

- Handling race conditions in real-time scoring
- Designing efficient Redis key structures
- Managing high-throughput event queues
- Ensuring consistency in a distributed system

---

## 📌 Future Improvements

- WebSocket-based real-time UI
- Sharded Redis cluster
- Advanced analytics dashboard
- AI-based quiz recommendations

---

## 🤝 Contribution

Contributions are welcome. Please open an issue or submit a pull request.

---

## 📜 License

Apache License
