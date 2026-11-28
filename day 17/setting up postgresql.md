# Day 17: Set Up a PostgreSQL Database and User

## Task
The Nautilus application uses PostgreSQL, so the database server needs preparing. PostgreSQL is already installed on the Nautilus database server (`stdb01`).

1. Create a database user `kodekloud_roy` with a password.
2. Create a database `kodekloud_db5` and grant user `kodekloud_roy` full permissions on it.

Note: do not restart the PostgreSQL service.

## Solution

### 1. Connect to the database server
```bash
ssh peter@stdb01
```

### 2. Open the PostgreSQL shell as the `postgres` superuser
```bash
sudo -u postgres psql
```

### 3. Create the user (role)
```sql
CREATE ROLE kodekloud_roy WITH LOGIN PASSWORD '<password>';
```
`LOGIN` allows the role to connect. Without it, the role cannot log in.

### 4. Create the database, owned by that user
```sql
CREATE DATABASE kodekloud_db5 OWNER kodekloud_roy;
```

### 5. Grant full permissions on the database
```sql
GRANT ALL PRIVILEGES ON DATABASE kodekloud_db5 TO kodekloud_roy;
```

### 6. Verify
```sql
\du
\l
```
`\du` should list `kodekloud_roy`, and `\l` should list `kodekloud_db5` with `kodekloud_roy` as its owner. Leave the shell with `\q`.

## What went wrong at first
I started by creating `kodekloud_roy` as a **Linux system user** with `useradd`. That is a different thing. PostgreSQL has its own users (called roles) that live inside the database server, and they are created from the `psql` shell, not from the operating system. I then found the correct approach: do everything inside `psql`.

## Key Takeaway
- PostgreSQL users are **roles**, managed inside the database. They are separate from Linux users.
- `OWNER` makes a role the owner of the database, which already gives it full control. `GRANT ALL PRIVILEGES ON DATABASE` adds explicit permissions on top.
- SQL statements end with a semicolon. Without it, `psql` waits for more input.
- Useful `psql` commands: `\l` lists databases, `\du` lists roles, `\c dbname` connects to a database, `\q` quits.