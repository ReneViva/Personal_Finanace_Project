# Personal Finance Hub — Code Guide

## 1. Project Purpose

Personal Finance Hub is a PostgreSQL database project for tracking users, accounts, income, expenses, budgets, recurring transactions, savings goals, loans, and loan payments. The project shows how a real personal finance system can be organized into normalized relational tables, protected with constraints, populated with generated test data, and queried for business insights such as monthly cashflow, budget performance, overspending, and top merchants.

The database is separated into schemas by responsibility:

| Schema | Purpose |
|---|---|
| `auth` | Stores application users and roles. |
| `ref` | Stores reference data such as categories and merchants. |
| `finance` | Stores core finance data: accounts, transactions, and budgets. |
| `plans` | Stores future-looking finance data: recurring rules, goals, loans, and loan payments. |
| `audit` | Stores audit/history records for transaction changes. |
| `reporting` | Stores reusable reporting views. |

Main business idea:

> A user owns accounts. Accounts receive transactions. Transactions belong to categories and may be connected to merchants. Users can set budgets for expense categories, define recurring transactions, track goals, and record loans and loan payments. Reporting views and DQL queries turn that data into useful financial analysis.

## 2. How to Run the Project

Run the files in this order:

```bash
psql -d personal_finance -f DDL.sql
psql -d personal_finance -f DML.sql
psql -d personal_finance -f Advanced_Operations.sql
psql -d personal_finance -f DQL.sql
```

Recommended explanation to the instructor:

> "I first run `DDL.sql` because it creates the database structure: schemas, tables, keys, constraints, and views. Then I run `DML.sql` to populate the database with generated sample data. After the data exists, I run `Advanced_Operations.sql` to add functions, triggers, audit logic, and indexes. Finally, I run `DQL.sql` to demonstrate reporting and analytical queries."

Important runtime notes:

| Step | File | Why it runs here |
|---|---|---|
| 1 | [`DDL.sql`](./DDL.sql) | Creates all schemas, tables, constraints, foreign keys, and reporting views. |
| 2 | [`DML.sql`](./DML.sql) | Inserts users, categories, merchants, accounts, transactions, budgets, rules, goals, loans, and payments. |
| 3 | [`Advanced_Operations.sql`](./Advanced_Operations.sql) | Adds PL/pgSQL functions, triggers, audit logging, validation logic, and indexes. |
| 4 | [`DQL.sql`](./DQL.sql) | Runs business queries that prove joins, subqueries, grouping, reporting, functions, and performance tests. |
| Optional before DML | [`data/generate_csv_data.py`](./data/generate_csv_data.py) | Generates CSV test files if CSV-based data loading or demonstration is needed. |
| Supporting data | [`data/users.csv`](./data/users.csv), [`data/transactions.csv`](./data/transactions.csv) | Show generated test users and transaction data. The current SQL population uses `generate_series`, but the CSV files support testing and data-generation explanation. |

## 3. Course Requirement Map

| Requirement / Concept | Where it appears | How to explain it |
|---|---|---|
| Schemas | [`DDL.sql#L11-L16`](./DDL.sql#L11-L16) | The project separates tables by domain: authentication, finance, plans, audit, and reporting. |
| Tables | [`DDL.sql#L18-L122`](./DDL.sql#L18-L122) | Each real-world entity is modeled as a table. |
| Primary keys | Many table definitions, for example [`DDL.sql#L19`](./DDL.sql#L19) | Every row has a unique identifier using `BIGSERIAL PRIMARY KEY`. |
| Foreign keys | For example [`DDL.sql#L42`](./DDL.sql#L42), [`DDL.sql#L54-L56`](./DDL.sql#L54-L56) | Relationships enforce valid references between users, accounts, transactions, categories, merchants, loans, and payments. |
| `CHECK` constraints | For example [`DDL.sql#L22`](./DDL.sql#L22), [`DDL.sql#L59`](./DDL.sql#L59), [`DDL.sql#L68-L69`](./DDL.sql#L68-L69) | Rules prevent invalid roles, zero transaction amounts, invalid budget months, and invalid statuses. |
| `UNIQUE` constraints | For example [`DDL.sql#L21`](./DDL.sql#L21), [`DDL.sql#L31`](./DDL.sql#L31), [`DDL.sql#L49`](./DDL.sql#L49) | Duplicate emails, category names by kind, and account names per user are prevented. |
| `INSERT` / data population | [`DML.sql`](./DML.sql) | The database is filled with large deterministic test data. |
| `SELECT` queries | [`DQL.sql`](./DQL.sql) | Queries answer business questions from the database. |
| Joins | [`DQL.sql#L3-L40`](./DQL.sql#L3-L40) | INNER, LEFT, and FULL OUTER JOINs are demonstrated. |
| Subqueries | [`DQL.sql#L42-L69`](./DQL.sql#L42-L69) | Scalar, `EXISTS`, and correlated subqueries are demonstrated. |
| `GROUP BY`, aggregation, `ORDER BY` | [`DQL.sql#L4-L12`](./DQL.sql#L4-L12), [`DQL.sql#L71-L78`](./DQL.sql#L71-L78) | Queries calculate totals and rank results. |
| Views | [`DDL.sql#L124-L146`](./DDL.sql#L124-L146) | Reusable reporting queries are stored as database views. |
| Functions | [`Advanced_Operations.sql#L4-L73`](./Advanced_Operations.sql#L4-L73) | Reusable business operations are implemented in PL/pgSQL. |
| Triggers | [`Advanced_Operations.sql#L75-L126`](./Advanced_Operations.sql#L75-L126) | Automatic validation and audit logging run when data changes. |
| Audit logs | [`DDL.sql#L113-L122`](./DDL.sql#L113-L122), [`Advanced_Operations.sql#L91-L112`](./Advanced_Operations.sql#L91-L112) | Transaction inserts, updates, and deletes are captured as JSONB history. |
| Indexes | [`Advanced_Operations.sql#L128-L131`](./Advanced_Operations.sql#L128-L131) | Indexes improve query performance on common filters. |
| `EXPLAIN ANALYZE` | [`DQL.sql#L83-L91`](./DQL.sql#L83-L91) | Used to prove/query-test index performance. |
| Generated data | [`DML.sql`](./DML.sql), [`data/generate_csv_data.py`](./data/generate_csv_data.py) | The project creates thousands of rows for realistic testing. |

## 4. DDL.sql - Database Structure

### DDL.sql - Header

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L1-L2`](./DDL.sql#L1-L2)

Explanation:

The file starts by identifying itself as the Data Definition Language script for the PostgreSQL implementation. DDL means this file is responsible for defining database structure, not querying or reporting.

Why this block exists:

It makes the role of the file clear: this is the script that creates the database schema.

Course requirement satisfied:

DDL organization and project documentation through comments.

Instructor explanation:

> "This file is the structural setup file. It defines schemas, tables, constraints, relationships, and views before any data is inserted."

### DDL.sql - Reset Existing Schemas

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L4-L9`](./DDL.sql#L4-L9)

Explanation:

This block drops the existing schemas if they already exist:

```sql
DROP SCHEMA IF EXISTS reporting CASCADE;
DROP SCHEMA IF EXISTS audit CASCADE;
DROP SCHEMA IF EXISTS plans CASCADE;
DROP SCHEMA IF EXISTS finance CASCADE;
DROP SCHEMA IF EXISTS ref CASCADE;
DROP SCHEMA IF EXISTS auth CASCADE;
```

`IF EXISTS` prevents an error if the schema is not present. `CASCADE` means PostgreSQL also drops dependent objects inside each schema, such as tables, views, triggers, and functions.

Business meaning:

This gives the project a clean restart. It is useful for classroom demos because the instructor can rerun the project from zero and get a predictable database state.

Why this block exists:

It prevents old test data or old table definitions from interfering with the current project.

Course requirement satisfied:

Schema management and repeatable DDL deployment.

Instructor explanation:

> "I drop the schemas first so the project can be rerun cleanly. The `CASCADE` option removes dependent objects, which is helpful during development and demonstration."

Important caution:

This block deletes existing project data in these schemas. It should be used in a test or demo database, not against a production database.

### DDL.sql - Create Schemas

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L11-L16`](./DDL.sql#L11-L16)

Explanation:

This block creates six schemas:

```sql
CREATE SCHEMA auth;
CREATE SCHEMA ref;
CREATE SCHEMA finance;
CREATE SCHEMA plans;
CREATE SCHEMA audit;
CREATE SCHEMA reporting;
```

A schema is like a namespace or folder inside the database. It keeps related objects together.

Business meaning:

The database is organized by responsibility:

| Schema | Meaning |
|---|---|
| `auth` | User identity and roles. |
| `ref` | Shared reference information. |
| `finance` | Core money movement data. |
| `plans` | Future or planned financial activity. |
| `audit` | Change history. |
| `reporting` | Reusable business reports. |

Why this block exists:

It improves organization, readability, and maintainability.

Course requirement satisfied:

Use of schemas and modular database design.

Instructor explanation:

> "Instead of putting every table in the public schema, I separated the database into logical schemas. This makes the design more professional and easier to explain."

### DDL.sql - `auth.users` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L18-L24`](./DDL.sql#L18-L24)

Explanation:

This table stores users of the Personal Finance Hub.

Important columns:

| Column | Meaning |
|---|---|
| `user_id BIGSERIAL PRIMARY KEY` | Auto-generated unique user ID. |
| `full_name VARCHAR(120) NOT NULL` | User's name is required. |
| `email VARCHAR(160) NOT NULL UNIQUE` | User email is required and cannot repeat. |
| `role VARCHAR(20) ... CHECK (...)` | Role must be `user`, `stakeholder`, or `admin`. |
| `created_at TIMESTAMP ... DEFAULT CURRENT_TIMESTAMP` | Automatically records when the user was created. |

SQL concepts used:

Primary key, `NOT NULL`, `UNIQUE`, `CHECK`, default timestamp.

Business meaning:

The application needs users because all accounts, budgets, goals, loans, and recurring rules belong to users.

Why this block exists:

It is the root entity for user-owned financial data.

Course requirement satisfied:

Table creation, primary key, unique constraint, check constraint, and default value.

Instructor explanation:

> "The users table stores the people using the finance system. I use a primary key for identity, a unique email to prevent duplicates, and a check constraint to limit roles to valid values."

### DDL.sql - `ref.categories` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L26-L32`](./DDL.sql#L26-L32)

Explanation:

This table stores transaction categories such as Salary, Groceries, Rent, Utilities, and Dining.

Important columns:

| Column | Meaning |
|---|---|
| `category_id BIGSERIAL PRIMARY KEY` | Auto-generated category ID. |
| `name VARCHAR(80) NOT NULL` | Category name. |
| `kind VARCHAR(10) ... CHECK (...)` | Category must be `income` or `expense`. |
| `parent_category_id BIGINT REFERENCES ref.categories(category_id)` | Optional self-reference for category hierarchy. |
| `UNIQUE(name, kind)` | Prevents duplicate category names within the same kind. |

SQL concepts used:

Primary key, self-referencing foreign key, `CHECK`, composite `UNIQUE`.

Business meaning:

Every transaction needs a category so spending and income can be grouped and reported.

Why this block exists:

It supports reporting by spending type and separates income categories from expense categories.

Course requirement satisfied:

Reference table, self-referencing relationship, unique constraint, and check constraint.

Instructor explanation:

> "Categories classify transactions. The `kind` check prevents invalid category types, and the self-reference allows future subcategories such as Food -> Groceries."

### DDL.sql - `ref.merchants` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L34-L38`](./DDL.sql#L34-L38)

Explanation:

This table stores merchants or payees connected to transactions.

Important columns:

| Column | Meaning |
|---|---|
| `merchant_id BIGSERIAL PRIMARY KEY` | Unique merchant ID. |
| `name VARCHAR(120) NOT NULL UNIQUE` | Merchant name must be unique. |
| `default_category_id BIGINT REFERENCES ref.categories(category_id)` | Optional default category for that merchant. |

SQL concepts used:

Primary key, unique constraint, foreign key.

Business meaning:

Merchants make transaction analysis more realistic. For example, the project can report which merchants receive the most spending.

Why this block exists:

It supports merchant-level reports and connects payees to likely spending categories.

Course requirement satisfied:

Reference data table and foreign key relationship.

Instructor explanation:

> "The merchants table lets transactions reference where money was spent. The optional default category can help classify transactions automatically."

### DDL.sql - `finance.accounts` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L40-L50`](./DDL.sql#L40-L50)

Explanation:

This table stores financial accounts owned by users.

Important columns:

| Column | Meaning |
|---|---|
| `account_id BIGSERIAL PRIMARY KEY` | Unique account ID. |
| `user_id BIGINT NOT NULL REFERENCES auth.users(user_id) ON DELETE CASCADE` | Account belongs to a user. If the user is deleted, accounts are deleted too. |
| `name VARCHAR(80) NOT NULL` | Account name, such as Checking Account. |
| `account_type ... CHECK (...)` | Type must be one of `cash`, `checking`, `savings`, `credit`, or `investment`. |
| `currency CHAR(3) NOT NULL DEFAULT 'USD'` | Currency code, defaulting to USD. |
| `opening_balance NUMERIC(14,2) NOT NULL DEFAULT 0` | Starting balance. |
| `is_active BOOLEAN NOT NULL DEFAULT TRUE` | Whether the account is active. |
| `UNIQUE(user_id, name)` | A user cannot have two accounts with the same name. |

SQL concepts used:

Primary key, foreign key, `ON DELETE CASCADE`, `CHECK`, default values, composite unique constraint.

Business meaning:

Users can have multiple accounts. Transactions are attached to accounts, not directly to users.

Why this block exists:

It models real finance behavior where one person may have checking, savings, cash, credit, or investment accounts.

Course requirement satisfied:

One-to-many relationship from users to accounts, constraints, and default values.

Instructor explanation:

> "Accounts are owned by users. I used a foreign key with `ON DELETE CASCADE` so account records do not remain orphaned if a user is removed."

### DDL.sql - `finance.transactions` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L52-L61`](./DDL.sql#L52-L61)

Explanation:

This table stores individual financial transactions.

Important columns:

| Column | Meaning |
|---|---|
| `txn_id BIGSERIAL PRIMARY KEY` | Unique transaction ID. |
| `account_id ... REFERENCES finance.accounts(account_id) ON DELETE CASCADE` | Transaction belongs to an account. |
| `category_id ... REFERENCES ref.categories(category_id)` | Transaction must have a valid category. |
| `merchant_id BIGINT REFERENCES ref.merchants(merchant_id)` | Optional merchant. |
| `txn_date DATE NOT NULL` | Transaction date. |
| `description VARCHAR(250)` | Optional text description. |
| `amount NUMERIC(14,2) NOT NULL CHECK (amount <> 0)` | Signed transaction amount. Positive means income/inflow; negative means expense/outflow. |
| `created_at TIMESTAMP ... DEFAULT CURRENT_TIMESTAMP` | Creation timestamp. |

SQL concepts used:

Primary key, multiple foreign keys, `CHECK`, default timestamp.

Business meaning:

Transactions are the central financial fact table. Reports calculate spending, income, cashflow, budgets, and merchant totals from this table.

Why this block exists:

It captures actual money movement.

Course requirement satisfied:

Core transactional table, referential integrity, and data validation.

Instructor explanation:

> "The transactions table is the heart of the project. It links each money movement to an account, category, optional merchant, date, and signed amount."

### DDL.sql - `finance.budgets` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L63-L71`](./DDL.sql#L63-L71)

Explanation:

This table stores monthly budget limits by user and category.

Important columns:

| Column | Meaning |
|---|---|
| `budget_id BIGSERIAL PRIMARY KEY` | Unique budget ID. |
| `user_id ... REFERENCES auth.users(user_id) ON DELETE CASCADE` | Budget belongs to a user. |
| `category_id ... REFERENCES ref.categories(category_id)` | Budget is for a category. |
| `month_start DATE NOT NULL` | First day of the budget month. |
| `limit_amount NUMERIC(14,2) ... CHECK (limit_amount > 0)` | Budget limit must be positive. |
| `CHECK (date_trunc('month', month_start)::date = month_start)` | Ensures the date is exactly the first day of a month. |
| `UNIQUE(user_id, category_id, month_start)` | Prevents duplicate budgets for the same user, category, and month. |

SQL concepts used:

Foreign keys, date check constraint, positive-value check, composite unique constraint.

Business meaning:

Users can set monthly spending limits for categories like groceries, rent, or dining.

Why this block exists:

It supports budget-vs-actual reporting and overspending detection.

Course requirement satisfied:

Business rule constraints and relational design.

Instructor explanation:

> "Budgets are stored per user, category, and month. The check constraint forces month_start to be the first day of a month, which keeps monthly reports consistent."

### DDL.sql - `plans.recurring_rules` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L73-L83`](./DDL.sql#L73-L83)

Explanation:

This table stores rules for recurring transactions such as rent, subscriptions, or salary.

Important columns:

| Column | Meaning |
|---|---|
| `rule_id BIGSERIAL PRIMARY KEY` | Unique recurring rule ID. |
| `user_id` | Rule belongs to a user. |
| `account_id` | Account where the transaction will be created. |
| `category_id` | Category of the recurring transaction. |
| `merchant_id` | Optional merchant. |
| `amount NUMERIC(14,2) ... CHECK (amount <> 0)` | Recurring amount cannot be zero. |
| `frequency ... CHECK (...)` | Frequency must be `weekly`, `monthly`, or `yearly`. |
| `next_run_date DATE NOT NULL` | Next date when the rule should create a transaction. |
| `is_active BOOLEAN NOT NULL DEFAULT TRUE` | Whether the rule should run. |

SQL concepts used:

Foreign keys, `CHECK`, boolean default.

Business meaning:

The project can model future automatic transactions instead of only historical records.

Why this block exists:

It supports recurring transaction automation through the `plans.run_recurring` function.

Course requirement satisfied:

Planning table, constraints, relationships, and advanced business logic support.

Instructor explanation:

> "Recurring rules store future automatic transactions. The frequency check ensures only valid schedule types are used."

### DDL.sql - `plans.goals` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L85-L93`](./DDL.sql#L85-L93)

Explanation:

This table stores savings or financial goals.

Important columns:

| Column | Meaning |
|---|---|
| `goal_id BIGSERIAL PRIMARY KEY` | Unique goal ID. |
| `user_id ... REFERENCES auth.users(user_id) ON DELETE CASCADE` | Goal belongs to a user. |
| `goal_name VARCHAR(120) NOT NULL` | Name of the goal. |
| `target_amount NUMERIC(14,2) CHECK (target_amount > 0)` | Goal target must be positive. |
| `current_amount NUMERIC(14,2) DEFAULT 0 CHECK (current_amount >= 0)` | Progress cannot be negative. |
| `deadline DATE` | Optional deadline. |
| `status ... CHECK (...)` | Status must be `active`, `completed`, `paused`, or `cancelled`. |

SQL concepts used:

Foreign key, positive and non-negative checks, status check, default value.

Business meaning:

Users can track progress toward financial targets.

Why this block exists:

It expands the project beyond transactions into personal finance planning.

Course requirement satisfied:

Entity modeling and business rule validation.

Instructor explanation:

> "Goals allow the system to track planned financial targets. Constraints keep target amounts positive and statuses valid."

### DDL.sql - `plans.loans` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L95-L103`](./DDL.sql#L95-L103)

Explanation:

This table stores loans connected to users.

Important columns:

| Column | Meaning |
|---|---|
| `loan_id BIGSERIAL PRIMARY KEY` | Unique loan ID. |
| `user_id ... REFERENCES auth.users(user_id) ON DELETE CASCADE` | Loan belongs to a user. |
| `lender VARCHAR(120) NOT NULL` | Lender name. |
| `principal NUMERIC(14,2) CHECK (principal > 0)` | Original loan amount must be positive. |
| `interest_rate NUMERIC(6,3) CHECK (interest_rate >= 0)` | Interest rate cannot be negative. |
| `start_date DATE NOT NULL` | Loan start date. |
| `due_date DATE` | Optional due date. |

SQL concepts used:

Foreign key, numeric precision, check constraints.

Business meaning:

The system can track debt obligations in addition to spending and saving.

Why this block exists:

It supports loan payment records and financial planning.

Course requirement satisfied:

Relational modeling of a one-to-many user-to-loans relationship.

Instructor explanation:

> "Loans belong to users and include financial constraints, such as positive principal and non-negative interest rate."

### DDL.sql - `plans.loan_payments` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L105-L111`](./DDL.sql#L105-L111)

Explanation:

This table stores payments made toward loans.

Important columns:

| Column | Meaning |
|---|---|
| `payment_id BIGSERIAL PRIMARY KEY` | Unique payment ID. |
| `loan_id ... REFERENCES plans.loans(loan_id) ON DELETE CASCADE` | Payment belongs to a loan. |
| `txn_id BIGINT REFERENCES finance.transactions(txn_id) ON DELETE SET NULL` | Optional link to an actual transaction. |
| `paid_date DATE NOT NULL` | Payment date. |
| `paid_amount NUMERIC(14,2) CHECK (paid_amount > 0)` | Payment must be positive. |

SQL concepts used:

Foreign keys, `ON DELETE CASCADE`, `ON DELETE SET NULL`, positive check.

Business meaning:

Loan payments can be tracked independently but optionally linked to real transactions.

Why this block exists:

It connects debt repayment records to the transaction system without requiring every payment to have a transaction.

Course requirement satisfied:

Optional relationship and referential action design.

Instructor explanation:

> "Loan payments belong to loans, and they can optionally link to transactions. If a transaction is deleted, the payment remains but the transaction reference becomes null."

### DDL.sql - `audit.audit_log` Table

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L113-L122`](./DDL.sql#L113-L122)

Explanation:

This table stores history of changes made to transactions.

Important columns:

| Column | Meaning |
|---|---|
| `audit_id BIGSERIAL PRIMARY KEY` | Unique audit entry ID. |
| `table_name VARCHAR(120) NOT NULL` | Table that changed. |
| `operation VARCHAR(10) ... CHECK (...)` | Operation must be `INSERT`, `UPDATE`, or `DELETE`. |
| `row_pk BIGINT` | Primary key of the changed row. |
| `changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | When the change happened. |
| `changed_by VARCHAR(160)` | Optional user/system identity. |
| `old_data JSONB` | Previous row state. |
| `new_data JSONB` | New row state. |

SQL concepts used:

Audit table, `CHECK`, timestamp default, `JSONB`.

Business meaning:

Finance systems need traceability. The audit table allows the project to record what changed in transaction data.

Why this block exists:

It supports the audit trigger in `Advanced_Operations.sql`.

Course requirement satisfied:

Audit logs and advanced database design.

Instructor explanation:

> "The audit log records transaction changes. I store old and new row versions as JSONB so the audit table can capture full row snapshots."

### DDL.sql - View `reporting.monthly_cashflow`

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L124-L132`](./DDL.sql#L124-L132)

Explanation:

This view calculates monthly income, expenses, and net cashflow for each user.

Key logic:

| SQL part | Meaning |
|---|---|
| `date_trunc('month', t.txn_date)::date` | Converts each transaction date to the first day of its month. |
| `SUM(CASE WHEN t.amount > 0 THEN t.amount ELSE 0 END)` | Adds only income amounts. |
| `SUM(CASE WHEN t.amount < 0 THEN -t.amount ELSE 0 END)` | Adds expenses as positive values. |
| `SUM(t.amount)` | Calculates net cashflow. |
| Joins from users to accounts to transactions | Connects transactions back to each user. |
| `GROUP BY` | Groups results by user and month. |

Business meaning:

This view answers: "How much did each user earn, spend, and keep each month?"

Why this block exists:

It creates a reusable report instead of repeating the same aggregation query in multiple places.

Course requirement satisfied:

Views, joins, aggregation, `CASE`, `GROUP BY`.

Instructor explanation:

> "This view summarizes monthly cashflow by joining users, accounts, and transactions. Positive amounts are income, negative amounts are expenses, and the sum gives net cashflow."

### DDL.sql - View `reporting.budget_vs_actual`

Source: [`DDL.sql`](./DDL.sql)  
Approx. lines: [`DDL.sql#L134-L146`](./DDL.sql#L134-L146)

Explanation:

This view compares each budget limit with actual spending in the same category and month.

Key logic:

| SQL part | Meaning |
|---|---|
| Starts from `finance.budgets b` | Ensures every budget appears. |
| Joins `ref.categories c` | Shows category names. |
| `LEFT JOIN finance.accounts` | Finds the user's accounts but keeps budgets even if matching spending is missing. |
| `LEFT JOIN finance.transactions` | Matches transactions by account, category, negative amount, and month. |
| `COALESCE(SUM(-t.amount), 0)` | Treats missing spending as zero. |
| `b.limit_amount - actual_spending` | Calculates remaining budget. |

Business meaning:

This view answers: "For each budget, how much was actually spent, and how much remains?"

Why this block exists:

It supports budget tracking and overspending queries.

Course requirement satisfied:

Views, `LEFT JOIN`, aggregation, `COALESCE`, business reporting.

Instructor explanation:

> "This view is built from budgets and left joins transactions, so even categories with no spending still appear with actual spending equal to zero."

## 5. DML.sql - Data Population

### DML.sql - Header

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L1-L2`](./DML.sql#L1-L2)

Explanation:

The header says this is the data population script and that it creates more than 10,000 total rows using deterministic generated data.

Why this block exists:

It identifies the file as DML, meaning Data Manipulation Language. This file inserts data into the tables created by `DDL.sql`.

Course requirement satisfied:

Data population and large test dataset.

Instructor explanation:

> "This file fills the database with generated records so my joins, views, indexes, and analytical queries have enough data to be meaningful."

### DML.sql - Insert 1,000 Users

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L4-L7`](./DML.sql#L4-L7)

Explanation:

This block inserts 1,000 users using `generate_series(1,1000)`.

Key logic:

| SQL part | Meaning |
|---|---|
| `generate_series(1,1000)` | Generates numbers from 1 to 1000. |
| `'User ' || gs` | Creates names like `User 1`, `User 2`, etc. |
| `'user' || gs || '@financehub.test'` | Creates deterministic emails. |
| `CASE WHEN gs <= 20 THEN 'admin' ...` | Assigns 20 admins, 60 stakeholders, and the remaining users as normal users. |

Business meaning:

The system needs many users to test scalability and reports.

Why this block exists:

It creates enough user records for realistic accounts, budgets, and transactions.

Course requirement satisfied:

Bulk `INSERT ... SELECT`, generated data, `CASE`.

Instructor explanation:

> "I use `generate_series` to create 1,000 test users. The `CASE` expression assigns roles so the user table contains admins, stakeholders, and regular users."

### DML.sql - Insert Categories

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L9-L14`](./DML.sql#L9-L14)

Explanation:

This block inserts income and expense categories.

Categories include:

| Income | Expense |
|---|---|
| Salary | Groceries |
| Freelance | Rent |
| Investment Income | Utilities |
| Gift | Transport |
|  | Health, Education, Entertainment, Dining, Insurance, Travel, Transfer |

`ON CONFLICT DO NOTHING` prevents duplicate errors if categories already exist.

Business meaning:

Categories allow the system to classify transactions and budgets.

Why this block exists:

Transactions and budgets depend on categories through foreign keys.

Course requirement satisfied:

Reference data population and conflict handling.

Instructor explanation:

> "Categories are inserted before transactions and budgets because those tables reference categories by foreign key."

### DML.sql - Insert 1,000 Merchants

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L16-L19`](./DML.sql#L16-L19)

Explanation:

This block inserts merchants named `Merchant 1` through `Merchant 1000`.

Key logic:

| SQL part | Meaning |
|---|---|
| `generate_series(1,1000)` | Creates 1,000 merchant records. |
| Subquery from `ref.categories` | Assigns an expense category as the default category. |
| `ORDER BY category_id OFFSET (gs % 10) LIMIT 1` | Rotates through expense categories. |

Business meaning:

Merchants represent stores, services, or payees involved in transactions.

Why this block exists:

It allows merchant-based spending analysis.

Course requirement satisfied:

Bulk insert, subquery, reference relationship.

Instructor explanation:

> "Each generated merchant gets a default expense category, which makes the test data more realistic for merchant spending reports."

### DML.sql - Insert Checking and Savings Accounts

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L21-L26`](./DML.sql#L21-L26)

Explanation:

This block inserts two accounts for every user:

| Account | Type | Opening balance logic |
|---|---|---|
| Checking Account | `checking` | `500 + (user_id % 1000)` |
| Savings Account | `savings` | `1000 + (user_id % 2000)` |

Since there are 1,000 users, this creates 2,000 accounts.

Business meaning:

Users usually have more than one financial account.

Why this block exists:

Transactions need accounts, and accounts belong to users.

Course requirement satisfied:

Foreign-key data population and one-to-many relationship.

Instructor explanation:

> "Each user receives a checking and savings account. This supports the one-to-many relationship where one user can own multiple accounts."

### DML.sql - Insert 12,000 Transactions

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L28-L37`](./DML.sql#L28-L37)

Explanation:

This block inserts 12,000 transactions.

Key logic:

| SQL part | Meaning |
|---|---|
| `generate_series(1,12000)` | Creates 12,000 rows. |
| `CASE WHEN gs % 5 = 0 THEN Salary ELSE expense category` | Every fifth transaction is income; the rest are expenses. |
| `merchant_id` is `NULL` for salary | Income does not need a merchant. |
| `DATE '2025-01-01' + ((gs % 365)::int)` | Spreads transactions across 2025. |
| Description is `Monthly income` or `Daily expense` | Labels transaction type. |
| Positive amount for income, negative amount for expense | Uses signed amounts for inflow/outflow. |
| Joins accounts by `account_id = ((gs % 2000) + 1)` | Distributes transactions across 2,000 accounts. |

Business meaning:

The project has enough transaction volume for meaningful monthly reports, budget analysis, merchant totals, and performance tests.

Why this block exists:

Most DQL queries depend on transaction data.

Course requirement satisfied:

Large generated dataset, `CASE`, joins during insertion, foreign-key consistency, realistic analytical workload.

Instructor explanation:

> "Transactions use positive values for income and negative values for expenses. This makes cashflow calculations simple because `SUM(amount)` gives the net result."

### DML.sql - Insert Budgets

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L39-L47`](./DML.sql#L39-L47)

Explanation:

This block inserts 1,200 generated budget records.

Key logic:

| SQL part | Meaning |
|---|---|
| `generate_series(1,1200)` | Creates generated budget rows. |
| Joins users by generated user ID | Assigns budgets to users. |
| Joins only expense categories | Budgets are for spending categories. |
| Month generated from January 2025 plus 0-11 months | Creates monthly budget periods. |
| `limit_amount = 300 + (gs % 700)` | Budget limits vary between generated values. |
| `ON CONFLICT DO NOTHING` | Avoids duplicates for the unique user/category/month rule. |

Business meaning:

Budgets allow users to compare planned spending with actual spending.

Why this block exists:

It provides data for `reporting.budget_vs_actual` and overspending queries.

Course requirement satisfied:

Bulk insert, date generation, conflict handling, foreign-key population.

Instructor explanation:

> "This block creates monthly budgets only for expense categories, which matches the business rule that budgets should limit spending, not income."

### DML.sql - Insert Recurring Rules

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L49-L58`](./DML.sql#L49-L58)

Explanation:

This block inserts 1,000 recurring transaction rules.

Key logic:

| SQL part | Meaning |
|---|---|
| Uses each user's checking account | Recurring transactions are tied to accounts. |
| Selects expense categories | Generated rules model recurring expenses. |
| Negative amount | Recurring rules represent money going out. |
| Frequency cycles between weekly, monthly, yearly | Demonstrates the frequency check constraint. |
| `next_run_date` starts from December 2025 plus generated offset | Creates future run dates. |
| `is_active = TRUE` | Rules are active by default. |

Business meaning:

Recurring rules model subscriptions, rent, utilities, or other scheduled expenses.

Why this block exists:

It provides test data for the `plans.run_recurring` function.

Course requirement satisfied:

Data for advanced PL/pgSQL function logic.

Instructor explanation:

> "The recurring rules table stores scheduled transactions. Later, the `run_recurring` function reads these rules, creates transactions, and advances the next run date."

### DML.sql - Insert Goals

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L60-L63`](./DML.sql#L60-L63)

Explanation:

This block inserts 1,000 generated goals.

Key logic:

| SQL part | Meaning |
|---|---|
| `Goal ` || gs | Creates goal names. |
| `1000 + (gs % 9000)` | Generates target amounts. |
| `gs % 2000` | Generates current progress. |
| Deadline after `2026-12-31` | Creates future deadlines. |
| Status is `active` | Starts all goals as active. |

Business meaning:

Users can track savings or personal finance targets.

Why this block exists:

It populates the planning part of the system.

Course requirement satisfied:

Generated data and entity population.

Instructor explanation:

> "Goals demonstrate that the project supports financial planning, not just historical transaction storage."

### DML.sql - Insert Loans

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L65-L68`](./DML.sql#L65-L68)

Explanation:

This block inserts 1,000 loan records.

Key logic:

| SQL part | Meaning |
|---|---|
| User ID cycles through 1,000 users | Assigns loans to users. |
| `Lender ` || (gs % 50)` | Creates 50 possible lender names. |
| Principal and interest are generated | Creates varied loan data. |
| Start and due dates are generated | Allows time-based loan analysis. |

Business meaning:

Loans represent debts that users need to track.

Why this block exists:

It supports loan payment records and debt-management functionality.

Course requirement satisfied:

Data population for a related entity.

Instructor explanation:

> "Loans are assigned to users and include principal, interest, start date, and due date, which are typical fields in a personal finance debt-tracking feature."

### DML.sql - Insert Loan Payments

Source: [`DML.sql`](./DML.sql)  
Approx. lines: [`DML.sql#L70-L72`](./DML.sql#L70-L72)

Explanation:

This block inserts 1,000 loan payment records.

Key logic:

| SQL part | Meaning |
|---|---|
| `loan_id = ((gs % 1000) + 1)` | Links payments to generated loans. |
| `txn_id = NULL` | Payments are not connected to a transaction in this generated dataset. |
| Payment dates are spread through 2025 | Gives time variety. |
| `paid_amount = 50 + (gs % 500)` | Generates positive payment amounts. |

Business meaning:

The system can track payments made against loans.

Why this block exists:

It completes the relationship between loans and loan payments.

Course requirement satisfied:

Foreign-key relationship and generated test data.

Instructor explanation:

> "Loan payments are linked to loans. The transaction link is optional, so in this generated data it is null, but the design still supports connecting a loan payment to an actual transaction later."

## 6. Advanced_Operations.sql - Functions, Triggers, Audit, Indexes

### Advanced_Operations.sql - Header

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L1-L2`](./Advanced_Operations.sql#L1-L2)

Explanation:

The header identifies this file as the advanced operations script. It contains functions, triggers, transactions-related logic, and indexes.

Why this block exists:

It separates advanced PostgreSQL logic from basic schema creation and data insertion.

Course requirement satisfied:

Advanced SQL/PostgreSQL organization.

Instructor explanation:

> "I separated advanced logic into its own file so the basic schema and data population remain clear."

### Advanced_Operations.sql - Function `auth.register_user`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L4-L13`](./Advanced_Operations.sql#L4-L13)

Explanation:

This PL/pgSQL function inserts a new user and returns the generated `user_id`.

Key logic:

| SQL part | Meaning |
|---|---|
| Parameters `p_full_name`, `p_email`, `p_role` | Inputs for the new user. |
| `p_role text DEFAULT 'user'` | If no role is provided, the user becomes a regular user. |
| `lower(p_email)` | Stores email in lowercase. |
| `RETURNING user_id INTO v_user_id` | Captures the generated primary key. |
| `RETURN v_user_id` | Returns the new user's ID to the caller. |

Business meaning:

User registration is a repeated business operation, so it is wrapped in a function.

Why this block exists:

It demonstrates reusable database-side logic.

Course requirement satisfied:

PL/pgSQL function, variables, `RETURNING`, default parameter.

Instructor explanation:

> "This function encapsulates user creation. It inserts the user, normalizes the email to lowercase, captures the new ID, and returns it."

### Advanced_Operations.sql - Function `finance.create_account`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L15-L24`](./Advanced_Operations.sql#L15-L24)

Explanation:

This function creates an account for a user and returns the generated `account_id`.

Key logic:

| SQL part | Meaning |
|---|---|
| Inputs include user, name, type, currency, opening balance | Values needed to create an account. |
| `p_opening numeric DEFAULT 0` | Opening balance defaults to zero. |
| `upper(p_currency)` | Normalizes currency to uppercase, such as `USD`. |
| `RETURNING account_id INTO v_account_id` | Captures the new account ID. |

Business meaning:

Creating accounts is a common operation for a finance application.

Why this block exists:

It makes account creation reusable and consistent.

Course requirement satisfied:

Function with parameters, default argument, and insert-returning logic.

Instructor explanation:

> "This function creates an account and returns its ID. It also normalizes the currency code to uppercase."

### Advanced_Operations.sql - Function `finance.add_transaction`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L26-L35`](./Advanced_Operations.sql#L26-L35)

Explanation:

This function inserts a transaction and returns the generated `txn_id`.

Key logic:

| SQL part | Meaning |
|---|---|
| Parameters match transaction columns | The caller provides account, category, merchant, date, description, and amount. |
| `INSERT INTO finance.transactions` | Creates the transaction row. |
| `RETURNING txn_id INTO v_txn_id` | Captures the new transaction ID. |
| `RETURN v_txn_id` | Returns it to the caller. |

Business meaning:

Transactions are central to the project, so adding one is a reusable operation.

Why this block exists:

It demonstrates how application actions can be exposed as database functions.

Course requirement satisfied:

PL/pgSQL function and DML inside a function.

Instructor explanation:

> "This function adds a transaction and returns the new transaction ID, which is useful if the application needs to immediately reference the inserted row."

### Advanced_Operations.sql - Function `finance.transfer_between_accounts`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L37-L53`](./Advanced_Operations.sql#L37-L53)

Explanation:

This function transfers money from one account to another by creating two transaction rows: one negative transaction for the source account and one positive transaction for the destination account.

Key logic:

| SQL part | Meaning |
|---|---|
| `IF p_amount <= 0 THEN RAISE EXCEPTION` | Prevents invalid transfer amounts. |
| Looks up category named `Transfer` | Finds the transfer category. |
| Inserts `Transfer` category if missing | Makes the function resilient. |
| Inserts `Transfer out` with `-p_amount` | Records money leaving the first account. |
| Inserts `Transfer in` with `p_amount` | Records money entering the second account. |

Business meaning:

Transfers are not income or spending overall; they move money between a user's accounts. Recording both sides keeps account histories accurate.

Why this block exists:

It demonstrates multi-step business logic inside the database. Since PL/pgSQL functions execute within a transaction context, both rows are handled together by the caller's transaction.

Course requirement satisfied:

Function, conditional logic, exception handling, multiple inserts, transaction-style business operation.

Instructor explanation:

> "This function models a transfer as two transactions: a negative amount from the source account and a positive amount into the destination account. If the amount is not positive, the function raises an exception."

### Advanced_Operations.sql - Function `plans.run_recurring`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L55-L73`](./Advanced_Operations.sql#L55-L73)

Explanation:

This function processes active recurring rules whose `next_run_date` is due.

Key logic:

| SQL part | Meaning |
|---|---|
| `FOR r IN SELECT * FROM plans.recurring_rules ... LOOP` | Loops through due active rules. |
| Inserts into `finance.transactions` | Creates the actual transaction. |
| Updates `next_run_date` | Moves the rule forward after it runs. |
| `CASE frequency` | Adds 7 days, 1 month, or 1 year depending on rule frequency. |
| `v_count := v_count + 1` | Counts how many recurring transactions were created. |
| `RETURN v_count` | Returns the number of processed rules. |

Business meaning:

This simulates automatic scheduled payments or income.

Why this block exists:

It demonstrates procedural database logic that does more than a simple insert or select.

Course requirement satisfied:

PL/pgSQL function, loop, record variable, conditional `CASE`, insert, update.

Instructor explanation:

> "The recurring function scans active rules that are due, creates transactions for them, advances their next run date, and returns how many rules were processed."

### Advanced_Operations.sql - Trigger Function `finance.prevent_income_budget`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L75-L85`](./Advanced_Operations.sql#L75-L85)

Explanation:

This trigger function prevents budgets from being created for income categories.

Key logic:

| SQL part | Meaning |
|---|---|
| `SELECT kind INTO v_kind` | Finds whether the selected category is income or expense. |
| `IF v_kind <> 'expense' THEN RAISE EXCEPTION` | Rejects non-expense budgets. |
| `RETURN NEW` | Allows the insert/update if the category is valid. |

Business meaning:

Budgets are meant to control spending. Income categories like Salary should not have spending limits.

Why this block exists:

It enforces a business rule that cannot be fully captured by the `budgets` table alone.

Course requirement satisfied:

Trigger function, validation logic, exception handling.

Instructor explanation:

> "This trigger function checks the category kind before a budget is inserted or updated. If the category is income, it raises an exception."

### Advanced_Operations.sql - Trigger `trg_budget_expense_only`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L87-L89`](./Advanced_Operations.sql#L87-L89)

Explanation:

This trigger attaches `finance.prevent_income_budget()` to the `finance.budgets` table.

Key logic:

| SQL part | Meaning |
|---|---|
| `BEFORE INSERT OR UPDATE` | Runs before budget rows are saved. |
| `FOR EACH ROW` | Checks every affected row individually. |
| `EXECUTE FUNCTION finance.prevent_income_budget()` | Calls the validation function. |

Business meaning:

Every new or changed budget is validated automatically.

Why this block exists:

The trigger makes the validation function active.

Course requirement satisfied:

Trigger creation and row-level validation.

Instructor explanation:

> "The trigger is what actually runs the validation function before insert or update on budgets."

### Advanced_Operations.sql - Trigger Function `audit.log_transaction_change`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L91-L108`](./Advanced_Operations.sql#L91-L108)

Explanation:

This trigger function writes transaction changes into `audit.audit_log`.

Key logic:

| Operation | What is stored |
|---|---|
| `DELETE` | Stores `OLD` row data as JSONB. |
| `UPDATE` | Stores both `OLD` and `NEW` row data as JSONB. |
| `INSERT` | Stores `NEW` row data as JSONB. |

Important trigger variables:

| Variable | Meaning |
|---|---|
| `TG_OP` | The operation type: `INSERT`, `UPDATE`, or `DELETE`. |
| `TG_TABLE_SCHEMA` | Schema name of the changed table. |
| `TG_TABLE_NAME` | Table name of the changed table. |
| `OLD` | Row before change. |
| `NEW` | Row after change. |

Business meaning:

Financial transaction history should be traceable. This audit logic records changes for accountability.

Why this block exists:

It automatically stores historical row versions whenever transaction data changes.

Course requirement satisfied:

Audit logging, trigger function, JSONB, conditional trigger logic.

Instructor explanation:

> "This function checks the operation type and stores the old row, new row, or both in JSONB format inside the audit log."

### Advanced_Operations.sql - Trigger `trg_transactions_audit`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L110-L112`](./Advanced_Operations.sql#L110-L112)

Explanation:

This trigger attaches the audit function to the `finance.transactions` table.

Key logic:

| SQL part | Meaning |
|---|---|
| `AFTER INSERT OR UPDATE OR DELETE` | Runs after transaction changes. |
| `ON finance.transactions` | Applies to the transactions table. |
| `FOR EACH ROW` | Logs each changed row. |
| `EXECUTE FUNCTION audit.log_transaction_change()` | Calls the audit function. |

Business meaning:

Every transaction change is logged automatically after it succeeds.

Why this block exists:

The trigger activates transaction auditing.

Course requirement satisfied:

Audit trigger and row-level trigger execution.

Instructor explanation:

> "This trigger runs after any insert, update, or delete on transactions and records the change in the audit log."

### Advanced_Operations.sql - Trigger Function `plans.validate_recurring_rule`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L114-L122`](./Advanced_Operations.sql#L114-L122)

Explanation:

This trigger function validates recurring rules. If an active rule has a `next_run_date` more than five years in the past, it automatically sets `is_active` to `FALSE`.

Key logic:

| SQL part | Meaning |
|---|---|
| `NEW.is_active` | Checks only active rules. |
| `NEW.next_run_date < CURRENT_DATE - INTERVAL '5 years'` | Detects very old due dates. |
| `NEW.is_active := FALSE` | Automatically deactivates outdated rules. |
| `RETURN NEW` | Saves the adjusted row. |

Business meaning:

Old recurring rules should not accidentally generate years of old transactions.

Why this block exists:

It protects data quality for recurring schedules.

Course requirement satisfied:

Trigger function, date logic, automatic row modification.

Instructor explanation:

> "This function prevents extremely old active recurring rules from staying active by automatically deactivating them."

### Advanced_Operations.sql - Trigger `trg_recurring_rule_validate`

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L124-L126`](./Advanced_Operations.sql#L124-L126)

Explanation:

This trigger attaches `plans.validate_recurring_rule()` to the `plans.recurring_rules` table.

Key logic:

| SQL part | Meaning |
|---|---|
| `BEFORE INSERT OR UPDATE` | Runs before a recurring rule is saved. |
| `FOR EACH ROW` | Checks each rule individually. |
| `EXECUTE FUNCTION plans.validate_recurring_rule()` | Calls validation logic. |

Business meaning:

Recurring rules are cleaned as they are inserted or updated.

Why this block exists:

It activates recurring-rule validation.

Course requirement satisfied:

Trigger and validation rule.

Instructor explanation:

> "The trigger makes sure each recurring rule is validated before it is saved."

### Advanced_Operations.sql - Indexes

Source: [`Advanced_Operations.sql`](./Advanced_Operations.sql)  
Approx. lines: [`Advanced_Operations.sql#L128-L131`](./Advanced_Operations.sql#L128-L131)

Explanation:

This block creates indexes to improve query performance.

Indexes:

| Index | Purpose |
|---|---|
| `idx_transactions_account_date` on `(account_id, txn_date)` | Speeds up account/date transaction searches. |
| `idx_transactions_category_date` on `(category_id, txn_date)` | Speeds up category/date aggregations. |
| `idx_budgets_user_month` on `(user_id, month_start)` | Speeds up budget lookup by user and month. |
| `idx_active_recurring_next_run` on `next_run_date WHERE is_active` | Partial index for active recurring rules only. |

SQL concepts used:

`CREATE INDEX IF NOT EXISTS`, composite indexes, partial index.

Business meaning:

Finance reports often filter by account, date, category, user, month, and active recurring rules.

Why this block exists:

It improves performance for common reporting and scheduled-processing queries.

Course requirement satisfied:

Indexes and performance optimization.

Instructor explanation:

> "These indexes match the most common filters in the project. The recurring-rule index is partial, so it only indexes active rules and stays smaller."

## 7. DQL.sql - Business Queries

### DQL.sql - Query 1: Monthly Spending by Category

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L3-L12`](./DQL.sql#L3-L12)

Original heading:

```sql
-- 1. INNER JOIN: monthly spending by category for each user.
```

Explanation:

This query calculates how much each user spent per category per month.

Key logic:

| SQL part | Meaning |
|---|---|
| `INNER JOIN finance.accounts a ON a.user_id = u.user_id` | Connects users to their accounts. |
| `INNER JOIN finance.transactions t ON t.account_id = a.account_id` | Connects accounts to transactions. |
| `INNER JOIN ref.categories c ON c.category_id = t.category_id` | Gets category names. |
| `WHERE t.amount < 0` | Keeps only expenses. |
| `date_trunc('month', t.txn_date)::date` | Groups transactions by month. |
| `SUM(-t.amount)` | Converts negative expenses to positive spending totals. |
| `GROUP BY` | Groups by user, month, and category. |
| `ORDER BY month_start, total_spent DESC` | Sorts by month and highest spending. |

Business meaning:

This report shows where each user spends money each month.

Why this query exists:

It demonstrates multi-table `INNER JOIN`, aggregation, date grouping, and sorting.

Course requirement satisfied:

`INNER JOIN`, `GROUP BY`, `SUM`, `ORDER BY`, date function.

Instructor explanation:

> "If asked, I would say this query joins users, accounts, transactions, and categories to calculate how much each user spent per category per month."

### DQL.sql - Query 2: Budget vs Actual Spending

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L14-L25`](./DQL.sql#L14-L25)

Original heading:

```sql
-- 2. LEFT JOIN: budget vs actual, including categories with no spending.
```

Explanation:

This query compares budget limits with actual spending and keeps budgets even when no matching spending exists.

Key logic:

| SQL part | Meaning |
|---|---|
| Starts from `finance.budgets b` | Every budget should appear. |
| `JOIN ref.categories c` | Adds category name. |
| `LEFT JOIN finance.accounts a` | Finds accounts for the budget's user. |
| `LEFT JOIN finance.transactions t` | Matches spending transactions. |
| `t.amount < 0` | Only expenses count as spending. |
| Matching `date_trunc('month', t.txn_date)` to `b.month_start` | Compares spending in the same month. |
| `COALESCE(SUM(-t.amount),0)` | Shows zero instead of null if no spending exists. |
| `remaining_amount` | Budget limit minus actual spending. |

Business meaning:

This report answers whether users stayed within budget.

Why this query exists:

It demonstrates `LEFT JOIN` and shows how missing matching rows can still produce useful report rows.

Course requirement satisfied:

`LEFT JOIN`, aggregation, `COALESCE`, date matching, budget report.

Instructor explanation:

> "If asked, I would say this query starts from budgets and left joins transactions, so categories with no spending still appear with actual spending as zero."

### DQL.sql - Query 3: Budgets Compared With Spending Months

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L27-L40`](./DQL.sql#L27-L40)

Original heading:

```sql
-- 3. FULL OUTER JOIN: compare months that have budgets vs months that have spending.
```

Explanation:

This query compares budget records against actual spending records, including both:

| Situation | Why it appears |
|---|---|
| Budget exists and spending exists | Shows planned vs actual. |
| Budget exists but spending does not | Shows unused or unspent budget. |
| Spending exists but budget does not | Shows spending without a planned budget. |

Key logic:

| SQL part | Meaning |
|---|---|
| `WITH spending AS (...)` | Creates a Common Table Expression with monthly spending by user/category/month. |
| `FULL OUTER JOIN spending s` | Keeps rows from both budgets and spending. |
| `COALESCE(b.user_id, s.user_id)` | Chooses whichever side has a value. |
| Join condition matches user, category, and month | Aligns budgets with actual spending. |

Business meaning:

This report helps find both budget coverage and missing budgets.

Why this query exists:

It demonstrates `FULL OUTER JOIN` and CTE usage.

Course requirement satisfied:

`FULL OUTER JOIN`, CTE, aggregation, `COALESCE`.

Instructor explanation:

> "If asked, I would say the CTE first calculates actual spending, then the full outer join compares it with budgets while keeping unmatched rows from both sides."

### DQL.sql - Query 4: Latest Transaction Date Per User

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L42-L47`](./DQL.sql#L42-L47)

Original heading:

```sql
-- 4. Scalar subquery: latest transaction date per user.
```

Explanation:

This query returns each user and the latest transaction date connected to that user's accounts.

Key logic:

| SQL part | Meaning |
|---|---|
| Outer query selects users | One result row per user. |
| Subquery calculates `MAX(t.txn_date)` | Finds the latest transaction date. |
| Subquery joins accounts and transactions | Finds transactions for the user's accounts. |
| `WHERE a.user_id = u.user_id` | Connects the subquery to the current user. |

Business meaning:

This can show how recently each user has financial activity.

Why this query exists:

It demonstrates a scalar subquery that returns one value per outer row.

Course requirement satisfied:

Scalar subquery, aggregate `MAX`, join inside subquery.

Instructor explanation:

> "If asked, I would say the outer query lists users, and the scalar subquery finds the latest transaction date for each user's accounts."

### DQL.sql - Query 5: Users Who Overspent a Budget

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L49-L55`](./DQL.sql#L49-L55)

Original heading:

```sql
-- 5. EXISTS subquery: users who overspent at least one budget.
```

Explanation:

This query returns users who have at least one budget where actual spending is greater than the budget limit.

Key logic:

| SQL part | Meaning |
|---|---|
| `SELECT DISTINCT u.user_id, u.full_name` | Lists each overspending user once. |
| `WHERE EXISTS (...)` | Checks whether at least one matching overspent budget exists. |
| Uses `reporting.budget_vs_actual` | Reuses the view from `DDL.sql`. |
| `actual_spending > limit_amount` | Defines overspending. |

Business meaning:

This is a useful alert-style query for users who exceeded any budget.

Why this query exists:

It demonstrates `EXISTS` and view reuse.

Course requirement satisfied:

`EXISTS` subquery, view usage, business rule query.

Instructor explanation:

> "If asked, I would say this query uses `EXISTS` to check whether a user has at least one budget where spending is above the limit."

### DQL.sql - Query 6: Transactions Above the User's Monthly Average Expense

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L57-L69`](./DQL.sql#L57-L69)

Original heading:

```sql
-- 6. Correlated subquery: transactions above the user's average expense for that month.
```

Explanation:

This query finds expense transactions that are larger than that user's average expense in the same month.

Key logic:

| SQL part | Meaning |
|---|---|
| Outer query selects expense transactions | Only negative amounts are considered. |
| Joins accounts to know the user | Each transaction is connected to a user through account. |
| Correlated subquery calculates `AVG(-t2.amount)` | Calculates average expense for the same user and month. |
| `a2.user_id = a.user_id` | Correlates the subquery to the outer user's row. |
| Matching `date_trunc('month', ...)` | Compares within the same month. |
| `-t.amount > average` | Returns unusually large expenses. |

Business meaning:

This query can identify unusually high expenses for a user.

Why this query exists:

It demonstrates a correlated subquery, where the inner query depends on values from the outer query.

Course requirement satisfied:

Correlated subquery, aggregate `AVG`, date grouping logic, comparison.

Instructor explanation:

> "If asked, I would say this query finds expenses that are above the user's own average expense for that same month, so it is personalized rather than using a global average."

### DQL.sql - Query 7: Top Merchants by Total Spending

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L71-L78`](./DQL.sql#L71-L78)

Original heading:

```sql
-- 7. Top merchants by total spending.
```

Explanation:

This query returns the 20 merchants with the highest total spending.

Key logic:

| SQL part | Meaning |
|---|---|
| Joins transactions to merchants | Gets merchant names. |
| `WHERE t.amount < 0` | Only expenses count. |
| `SUM(-t.amount)` | Calculates total spending as a positive number. |
| `COUNT(*)` | Counts transactions per merchant. |
| `GROUP BY m.name` | One row per merchant. |
| `ORDER BY total_spending DESC` | Highest spending first. |
| `LIMIT 20` | Shows only the top 20. |

Business meaning:

This report shows where users spend the most money overall.

Why this query exists:

It demonstrates aggregation, grouping, sorting, and limiting.

Course requirement satisfied:

Join, `GROUP BY`, `SUM`, `COUNT`, `ORDER BY`, `LIMIT`.

Instructor explanation:

> "If asked, I would say this query ranks merchants by total expense amount and also counts how many transactions each merchant has."

### DQL.sql - Query 8: Function Demo

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L80-L81`](./DQL.sql#L80-L81)

Original heading:

```sql
-- 8. Function demo.
```

Explanation:

This query calls:

```sql
SELECT plans.run_recurring(CURRENT_DATE);
```

It runs the recurring transaction function using the current date.

Business meaning:

Any active recurring rules due on or before the current date can generate actual transaction rows.

Why this query exists:

It demonstrates calling a database function from SQL.

Course requirement satisfied:

Function execution and advanced PostgreSQL logic.

Instructor explanation:

> "If asked, I would say this line demonstrates my recurring transaction function. It processes rules that are due as of the current date and returns how many it processed."

### DQL.sql - Query 9A: Index Performance Proof for Account and Date

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L83-L87`](./DQL.sql#L83-L87)

Original heading:

```sql
-- 9. Index performance proof examples: run before and after indexes if testing manually.
```

Explanation:

This query uses `EXPLAIN ANALYZE` to measure the execution plan and runtime for filtering transactions by account and date range.

Key logic:

| SQL part | Meaning |
|---|---|
| `EXPLAIN ANALYZE` | Runs the query and shows the execution plan and timing. |
| `WHERE account_id = 10` | Filters by one account. |
| `txn_date BETWEEN ...` | Filters transactions in 2025. |
| Index supported by `idx_transactions_account_date` | The index from `Advanced_Operations.sql` should help this query. |

Business meaning:

A finance app often needs to show transactions for one account within a date range.

Why this query exists:

It proves the value of the account/date index.

Course requirement satisfied:

`EXPLAIN ANALYZE`, indexing, performance testing.

Instructor explanation:

> "If asked, I would say this is a performance test. The query matches the `(account_id, txn_date)` index, so PostgreSQL can search account transactions more efficiently."

### DQL.sql - Query 9B: Index Performance Proof for Category Aggregation

Source: [`DQL.sql`](./DQL.sql)  
Approx. lines: [`DQL.sql#L88-L91`](./DQL.sql#L88-L91)

Explanation:

This query uses `EXPLAIN ANALYZE` to measure a category-based aggregation over transactions from 2025 onward.

Key logic:

| SQL part | Meaning |
|---|---|
| `EXPLAIN ANALYZE` | Shows runtime and query plan. |
| `SELECT category_id, SUM(amount)` | Aggregates transaction totals by category. |
| `WHERE txn_date >= DATE '2025-01-01'` | Filters by date. |
| `GROUP BY category_id` | Produces one row per category. |
| Supported by `idx_transactions_category_date` | The category/date index can help category-date reporting. |

Business meaning:

This supports reports like total spending or income by category after a certain date.

Why this query exists:

It demonstrates performance analysis for grouped reporting queries.

Course requirement satisfied:

`EXPLAIN ANALYZE`, aggregation, indexing.

Instructor explanation:

> "If asked, I would say this query checks performance for category-based reporting, which is one of the main analytical needs of the project."

## 8. generate_csv_data.py - CSV Data Generator

### generate_csv_data.py - Imports, Output Folder, Random Seed

Source: [`data/generate_csv_data.py`](./data/generate_csv_data.py)  
Approx. lines: [`data/generate_csv_data.py#L1-L5`](./data/generate_csv_data.py#L1-L5)

Explanation:

This script imports standard Python modules and defines the output folder:

| Code | Meaning |
|---|---|
| `import csv, random, datetime` | Imports modules for CSV writing, random generation, and dates. |
| `from pathlib import Path` | Handles file paths safely. |
| `out = Path(__file__).resolve().parents[1] / 'data'` | Sets output to the project `data` folder. |
| `out.mkdir(exist_ok=True)` | Creates the folder if it does not exist. |
| `random.seed(42)` | Makes random generation reproducible. |

Business meaning:

The project can regenerate consistent test data.

Why this block exists:

It prepares the CSV output location and makes data generation deterministic.

Course requirement satisfied:

Generated data and reproducibility.

Instructor explanation:

> "The generator writes CSV files into the data folder. The random seed makes the result reproducible, although this script mostly uses deterministic formulas."

### generate_csv_data.py - Generate `users.csv`

Source: [`data/generate_csv_data.py`](./data/generate_csv_data.py)  
Approx. lines: [`data/generate_csv_data.py#L6-L10`](./data/generate_csv_data.py#L6-L10)

Explanation:

This block creates `users.csv`.

Key logic:

| Code | Meaning |
|---|---|
| `with open(out/'users.csv','w',newline='') as f:` | Opens the users CSV for writing. |
| `w.writerow(['user_id','full_name','email','role'])` | Writes the header row. |
| `for i in range(1,1001):` | Creates 1,000 users. |
| Role expression | First 20 users are admins, next 60 are stakeholders, remaining users are regular users. |
| `w.writerow([...])` | Writes each user row. |

Business meaning:

This mirrors the users generated in `DML.sql`.

Why this block exists:

It provides CSV-format test data for user records.

Course requirement satisfied:

CSV data generation and sample data preparation.

Instructor explanation:

> "This Python block creates a users CSV with the same role distribution as the SQL data: admins, stakeholders, and regular users."

### generate_csv_data.py - Generate `transactions.csv`

Source: [`data/generate_csv_data.py`](./data/generate_csv_data.py)  
Approx. lines: [`data/generate_csv_data.py#L11-L16`](./data/generate_csv_data.py#L11-L16)

Explanation:

This block creates `transactions.csv` with 12,000 generated transaction rows.

Key logic:

| Code | Meaning |
|---|---|
| Header row | Defines columns: `txn_id`, `account_id`, `category_id`, `merchant_id`, `txn_date`, `description`, `amount`. |
| `start=datetime.date(2025,1,1)` | Starts generated dates at January 1, 2025. |
| `for i in range(1,12001):` | Creates 12,000 transactions. |
| `income = i % 5 == 0` | Every fifth transaction is income. |
| Account/category formulas | Distribute data across accounts and categories. |
| Empty merchant for income | Income rows do not use merchant IDs. |
| Positive income, negative expense | Matches the database's signed amount design. |

Business meaning:

The CSV file provides a realistic transaction dataset for reports and testing.

Why this block exists:

It supports generated testing data outside the database.

Course requirement satisfied:

CSV generation, generated data, test dataset.

Instructor explanation:

> "The transaction generator creates 12,000 rows. Every fifth row is income, and the other rows are expenses, so the reports have both inflow and outflow data."

### generate_csv_data.py - Completion Message

Source: [`data/generate_csv_data.py`](./data/generate_csv_data.py)  
Approx. lines: [`data/generate_csv_data.py#L17`](./data/generate_csv_data.py#L17)

Explanation:

The final line prints where the CSV data was generated.

Why this block exists:

It gives the user confirmation after running the script.

Course requirement satisfied:

Usability for data generation.

Instructor explanation:

> "The script prints the output folder so I can confirm where the CSV files were created."

## 9. CSV Files - Generated Data

### data/users.csv

Source: [`data/users.csv`](./data/users.csv)  
Approx. lines: [`data/users.csv#L1-L1001`](./data/users.csv#L1-L1001)

Explanation:

This CSV contains 1,000 generated users plus one header row.

Header:

```csv
user_id,full_name,email,role
```

Columns:

| Column | Meaning |
|---|---|
| `user_id` | User identifier. |
| `full_name` | Generated name such as `User 1`. |
| `email` | Generated email such as `user1@financehub.test`. |
| `role` | User role: `admin`, `stakeholder`, or `user`. |

Business meaning:

This file supports testing user-related tables and relationships.

How it supports the project:

It mirrors the user-generation logic in `DML.sql` and can be used to demonstrate generated data outside SQL.

Course requirement satisfied:

CSV data, generated sample data, user population.

Instructor explanation:

> "This CSV contains generated users. It is useful if I want to show the dataset outside PostgreSQL or explain how sample users were created."

### data/transactions.csv

Source: [`data/transactions.csv`](./data/transactions.csv)  
Approx. lines: [`data/transactions.csv#L1-L12001`](./data/transactions.csv#L1-L12001)

Explanation:

This CSV contains 12,000 generated transactions plus one header row.

Header:

```csv
txn_id,account_id,category_id,merchant_id,txn_date,description,amount
```

Columns:

| Column | Meaning |
|---|---|
| `txn_id` | Transaction identifier. |
| `account_id` | Account connected to the transaction. |
| `category_id` | Category connected to the transaction. |
| `merchant_id` | Merchant ID, blank for income rows. |
| `txn_date` | Transaction date in 2025. |
| `description` | Either `Monthly income` or `Daily expense`. |
| `amount` | Positive for income, negative for expenses. |

Business meaning:

This file provides a large transaction dataset for analytics and performance testing.

How it supports the project:

It matches the transaction-generation idea in `DML.sql` and demonstrates that the project can work with external generated data files.

Course requirement satisfied:

CSV data, generated transaction data, testing support.

Instructor explanation:

> "This CSV stores generated transaction test data. Positive amounts represent income, and negative amounts represent expenses, which matches the database design."

## 10. ERD and Documentation Files

### ERD.drawio.png

Source: [`ERD.drawio.png`](./ERD.drawio.png)

Explanation:

This image is the visual entity-relationship diagram for the Personal Finance Hub. It shows the main conceptual entities and relationships, including:

| Entity in ERD | Related implemented table |
|---|---|
| Users | `auth.users` |
| Accounts | `finance.accounts` |
| Transactions | `finance.transactions` |
| Categories | `ref.categories` |
| Merchants | `ref.merchants` |
| Budgets | `finance.budgets` |
| Recurring Rules | `plans.recurring_rules` |
| Saving Goals | `plans.goals` |
| Loans | `plans.loans` |
| Loan Payments | `plans.loan_payments` |

Business meaning:

The ERD gives a visual overview of the system before looking at SQL code. It shows that users own accounts, accounts have transactions, transactions are categorized and may involve merchants, and users can also have budgets, recurring rules, goals, loans, and loan payments.

How to explain differences:

The ERD is a conceptual design artifact. The final implemented SQL in `DDL.sql` is the authoritative physical design. Some attribute names in the ERD are conceptual, while the final database uses implementation-specific names such as `txn_id`, `txn_date`, `month_start`, `goal_name`, and `limit_amount`.

Course requirement satisfied:

ER modeling, relationship design, and visual schema documentation.

Instructor explanation:

> "The ERD shows the high-level design and relationships. The SQL DDL is the final implementation, while the ERD helps explain the database visually."

### README.pdf

Source: [`README.pdf`](./README.pdf)

Explanation:

This is a supporting project documentation PDF. In this workspace, the PDF text was not directly extractable with the available command-line tools, so this guide focuses on the readable source files: SQL, Python, CSV, and the ERD image.

How to use it in explanation:

Use this file as the general project handout or overview if your instructor asks for project documentation.

Course requirement satisfied:

Project documentation.

Instructor explanation:

> "The README PDF is supporting documentation. For code-level explanation, I use the SQL files and this code guide."

### Project Learning Summary.pdf

Source: [`Project Learning Summary.pdf`](./Project%20Learning%20Summary.pdf)

Explanation:

This is a supporting learning-summary PDF. Like the README PDF, its text was not extractable in the local tool environment, so the code guide does not quote or depend on its contents.

How to use it in explanation:

Use it to discuss what was learned from the project, while using this guide to explain the code line by line.

Course requirement satisfied:

Reflection / learning summary documentation.

Instructor explanation:

> "The learning summary is separate from the code. It describes the learning process, while this guide explains the implementation details."

## 11. End-to-End Story to Tell the Instructor

Use this concise explanation if asked to summarize the whole project:

> "Personal Finance Hub is a PostgreSQL database for personal finance tracking. I designed schemas for users, reference data, finance records, planning records, audit logs, and reporting. The DDL file creates normalized tables with primary keys, foreign keys, unique constraints, check constraints, and views. The DML file inserts more than 10,000 generated rows so the database has realistic test data. The advanced operations file adds PL/pgSQL functions, triggers, audit logging, validation logic, and indexes. The DQL file demonstrates business queries using joins, subqueries, grouping, views, function calls, and `EXPLAIN ANALYZE` performance checks."

## 12. Common Instructor Questions and Answers

### Why did you use multiple schemas?

Answer:

> "I used schemas to organize the database by responsibility. For example, `auth` stores users, `finance` stores accounts and transactions, `plans` stores future financial planning features, `audit` stores logs, and `reporting` stores views."

### Why are transaction expenses stored as negative amounts?

Answer:

> "Using signed amounts makes calculations easier. Income is positive, expenses are negative, and `SUM(amount)` gives net cashflow. When I want total spending as a positive number, I use `SUM(-amount)` for negative rows."

### Why do budgets use `month_start`?

Answer:

> "Budgets are monthly, so `month_start` represents the first day of the month. The check constraint guarantees consistency by preventing dates like the 15th from being used as budget month identifiers."

### Why use `LEFT JOIN` in budget reports?

Answer:

> "A budget should appear even if there are no transactions yet. `LEFT JOIN` keeps the budget row and `COALESCE` turns missing spending into zero."

### Why use `FULL OUTER JOIN`?

Answer:

> "The full outer join shows both sides of the comparison: budgets without spending and spending without budgets. That helps identify missing planning or unused budgets."

### Why use views?

Answer:

> "Views store reusable reporting logic. Instead of rewriting the same monthly cashflow or budget-vs-actual query, I can query the view directly."

### Why use triggers?

Answer:

> "Triggers enforce automatic behavior. One trigger prevents invalid income budgets, another logs every transaction insert/update/delete, and another validates old recurring rules."

### Why use JSONB in the audit log?

Answer:

> "JSONB lets the audit log store a full copy of the old or new row without creating separate audit columns for every transaction column."

### Why use indexes?

Answer:

> "Indexes improve performance for common filters, such as transactions by account/date, transactions by category/date, budgets by user/month, and active recurring rules by next run date."

### What is the difference between DML-generated data and CSV-generated data?

Answer:

> "The DML file inserts generated data directly inside PostgreSQL using `generate_series`. The Python script generates CSV files with similar test data, which can be used for external data-loading demonstrations or dataset inspection."

## 13. Quick File-by-File Summary

| File | Main role | Best one-sentence explanation |
|---|---|---|
| [`DDL.sql`](./DDL.sql) | Structure | Creates schemas, tables, constraints, keys, relationships, and reporting views. |
| [`DML.sql`](./DML.sql) | Data | Populates the database with thousands of generated sample rows. |
| [`Advanced_Operations.sql`](./Advanced_Operations.sql) | Advanced logic | Adds functions, triggers, audit logging, validation rules, and indexes. |
| [`DQL.sql`](./DQL.sql) | Queries | Demonstrates reporting and analytical SQL queries. |
| [`data/generate_csv_data.py`](./data/generate_csv_data.py) | Data generator | Generates users and transactions CSV files. |
| [`data/users.csv`](./data/users.csv) | CSV data | Contains 1,000 generated users plus header. |
| [`data/transactions.csv`](./data/transactions.csv) | CSV data | Contains 12,000 generated transactions plus header. |
| [`ERD.drawio.png`](./ERD.drawio.png) | ERD | Visualizes the conceptual entity relationships. |
| [`README.pdf`](./README.pdf) | Documentation | Supporting project README. |
| [`Project Learning Summary.pdf`](./Project%20Learning%20Summary.pdf) | Documentation | Supporting learning/reflection summary. |

## 14. Best Demo Flow

1. Show [`ERD.drawio.png`](./ERD.drawio.png) first to explain the idea visually.
2. Open [`DDL.sql`](./DDL.sql) and explain schemas, tables, keys, constraints, and views.
3. Open [`DML.sql`](./DML.sql) and explain generated test data.
4. Open [`Advanced_Operations.sql`](./Advanced_Operations.sql) and explain functions, triggers, audit logging, and indexes.
5. Open [`DQL.sql`](./DQL.sql) and run the queries one by one.
6. Mention [`data/generate_csv_data.py`](./data/generate_csv_data.py) and the CSV files as supporting generated data artifacts.

Final explanation:

> "The project starts with a normalized relational schema, fills it with large generated data, adds advanced PostgreSQL logic, and then demonstrates business reporting queries that answer realistic personal finance questions."
