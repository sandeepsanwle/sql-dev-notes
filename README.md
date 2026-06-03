<div align="center">

# 🗄️ sql-dev-notes

### The Ultimate SQL & Database Learning + Interview Preparation Resource

**From absolute beginner to senior database engineer — one repository, zero other notes needed.**

![SQL](https://img.shields.io/badge/SQL-Expert-blue?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Track-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Track-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Track-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

![Maintained](https://img.shields.io/badge/Maintained-yes-brightgreen?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)
![License MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Advanced-orange?style=flat-square)
![Topics](https://img.shields.io/badge/Topics-100%2B-informational?style=flat-square)

</div>

---

## 📌 Introduction

**sql-dev-notes** is a complete, structured, and beginner-friendly knowledge base for learning **SQL and databases** — built the way a senior database architect would teach it.

It covers everything from `SELECT * FROM users;` to **sharding, replication, query execution plans, and distributed database system design**. Every topic is written in plain language first, then deepened with interview-grade detail, real-world use cases, common mistakes, and advanced notes.

Whether you are:

- 🎓 A **student** learning databases for the first time,
- 💼 A **developer** preparing for SQL-heavy interviews,
- 🏗️ A **backend engineer** designing scalable schemas, or
- 📈 A **data professional** optimizing slow queries,

...this repository is designed to be your **single source of truth**.

---

## ❓ Why SQL Is Important

> Data is the backbone of every application. SQL is the language you use to talk to that data.

| Reason | Why It Matters |
|--------|----------------|
| 🌍 **Universal** | SQL powers MySQL, PostgreSQL, SQL Server, Oracle, SQLite, and more. Learn once, use everywhere. |
| 💼 **In-demand skill** | Nearly every backend, data, analytics, and DevOps role expects SQL fluency. |
| ⚡ **Performance** | Knowing indexes, joins, and execution plans is the difference between a 10ms and a 10s query. |
| 🧠 **Foundational** | Understanding relational theory makes you better at API design, caching, and system design. |
| 🔒 **Reliability** | Transactions and ACID guarantees protect money, orders, and user trust. |
| 📊 **Decades of relevance** | SQL is 50+ years old and still the #1 data language. It is not going away. |

---

## 📑 Table of Contents

1. [Introduction](#-introduction)
2. [Why SQL Is Important](#-why-sql-is-important)
3. [Database Roadmap](#-database-roadmap)
4. [Recommended Learning Sequence](#-recommended-learning-sequence)
5. [Folder Structure](#-folder-structure)
6. [Beginner → Advanced Roadmap](#-beginner--advanced-roadmap)
7. [Database Career Paths](#-database-career-paths)
8. [Topic Format Standard](#-topic-format-standard)
9. [Progress Tracking Checklist](#-progress-tracking-checklist)
10. [How to Use This Repo](#-how-to-use-this-repo)
11. [Contribution Guide](#-contribution-guide)
12. [License](#-license)

---

## 🗺️ Database Roadmap

```mermaid
graph TD
    A[Start: What is Data?] --> B[SQL Basics]
    B --> C[Intermediate SQL: Joins, Subqueries, CTEs, Window Functions]
    C --> D[Database Design & Normalization]
    D --> E[Indexing & Query Optimization]
    E --> F[Transactions, Locking & Concurrency]
    F --> G[Advanced: Partitioning, Sharding, Replication]
    G --> H[Database System Design]
    H --> I{Specialize}
    I --> J[MySQL Track]
    I --> K[PostgreSQL Track]
    I --> L[MongoDB / NoSQL Track]
    J --> M[Interview Preparation]
    K --> M
    L --> M
    M --> N[Senior DB Engineer 🚀]
```

---

## 🎯 Recommended Learning Sequence

Follow this order for the smoothest learning curve:

| Step | Folder | What You Learn | Level |
|------|--------|----------------|-------|
| 1 | [`sql-basics/`](./sql-basics) | SELECT, INSERT, WHERE, GROUP BY, keys, constraints | 🟢 Beginner |
| 2 | [`joins-and-subqueries/`](./joins-and-subqueries) | All joins, subqueries, correlated queries | 🟢 Beginner → 🟡 Intermediate |
| 3 | [`sql-intermediate/`](./sql-intermediate) | Views, CTEs, window functions, CASE, set operators | 🟡 Intermediate |
| 4 | [`normalization/`](./normalization) | 1NF → BCNF, denormalization | 🟡 Intermediate |
| 5 | [`database-design/`](./database-design) | ER diagrams, relationships, schema & data modeling | 🟡 Intermediate |
| 6 | [`indexing/`](./indexing) | B-Tree, hash, composite, covering indexes | 🟡 Intermediate → 🔴 Advanced |
| 7 | [`query-optimization/`](./query-optimization) | Execution plans, avoiding scans, refactoring | 🔴 Advanced |
| 8 | [`transactions-and-locking/`](./transactions-and-locking) | ACID, isolation levels, deadlocks | 🔴 Advanced |
| 9 | [`stored-procedures-and-functions/`](./stored-procedures-and-functions) | Procedures, functions | 🟡 Intermediate |
| 10 | [`triggers-and-events/`](./triggers-and-events) | Triggers, scheduled events | 🟡 Intermediate |
| 11 | [`sql-advanced/`](./sql-advanced) | Partitioning, sharding, replication, security, scaling | 🔴 Advanced |
| 12 | [`system-design/`](./system-design) | Database system design for interviews | 🔴 Advanced |
| 13 | Pick a track | [`mysql/`](./mysql) · [`postgresql/`](./postgresql) · [`mongodb/`](./mongodb) | 🔴 Advanced |
| 14 | [`real-world-projects/`](./real-world-projects) | Build real schemas end-to-end | 🟡🔴 All |
| 15 | [`interview-preparation/`](./interview-preparation) | Q&A across all topics | 🟡🔴 All |
| ⚡ | [`cheat-sheets/`](./cheat-sheets) | Quick revision before interviews | All |

---

## 📂 Folder Structure

```text
sql-dev-notes/
│
├── README.md                          # You are here
├── CONTRIBUTING.md                    # How to contribute
├── LICENSE                            # MIT License
├── LEARNING-CHECKLIST.md              # Track your progress
│
├── sql-basics/                        # SQL fundamentals
├── sql-intermediate/                  # Joins, CTEs, window functions, views
├── sql-advanced/                      # Sharding, replication, scaling, security
├── database-design/                   # ER diagrams, relationships, modeling
├── query-optimization/                # Execution plans, tuning techniques
├── transactions-and-locking/          # ACID, isolation, deadlocks
├── indexing/                          # B-Tree, hash, composite, covering
├── normalization/                     # 1NF → BCNF, denormalization
├── joins-and-subqueries/              # Every join type + subqueries
├── stored-procedures-and-functions/   # Procedures & functions
├── triggers-and-events/               # Triggers & scheduled events
├── interview-preparation/             # SQL, MySQL, PG, Mongo, system design Q&A
├── system-design/                     # Database system design concepts
├── cheat-sheets/                      # Quick revision references
├── real-world-projects/               # E-commerce, banking, hospital, etc.
├── assets/                            # Diagrams & images
│
├── mysql/                             # Dedicated MySQL roadmap
├── postgresql/                        # Dedicated PostgreSQL roadmap
└── mongodb/                           # Dedicated MongoDB / NoSQL roadmap
```

---

## 📈 Beginner → Advanced Roadmap

```mermaid
flowchart LR
    subgraph Beginner["🟢 Beginner"]
        B1[SQL Syntax]
        B2[CRUD Operations]
        B3[Filtering & Sorting]
        B4[Keys & Constraints]
    end
    subgraph Intermediate["🟡 Intermediate"]
        I1[Joins]
        I2[Subqueries & CTEs]
        I3[Aggregation & Grouping]
        I4[Window Functions]
        I5[Normalization]
        I6[Schema Design]
    end
    subgraph Advanced["🔴 Advanced"]
        A1[Indexing]
        A2[Query Optimization]
        A3[Transactions & Locking]
        A4[Partitioning & Sharding]
        A5[Replication & Scaling]
        A6[System Design]
    end
    Beginner --> Intermediate --> Advanced
```

**Milestones**

- ✅ **Week 1–2:** Comfortable writing SELECT/INSERT/UPDATE/DELETE with filtering, sorting, grouping.
- ✅ **Week 3–4:** Master all joins, subqueries, and aggregation. Build your first schema.
- ✅ **Week 5–6:** Understand normalization, indexing, and how to read an execution plan.
- ✅ **Week 7–8:** Transactions, isolation levels, locking, deadlocks.
- ✅ **Week 9–10:** Pick a database (MySQL/PostgreSQL/MongoDB) and go deep.
- ✅ **Week 11–12:** System design + full interview preparation + projects.

---

## 💼 Database Career Paths

```mermaid
graph LR
    SQL[Strong SQL Foundation] --> BE[Backend Engineer]
    SQL --> DBA[Database Administrator]
    SQL --> DE[Data Engineer]
    SQL --> DA[Data Analyst]
    SQL --> DS[Data Scientist]
    SQL --> ARCH[Database / Solutions Architect]
    SQL --> SRE[Site Reliability Engineer]
```

| Role | What They Do | Key Topics From This Repo |
|------|--------------|---------------------------|
| **Data Analyst** | Query data, build reports | Basics, Joins, Aggregation, Window Functions |
| **Backend Engineer** | Build APIs, manage schemas | Design, Indexing, Transactions, Optimization |
| **Data Engineer** | Build pipelines & warehouses | Partitioning, Star/Snowflake schema, Optimization |
| **Database Administrator (DBA)** | Operate & tune databases | Replication, Backup, Security, Performance Tuning |
| **Database Architect** | Design data systems at scale | System Design, Sharding, Replication, Scaling |

---

## 🧩 Topic Format Standard

Every topic file in this repository follows the **exact same 10-section structure** so learning stays consistent and predictable:

```text
# Topic Name
## Difficulty Level
## 1. Basic Definition        → interview-style definition
## 2. Simple Explanation      → plain, beginner-friendly words
## 3. Why It Is Used          → real-world purpose
## 4. Key Points              → rules, behavior, interview concepts
## 5. Syntax                  → proper syntax breakdown
## 6. Example                 → practical example
## 7. Real World Use Case     → industry usage
## 8. Interview Questions     → 5 Q&A
## 9. Common Mistakes         → beginner pitfalls + fixes
## 10. Advanced Notes         → deep concepts for experts
```

See the [template](./TOPIC-TEMPLATE.md) used to write every note.

---

## ✅ Progress Tracking Checklist

Track your journey in [`LEARNING-CHECKLIST.md`](./LEARNING-CHECKLIST.md). Quick view:

- [ ] **SQL Basics** — CRUD, filtering, grouping, keys, constraints
- [ ] **Joins & Subqueries** — all join types, correlated subqueries
- [ ] **Intermediate SQL** — CTEs, window functions, views, set operators
- [ ] **Normalization** — 1NF → BCNF + denormalization
- [ ] **Database Design** — ER diagrams, relationships, schema modeling
- [ ] **Indexing** — B-Tree, hash, composite, covering indexes
- [ ] **Query Optimization** — execution plans, refactoring, avoiding scans
- [ ] **Transactions & Locking** — ACID, isolation levels, deadlocks
- [ ] **Stored Procedures, Functions, Triggers**
- [ ] **Advanced SQL** — partitioning, sharding, replication, scaling, security
- [ ] **System Design** — database system design
- [ ] **MySQL Track**
- [ ] **PostgreSQL Track**
- [ ] **MongoDB Track**
- [ ] **Real-World Projects** — at least 2 built end-to-end
- [ ] **Interview Preparation** — completed all Q&A files

---

## 🚀 How to Use This Repo

1. **Clone it:**
   ```bash
   git clone https://github.com/<your-username>/sql-dev-notes.git
   cd sql-dev-notes
   ```
2. **Follow the [learning sequence](#-recommended-learning-sequence)** top-to-bottom.
3. **Practice as you read** — run every example in a real database.
4. **Tick off the [checklist](./LEARNING-CHECKLIST.md)** as you finish each section.
5. **Before interviews**, revise with [`cheat-sheets/`](./cheat-sheets) and [`interview-preparation/`](./interview-preparation).
6. **Build at least 2 projects** from [`real-world-projects/`](./real-world-projects).

> 💡 **Tip:** Use a free playground like [DB Fiddle](https://www.db-fiddle.com/), [SQLite Online](https://sqliteonline.com/), or a local Docker container to run every query you read.

---

## 🤝 Contribution Guide

Contributions are warmly welcome! See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for full details.

**Quick version:**

1. Fork the repo and create a branch: `git checkout -b add/topic-name`
2. Follow the [Topic Format Standard](#-topic-format-standard) for any new note.
3. Use clean Markdown, Mermaid diagrams, and proper SQL code blocks.
4. Keep explanations beginner-friendly first, advanced detail second.
5. Open a Pull Request with a clear description.

---

## 📜 License

This project is licensed under the **MIT License** — see [`LICENSE`](./LICENSE).

---

<div align="center">

### ⭐ If this repo helps you, give it a star and share it!

**Happy querying — may your indexes always be used and your scans always be sequential by choice. 🚀**

</div>
