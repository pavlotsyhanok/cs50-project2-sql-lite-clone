# Computer Science Project — SQLite Clone

A compact, educational database engine inspired by SQLite, implemented in C. This project demonstrates core database concepts including page-based storage, B+ trees, SQL parsing, and transaction durability. Designed for learning systems programming and as a reference for course evaluation.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Build & Run](#build--run)
- [Usage Example](#usage-example)
- [Progress Tracker](#progress-tracker)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Design Notes & References](#design-notes--references)
- [License](#license)
- [Contact](#contact)

## Features

- Page-based file storage (fixed-size pages)
- B+ tree index for tables (split/merge, search)
- Simple SQL parser (tokenizer, AST, planner)
- Persistent file format & basic WAL durability
- Row serialization/deserialization
- Command-line REPL
- Supported SQL: `CREATE TABLE`, `INSERT`, `SELECT` (subset)

## Progress Tracker

**Overall progress:** 45%

### Core Tasks

- [ ] Project scaffold & README
- [ ] Pager: DB file, fixed-size pages
- [ ] Row encoding/decoding
- [ ] B+ tree leaf inserts & search
- [ ] CLI / REPL
- [ ] Internal schema management (multi-table)
- [ ] Non-leaf B+ tree splits/propagation
- [ ] DELETE/UPDATE support
- [ ] SQL parser for expressions/WHERE
- [ ] Transaction WAL & recovery
- [ ] Concurrency / basic locking
- [ ] Unit & integration tests
- [ ] Documentation & format spec

### Milestones

- **Milestone 1:** Persistence & REPL _(Complete)_
- **Milestone 2:** Inserts & single-table queries _(In progress)_
- **Milestone 3:** Transactions & recovery _(Planned)_
- **Milestone 4:** Query planner & indices _(Planned)_

**Progress measurement:**

- Unit tests passing/module: +3%
- Integration tests passing: +10%
- Peer review & docs: +2%
- Performance comparison: +5%

## Roadmap

- ACID transaction isolation levels
- Query optimizer (index selection vs table scan)
- Variable-length records & overflow pages
- Secondary indexes & VACUUM
- Throughput/latency comparison with SQLite
