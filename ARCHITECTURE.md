# Technical architecture

[Back to overview](README.md)

P13 is a local, menu-driven Python application. It separates input, persistence and reporting across seven modules:

| Module | Responsibility |
|---|---|
| `main.py` | Entry point, menu dispatch, lifecycle of the SQLite connection |
| `database.py` | Database connection, foreign-key configuration and schema creation |
| `clients.py` | Add, list, partial-name search, update and delete client records |
| `orders.py` | Add and list service orders |
| `payments.py` | Add and list payments |
| `validators.py` | Required fields, positive integers, ISO calendar dates, accepted currencies and statuses |
| `reports.py` | Common statistics calculation, terminal summary and Excel generation |

The modules receive a database connection from the main entry point. User-supplied values are passed as SQL parameters.

## Relational data model

```mermaid
erDiagram
    CLIENTS ||--o{ ORDERS : places
    ORDERS ||--o{ PAYMENTS : receives
    CLIENTS {
        integer id PK
        text name
        text email
    }
    ORDERS {
        integer id PK
        integer client_id FK
        text service
        integer amount_cents
        text currency
        text status
        text order_date
    }
    PAYMENTS {
        integer id PK
        integer order_id FK
        integer amount_cents
        text payment_date
        text payment_status
    }
```

An order references an existing client. Multiple payments can reference one order. Payment currency is derived from the corresponding order. SQLite's foreign-key enforcement is enabled when the connection is opened; a client with linked orders cannot be deleted from the menu.

## Why integer cents?

Monetary input is recorded as positive integer cents to avoid fractional floating-point inputs for individual transactions. Amounts are divided by 100 for terminal output. Mean order values may be fractional cents because the average is calculated by SQLite. Very large sums may exceed SQLite's integer range; Excel also has numeric precision limits.

## Validation and calculation

1. Trim whitespace, reject empty required text and invalid integer input.
2. Parse true calendar dates in `YYYY-MM-DD` format.
3. Normalize case for accepted currency and status values.
4. Write records with parameterized SQL and commit successful operations.
5. Aggregate order values by normalized currency; separately aggregate only payments with normalized status `Paid`. This avoids counting an order more than once when it has multiple payments.
6. Calculate remaining balance as total order value − received.
7. Reuse those same statistics for the terminal output and Excel export.

## Resilience and boundaries

- Foreign keys prevent orphan orders and payments. The menu rejects invalid IDs and fields.
- Reporting recognizes previously stored variations of case and spaces without rewriting the existing rows.
- The output workbook uses exclusive creation to avoid overwriting an existing report.
- Text values in exported records are stored as strings, including those beginning with `=`.
- This is not a guarantee of application security or production readiness. Business rules such as cancelled orders, negative balances after overpayment, email format checks and backups are candidates for future work.
