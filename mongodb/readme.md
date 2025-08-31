# Running MongoDB with Docker Compose

## Start MongoDB
If `docker-compose.yml` is in **root**:
```bash
docker compose up -d
```

If it’s in a **nested folder** (e.g., `mongodb/`):
```bash
docker compose -f mongodb/docker-compose.yml up -d
```

---

## .env Configuration
Edit `.env` file at the project root:

```env
MONGO_INITDB_ROOT_USERNAME=root     // change this
MONGO_INITDB_ROOT_PASSWORD=example  // change this
MONGO_PORT=27017
```

---

## Connection String
Use this to connect from apps or tools:
```bash
mongodb://<username>:<password>@localhost:27017
```

Example (from `.env`):
```bash
mongodb://root:example@localhost:27017
```

---

## Connect via MongoDB Compass (GUI)
1. [Download MongoDB Compass](https://www.mongodb.com/products/tools/compass)  
2. Paste the connection string above (`root` / `example`)  
3. Hit **Connect** ✅

---

## Connect via Mongo Shell (CLI)

### 1. Open shell **without authentication**:
```bash
docker compose -f mongodb/docker-compose.yml run mongo mongosh --host mongo
```
👉 You’ll connect, but won’t be able to run commands like `show dbs` because authentication is required.

### 2. Open shell **with authentication**:
```bash
docker compose -f mongodb/docker-compose.yml run mongo mongosh -u root -p example --host mongo
```

- `-u root` → username from `MONGO_INITDB_ROOT_USERNAME`  
- `-p example` → password from `MONGO_INITDB_ROOT_PASSWORD`  
- `--host mongo` → container name (not `localhost`)  

Now you can run:
```bash
show dbs
```
Output:
```
admin   100.00 KiB
config  108.00 KiB
local    72.00 KiB
```

---

## Quit Mongo Shell
```bash
quit
```

---

✅ That’s it — you now have MongoDB running locally, with both GUI (Compass) and CLI (mongosh) access.
