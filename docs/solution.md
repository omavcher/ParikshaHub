# ParikshaHub - Solution Document

## 1. Requirements

### Core Flows
- 

### System Rules (Invariants)
- 

## 2. Conflicts and Open Questions

| Topic | Conflict / Open Question | Decision |
|-------|--------------------------|----------|
| | | |

## 3. Architecture Diagram

```mermaid
flowchart LR
```

## 4. Services and Workers

### Services
| Service | Data Owned | Main Responsibilities |
|---------|------------|-----------------------|
| | | |

### Workers
| Worker | Queue | Main Responsibilities |
|--------|-------|-----------------------|
| | | |

## 5. Key Decisions

### Decision 1: Message Broker (RabbitMQ)
- **Decision:**
- **Reason:**
- **Trade-offs:**

### Decision 2: Database and ORM (PostgreSQL + Prisma)
- **Decision:**
- **Reason:**
- **Trade-offs:**

## 6. Scenario Coverage

| # | Scenario | Status | Automated Test | Scenario Runner | Notes |
|---|----------|--------|----------------|-----------------|-------|
| 1 | Duplicate or late payment callback | Pending | | | |
| 2 | Deterministic allocation for 9 lakh applicants | Pending | | | |
| 3 | Centre cancellation and seat reassignment | Pending | | | |
| 4 | Admit card generation with worker crash | Pending | | | |
| 5 | Photo update and priority admit card reissue | Pending | | | |
| 6 | Concurrent admit card status checks and downloads | Pending | | | |
| 7 | Resumable and duplicate scan hub uploads | Pending | | | |
| 8 | Unreadable sheets review queue | Pending | | | |
| 9 | Answer key objections and exact-once refund | Pending | | | |
| 10 | Revised answer key rescoring and mark breakdown | Pending | | | |
| 11 | Scoring worker crash during rescoring | Pending | | | |
| 12 | Scheduled result release and read-model uptime | Pending | | | |
| 13 | SMS drops and fallback notification without duplicates | Pending | | | |
| 14 | Post-result correction and department webhook retry | Pending | | | |
| 15 | Late offline attendance vs scanned sheet | Pending | | | |
| 16 | Corrupt sheet image handling without blocking queue | Pending | | | |
| 17 | Event version change running side by side | Pending | | | |
| 18 | Rebuilding merit list from system history | Pending | | | |

## 7. Known Bugs and Limitations

- 

## 8. AI Usage and Verification

- **Where AI was used:**
- **How it was checked:**
