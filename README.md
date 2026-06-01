# Comprehensive SQL Guide

A complete guide to SQL covering all fundamental and advanced concepts with practical examples, diagrams, and best practices.

## 📚 Table of Contents

### 1. [SQL Basics & DDL Operations](./01-basics/README.md)
- Database Creation and Management
- Table Creation and Structure
- Data Types
- ALTER TABLE Operations
- DROP Operations
- TRUNCATE vs DELETE

### 2. [Data Manipulation Language (DML)](./02-dml/README.md)
- INSERT Operations
- UPDATE Operations
- DELETE Operations
- SELECT Queries
- MERGE Operations

### 3. [Constraints](./03-constraints/README.md)
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT
- Constraint Management

### 4. [Joins](./04-joins/README.md)
- INNER JOIN
- LEFT JOIN (LEFT OUTER JOIN)
- RIGHT JOIN (RIGHT OUTER JOIN)
- FULL OUTER JOIN
- CROSS JOIN
- SELF JOIN
- Join Performance Considerations

### 5. [Subqueries](./05-subqueries/README.md)
- Scalar Subqueries
- Row Subqueries
- Table Subqueries
- Correlated Subqueries
- EXISTS and NOT EXISTS
- IN and NOT IN
- ANY and ALL

### 6. [Aggregate Functions](./06-aggregate-functions/README.md)
- COUNT
- SUM
- AVG
- MIN/MAX
- GROUP BY
- HAVING
- GROUPING SETS
- ROLLUP
- CUBE

### 7. [Window Functions](./07-window-functions/README.md)
- ROW_NUMBER()
- RANK() and DENSE_RANK()
- NTILE()
- LAG() and LEAD()
- FIRST_VALUE() and LAST_VALUE()
- Aggregate Window Functions
- PARTITION BY
- ORDER BY in Window Functions
- Frame Specifications

### 8. [Views](./08-views/README.md)
- Creating Views
- Updatable Views
- Materialized Views
- Indexed Views
- View Management
- Security with Views

### 9. [Indexes](./09-indexes/README.md)
- Clustered Indexes
- Non-Clustered Indexes
- Unique Indexes
- Composite Indexes
- Covering Indexes
- Full-Text Indexes
- Index Maintenance
- Performance Considerations

### 10. [Stored Procedures](./10-stored-procedures/README.md)
- Creating Procedures
- Parameters (IN, OUT, INOUT)
- Control Flow (IF, CASE, WHILE, LOOP)
- Error Handling
- Cursors
- Dynamic SQL
- Best Practices

### 11. [Functions](./11-functions/README.md)
- Scalar Functions
- Table-Valued Functions
- Inline Table-Valued Functions
- Multi-Statement Table-Valued Functions
- Built-in Functions
- User-Defined Functions
- Deterministic vs Non-Deterministic

### 12. [Triggers](./12-triggers/README.md)
- DML Triggers (AFTER, INSTEAD OF)
- DDL Triggers
- LOGON Triggers
- Trigger Execution Order
- INSERTED and DELETED Tables
- Trigger Best Practices
- Trigger Limitations

### 13. [Transactions](./13-transactions/README.md)
- ACID Properties
- BEGIN TRANSACTION
- COMMIT
- ROLLBACK
- SAVEPOINT
- Transaction Isolation Levels
- Locking Mechanisms
- Deadlocks

### 14. [Advanced Topics](./14-advanced-topics/README.md)
- Common Table Expressions (CTEs)
- Recursive CTEs
- PIVOT and UNPIVOT
- Temporary Tables
- Table Variables
- Dynamic SQL
- Query Optimization
- Execution Plans
- Partitioning
- Sequences

### 15. [Sample Database](./15-sample-database/README.md)
- Complete Database Schema
- Sample Data
- Entity Relationship Diagrams
- Data Flow Examples

## 🎯 Learning Path

### Beginner Level
1. Start with [SQL Basics & DDL Operations](./01-basics/README.md)
2. Learn [Data Manipulation Language (DML)](./02-dml/README.md)
3. Understand [Constraints](./03-constraints/README.md)
4. Master [Joins](./04-joins/README.md)

### Intermediate Level
5. Explore [Subqueries](./05-subqueries/README.md)
6. Learn [Aggregate Functions](./06-aggregate-functions/README.md)
7. Understand [Views](./08-views/README.md)
8. Study [Indexes](./09-indexes/README.md)

### Advanced Level
9. Master [Window Functions](./07-window-functions/README.md)
10. Learn [Stored Procedures](./10-stored-procedures/README.md)
11. Understand [Functions](./11-functions/README.md)
12. Study [Triggers](./12-triggers/README.md)
13. Master [Transactions](./13-transactions/README.md)
14. Explore [Advanced Topics](./14-advanced-topics/README.md)

## 📊 Sample Database Schema

Throughout this guide, we'll use a consistent sample database representing an e-commerce system with the following tables:

- **Customers** - Customer information
- **Products** - Product catalog
- **Categories** - Product categories
- **Orders** - Customer orders
- **OrderDetails** - Order line items
- **Employees** - Employee information
- **Departments** - Department structure
- **Suppliers** - Product suppliers

See the [Sample Database](./15-sample-database/README.md) section for complete schema and data.

## 🔧 SQL Dialects Covered

This guide covers standard SQL with examples for:
- **MySQL**
- **PostgreSQL**
- **SQL Server (T-SQL)**
- **Oracle**

Dialect-specific features are clearly marked.

## 📖 How to Use This Guide

1. **Sequential Learning**: Follow the table of contents in order for a structured learning path
2. **Topic-Based**: Jump to specific topics you need to learn or reference
3. **Hands-On Practice**: Each section includes practical examples you can run
4. **Visual Learning**: Diagrams and flowcharts illustrate complex concepts

## 🎓 Prerequisites

- Basic understanding of databases
- Familiarity with relational database concepts
- Access to a SQL database system (MySQL, PostgreSQL, SQL Server, or Oracle)

## 💡 Tips for Success

- **Practice Regularly**: Run the examples in your own database
- **Experiment**: Modify examples to see different results
- **Build Projects**: Apply concepts to real-world scenarios
- **Understand, Don't Memorize**: Focus on understanding concepts rather than memorizing syntax

## 📝 Contributing

This guide is designed to be comprehensive and continuously improved. Suggestions and corrections are welcome.

## 📄 License

This guide is provided for educational purposes.

---

**Ready to start?** Begin with [SQL Basics & DDL Operations](./01-basics/README.md)