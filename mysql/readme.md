# Running MySQL with Docker Compose

## Start MySQL
If `docker-compose.yml` is in **root**:
```bash
docker compose up -d
```

If it’s in a **nested folder** (e.g., `mysql/`):
```bash
docker compose -f mysql/docker-compose.yml up -d
```

---

## .env Configuration
Create a `.env` file at the project root:

```env
MYSQL_ROOT_PASSWORD=root    // change this
MYSQL_DATABASE=example      // change this
MYSQL_USER=yourname         // change this
MYSQL_PASSWORD=pass         // change this
MYSQL_PORT=3306

ADMINER_PORT=8080
```

---

## Access Adminer (GUI)
1. Open [http://localhost:8080](http://localhost:8080)  
2. Select **MySQL** as the system  
3. ✅ You’re connected to MySQL via GUI  

---

## Access MySQL Monitor (CLI)

Run the following to open the MySQL shell:

```bash
docker compose -f mysql/docker-compose.yml run db mysql -u ${MYSQL_USER} -p --host=db
```

- `-u ${MYSQL_USER}` → username from `.env`  
- `-p` → prompts for password (`MYSQL_PASSWORD` from `.env`)  
- `--host=db` → container service name  

---

## Example Session

After entering the password ( from `.env`):

```bash
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 14
Server version: 8.0 MySQL Community Server - GPL
```

---

## List All Databases

```sql
SHOW DATABASES;
```

Output:

```
+--------------------+
| Database           |
+--------------------+
| example            |
| information_schema |
| performance_schema |
+--------------------+
```

---

✅ Now you can run any MySQL commands via Adminer (GUI) or MySQL Monitor (CLI).
