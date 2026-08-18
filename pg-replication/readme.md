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

### Stage 1: Basic replication

### Stage 2: Observe replication

### Stage 3: Break things
