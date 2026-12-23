# GitLab Database Outage of 31st January 2017

Postmortem on the database outage of January 31, 2017, with the lessons we learned.

- Caused by accidental removal of data from our primary database server.
- How big was the outage?
    - Unavailability of services for around 18 hrs.
    - It impacted roughly 5k projects, 5k comments and 700 new users.
    - Git repositories and wikis were unavailable during the outage, but their data was not lost.
    - Enterprise, GitHost and self-hosted GitLab users were not affected.
- GitLab was using a single primary and a single secondary hot-standby database.
    - Hot standby means it is synced with the primary database, and if the primary goes down, the secondary is ready to take over.

## Timeline (UTC)

- They were experimenting with connection pooling and load balancing using **pgpool-II** on the staging database.
- Before starting, an engineer took a manual **LVM snapshot** of production and loaded it into staging (~17:20).
    - An LVM snapshot is the state of the filesystem at a particular time.
- Around 19:00, the database load increased, suspected to be due to spam.
    - Part of the load was caused by a background job trying to remove a GitLab employee and their associated data, because the account was flagged for abuse and accidentally scheduled for removal.
- Around 23:00, due to the load, the secondary started lagging behind and replication failed.

### How hot standby works: WAL

- Hot standby works on the concept of **WAL (Write-Ahead Log)**. Whenever something changes in the database, it is written to WAL files in the WAL directory, and the secondary consumes them.
- WAL has a retention policy. It uses storage, so after a configured amount, the primary starts reusing the space of older segments for new WAL records.
    - **WAL Generation:** Primary records every database change in transaction logs.
    - **WAL Consumption:** Secondary receives and replays those logs to stay synchronized.
    - **WAL Retention:** Primary decides how long to keep WAL files before recycling or removing them.
    - **WAL Archiving:** PostgreSQL stores copies of completed WAL files in external storage for future use. **GitLab was not using this.**

### Re-syncing the secondary

- The primary had already removed WAL segments that the secondary still needed, so the engineer had to run `pg_basebackup`, which copies the Postgres cluster from the primary.
    - For this, we need to stop the secondary, clear its data directory, resync it with the primary and start fresh.
    - That means for some time GitLab had no failover secondary database.
- `pg_basebackup` also requires a WAL connection, so the engineer could not connect to the primary for the backup.
    - **`max_wal_senders` limit:** Initially the limit was 3. Because the engineer could not connect, they increased it to 32.
    - PostgreSQL then failed to restart, as `max_connections` was set to 8000, which required too many semaphores. After changing it to 2000, things started again.
- `pg_basebackup` still appeared to hang. It was actually waiting for the primary to start sending data, which is normal but was not clearly documented.

### The accidental deletion

- Around 23:30, the engineer thought leftover files in the secondary's data directory were the problem. While trying to delete that directory, they accidentally deleted the **primary** database directory.
- Approximately 300 GB of data got deleted. At this point, the primary data was also gone.

### Why the backups didn't help

- The daily `pg_dump` backup wasn't available due to a version mismatch (`pg_dump` 9.2 against PostgreSQL 9.6).
- The failures went unnoticed because the alert emails were rejected, as DMARC signing wasn't configured for them.
- Azure disk snapshots were not enabled for the database servers.

## Recovery

- GitLab had two LVM snapshots available. One was almost 24 hours old, while the other was approximately 6 hours old.
- They decided to recover using the more recent snapshot.
- They copied the database from staging back to production.
- They separately restored webhooks, and increased database sequences by 100,000 to avoid reusing existing IDs.
- The recovery was extremely slow because staging was on slow Azure disks.
- Copying the database took approximately 18 hours.

## Lessons / Improvements

- Test backup restores regularly and give someone ownership of them.
- Monitor backups properly instead of relying only on failure emails.
- Take more frequent snapshots, and use WAL archiving for point-in-time recovery.
- Make it obvious which server you are on (production vs staging, primary vs secondary).