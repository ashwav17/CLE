# CLE Week 1 – SQL Fundamentals | Aadhyansh Sharma

**Learner:** Aadhyansh Sharma  
**Learning track:** Data Engineering  
**Company:** Celebal Technologies  
**Program:** Celebal Learning Experience (CLE) – Pre-joining  
**Week:** 1  
**Primary focus:** SQL fundamentals, relational databases, PostgreSQL and SQL practice

## Learning objective

Build a beginner-level foundation in relational database concepts and SQL. This repository is a learning record for Week 1: it separates topics being studied, practice material, and work planned for later. The presence of a query in a file does not mean it has been executed or completed.

## Learning progress

- **Started:** Introductory SQL learning on SQLBolt.
- **Explored:** LeetCode SQL learning resources and the SQL 50 practice pathway.
- **In progress:** SQL fundamentals and relational database concepts.
- **Planned:** Work through the practice scripts and complete the Sales Analytics mini-project.
- **Not claimed as complete:** The full topic roadmap, LeetCode SQL 50, or Sales Analytics implementation/results.

See [Weekly-Progress-Report.md](Weekly-Progress-Report.md) for the Week 1 status.

## Topics in the Week 1 roadmap

The following topics organise the learning material. They are a roadmap, not a declaration that every topic has been mastered.

1. Relational databases; tables, rows, columns and schemas
2. Primary keys, foreign keys and SQL data types
3. `SELECT`, `WHERE`, `ORDER BY` and `NULL` handling
4. `CASE` expressions and aggregate functions
5. `GROUP BY` and `HAVING`
6. `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` and `FULL OUTER JOIN`
7. `SELF JOIN`, `CROSS JOIN`, duplicate rows and join fanout
8. Subqueries and correlated subqueries
9. `UNION`, `UNION ALL` and set operations
10. SQL query logical execution order

## Learning resources

- [SQLBolt – Interactive SQL lessons](https://sqlbolt.com/)
- [LeetCode – Top SQL 50 Study Plan](https://leetcode.com/studyplan/top-sql-50/)

These are the resources being used or explored; this README does not imply completion of either course.

## Repository guide

```text
CLE/
├── README.md
├── Week-1-SQL-Fundamentals/
│   ├── Learning-Notes.md
│   ├── Database-Concepts.md
│   └── SQL-Query-Execution-Order.md
├── SQL-Practice/
│   ├── Day-1-SQL-Basics.sql
│   ├── Day-2-Filtering-and-Sorting.sql
│   ├── Day-3-Aggregation.sql
│   ├── Day-4-Basic-Joins.sql
│   ├── Day-5-Advanced-Joins.sql
│   └── Day-6-Subqueries-and-Set-Operations.sql
├── Day-7-Sales-Analytics/
│   ├── README.md
│   └── Sales-Analytics.sql
├── Evidence/
│   └── README.md
└── Weekly-Progress-Report.md
```

## PostgreSQL setup

The practice material uses PostgreSQL syntax where dialect-specific syntax is needed.

1. Install PostgreSQL and a client such as [pgAdmin](https://www.pgadmin.org/) or use `psql`.
2. Create or connect to a practice database.
3. Open a `.sql` file in your SQL client and execute selected statements.
4. Read each file's header first. Some examples require tables such as `employees`, `customers`, `orders`, `order_details`, `products` or `categories`; those tables must exist before the relevant query can run.

Example using `psql`:

```bash
psql -U your_username -d your_database -f SQL-Practice/Day-1-SQL-Basics.sql
```

Replace the username and database name with your local values. Run scripts individually and verify their output in your own environment.

## Sales Analytics mini-project status

**Status: Planned / pending implementation and verification.**

The intended questions are:
1. Identify top customers by revenue.
2. Calculate monthly revenue.
3. Identify best-selling product categories.
4. Calculate average delivery delay.
5. Analyse orders by state/region.

An earlier SQL file containing candidate queries has been retained in `Day-7-Sales-Analytics/Sales-Analytics.sql`. However, the original ZIP did not include the Northwind database dump or dataset. Therefore, the queries have not been executed as part of this repository update, and no result tables, screenshots or business insights are presented as verified outcomes. The shipping-date calculation is a fulfillment proxy, not a customer-delivery measurement.

## Verification and limitations

- Files were inspected and reorganised.
- SQL was reviewed for apparent PostgreSQL syntax and logic issues.
- **SQL execution testing was not performed.** A PostgreSQL runtime and the required dataset/schema were not provided.
- No Git history was modified or included.
- No claim is made that the original SQL was authored by the learner; the source ZIP contained no explicit author attribution.

## Future work

- Continue the SQLBolt introductory lessons and record learning notes.
- Practise the roadmap topics using the scripts in `SQL-Practice/`.
- Complete selected LeetCode SQL exercises and record progress accurately.
- Obtain or create a permitted Northwind database instance, verify its schema, execute and validate the Sales Analytics queries, and add genuine outputs/evidence.
- Update the weekly report as learning and implementation progress changes.

---

**Author / learner:** Aadhyansh Sharma  
**Submission:** CLE Data Engineering – Week 1
