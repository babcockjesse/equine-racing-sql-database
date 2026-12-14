# Equine Racing Relational Database (T-SQL)

A normalized 9-table relational database built in Microsoft SQL Server (T-SQL) to model horse racing operations—tracking owners, horses, jockeys, trainers, and races across four many-to-many relationships.

The repository contains a single end-to-end build script (`equine_racing_database.sql`) covering physical schema design, seed data, reporting queries, views, stored procedures, and triggers.

## Entity-Relationship Diagram

```mermaid
erDiagram
    OWNER {
        int OWNER_ID PK
        varchar OWNER_FNAME
        varchar OWNER_LNAME
        char HOME_STATE
    }
    HORSE {
        int HORSE_ID PK
        varchar HORSE_NAME
    }
    JOCKEY {
        int JOCKEY_ID PK
        varchar JOCKEY_FNAME
        varchar JOCKEY_LNAME
    }
    TRAINER {
        int TRAINER_ID PK
        varchar TRAINER_FNAME
        varchar TRAINER_LNAME
        decimal DAY_RATE
        date LICENSE_EXP
    }
    RACE {
        int RACE_ID PK
        varchar RACE_NAME
        decimal FURLONGS
        decimal ENTRY_FEE
    }
    HORSE_OWNER {
        int HORSE_ID PK,FK
        int OWNER_ID PK,FK
    }
    HORSE_JOCKEY {
        int HORSE_ID PK,FK
        int JOCKEY_ID PK,FK
    }
    HORSE_TRAINER {
        int HORSE_ID PK,FK
        int TRAINER_ID PK,FK
    }
    HORSE_RACE {
        int RACE_ID PK,FK
        int HORSE_ID PK,FK
    }

    OWNER ||--o{ HORSE_OWNER : owns
    HORSE ||--o{ HORSE_OWNER : "owned by"
    HORSE ||--o{ HORSE_JOCKEY : "ridden by"
    JOCKEY ||--o{ HORSE_JOCKEY : rides
    HORSE ||--o{ HORSE_TRAINER : "trained by"
    TRAINER ||--o{ HORSE_TRAINER : trains
    RACE ||--o{ HORSE_RACE : includes
    HORSE ||--o{ HORSE_RACE : "entered in"
```

## Schema Design

The database is structured in Third Normal Form (3NF) using `IDENTITY(1,1)` surrogate primary keys on core entities and composite primary keys with foreign key constraints on bridge tables.

* **Core Tables (5):** `OWNER`, `HORSE`, `JOCKEY`, `TRAINER`, `RACE`
* **Many-to-Many Bridge Tables (4):** `HORSE_OWNER`, `HORSE_JOCKEY`, `HORSE_TRAINER`, `HORSE_RACE`

## Database Objects & Reporting Logic

### Views
| Object | Description |
| :--- | :--- |
| `RACE_LINEUP` | Joins `RACE`, `HORSE_RACE`, and `HORSE` to display each race, its distance in furlongs, and the entered horses. |
| `TRAINER_ROSTER` | Joins `HORSE`, `HORSE_TRAINER`, and `TRAINER` to list each horse alongside its assigned trainer and daily rate. |

### Stored Procedures
| Object | Parameters | Description |
| :--- | :--- | :--- |
| `ENTER_HORSE_IN_RACE` | `@RACE_ID`, `@HORSE_ID` | Enters an existing horse into a scheduled race in `HORSE_RACE`. |
| `UPDATE_TRAINER_RATE` | `@TRAINER_ID`, `@NEW_RATE` | Updates a trainer's daily rate (`DAY_RATE`) in `TRAINER`. |

### Triggers & Cursor
| Object | Event | Description |
| :--- | :--- | :--- |
| `CANCEL_RACE` | `INSTEAD OF DELETE` on `RACE` | Reads the canceled `RACE_ID` from `DELETED`, clears dependent entries from `HORSE_RACE` first to preserve referential integrity, and deletes the parent record from `RACE`. |
| `EXTEND_RACE_FEE` | `AFTER UPDATE` on `RACE` | Joins `INSERTED` and `DELETED` to isolate races where `FURLONGS` increased, then uses the `EXTENDED_RACES` cursor to loop through affected rows and apply a 10% `ENTRY_FEE` increase rounded to two decimal places. |

### Reporting Queries Included
* **Out-of-state owner tax list:** Filters owners outside California (`HOME_STATE != 'CA'`).
* **Entry fee projections:** Calculates a 15% fee increase for races 8 furlongs or longer using `ROUND` and `CAST`.
* **License renewal reminders:** Flags trainers expiring before 2027 and computes a 30-day advance reminder date with `DATEADD`.
* **Race day program formatting:** Builds uppercase full jockey names using `UPPER` and `CONCAT`.
* **Themed race promotion filter:** Uses wildcard matching (`LIKE 'Golden%'`) on `HORSE_NAME`.
* **Multi-horse boarding discount eligibility:** Aggregates ownership counts with `GROUP BY` and `HAVING COUNT > 1`.
* **Unentered horse lookup:** Identifies horses with no race entries via a `LEFT OUTER JOIN` (`WHERE RACE_ID IS NULL`).
* **Per-horse entry fee totals:** Sums total `ENTRY_FEE` across all races for a specific horse using a three-table join.

## How to Run

1. Create a new empty database in SQL Server Management Studio (SSMS) or Azure SQL.
2. Open `equine_racing_database.sql` in a query window connected to that database.
3. Execute the full script (`F5`). Batch separators (`GO`) are included around all view, stored procedure, and trigger definitions so the entire build runs cleanly top to bottom.

## Tech Stack
* Microsoft SQL Server / Azure SQL
* T-SQL (DDL, DML, Joins, Views, Stored Procedures, Triggers, Cursors)
* SQL Server Management Studio (SSMS)
