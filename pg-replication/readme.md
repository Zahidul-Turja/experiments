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

<!--
Paste this after "### 2. Prepare the primary database" in your README.
It replaces the empty "## Stage 2" and "## Stage 3" headings.

Assumptions (adjust if your docker-compose.yml differs):
- compose services: primary, replica1, replica2, replica3
- container names: pg-primary, pg-replica1, pg-replica2, pg-replica3
- each node has its own volume mounted at /var/lib/postgresql/data
- superuser: postgres, database: replication_lab
-->

### 3. Create a replication user

Replicas connect to the primary as a normal PostgreSQL role that has the `REPLICATION` attribute. That attribute lets the role stream WAL; it does not by itself grant access to table data.

```bash
docker exec -it pg-primary \
  psql -U postgres -d replication_lab \
  -c "CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'replicator_pass';"
```

(Fine for a lab. Never hard-code passwords like this in real setups.)

### 4. Allow replicas to connect (`pg_hba.conf`)

The `database` column in `pg_hba.conf` has a special keyword, `replication`. The keyword `all` does **not** match it, so the default `host all all all ...` line doesn't cover replication connections from other containers. Add an explicit rule:

```bash
docker exec pg-primary bash -c \
  "echo 'host replication replicator all scram-sha-256' >> /var/lib/postgresql/data/pg_hba.conf"

docker exec -it pg-primary \
  psql -U postgres -d replication_lab -c "SELECT pg_reload_conf();"
```

Verify PostgreSQL parsed the rule:

```bash
docker exec -it pg-primary \
  psql -U postgres -d replication_lab \
  -c "SELECT line_number, type, database, user_name, address, auth_method, error FROM pg_hba_file_rules;"
```

You should see your new `replication | {replicator}` row with an empty `error` column. In production, replace `all` with the replicas' actual subnet.

### 5. Turn the replicas into real standbys

Right now `replica1..3` are just independent PostgreSQL clusters that happen to be running. Each has its own system identifier, so they can't replay the primary's WAL. A standby must start from a **physical copy** of the primary. The tool for that is `pg_basebackup`.

For each replica we will:

1. Stop the container.
2. Create a **replication slot** on the primary. A slot makes the primary keep the WAL a replica hasn't received yet, so a slow or disconnected replica doesn't lose its place.
3. Wipe the replica's data directory.
4. Run `pg_basebackup` from the primary into it.
   - `-X stream` also streams the WAL generated during the copy
   - `-S` uses the slot
   - `-R` writes `standby.signal` (which makes PostgreSQL start in standby mode) and `primary_conninfo` / `primary_slot_name` into `postgresql.auto.conf`
5. Start the container again.

We'll need this procedure again later (rebuilding a failed replica), so put it in a script, `rebuild-replica.sh`:

```bash
#!/usr/bin/env bash
# usage: ./rebuild-replica.sh <compose-service> <name> <upstream-container>
# e.g.   ./rebuild-replica.sh replica1 replica1 pg-primary
set -euo pipefail

SERVICE=$1
NAME=$2
UPSTREAM=$3
SLOT="${NAME}_slot"

docker compose stop "$SERVICE"

# (re)create the slot on the upstream node
docker exec "$UPSTREAM" psql -U postgres -d replication_lab -v ON_ERROR_STOP=1 \
  -c "SELECT pg_drop_replication_slot(slot_name) FROM pg_replication_slots WHERE slot_name = '$SLOT';" \
  -c "SELECT pg_create_physical_replication_slot('$SLOT');"

# wipe the data dir and take a base backup into it
docker compose run --rm --no-deps -T --entrypoint bash "$SERVICE" -c "
  find /var/lib/postgresql/data -mindepth 1 -delete &&
  gosu postgres pg_basebackup \
    -d 'host=$UPSTREAM port=5432 user=replicator password=replicator_pass application_name=$NAME' \
    -D /var/lib/postgresql/data -X stream -S '$SLOT' -R -P
"

docker compose start "$SERVICE"
```

Note that `application_name=replicaN` is baked into the connection string. That is how each standby will be identified in `pg_stat_replication` (otherwise they all show up as `walreceiver`), and it is what synchronous replication matches on in Stage 4.

Run it for all three replicas:

```bash
chmod +x rebuild-replica.sh
for i in 1 2 3; do ./rebuild-replica.sh replica$i replica$i pg-primary; done
```

Peek at what `-R` generated:

```bash
docker exec pg-replica1 bash -c \
  "ls /var/lib/postgresql/data/standby.signal && tail -n 3 /var/lib/postgresql/data/postgresql.auto.conf"
```

### 6. Verify replication is running

Check the replica logs for a line like `started streaming WAL from primary`:

```bash
docker compose logs replica1 | grep -i -E "streaming|ready to accept read-only"
```

Each replica should report that it is in recovery (= standby):

```bash
for c in pg-replica1 pg-replica2 pg-replica3; do
  docker exec $c psql -U postgres -d replication_lab -Atc "SELECT '$c', pg_is_in_recovery();"
done
```

Expected: `t` for every replica. On `pg-primary` the same query returns `f`.

On the primary you should now see three connected standbys:

```bash
docker exec -it pg-primary \
  psql -U postgres -d replication_lab \
  -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
```

Expected: three rows with `state = streaming` and `sync_state = async` (the default).

---

## Stage 2: Observe replication

### 1. Write on the primary, read on the replicas

```bash
docker exec -it pg-primary psql -U postgres -d replication_lab -c "
CREATE TABLE events (
  id         serial PRIMARY KEY,
  payload    text,
  created_at timestamptz DEFAULT now()
);
INSERT INTO events (payload) VALUES ('hello'), ('from'), ('primary');"
```

Read it from a replica:

```bash
docker exec -it pg-replica1 psql -U postgres -d replication_lab -c "SELECT * FROM events;"
```

(You can also use your host's `psql` / a GUI on ports 5433, 5434, 5435.)

### 2. Replicas are read-only

```bash
docker exec -it pg-replica1 psql -U postgres -d replication_lab \
  -c "INSERT INTO events (payload) VALUES ('nope');"
```

You should get `ERROR: cannot execute INSERT in a read-only transaction`. This is a *hot standby*: it replays WAL continuously and serves read-only queries at the same time.

### 3. Primary-side view: `pg_stat_replication`

One row per connected standby (actually per WAL sender process):

```sql
SELECT application_name, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

An **LSN** (Log Sequence Number) is a position in the WAL. The columns are a pipeline:

| Column | Meaning |
|---|---|
| `sent_lsn` | WAL sent over the network |
| `write_lsn` | written to the standby's OS cache |
| `flush_lsn` | flushed (fsync) to the standby's disk |
| `replay_lsn` | actually applied, so *visible to queries* on the standby |

Lag in bytes per replica:

```sql
SELECT application_name,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replay_lag_bytes
FROM pg_stat_replication;
```

### 4. Standby-side view: `pg_stat_wal_receiver`

Run on a replica:

```sql
SELECT status, sender_host, slot_name, receive_start_lsn, written_lsn, flushed_lsn,
       latest_end_lsn, latest_end_time
FROM pg_stat_wal_receiver;

SELECT pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn()  AS replayed,
       pg_last_xact_replay_timestamp() AS last_replayed_commit;
```

Received but not yet replayed WAL is normal under load. Large gaps between the two mean the replica is struggling to *apply* changes, not to *receive* them.

### 5. Replication slots

On the primary:

```sql
SELECT slot_name, slot_type, active, restart_lsn, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retained
FROM pg_replication_slots;
```

`restart_lsn` is the oldest WAL position the primary must keep for that slot. Keep an eye on this view; we'll abuse it in Stage 3.

### 6. Create some lag on purpose

Generate a burst of writes and immediately look at the lag:

```sql
-- on primary
INSERT INTO events (payload)
SELECT md5(random()::text) FROM generate_series(1, 2000000);

SELECT application_name, replay_lag,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS bytes_behind
FROM pg_stat_replication;
```

Then pause replay on one replica to see **stale reads** (replication is asynchronous!):

```sql
-- on replica1
SELECT pg_wal_replay_pause();

-- on primary
INSERT INTO events (payload) VALUES ('you cannot see me on replica1 yet');

-- on replica1: row is missing, but WAL has been received
SELECT count(*) FROM events WHERE payload LIKE 'you cannot%';
SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();   -- receive is ahead of replay

-- on replica1: resume
SELECT pg_wal_replay_resume();
```

---

## Stage 3: Break things

> Start from a healthy cluster (Stage 1 done, Stage 2 table present). If you wreck the lab, reset it:
> ```bash
> docker compose down -v      # deletes ALL volumes
> docker compose up -d
> ```
> then redo Stage 1 steps 3 to 6.

### 1. A replica goes down

```bash
docker compose stop replica2
```

On the primary:

```sql
SELECT application_name, state FROM pg_stat_replication;      -- only 2 rows now
SELECT slot_name, active, wal_status FROM pg_replication_slots; -- replica2_slot: active = f

INSERT INTO events (payload) SELECT md5(random()::text) FROM generate_series(1, 500000);

SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retained
FROM pg_replication_slots;
```

The primary keeps writing normally, but the slot for `replica2` forces it to hold on to WAL. Bring the replica back and watch it catch up:

```bash
docker compose start replica2
docker exec -it pg-primary psql -U postgres -d replication_lab \
  -c "SELECT application_name, state, pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS bytes_behind FROM pg_stat_replication;"
```

**Lesson:** slots make replicas resilient to downtime, but an abandoned slot makes the primary's `pg_wal` grow until the disk fills up.

### 2. A replica falls too far behind

Cap how much WAL a slot may retain, then exceed it:

```sql
-- on primary
ALTER SYSTEM SET max_slot_wal_keep_size = '64MB';
SELECT pg_reload_conf();
```

```bash
docker compose stop replica2
```

```sql
-- on primary: generate well over 64MB of WAL
INSERT INTO events (payload) SELECT md5(random()::text) FROM generate_series(1, 3000000);
CHECKPOINT;

SELECT slot_name, wal_status FROM pg_replication_slots;   -- replica2_slot should become 'lost'
```

```bash
docker compose start replica2
docker compose logs --tail 20 replica2     # "requested WAL segment ... has already been removed"
```

The replica can no longer catch up. The only fix is a fresh base backup (see "Rebuild a failed replica" below). This is the trade-off of `max_slot_wal_keep_size`: the primary's disk is protected, but replicas can be sacrificed.

Reset the setting when done:

```sql
ALTER SYSTEM RESET max_slot_wal_keep_size;
SELECT pg_reload_conf();
```

### 3. Rebuild a failed replica

Exactly the procedure from Stage 1, which is why it's a script:

```bash
./rebuild-replica.sh replica2 replica2 pg-primary
```

Verify it's streaming again in `pg_stat_replication`.

### 4. The primary goes down

```bash
docker compose stop primary
```

- Writes are impossible everywhere (nobody is writable).
- Replicas keep serving **reads**, with data as of the last WAL they received.
- Replica logs show repeated `could not connect to the primary server`, and the standbys keep retrying.

```bash
docker exec -it pg-replica1 psql -U postgres -d replication_lab -c "SELECT count(*) FROM events;"
```

PostgreSQL will **not** promote a replica automatically. Something (a human, Patroni, repmgr, ...) has to decide.

### 5. Failover: promote a replica

First, pick the most up-to-date replica (the one that received the most WAL). Compare on each replica:

```bash
for c in pg-replica1 pg-replica2 pg-replica3; do
  docker exec $c psql -U postgres -d replication_lab -Atc "SELECT '$c', pg_last_wal_receive_lsn();"
done
```

Promote the winner (say `pg-replica1`):

```bash
docker exec -it pg-replica1 psql -U postgres -d replication_lab -c "SELECT pg_promote();"
```

Verify:

```sql
SELECT pg_is_in_recovery();                 -- f
SELECT timeline_id FROM pg_control_checkpoint();   -- timeline increased (e.g. 2)
INSERT INTO events (payload) VALUES ('written after failover');
```

The **timeline** is a numbered branch of WAL history. Every promotion starts a new timeline, which is how PostgreSQL tells apart "history before failover" from "history after".

Now repoint the remaining replicas to the new primary. First create their slots on the new primary:

```sql
-- on pg-replica1 (new primary)
SELECT pg_create_physical_replication_slot('replica2_slot');
SELECT pg_create_physical_replication_slot('replica3_slot');
```

Then on each remaining replica (change the name accordingly):

```sql
-- on pg-replica2
ALTER SYSTEM SET primary_conninfo =
  'host=pg-replica1 port=5432 user=replicator password=replicator_pass application_name=replica2';
SELECT pg_reload_conf();
```

Check `pg_stat_replication` on `pg-replica1`. By default replicas follow the new timeline automatically (`recovery_target_timeline = 'latest'`).

If a replica had received *more* WAL than the one you promoted, it has diverged and can't follow. That's why you promote the most advanced one, and why such a replica must be rebuilt.

### 6. The old primary comes back (split-brain)

```bash
docker compose start primary
docker exec -it pg-primary psql -U postgres -d replication_lab -c "SELECT pg_is_in_recovery();"
```

It returns `f`. The old primary doesn't know it was replaced and happily accepts writes, so now there are **two primaries with different data**. This is split-brain, and exactly what real failover tooling (and fencing) exists to prevent.

To bring it back as a standby of the new primary, either use `pg_rewind` (needs `wal_log_hints = on` or data checksums, which this lab doesn't enable) or just rebuild it:

```bash
./rebuild-replica.sh primary old_primary pg-replica1
```

Now the topology is: `pg-replica1` primary, with `replica2`, `replica3` and `pg-primary` as standbys.

### 7. Replication is not a backup

Replication copies **every** change, including mistakes. Try it (on whichever node is the current primary):

```sql
CREATE TABLE important AS SELECT * FROM events LIMIT 10;
SELECT count(*) FROM important;     -- on a replica: 10

DROP TABLE important;
-- on a replica, moments later:
SELECT count(*) FROM important;     -- ERROR: relation "important" does not exist
```

The `DROP TABLE` (or a bad `DELETE`/`UPDATE`) reached all the replicas within milliseconds. Real protection requires:

- **Base backups + WAL archiving** for point-in-time recovery (PITR), usually via pgBackRest or Barman
- Logical dumps (`pg_dump`) for portability
- Optionally a **delayed replica**, which is a standby that deliberately applies WAL late:

```sql
-- on a replica
ALTER SYSTEM SET recovery_min_apply_delay = '5min';
SELECT pg_reload_conf();
```

That gives you a window to notice a mistake and recover from the delayed replica, but it's a safety net, not a replacement for backups.

---

## Stage 4: Synchronous replication

> Do this on a fresh lab (`docker compose down -v`, then Stage 1) so the topology is the original one.

By default replication is **asynchronous**: `COMMIT` returns as soon as WAL is flushed on the primary. That is fast, but a primary crash can lose recently committed transactions that hadn't reached any replica.

Make `replica1` and `replica2` synchronous candidates, where the primary waits for any one of them:

```sql
-- on primary
ALTER SYSTEM SET synchronous_standby_names = 'FIRST 1 (replica1, replica2)';
SELECT pg_reload_conf();

SELECT application_name, sync_state FROM pg_stat_replication;
```

Expected: `replica1 = sync`, `replica2 = potential`, `replica3 = async`. The names must match each standby's `application_name`, which is why we set it in `primary_conninfo`.

Now check what a commit really waits for. The `synchronous_commit` setting controls it:

| `synchronous_commit` | `COMMIT` returns when... | Risk |
|---|---|---|
| `off` | before local WAL flush | can lose recent commits on crash |
| `local` | flushed on primary only | lost if primary dies before replicas get it |
| `remote_write` | sync standby has written WAL (OS cache) | |
| `on` (default) | sync standby has **flushed** WAL to disk | |
| `remote_apply` | sync standby has **applied** it | replicas read your write immediately |

Break it. Stop both synchronous candidates:

```bash
docker compose stop replica1 replica2
```

```sql
-- on primary: this will HANG
INSERT INTO events (payload) VALUES ('blocked');
```

Cancel it with Ctrl+C. The primary refuses to acknowledge a commit it can't guarantee, so **synchronous replication trades availability for durability**. In another session you can see it waiting with:

```sql
SELECT pid, wait_event_type, wait_event, query FROM pg_stat_activity WHERE wait_event = 'SyncRep';
```

Start the replicas again and the stuck commits complete.

Try `SET synchronous_commit = remote_apply;` in a session, insert on the primary and immediately read from `replica1`: the row is always there. Then undo the whole thing:

```sql
ALTER SYSTEM RESET synchronous_standby_names;
SELECT pg_reload_conf();
```

---

## Stage 5: Read scaling and connection routing

Replicas can serve read traffic, but **the application must decide where each query goes**. Options, from simple to heavy:

- **In the application** (e.g. Django database routers, below)
- **A proxy that understands roles**: HAProxy with a health check (e.g. against Patroni's REST API), pgpool-II, or PgBouncer in front of each node
- **Multi-host connection strings** from libpq/psycopg: `host=a,b,c target_session_attrs=read-write` finds the primary, and `target_session_attrs=prefer-standby` prefers a replica

Django example:

```python
# settings.py
DATABASES = {
    "default": {  # primary
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "replication_lab", "USER": "postgres", "PASSWORD": "postgres",
        "HOST": "localhost", "PORT": "5432",
    },
    "replica": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "replication_lab", "USER": "postgres", "PASSWORD": "postgres",
        "HOST": "localhost", "PORT": "5433",
    },
}
DATABASE_ROUTERS = ["routers.PrimaryReplicaRouter"]

# routers.py
class PrimaryReplicaRouter:
    def db_for_read(self, model, **hints):
        return "replica"

    def db_for_write(self, model, **hints):
        return "default"

    def allow_relation(self, obj1, obj2, **hints):
        return True

    def allow_migrate(self, db, app_label, model_name=None, **hints):
        return db == "default"
```

Things to think about once you route reads to replicas:

- **Read-your-writes:** a user saves something and the next page load reads from a lagging replica and doesn't see it. Fixes: read from the primary right after a write, use `remote_apply` for critical writes, or route by session.
- **Replica lag as a health signal:** take a replica out of rotation when its lag exceeds a threshold.
- **Long queries on replicas** can conflict with WAL replay (`canceling statement due to conflict with recovery`). Look at `hot_standby_feedback` and `max_standby_streaming_delay`, and their trade-offs.
- **Failover automation:** this lab does it by hand. Look at Patroni, repmgr or a managed service for the real thing.

---

## Cheat sheet

| What | Where | Query / command |
|---|---|---|
| Am I a standby? | any node | `SELECT pg_is_in_recovery();` |
| Connected standbys, lag | primary | `SELECT * FROM pg_stat_replication;` |
| Receiver status | standby | `SELECT * FROM pg_stat_wal_receiver;` |
| Slots and retained WAL | primary | `SELECT * FROM pg_replication_slots;` |
| Current WAL position | primary | `SELECT pg_current_wal_lsn();` |
| Received / replayed position | standby | `SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();` |
| Byte difference of two LSNs | any | `SELECT pg_wal_lsn_diff(lsn1, lsn2);` |
| Pause / resume replay | standby | `pg_wal_replay_pause()` / `pg_wal_replay_resume()` |
| Promote a standby | standby | `SELECT pg_promote();` |
| Current timeline | any | `SELECT timeline_id FROM pg_control_checkpoint();` |
| Rebuild a replica | host | `./rebuild-replica.sh <service> <name> <upstream-container>` |

## Clean up

```bash
docker compose down -v
```
