# Running PostgreSQL with Docker Compose

## Start local PostgreSQL

### When `docker-compose.yml` is in the root folder

```bash
docker-compose up
```

### When `docker-compose.yml` is in nested folders

```bash
docker-compose -f ./postgresql/docker-compose.yml up
```

---

## .env Configuration

Create a `.env` file in the **project root** with the following content:

```env
POSTGRES_USER=root        // change this
POSTGRES_PASSWORD=pass    // change this
POSTGRES_DB=example       // change this
POSTGRES_PORT=5432        // change this

ADMINER_PORT=8080
```

---

## Access Adminer

- Open: [http://localhost:8080](http://localhost:8080)
- Select system as **PostgreSQL**
- Enter credentials from `.env`
- Hit login ✅

---

## Run Commands inside the Container

Example: check PostgreSQL version

```bash
docker-compose -f postgresql/docker-compose.yml run db \
  psql -U ${POSTGRES_USER} -p ${POSTGRES_PORT} -h db -d ${POSTGRES_DB} -c "SELECT version();"
```

---

### Explanation:
- `-U ${POSTGRES_USER}` → username from `.env`
- `-p ${POSTGRES_PORT}` → port (default 5432)
- `-h db` → host is the service name `db`
- `-d ${POSTGRES_DB}` → database name
- `-c "..."` → SQL command to run

---

### Sample Output

```sql
                                                           version
--------------------------------------------------------------------------------------------------------------------------
 PostgreSQL 16.1 (Debian 16.1-1.pgdg120+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 12.2.0-14) 12.2.0, 64-bit
(1 row)
```

---

✅ Now you can run any PostgreSQL commands via Adminer (GUI) or PostgreSQL Monitor (CLI).
