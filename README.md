# Data Architect / Data Modeler Playbook

A practical guide to reviewing and fixing data models, including AI-generated ones, for hospitality, construction and wholesale distribution.

> An AI-generated model can *look* right. The architect's job is to prove it behaves like the real business.

## Contents

1. [The flow](#1-the-flow)
2. [Interview preparation](#2-interview-preparation)
3. [Working method](#3-working-method)
4. [Review checklist](#4-review-checklist)
5. [Worked example: hotel booking](#5-worked-example-hotel-booking)
6. [Tests that prove the model](#6-tests-that-prove-the-model)
7. [Deliverables](#7-deliverables)
8. [Connecting Claude to PostgreSQL and Oracle](#8-connecting-claude-to-postgresql-and-oracle)
9. [Roadmap](#9-roadmap)

## 1. The flow

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    A[Interview] --> B[Understand the business]
    B --> C[Review the model]
    C --> D[Fix and approve]
    D --> E[Generate data and test]
    E --> F[Standards and reuse]
    F --> C
```

## 2. Interview preparation

| Question | Core of a good answer |
|---|---|
| How do you review an AI-generated model? | Business process, then grain, keys, relationships, rules, then data tests. |
| 3NF or dimensional? | 3NF for operational systems, star schema for analytics. |
| How do you handle history? | Slowly changing dimensions, effective dates, price stored on the order line. |
| How do you know synthetic data is realistic? | Integrity, distributions, event order and financial totals all pass. |

Questions to ask the interviewer:

- What does a finished model look like: ER diagram, DDL or generator rules?
- Which database and tools do developers use?
- Who confirms industry rules when reviewers disagree?

## 3. Working method

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    A[Write the business process] --> B[State the grain of each table]
    B --> C[Review with the checklist]
    C --> D[Log findings]
    D --> E[Fix logical model and DDL]
    E --> F[Load data and run tests]
    F --> G{All tests pass?}
    G -->|No| D
    G -->|Yes| H[Sign off and record patterns]
```

- **Grain:** describe one row of each table in a single sentence. If you can't, the table needs rework.
- **Findings log:** ID, table, issue, business impact, fix, severity.

## 4. Review checklist

| Area | Check |
|---|---|
| Entities | Is any business event or document missing? |
| Attributes | Right type, one fact per column, derived values only with a reason |
| Keys | Primary key plus a unique business key |
| Relationships | Every foreign key declared, many-to-many resolved |
| Cardinality | Optional or mandatory, one or many, confirmed against the process |
| Integrity | NOT NULL, UNIQUE, CHECK, foreign keys |
| Redundancy | Same fact stored in two places |
| Master vs transaction | Customer, item and account kept apart from orders and payments |
| Time | Status history, effective dates, valid event order |
| Reconciliation | Operational totals match invoices, payments and ledger |

## 5. Worked example: hotel booking

### Weak model (typical first draft)

```mermaid
%%{init: {'theme': 'neutral'}}%%
erDiagram
    GUEST ||--o{ BOOKING : makes
    BOOKING {
        int booking_id PK
        int guest_id FK
        string room_no
        decimal room_rate
        decimal paid_amount
    }
```

It cannot handle several rooms per booking, nightly rate changes, part payments or split bills.

### Better model

```mermaid
%%{init: {'theme': 'neutral'}}%%
erDiagram
    GUEST ||--o{ RESERVATION : makes
    RESERVATION ||--|{ RESERVED_ROOM_NIGHT : contains
    ROOM ||--o{ RESERVED_ROOM_NIGHT : "is booked as"
    RESERVATION ||--o{ FOLIO : "is billed on"
    FOLIO ||--o{ FOLIO_CHARGE : lists
    FOLIO ||--o{ PAYMENT : receives
```

## 6. Tests that prove the model

```sql
-- Orphan charges
SELECT c.charge_id
FROM folio_charge c
LEFT JOIN folio f ON f.folio_id = c.folio_id
WHERE f.folio_id IS NULL;

-- Same room sold twice on one night
SELECT room_id, stay_date, COUNT(*)
FROM reserved_room_night
WHERE status <> 'CANCELLED'
GROUP BY room_id, stay_date
HAVING COUNT(*) > 1;

-- Payments greater than charges (including folios with no charges)
SELECT p.folio_id, COALESCE(c.total_charged, 0) AS total_charged, p.total_paid
FROM (SELECT folio_id, SUM(amount) AS total_paid
      FROM payment GROUP BY folio_id) p
LEFT JOIN (SELECT folio_id, SUM(amount) AS total_charged
           FROM folio_charge GROUP BY folio_id) c
       ON c.folio_id = p.folio_id
WHERE p.total_paid > COALESCE(c.total_charged, 0);
```

Advance deposits can make the last result legitimate, so confirm the business rule before calling it a defect.

## 7. Deliverables

- Business process note and glossary
- Logical ER diagram and physical DDL
- Data dictionary with the grain of each table
- Business rules for the data generator
- Findings log and reconciliation test scripts
- Modeling standards: naming, keys, audit columns, history, money and currency

## 8. Connecting Claude to PostgreSQL and Oracle

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    A[Claude Desktop] <--> B[PostgreSQL MCP server]
    A <--> C[Oracle SQLcl MCP server]
    B <--> D[(PostgreSQL)]
    C <--> E[(Oracle)]
```

Local MCP servers work with Claude Desktop, including on the free plan, within its usage limits.

### Create read-only users

```sql
-- PostgreSQL
CREATE ROLE dm_review LOGIN PASSWORD 'change_me';
GRANT USAGE ON SCHEMA public TO dm_review;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dm_review;

-- Oracle (repeat the grant for each table to review)
CREATE USER dm_review IDENTIFIED BY "Change_me_1";
GRANT CREATE SESSION TO dm_review;
GRANT SELECT ON app_owner.folio TO dm_review;
```

### Save the Oracle connection

Requires SQLcl 25.2 or later and Java 17 or 21.

```
sql /nolog
SQL> conn -save dm_oracle -savepwd dm_review/Change_me_1@//localhost:1521/FREEPDB1
```

### Configure Claude Desktop

Edit `claude_desktop_config.json` from the developer settings, then restart the app. The PostgreSQL entry uses Postgres MCP Pro and needs `uv` installed. Adjust paths and connection strings.

```json
{
  "mcpServers": {
    "postgres": {
      "command": "uvx",
      "args": ["postgres-mcp", "--access-mode=restricted"],
      "env": {
        "DATABASE_URI": "postgresql://dm_review:change_me@localhost:5432/hotel"
      }
    },
    "oracle": {
      "command": "C:\\sqlcl\\bin\\sql.exe",
      "args": ["-mcp"]
    }
  }
}
```

> **Caution:** query results are sent to the model. Use synthetic or practice data only, and never commit real passwords to GitHub.

## 9. Roadmap

- [x] Playbook (this README)
- [ ] Wholesale distribution model: first draft and findings log
- [ ] Corrected PostgreSQL DDL
- [ ] Synthetic data generator in Python
- [ ] Integrity and reconciliation test scripts
- [ ] Hospitality and construction models

## References

- [Claude custom connectors](https://support.claude.com/en/articles/11503834-building-custom-integrations-via-remote-mcp-servers)
- [Oracle SQLcl MCP Server](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/26.1/sqcug/starting-and-managing-sqlcl-mcp-server.html)
