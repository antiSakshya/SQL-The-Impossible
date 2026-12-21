# Chapter 01 – Database Fundamentals and RDBMS

**Status:** Completed  
**Practical course scenario:** A university management system.

## 1. Why applications need databases

Imagine a university application that stores student profiles, courses, enrollments and fees. Ordinary application variables are usually held in memory and do not provide the persistent storage required after an application stops.

A database provides organized, persistent storage so information can be retrieved and managed later.

## 2. Database and DBMS

- **Database:** an organized collection of data.
- **DBMS (Database Management System):** software used to define, create, store, retrieve, update and manage databases.

A DBMS commonly handles data access, concurrency, permissions, recovery and storage management.

Typical flow:

```text
User
  |
Application
  |
Database request (often SQL)
  |
DBMS
  |
Database storage
```

The application communicates with the DBMS; the DBMS manages access to the stored data.

## 3. RDBMS

A **Relational Database Management System (RDBMS)** is a DBMS based on the relational model. It organizes data into relations, commonly represented as tables, and supports relationships between tables.

Examples include MySQL, PostgreSQL, Oracle Database and Microsoft SQL Server.

**Remember:** Every RDBMS is a DBMS, but not every DBMS is an RDBMS.

## 4. Anatomy of a table

Example: `STUDENTS`

| Student_ID | Name | Age | Branch |
|---:|---|---:|---|
| 101 | Rahul | 21 | CSE |
| 102 | Priya | 20 | ECE |
| 103 | Aman | 22 | CSE |

- **Table:** a structured collection of related records.
- **Row (record):** one complete record, such as Rahul's entry.
- **Column (attribute):** one property, such as `Name` or `Age`.
- **Cell:** one value at a row/column intersection.
- **Data type:** defines the kind of values a column can hold, such as INTEGER, VARCHAR, DATE or DECIMAL.

## 5. Primary key

A **primary key** is a column or set of columns chosen to uniquely identify each row in a table.

For `STUDENTS`, `Student_ID` can be the primary key.

Primary key properties:
- Values must be unique.
- Values cannot be NULL.
- A table has one primary-key constraint, which can be composite (made of multiple columns).

Memory aid: **Primary key = identity of a row.**

## 6. Foreign key

A **foreign key** is a column or set of columns in one table that references a candidate key (commonly a primary key) in another table.

Example:

**STUDENTS**

| Student_ID (PK) | Name |
|---:|---|
| 101 | Rahul |
| 102 | Priya |
| 103 | Aman |

**ENROLLMENTS**

| Enrollment_ID (PK) | Student_ID (FK) | Course |
|---:|---:|---|
| 1 | 101 | SQL |
| 2 | 102 | Python |
| 3 | 101 | Java |
| 4 | 103 | SQL |

The foreign key `ENROLLMENTS.Student_ID` references `STUDENTS.Student_ID`.

A foreign key can contain duplicate values: Rahul (101) has two enrollment rows. A foreign key may be NULL if the column and constraint permit it.

Memory aid:
- Primary key = Who am I?
- Foreign key = Which related record do I refer to?

## 7. Referential integrity

Referential integrity keeps references between related tables valid.

When a foreign key constraint is enforced, a non-NULL foreign-key value must match a referenced key value in the parent table. This prevents an enrollment from referring to a student that does not exist.

## 8. Why split information across tables?

Putting every detail in one large table can repeat information. Repetition can lead to anomalies:

- **Update anomaly:** a fact is repeated in multiple rows and not every copy gets updated.
- **Insertion anomaly:** a fact cannot easily be recorded without also recording an unrelated fact.
- **Deletion anomaly:** deleting one record unintentionally removes the only copy of another fact.

**Normalization** is the process of structuring relational tables to reduce unnecessary redundancy and avoid these anomalies. It will be studied in detail later.

## Key takeaways

1. A database stores organized information; a DBMS manages it.
2. An RDBMS manages relational data using tables and relationships.
3. Rows are records; columns are attributes.
4. A primary key uniquely identifies a row and cannot be NULL.
5. A foreign key references a candidate key in another table and can repeat.
6. Referential integrity protects relationships between tables.
7. Normalization helps reduce redundancy and data anomalies.

## Quick revision questions

1. How is a DBMS different from a database?
2. Why is an RDBMS a type of DBMS?
3. What is the difference between a row and a column?
4. Can a foreign key contain duplicate values? Why?
5. What problem does referential integrity prevent?
6. Explain update, insertion and deletion anomalies in your own words.

**Next:** Chapter 02 – MySQL and Environment Setup.
