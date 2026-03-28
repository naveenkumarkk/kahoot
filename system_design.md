# System Design

## Overview
QuizRush is a Kahoot-like real-time quiz platform where a host runs a quiz session and players join using a room code. Questions are pushed live, answers are submitted live, scores are computed safely, and the leaderboard updates in near real time.

The goal of this design is to separate responsibilities clearly so the system is easier to scale, debug, and extend.

---

## High-Level Architecture

```text
             +----------------------+
             |   Frontend / Client  |
             | Host UI / Player UI  |
             +----------+-----------+
                        |
                        |
         +--------------+--------------+
         |                             |
         v                             v
+-------------------+         +----------------------+
|    API Service    |         |   Real-Time Layer    |
| HTTP / REST       |         | WebSocket Service    |
+---------+---------+         +----------+-----------+
          |                              |
          +--------------+---------------+
                         |
                         v
                 +---------------+
                 |     Redis     |
                 | state / queue |
                 | pubsub/cache  |
                 +------+--------+
                        |
                        v
                +---------------+
                |    Worker     |
                | scoring/jobs  |
                +------+--------+
                       |
              +--------+---------+
              |                  |
              v                  v
     +----------------+   +----------------------+
     | PostgreSQL     |   | Monitoring / Logging |
     | persistent db  |   | metrics / logs       |
     +----------------+   +----------------------+