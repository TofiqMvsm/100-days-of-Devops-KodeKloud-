# Day 18: Set Up a MariaDB Database and User

## Task
Set up a database server on the Nautilus DB Server (`stdb01`) in the Stratos Datacenter:

1. Install and configure MariaDB server.
2. Create a database named `kodekloud_db6`.
3. Create a user `kodekloud_rin` with a password.
4. Grant the user full permissions on `kodekloud_db6`.

## Solution

### 1. Connect to the database server
```bash
ssh peter@stdb01
```

### 2. Install MariaDB and start it
```bash
sudo dnf install mariadb mariadb-server -y
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```
`enable --now` starts the service immediately and also at every boot.

### 3. Open the MariaDB shell as root
```bash
sudo mysql -uroot
```

### 4. Create the database, user and permissions
```sql
CREATE DATABASE kodekloud_db6;
CREATE USER 'kodekloud_rin'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON kodekloud_db6.* TO 'kodekloud_rin'@'%';
FLUSH PRIVILEGES;
```

### 5. Verify
```sql
SHOW DATABASES;
SHOW GRANTS FOR 'kodekloud_rin'@'%';
```


## How it works
- `kodekloud_db6.*` means "every table in the database `kodekloud_db6`". `*.*` would mean every database, which is far too much.
- `'kodekloud_rin'@'%'` is user plus host. `%` means the user can connect from any host. If the host is left out, MariaDB uses `%`.
- `GRANT ALL PRIVILEGES` takes effect immediately. `FLUSH PRIVILEGES` isn't strictly needed after `GRANT` or `CREATE USER`, but it is harmless.
- `sudo mysql -uroot` works without a password because root authenticates through the local socket for the OS root user.

## Key Takeaway
- In MariaDB and MySQL, users and databases are created in the SQL shell, not the OS. This is the same idea as PostgreSQL roles on Day 17.
- A MariaDB user is identified by name **and** host, so `'user'@'localhost'` and `'user'@'%'` are different accounts.