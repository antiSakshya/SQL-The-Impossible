# Chapter 02 – Meet MySQL and Set Up the Environment

**Status:** In progress – installation reported complete; connection and first query still to be verified.  
**Platform:** Windows  
**Goal:** Prepare a working MySQL environment for hands-on SQL practice.

## 1. SQL vs MySQL

- **SQL (Structured Query Language):** the language used to define, query and manipulate relational data.
- **MySQL:** a relational database management system (RDBMS) that implements SQL and manages databases.

Memory trick: **SQL is the language; MySQL is the database system that understands and executes it.**

## 2. MySQL Server vs MySQL Workbench

### MySQL Server
The database server is the actual database engine. It stores data, processes SQL statements, manages users and permissions, and handles database operations.

### MySQL Workbench
Workbench is a graphical client application. It can connect to a MySQL Server, let us write SQL in an editor, inspect schemas and manage database objects.

**Important:** Workbench is not the database server. Installing Workbench alone does not install or run the server.

## 3. Installation path used

For Windows, use the official MySQL download pages:

- MySQL Installer: https://dev.mysql.com/downloads/installer/
- MySQL Community Server: https://dev.mysql.com/downloads/mysql/
- MySQL Workbench: https://dev.mysql.com/downloads/workbench/

The MySQL Installer can install and configure the server and Workbench together.

Typical setup choices for a local development machine:

| Setting | Typical value |
|---|---|
| Setup type | Developer Default (if offered) |
| Config type | Development Computer |
| Connection protocol | TCP/IP |
| Port | 3306 (default) |
| Authentication | Recommended strong password authentication |
| Administrative account | root |
| Password | A private password chosen during setup |

The exact installer screens and available options can vary by version. Keep the root password private.

## 4. How the connection works

When Workbench connects to a local server, the basic details usually look like this:

- Hostname: `127.0.0.1` or `localhost`
- Port: `3306`
- Username: `root` (for the initial local learning setup)
- Password: the one configured during installation

Conceptual flow:

```text
SQL typed in MySQL Workbench
          |
          v
   MySQL connection
          |
          v
      MySQL Server
          |
          v
  Database and its tables
```

## 5. Installation checkpoint

The learner has reported that the installation/setup step is done.

- [x] MySQL setup steps completed (reported by learner).
- [ ] Confirm that MySQL Server is running.
- [ ] Open Workbench and connect to the local server.
- [ ] Run a test query successfully.
- [ ] Create the UniversityDB database.

We should only mark the chapter complete after the server connection and first query have been verified.

## 6. First connection test (next practical step)

Open MySQL Workbench and select the local connection. Enter the password configured during setup.

Once connected, run:

```sql
SELECT VERSION();
```

This asks the server to return its MySQL version. If a version value is returned, the connection and query execution are working.

Then try:

```sql
SELECT 'Hello, SQL!' AS message;
```

This returns a one-row result with a column named `message`.

## Key takeaways

1. SQL is a language; MySQL is an RDBMS.
2. MySQL Server stores and manages the data.
3. MySQL Workbench is a graphical client used to connect to the server.
4. A local MySQL connection commonly uses port 3306.
5. `SELECT VERSION();` is a simple way to test a working connection.

## Quick revision questions

1. Is MySQL a language or an RDBMS?
2. What is the difference between MySQL Server and Workbench?
3. What does localhost mean in a local database connection?
4. What does `SELECT VERSION();` help us verify?
5. Why should the root password be kept private?

**Next:** Verify the connection, then create `UniversityDB` and write the first database commands.
