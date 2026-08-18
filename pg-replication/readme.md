## Primary plan

                    ┌──────────────┐
                    │   pg-primary │
                    │   PostgreSQL │
                    └──────┬───────┘
                           │
              WAL streaming replication
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
       ┌─────────────┐  ┌─────────────┐  ┌──────────────┐
       │ pg-replica1 │  │ pg-replica2 │  │  pg-replica3 │
       │   standby   │  │   standby   │  │    standby   │
       └─────────────┘  └─────────────┘  └──────────────┘

## What we will learn

Primary vs standby
WAL
Streaming replication
Replication slots
pg_stat_replication
pg_stat_wal_receiver
Synchronous vs asynchronous replication
Replica lag
Promotion
Failover
What happens when a replica goes down
What happens when the primary goes down
Rebuilding a failed replica
Why replication isn't the same thing as backup
Eventually, read scaling and connection routing

## Stage 1: Basic replication

### 1. Fire up the containers

1. Start the databases by
   ```bash
   docker compose up -d
   ```

````
   then check the containers with
```bash
docker compose ps
````

you should see something like

```bash
NAME          IMAGE         COMMAND                  SERVICE    CREATED          STATUS         PORTS
pg-primary    postgres:17   "docker-entrypoint.s…"   primary    11 seconds ago   Up 7 seconds   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp
pg-replica1   postgres:17   "docker-entrypoint.s…"   replica1   11 seconds ago   Up 7 seconds   0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp
pg-replica2   postgres:17   "docker-entrypoint.s…"   replica2   11 seconds ago   Up 7 seconds   0.0.0.0:5434->5432/tcp, [::]:5434->5432/tcp
pg-replica3   postgres:17   "docker-entrypoint.s…"   replica3   11 seconds ago   Up 7 seconds   0.0.0.0:5435->5432/tcp, [::]:5435->5432/tcp
```

then you can run

```bash
docker compose logs
```

and look for _database system is ready to accept connections_ for each containers. this indicates the databases are ready to accept connections

then can verify by the following

```bash
docker exec -it pg-primary \
    psql -U postgres -d replication_lab \
    -c "SELECT version(), current_database();"
```

here _pg-primary_ is the container name so to check the replicas you need to update this part the respective container names: `pg-replica1`, `pg-replica2`, and `pg-replica3` and as the user and password is same for every one no need to change them

you should see something like this

```bash
                                                       version                                                        | current_database
----------------------------------------------------------------------------------------------------------------------+------------------
 PostgreSQL 17.11 (Debian 17.11-1.pgdg13+2) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit | replication_lab
(1 row)
```

### 2. Prepare the primary database

PostgreSQL writes changes to the _Write-Ahead Log (WAL)_. For replication, PostgreSQL needs to put enough information into WAL for another PostgreSQL instance to reproduce those changes.

We also need to set (or check if the defaults are suited for replication) some parameters: `wal_level`, `max_wal_senders`, `max_replication_slots`. Also we need to update the `pg_hba.conf` for setting permissions to connect for the replicas because even if PostgreSQL is configured to generate and send WAL, the replicas still need permission to connect. **HBA = Host-Based Authentication.**

run the following command

```bash
docker exec -it pg-primary \
  psql -U postgres -d replication_lab \
  -c "SHOW wal_level;" \
  -c "SHOW max_wal_senders;" \
  -c "SHOW max_replication_slots;"
```

you should see something like this

```bash
 wal_level
-----------
 replica
(1 row)

 max_wal_senders
-----------------
 10
(1 row)

 max_replication_slots
-----------------------
 10
(1 row)
```

then to locate the Host-Based Authentication file (pg_hba.conf)

```bash
docker exec -it pg-primary \
  psql -U postgres -d replication_lab \
  -c "SHOW hba_file;"
```

```bash
               hba_file
--------------------------------------
 /var/lib/postgresql/data/pg_hba.conf
(1 row)
```

So we have

```bash
wal_level              = replica
max_wal_senders        = 10
max_replication_slots  = 10
hba_file               = /var/lib/postgresql/data/pg_hba.conf
```

## Stage 2: Observe replication

## Stage 3: Break things
