# Chapter 00 – History and Evolution of SQL

**Status:** Completed  
**Purpose:** Understand the problem SQL was created to solve and the historical ideas behind relational databases.

## 1. Before SQL: the data-management problem

As organizations began storing more information, they needed reliable ways to organize, retrieve and update it.

### File-based systems
Applications could store information in separate files, but each application often had to implement its own logic to read, update and connect those files. This could lead to:
- Duplicate data and inconsistent copies.
- Difficult relationships across files.
- More application code for common data operations.
- Harder concurrent access and maintenance.

### Hierarchical and network database models
These models offered more structured ways to organize records:
- **Hierarchical model:** organizes records in a tree-like parent/child structure.
- **Network model:** supports more complex links between records.

They were useful, but applications could be closely tied to the way records were organized and navigated.

## 2. The relational model – 1970

In 1970, IBM researcher **Edgar F. Codd** published *A Relational Model of Data for Large Shared Data Banks*.

The relational model represents data through relations, commonly presented as tables. Data in separate tables can be related using shared values and keys.

Example:

**STUDENTS**

| Student_ID | Name | Branch |
|---:|---|---|
| 101 | Rahul | CSE |
| 102 | Priya | ECE |

**FEES**

| Student_ID | Amount |
|---:|---:|
| 101 | 50000 |
| 102 | 45000 |

The shared `Student_ID` value provides a way to relate student details to fee details.

**Important:** Codd introduced the relational model, not SQL itself.

## 3. The birth of SQL's predecessor – 1974

At IBM, **Donald D. Chamberlin and Raymond F. Boyce** worked on a language for querying relational data. Their work produced **SEQUEL**, short for Structured English Query Language.

The name was later shortened to **SQL**.

SQL lets a user express the information they want without manually specifying every low-level retrieval step.

Example:

```sql
SELECT *
FROM Employees
WHERE salary > 50000;
```

This asks for all columns from rows in `Employees` where salary is greater than 50,000.

## 4. Declarative vs procedural thinking

- **Procedural:** describes the steps or process for obtaining a result (HOW).
- **Declarative:** describes the desired result (WHAT).

SQL is primarily declarative. The database engine determines an execution strategy for the request. This does not mean SQL has no procedural extensions; many database systems provide them.

## 5. Adoption and standardization

| Year | Milestone |
|---|---|
| 1970 | Codd publishes the relational model. |
| 1974 | IBM researchers develop SEQUEL. |
| 1970s | The name evolves to SQL. |
| 1979 | Relational Software Inc. releases a commercial SQL database product. |
| 1986 | SQL is standardized by ANSI. |
| 1987 | SQL is adopted as an ISO international standard. |

Standards provide a shared foundation, although database products still have dialects and vendor-specific features.

## 6. What if SQL had never existed?

Databases would still have existed. Other models and query languages could have continued to develop. Plausible alternatives include:
- More reliance on file-based storage and application-specific retrieval code.
- Continued use and evolution of hierarchical or network database systems.
- Different vendors developing incompatible query interfaces.

These are hypothetical possibilities, not facts about an alternate history.

SQL's major contribution was to provide a widely adopted, expressive and standardized way to work with relational data.

## Key takeaways

1. A database stores organized information.
2. Codd's 1970 relational model provided the conceptual foundation for relational databases.
3. SEQUEL was developed at IBM in 1974 and evolved into SQL.
4. SQL is a language; a DBMS is software that manages databases.
5. SQL is primarily declarative: describe the result you want.
6. ANSI and ISO standardization helped establish a common SQL foundation.

## Quick revision questions

1. Who introduced the relational model, and in what year?
2. Who developed SEQUEL?
3. What is the difference between procedural and declarative approaches?
4. Why was SQL standardization useful?
5. Would databases have been impossible without SQL? Explain why not.

**Next:** Chapter 01 – Database Fundamentals and RDBMS.
