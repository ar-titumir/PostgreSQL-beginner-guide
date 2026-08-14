# PostgreSQL-beginner-guide
Beginner Guide for Working with PostgreSQL

## PostgreSQL — Beginner Quick Note

### 1. Installation

* Install **PostgreSQL** from the official installer.
* During installation, remember:

  * Username: usually `postgres`
  * Password: choose your own
  * Port: `5432`
* PostgreSQL includes:

  * **Server**
  * **psql**
  * **pgAdmin**
* Add this to Windows **PATH**:

  ```text
  C:\Program Files\PostgreSQL\17\bin
  ```

### 2. Starting / checking server

PostgreSQL is configured to **start automatically with Windows**.

Check server:

```cmd
pg_isready
```

Expected:

```text
5432 - accepting connections
```

Start manually:

```cmd
net start postgresql-x64-17
```

Stop:

```cmd
net stop postgresql-x64-17
```

### 3. Basic commands

Connect:

```cmd
psql -U postgres
```

Check PostgreSQL version:

```cmd
psql --version
```

Inside `psql`:

```text
\l          → list databases
\c school   → connect to database
\dt         → list tables
\d table    → describe table
\q          → quit
```

Run SQL:

```sql
SELECT 2 + 3;
```

### Mental model

```text
Install PostgreSQL
       ↓
Server runs
       ↓
psql / pgAdmin connects
       ↓
Choose database
       ↓
Write SQL
       ↓
PostgreSQL executes it
```
