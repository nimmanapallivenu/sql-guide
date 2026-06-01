# SQL Transactions

## Table of Contents
1. [Introduction to Transactions](#introduction-to-transactions)
2. [ACID Properties](#acid-properties)
3. [Transaction Control Commands](#transaction-control-commands)
4. [Transaction Isolation Levels](#transaction-isolation-levels)
5. [Locking Mechanisms](#locking-mechanisms)
6. [Deadlocks](#deadlocks)
7. [Savepoints](#savepoints)
8. [Distributed Transactions](#distributed-transactions)
9. [Transaction Best Practices](#transaction-best-practices)

---

## Introduction to Transactions

A **transaction** is a logical unit of work that contains one or more SQL statements. All statements in a transaction either complete successfully (commit) or fail together (rollback).

### Transaction Lifecycle

```
┌──────────────────────────────────────────────────────────┐
│              TRANSACTION LIFECYCLE                        │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────┐                                         │
│  │   BEGIN     │  Start transaction                      │
│  │ TRANSACTION │                                         │
│  └──────┬──────┘                                         │
│         │                                                 │
│         ▼                                                 │
│  ┌─────────────┐                                         │
│  │   Execute   │  Run SQL statements                     │
│  │ Statements  │  (INSERT, UPDATE, DELETE)               │
│  └──────┬──────┘                                         │
│         │                                                 │
│         ▼                                                 │
│    ┌────────┐                                            │
│    │ Error? │                                            │
│    └───┬─┬──┘                                            │
│        │ │                                                │
│    No  │ │  Yes                                          │
│        │ │                                                │
│        ▼ ▼                                                │
│  ┌────────┐  ┌──────────┐                               │
│  │ COMMIT │  │ ROLLBACK │                               │
│  └────┬───┘  └────┬─────┘                               │
│       │           │                                       │
│       ▼           ▼                                       │
│  [Success]   [Cancelled]                                 │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Why Use Transactions?

```
┌──────────────────────────────────────────────────────────┐
│              TRANSACTION BENEFITS                         │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ✅ Data Integrity                                       │
│     - Ensure all-or-nothing execution                    │
│     - Maintain consistency                               │
│                                                           │
│  ✅ Concurrency Control                                  │
│     - Handle multiple users                              │
│     - Prevent conflicts                                  │
│                                                           │
│  ✅ Error Recovery                                       │
│     - Rollback on failure                                │
│     - Maintain valid state                               │
│                                                           │
│  ✅ Business Logic                                       │
│     - Group related operations                           │
│     - Enforce business rules                             │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Sample Tables

```sql
-- Create sample tables for examples
CREATE TABLE accounts (
    account_id INT PRIMARY KEY AUTO_INCREMENT,
    account_number VARCHAR(20) NOT NULL UNIQUE,
    customer_name VARCHAR(100) NOT NULL,
    balance DECIMAL(15,2) NOT NULL DEFAULT 0.00,
    account_type VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE transactions (
    transaction_id INT PRIMARY KEY AUTO_INCREMENT,
    from_account_id INT,
    to_account_id INT,
    amount DECIMAL(15,2) NOT NULL,
    transaction_type VARCHAR(20) NOT NULL,
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'pending',
    FOREIGN KEY (from_account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (to_account_id) REFERENCES accounts(account_id)
);

CREATE TABLE audit_log (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    table_name VARCHAR(50),
    operation VARCHAR(20),
    record_id INT,
    old_value TEXT,
    new_value TEXT,
    changed_by VARCHAR(50),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert sample data
INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES 
    ('ACC001', 'John Doe', 5000.00, 'checking'),
    ('ACC002', 'Jane Smith', 3000.00, 'savings'),
    ('ACC003', 'Bob Johnson', 10000.00, 'checking');
```

---

## ACID Properties

ACID ensures reliable transaction processing.

### Atomicity

**All or Nothing** - Either all operations succeed or all fail.

```sql
-- Example: Money transfer (Atomicity)
START TRANSACTION;

-- Deduct from source account
UPDATE accounts 
SET balance = balance - 500.00 
WHERE account_id = 1;

-- Add to destination account
UPDATE accounts 
SET balance = balance + 500.00 
WHERE account_id = 2;

-- If any operation fails, rollback both
-- If all succeed, commit both
COMMIT;
```

```
┌──────────────────────────────────────────────────────────┐
│                    ATOMICITY                              │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Scenario 1: Success                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐          │
│  │ Deduct   │───▶│   Add    │───▶│  COMMIT  │          │
│  │  $500    │ ✓  │  $500    │ ✓  │   Both   │          │
│  └──────────┘    └──────────┘    └──────────┘          │
│                                                           │
│  Scenario 2: Failure                                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐          │
│  │ Deduct   │───▶│   Add    │───▶│ ROLLBACK │          │
│  │  $500    │ ✓  │  $500    │ ✗  │   Both   │          │
│  └──────────┘    └──────────┘    └──────────┘          │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Consistency

**Valid State** - Database moves from one valid state to another.

```sql
-- Example: Maintain balance constraints (Consistency)
START TRANSACTION;

-- Check balance before transfer
DECLARE @source_balance DECIMAL(15,2);
SELECT @source_balance = balance FROM accounts WHERE account_id = 1;

IF @source_balance >= 500.00
BEGIN
    -- Perform transfer
    UPDATE accounts SET balance = balance - 500.00 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 500.00 WHERE account_id = 2;
    
    -- Verify total balance unchanged
    DECLARE @total_before DECIMAL(15,2) = 8000.00;
    DECLARE @total_after DECIMAL(15,2);
    SELECT @total_after = SUM(balance) FROM accounts;
    
    IF @total_before = @total_after
        COMMIT;
    ELSE
        ROLLBACK;
END
ELSE
BEGIN
    ROLLBACK;
    RAISERROR('Insufficient funds', 16, 1);
END
```

### Isolation

**Concurrent Transactions** - Transactions don't interfere with each other.

```sql
-- Example: Isolation levels prevent interference

-- Transaction 1
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
-- Not yet committed

-- Transaction 2 (running concurrently)
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 1;
-- Sees old or new value depending on isolation level
COMMIT;

-- Transaction 1 continues
COMMIT;
```

```
┌──────────────────────────────────────────────────────────┐
│                    ISOLATION                              │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Transaction 1          Transaction 2                     │
│  ─────────────          ─────────────                     │
│  BEGIN                                                    │
│  UPDATE balance                                           │
│  (not committed)        BEGIN                             │
│                         SELECT balance                    │
│                         (sees old value)                  │
│                         COMMIT                            │
│  COMMIT                                                   │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Durability

**Permanent Changes** - Committed changes survive system failures.

```sql
-- Example: Durability ensures persistence
START TRANSACTION;

UPDATE accounts SET balance = balance + 1000 WHERE account_id = 1;

-- Record in transaction log
INSERT INTO audit_log (table_name, operation, record_id)
VALUES ('accounts', 'UPDATE', 1);

COMMIT;  -- Changes written to disk, survive crashes
```

---

## Transaction Control Commands

### BEGIN TRANSACTION

Start a new transaction.

```sql
-- MySQL
START TRANSACTION;
-- or
BEGIN;

-- SQL Server
BEGIN TRANSACTION;
-- or
BEGIN TRAN;

-- PostgreSQL
BEGIN;
-- or
BEGIN TRANSACTION;

-- Oracle
-- Implicit - no BEGIN needed
```

### COMMIT

Save all changes permanently.

```sql
-- Example 1: Simple commit
START TRANSACTION;

INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES ('ACC004', 'Alice Brown', 2000.00, 'savings');

COMMIT;  -- Changes are permanent

-- Example 2: Conditional commit
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;

IF @@ROWCOUNT > 0
    COMMIT;
ELSE
    ROLLBACK;
```

### ROLLBACK

Undo all changes in the transaction.

```sql
-- Example 1: Explicit rollback
START TRANSACTION;

DELETE FROM accounts WHERE account_id = 1;

-- Oops, wrong account!
ROLLBACK;  -- Changes undone

-- Example 2: Rollback on error
START TRANSACTION;

BEGIN TRY
    UPDATE accounts SET balance = balance - 5000 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 5000 WHERE account_id = 2;
    COMMIT;
END TRY
BEGIN CATCH
    ROLLBACK;
    PRINT 'Transaction failed: ' + ERROR_MESSAGE();
END CATCH;
```

### Auto-commit Mode

```sql
-- MySQL: Check auto-commit status
SELECT @@autocommit;  -- 1 = ON, 0 = OFF

-- Disable auto-commit
SET autocommit = 0;

-- Enable auto-commit
SET autocommit = 1;

-- SQL Server: Implicit transactions
SET IMPLICIT_TRANSACTIONS ON;  -- Manual commit required
SET IMPLICIT_TRANSACTIONS OFF; -- Auto-commit
```

---

## Transaction Isolation Levels

Isolation levels control how transactions interact with each other.

### Isolation Level Hierarchy

```
┌──────────────────────────────────────────────────────────┐
│            ISOLATION LEVELS (Strictest to Loosest)        │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  SERIALIZABLE          ▲                                  │
│  (Highest Isolation)   │  More Isolation                  │
│                        │  Less Concurrency                │
│  REPEATABLE READ       │  Fewer Anomalies                 │
│                        │                                   │
│  READ COMMITTED        │                                   │
│                        │                                   │
│  READ UNCOMMITTED      │  Less Isolation                  │
│  (Lowest Isolation)    ▼  More Concurrency                │
│                           More Anomalies                  │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Isolation Level Comparison

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|------------|---------------------|--------------|
| **READ UNCOMMITTED** | ✗ Possible | ✗ Possible | ✗ Possible |
| **READ COMMITTED** | ✓ Prevented | ✗ Possible | ✗ Possible |
| **REPEATABLE READ** | ✓ Prevented | ✓ Prevented | ✗ Possible |
| **SERIALIZABLE** | ✓ Prevented | ✓ Prevented | ✓ Prevented |

### READ UNCOMMITTED

Lowest isolation level - can read uncommitted changes.

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

START TRANSACTION;

-- Can see uncommitted changes from other transactions
SELECT * FROM accounts WHERE account_id = 1;
-- May see "dirty" data that gets rolled back

COMMIT;

-- Example: Dirty Read Problem
-- Transaction 1
START TRANSACTION;
UPDATE accounts SET balance = 10000 WHERE account_id = 1;
-- Not committed yet

-- Transaction 2 (READ UNCOMMITTED)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 1;
-- Sees 10000 (uncommitted value)
COMMIT;

-- Transaction 1
ROLLBACK;  -- Transaction 2 saw invalid data!
```

### READ COMMITTED

Default level - only reads committed data.

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

START TRANSACTION;

-- Only sees committed changes
SELECT * FROM accounts WHERE account_id = 1;

COMMIT;

-- Example: Prevents Dirty Reads
-- Transaction 1
START TRANSACTION;
UPDATE accounts SET balance = 10000 WHERE account_id = 1;
-- Not committed yet

-- Transaction 2 (READ COMMITTED)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
SELECT balance FROM accounts WHERE account_id = 1;
-- Sees old value (5000), waits or sees committed value
COMMIT;

-- Transaction 1
COMMIT;  -- Now Transaction 2 can see new value
```

### REPEATABLE READ

Prevents non-repeatable reads within transaction.

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

START TRANSACTION;

-- First read
SELECT balance FROM accounts WHERE account_id = 1;
-- Returns 5000

-- Another transaction updates and commits
-- UPDATE accounts SET balance = 6000 WHERE account_id = 1;

-- Second read in same transaction
SELECT balance FROM accounts WHERE account_id = 1;
-- Still returns 5000 (repeatable read)

COMMIT;

-- Example: Consistent reads
-- Transaction 1 (REPEATABLE READ)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;

SELECT balance FROM accounts WHERE account_id = 1;  -- 5000

-- Transaction 2
START TRANSACTION;
UPDATE accounts SET balance = 6000 WHERE account_id = 1;
COMMIT;

-- Transaction 1 continues
SELECT balance FROM accounts WHERE account_id = 1;  -- Still 5000!

COMMIT;
```

### SERIALIZABLE

Highest isolation level - complete isolation.

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

START TRANSACTION;

-- Locks prevent other transactions from modifying data
SELECT * FROM accounts WHERE balance > 1000;

-- Other transactions must wait
COMMIT;

-- Example: Prevent Phantom Reads
-- Transaction 1 (SERIALIZABLE)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;

SELECT COUNT(*) FROM accounts WHERE balance > 1000;  -- Returns 5

-- Transaction 2 tries to insert
START TRANSACTION;
INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES ('ACC005', 'New Customer', 2000.00, 'checking');
-- Blocked until Transaction 1 completes

-- Transaction 1 continues
SELECT COUNT(*) FROM accounts WHERE balance > 1000;  -- Still 5

COMMIT;  -- Now Transaction 2 can proceed
```

### Setting Isolation Levels

```sql
-- MySQL
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET GLOBAL TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- SQL Server
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- PostgreSQL
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN;
-- transaction statements
COMMIT;

-- Oracle
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- Check current isolation level
-- MySQL
SELECT @@transaction_isolation;

-- SQL Server
SELECT CASE transaction_isolation_level 
    WHEN 0 THEN 'Unspecified'
    WHEN 1 THEN 'ReadUncommitted'
    WHEN 2 THEN 'ReadCommitted'
    WHEN 3 THEN 'RepeatableRead'
    WHEN 4 THEN 'Serializable'
    WHEN 5 THEN 'Snapshot'
END AS isolation_level
FROM sys.dm_exec_sessions
WHERE session_id = @@SPID;
```

---

## Locking Mechanisms

Locks prevent concurrent access conflicts.

### Lock Types

```
┌──────────────────────────────────────────────────────────┐
│                    LOCK TYPES                             │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Shared Lock (S):                                         │
│    - Read operations                                      │
│    - Multiple transactions can hold                       │
│    - Prevents modifications                               │
│                                                           │
│  Exclusive Lock (X):                                      │
│    - Write operations                                     │
│    - Only one transaction can hold                        │
│    - Prevents reads and writes                            │
│                                                           │
│  Update Lock (U):                                         │
│    - Intention to update                                  │
│    - Prevents deadlocks                                   │
│    - Converts to exclusive when updating                  │
│                                                           │
│  Intent Locks (IS, IX, IU):                               │
│    - Indicate intention at higher level                   │
│    - Improve performance                                  │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Lock Compatibility Matrix

```
┌──────────────────────────────────────────────────────────┐
│              LOCK COMPATIBILITY                           │
├──────────────────────────────────────────────────────────┤
│                                                           │
│           │  S  │  X  │  U  │ IS  │ IX  │                │
│  ─────────┼─────┼─────┼─────┼─────┼─────┤                │
│     S     │  ✓  │  ✗  │  ✓  │  ✓  │  ✗  │                │
│     X     │  ✗  │  ✗  │  ✗  │  ✗  │  ✗  │                │
│     U     │  ✓  │  ✗  │  ✗  │  ✓  │  ✗  │                │
│    IS     │  ✓  │  ✗  │  ✓  │  ✓  │  ✓  │                │
│    IX     │  ✗  │  ✗  │  ✗  │  ✓  │  ✓  │                │
│                                                           │
│  ✓ = Compatible    ✗ = Incompatible                      │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Explicit Locking

```sql
-- MySQL: Lock tables
LOCK TABLES accounts WRITE;
-- Perform operations
UPDATE accounts SET balance = balance + 100 WHERE account_id = 1;
UNLOCK TABLES;

-- MySQL: Lock for read
LOCK TABLES accounts READ;
SELECT * FROM accounts;
UNLOCK TABLES;

-- SQL Server: Lock hints
-- Shared lock
SELECT * FROM accounts WITH (HOLDLOCK)
WHERE account_id = 1;

-- Exclusive lock
SELECT * FROM accounts WITH (XLOCK)
WHERE account_id = 1;

-- Update lock
SELECT * FROM accounts WITH (UPDLOCK)
WHERE account_id = 1;

-- No lock (dirty read)
SELECT * FROM accounts WITH (NOLOCK)
WHERE account_id = 1;

-- PostgreSQL: Explicit locking
BEGIN;
SELECT * FROM accounts WHERE account_id = 1 FOR UPDATE;
-- Row is locked for update
UPDATE accounts SET balance = balance + 100 WHERE account_id = 1;
COMMIT;

-- Lock for share
BEGIN;
SELECT * FROM accounts WHERE account_id = 1 FOR SHARE;
-- Row is locked for reading
COMMIT;
```

### Row-Level vs Table-Level Locks

```sql
-- Row-level locking (more concurrency)
START TRANSACTION;
SELECT * FROM accounts WHERE account_id = 1 FOR UPDATE;
-- Only locks specific row
UPDATE accounts SET balance = balance + 100 WHERE account_id = 1;
COMMIT;

-- Table-level locking (less concurrency)
LOCK TABLES accounts WRITE;
-- Locks entire table
UPDATE accounts SET balance = balance + 100;
UNLOCK TABLES;
```

### Viewing Locks

```sql
-- MySQL: Show locks
SELECT * FROM performance_schema.data_locks;

-- SQL Server: View locks
SELECT 
    resource_type,
    resource_database_id,
    resource_description,
    request_mode,
    request_status
FROM sys.dm_tran_locks
WHERE request_session_id = @@SPID;

-- PostgreSQL: View locks
SELECT 
    locktype,
    database,
    relation::regclass,
    page,
    tuple,
    transactionid,
    mode,
    granted
FROM pg_locks;
```

---

## Deadlocks

Deadlocks occur when two transactions wait for each other's locks.

### Deadlock Scenario

```
┌──────────────────────────────────────────────────────────┐
│                  DEADLOCK EXAMPLE                         │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Time  Transaction 1           Transaction 2              │
│  ────  ──────────────           ──────────────            │
│   1    BEGIN                    BEGIN                     │
│   2    LOCK Account A           LOCK Account B            │
│   3    (processing...)          (processing...)           │
│   4    Request LOCK Account B   Request LOCK Account A    │
│   5    ⏳ WAITING...            ⏳ WAITING...             │
│                                                           │
│        💥 DEADLOCK! Both waiting for each other           │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Example: Creating a Deadlock

```sql
-- Transaction 1
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
-- Waits 5 seconds
SELECT SLEEP(5);
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
COMMIT;

-- Transaction 2 (run simultaneously)
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 2;
-- Waits 5 seconds
SELECT SLEEP(5);
UPDATE accounts SET balance = balance + 100 WHERE account_id = 1;
COMMIT;

-- Result: Deadlock! One transaction will be rolled back
```

### Detecting Deadlocks

```sql
-- SQL Server: View deadlock information
SELECT 
    deadlock_time,
    database_name,
    object_name,
    index_name,
    lock_mode,
    resource_type
FROM sys.dm_db_deadlock_stats;

-- MySQL: Enable deadlock logging
SET GLOBAL innodb_print_all_deadlocks = ON;

-- Check error log for deadlock information
SHOW ENGINE INNODB STATUS;
```

### Preventing Deadlocks

```sql
-- ✅ Good: Access resources in same order
-- Transaction 1
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
COMMIT;

-- Transaction 2
START TRANSACTION;
UPDATE accounts SET balance = balance - 50 WHERE account_id = 1;  -- Same order
UPDATE accounts SET balance = balance + 50 WHERE account_id = 2;
COMMIT;

-- ✅ Good: Use shorter transactions
START TRANSACTION;
-- Quick operations only
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
COMMIT;

-- ✅ Good: Use appropriate isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- ✅ Good: Use lock timeout
SET LOCK_TIMEOUT 5000;  -- 5 seconds (SQL Server)
SET innodb_lock_wait_timeout = 5;  -- 5 seconds (MySQL)
```

### Handling Deadlocks

```sql
-- SQL Server: Retry logic
DECLARE @retry_count INT = 0;
DECLARE @max_retries INT = 3;

WHILE @retry_count < @max_retries
BEGIN
    BEGIN TRY
        BEGIN TRANSACTION;
        
        -- Transaction operations
        UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
        UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
        
        COMMIT;
        BREAK;  -- Success, exit loop
        
    END TRY
    BEGIN CATCH
        IF ERROR_NUMBER() = 1205  -- Deadlock error
        BEGIN
            ROLLBACK;
            SET @retry_count = @retry_count + 1;
            WAITFOR DELAY '00:00:01';  -- Wait 1 second
            
            IF @retry_count >= @max_retries
            BEGIN
                PRINT 'Transaction failed after ' + CAST(@max_retries AS VARCHAR) + ' retries';
                THROW;
            END
        END
        ELSE
        BEGIN
            ROLLBACK;
            THROW;
        END
    END CATCH
END
```

---

## Savepoints

Savepoints allow partial rollback within a transaction.

### Creating Savepoints

```sql
-- MySQL
START TRANSACTION;

INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES ('ACC005', 'Charlie Brown', 1000.00, 'checking');

SAVEPOINT after_insert;

UPDATE accounts SET balance = balance + 500 WHERE account_id = 5;

SAVEPOINT after_update;

DELETE FROM accounts WHERE account_id = 3;

-- Rollback to savepoint
ROLLBACK TO SAVEPOINT after_update;  -- Undoes DELETE only

COMMIT;  -- Commits INSERT and UPDATE
```

### Example: Complex Transaction with Savepoints

```sql
-- SQL Server
BEGIN TRANSACTION;

-- Step 1: Create new account
INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES ('ACC006', 'David Wilson', 5000.00, 'checking');

SAVE TRANSACTION step1;

-- Step 2: Transfer money
BEGIN TRY
    UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 1000 WHERE account_id = 6;
    
    SAVE TRANSACTION step2;
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION step1;  -- Rollback to after account creation
    PRINT 'Transfer failed, but account created';
END CATCH

-- Step 3: Update transaction log
INSERT INTO transactions (from_account_id, to_account_id, amount, transaction_type)
VALUES (1, 6, 1000.00, 'transfer');

COMMIT TRANSACTION;
```

### Nested Transactions with Savepoints

```sql
-- PostgreSQL
BEGIN;

-- Outer transaction
INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES ('ACC007', 'Eve Martinez', 3000.00, 'savings');

SAVEPOINT outer_save;

-- Inner "transaction"
BEGIN;
    UPDATE accounts SET balance = balance + 100 WHERE account_id = 7;
    SAVEPOINT inner_save;
    
    DELETE FROM accounts WHERE account_id = 999;  -- Error: doesn't exist
    
    -- Rollback inner changes only
    ROLLBACK TO SAVEPOINT inner_save;
COMMIT;

-- Outer transaction continues
COMMIT;
```

---

## Distributed Transactions

Transactions spanning multiple databases or servers.

### Two-Phase Commit (2PC)

```
┌──────────────────────────────────────────────────────────┐
│            TWO-PHASE COMMIT PROTOCOL                      │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Phase 1: Prepare                                         │
│  ┌────────────┐                                          │
│  │Coordinator │                                          │
│  └─────┬──────┘                                          │
│        │ "Prepare to commit"                             │
│        ├──────────────┬──────────────┐                   │
│        ▼              ▼              ▼                    │
│   ┌────────┐    ┌────────┐    ┌────────┐               │
│   │ Node 1 │    │ Node 2 │    │ Node 3 │               │
│   └────┬───┘    └────┬───┘    └────┬───┘               │
│        │ "Ready"     │ "Ready"     │ "Ready"            │
│        └─────────────┴─────────────┘                     │
│                      │                                    │
│  Phase 2: Commit                                          │
│                      ▼                                    │
│                ┌────────────┐                            │
│                │Coordinator │                            │
│                └─────┬──────┘                            │
│                      │ "Commit"                          │
│        ┌─────────────┼─────────────┐                     │
│        ▼             ▼             ▼                      │
│   ┌────────┐    ┌────────┐    ┌────────┐               │
│   │ Node 1 │    │ Node 2 │    │ Node 3 │               │
│   │ COMMIT │    │ COMMIT │    │ COMMIT │               │
│   └────────┘    └────────┘    └────────┘               │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Example: Distributed Transaction (SQL Server)

```sql
-- SQL Server: Distributed transaction
BEGIN DISTRIBUTED TRANSACTION;

-- Update local database
UPDATE LocalDB.dbo.accounts 
SET balance = balance - 1000 
WHERE account_id = 1;

-- Update remote database
UPDATE RemoteServer.RemoteDB.dbo.accounts 
SET balance = balance + 1000 
WHERE account_id = 2;

-- Commit both or rollback both
COMMIT TRANSACTION;
```

### Example: XA Transactions (MySQL)

```sql
-- MySQL: XA transaction
XA START 'transaction1';

UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;

XA END 'transaction1';
XA PREPARE 'transaction1';

-- On another connection/database
XA START 'transaction2';

UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;

XA END 'transaction2';
XA PREPARE 'transaction2';

-- Commit both
XA COMMIT 'transaction1';
XA COMMIT 'transaction2';
```

---

## Transaction Best Practices

### 1. Keep Transactions Short

```sql
-- ❌ Bad: Long transaction
START TRANSACTION;
SELECT * FROM large_table;  -- Long operation
-- User thinks for 5 minutes
UPDATE accounts SET balance = balance + 100 WHERE account_id = 1;
COMMIT;

-- ✅ Good: Short transaction
-- Do reads outside transaction
SELECT * FROM large_table;

-- Quick transaction
START TRANSACTION;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 1;
COMMIT;
```

### 2. Access Resources in Consistent Order

```sql
-- ✅ Good: Always access in same order (prevents deadlocks)
START TRANSACTION;
-- Always lock account with lower ID first
UPDATE accounts SET balance = balance - 100 
WHERE account_id = LEAST(@from_id, @to_id);

UPDATE accounts SET balance = balance + 100 
WHERE account_id = GREATEST(@from_id, @to_id);
COMMIT;
```

### 3. Use Appropriate Isolation Level

```sql
-- ✅ Good: Choose based on requirements
-- For reports (consistency not critical)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SELECT COUNT(*) FROM orders;

-- For financial transactions (consistency critical)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
-- Transfer money
COMMIT;
```

### 4. Handle Errors Properly

```sql
-- ✅ Good: Comprehensive error handling
START TRANSACTION;

BEGIN TRY
    -- Transaction operations
    UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;
    
    IF @@ROWCOUNT = 0
        THROW 50001, 'Account not found', 1;
    
    UPDATE accounts SET balance = balance + 1000 WHERE account_id = 2;
    
    IF @@ROWCOUNT = 0
        THROW 50002, 'Destination account not found', 1;
    
    -- Log transaction
    INSERT INTO transactions (from_account_id, to_account_id, amount)
    VALUES (1, 2, 1000);
    
    COMMIT;
END TRY
BEGIN CATCH
    ROLLBACK;
    
    -- Log error
    INSERT INTO error_log (error_message, error_date)
    VALUES (ERROR_MESSAGE(), GETDATE());
    
    -- Re-throw
    THROW;
END CATCH;
```

### 5. Use Savepoints for Complex Logic

```sql
-- ✅ Good: Savepoints for partial rollback
START TRANSACTION;

-- Critical operation
INSERT INTO accounts (account_number, customer_name, balance, account_type)
VALUES ('ACC008', 'Frank Miller', 5000.00, 'checking');

SAVEPOINT account_created;

-- Optional operations
BEGIN TRY
    -- Try to send welcome email
    INSERT INTO email_queue (recipient, subject, body)
    VALUES ('frank@example.com', 'Welcome', 'Welcome message');
END TRY
BEGIN CATCH
    -- Email failed, but keep account
    ROLLBACK TO SAVEPOINT account_created;
    PRINT 'Account created, but email failed';
END CATCH

COMMIT;
```

### 6. Monitor Transaction Duration

```sql
-- ✅ Good: Track long-running transactions
-- SQL Server
SELECT 
    session_id,
    transaction_id,
    DATEDIFF(SECOND, transaction_begin_time, GETDATE()) AS duration_seconds,
    database_id,
    database_transaction_log_bytes_used
FROM sys.dm_tran_active_transactions t
INNER JOIN sys.dm_tran_session_transactions st ON t.transaction_id = st.transaction_id
WHERE DATEDIFF(SECOND, transaction_begin_time, GETDATE()) > 30;  -- Over 30 seconds
```

### 7. Use Read-Only Transactions When Possible

```sql
-- ✅ Good: Mark read-only transactions
-- PostgreSQL
BEGIN TRANSACTION READ ONLY;
SELECT * FROM accounts WHERE balance > 1000;
COMMIT;

-- MySQL
START TRANSACTION READ ONLY;
SELECT * FROM accounts WHERE balance > 1000;
COMMIT;
```

### 8. Avoid User Interaction in Transactions

```sql
-- ❌ Bad: Waiting for user input
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;
-- Wait for user confirmation (locks held!)
-- WAITFOR user_input
COMMIT;

-- ✅ Good: Get confirmation first
-- Get user confirmation
-- WAITFOR user_input

-- Then execute transaction
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;
COMMIT;
```

### 9. Log Important Transactions

```sql
-- ✅ Good: Audit trail
START TRANSACTION;

-- Perform operation
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 1;

-- Log the transaction
INSERT INTO audit_log (
    table_name,
    operation,
    record_id,
    old_value,
    new_value,
    changed_by,
    changed_at
)
SELECT 
    'accounts',
    'UPDATE',
    1,
    '5000.00',
    '4000.00',
    CURRENT_USER,
    CURRENT_TIMESTAMP;

COMMIT;
```

### 10. Test Transaction Scenarios

```sql
-- Test successful transaction
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 2;
COMMIT;

-- Test rollback scenario
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE account_id = 999;  -- Doesn't exist
ROLLBACK;

-- Test concurrent transactions
-- Run multiple transactions simultaneously

-- Test deadlock scenarios
-- Simulate deadlock conditions

-- Test isolation levels
-- Verify behavior at different isolation levels
```

---

## Summary

This section covered:
- ✅ Transaction fundamentals and lifecycle
- ✅ ACID properties (Atomicity, Consistency, Isolation, Durability)
- ✅ Transaction control commands (BEGIN, COMMIT, ROLLBACK)
- ✅ Isolation levels and their trade-offs
- ✅ Locking mechanisms and lock types
- ✅ Deadlock detection, prevention, and handling
- ✅ Savepoints for partial rollback
- ✅ Distributed transactions and 2PC
- ✅ Best practices for transaction management
- ✅ Performance and concurrency considerations

**Next:** [Advanced Topics](../14-advanced-topics/README.md)

---

[← Back to Main](../README.md) | [Next: Advanced Topics →](../14-advanced-topics/README.md)