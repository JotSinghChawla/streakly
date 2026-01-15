# Streakly

**Break the pattern. Build consistency.**

Streakly is a modern habit consistency platform designed to help people escape unhealthy patterns and build momentum through meaningful streaks, insights, and system-driven design.

This project is built with a strong focus on **correctness, scalability, and real-world engineering trade-offs**, not just UI checklists.

---

## 🚀 Why Streakly?

Most habit trackers focus on *tracking*.  
Streakly focuses on **patterns** — how they form, how they break, and how consistency is sustained over time.

The goal is not perfection.  
The goal is **momentum**.

---

## 🧠 Core Ideas

- Habits are patterns, not events  
- Streaks should be **earned**, not inflated  
- Systems > motivation  
- Insights matter more than reminders  

---

## ✨ Key Features (Planned & In Progress)

### Habit Management
- Create flexible habits (daily, weekly, custom frequency)
- Timezone-aware tracking
- Backfilling with constraints to prevent abuse

### Streak Engine
- Accurate current & longest streak calculation
- Grace days support
- Rebuildable streaks via background jobs

### Analytics & Insights
- Weekly / monthly completion trends
- Drop-off detection
- Habit performance comparison

### Background Processing
- Daily jobs for habit state generation
- Idempotent streak recalculation
- Async notifications & reminders

### API-First Design
- Versioned REST APIs
- Clean separation of concerns
- Ready for mobile or third-party clients

---

## 🏗️ Architecture Overview

Streakly is designed as a **backend-first system** with scalability in mind.

- Stateless APIs
- Immutable habit completion records
- Derived data (streaks, stats) rebuilt asynchronously
- Clear domain boundaries

Planned scaling considerations include caching, read optimization, and background recomputation.

---

## 🛠 Tech Stack

**Backend**
- Ruby on Rails
- PostgreSQL
- Sidekiq + Redis

**Frontend**
- React

**Infra**
- Docker
- Cloud deployment (Render / Fly.io)
- AWS-compatible architecture

---

## 📐 Engineering Focus Areas

This project intentionally explores:
- Data consistency vs performance trade-offs
- Timezone correctness
- Background job reliability
- Idempotent APIs
- Scalable analytics queries

---

## 📍 Status

🟡 Active development  
🧪 Used daily by the creator  
🚧 Features evolving rapidly

---

## 🔮 Roadmap (High-Level)

- Streak insights & anomaly detection  
- Smart reminders based on behaviour  
- Caching & performance optimizations  
- Mobile-ready API improvements  

---

## 🧑‍💻 Author

Built and maintained by a backend-focused software engineer with experience in production systems, microservices, and Rails-based architectures.

---

## 📄 Note

This is an independent project and is not affiliated with other products that may share a similar name.
