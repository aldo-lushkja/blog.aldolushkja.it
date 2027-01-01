---
title: "One Authoritative Writer per Record During a Database Cutover"
description: "How Pinecone migrated metadata from Postgres to FoundationDB using WAL positions, read fallbacks, and short per-index write freezes."
pubDate: 2027-01-01
tags: ["distributed-systems", "database-migrations", "consistency", "foundationdb"]
draft: true
---

Migrating a database is relatively straightforward when you can stop the application, copy the data, verify it, and point everything at the new database.

Things get interesting when the application keeps writing to the records you're copying.

In September 2026, Pinecone finished removing Postgres from its data plane. At its peak, the infrastructure included roughly 77 managed Postgres databases across AWS, GCP, and Azure. Some of that data moved to object storage, while **FoundationDB** took over the remaining system and control metadata.

One particularly interesting decision in [Pinecone's migration write-up](https://www.pinecone.io/blog/postgres-to-foundationdb/) was how the team avoided application-level dual writes.

Each application write went to a single database. Reads could temporarily consult both.

Making that work required two different migration strategies, depending on whether the underlying data could be reconstructed.

## The Problem with Dual Writes

A common approach to a live database migration is to introduce a period during which the application writes to both databases.

In Java, a simplified implementation might look like this.

```java
public void saveMapping(NamespaceMapping mapping) {
    postgresRepository.save(mapping);
    foundationDbRepository.save(mapping);
}
```

What happens if Postgres commits successfully and the application crashes before executing the second call?

Postgres now contains a change that FoundationDB knows nothing about. Wrapping the method in a local database transaction doesn't make the two independent commits atomic.

Retries introduce another problem. Consider two updates to the same record.

| Operation | Postgres | FoundationDB |
| :--- | :--- | :--- |
| Write A succeeds only in Postgres | A | — |
| Write B succeeds in both databases | B | B |
| Retry the failed FoundationDB write for A | B | A |

Both operations have now completed, and the databases still disagree.

You can solve this with version checks, durable change streams, reconciliation jobs, or a suitable distributed transaction protocol. Each introduces additional work into the migration.

Pinecone chose to keep a single destination for each application write and handle the transfer of existing records separately.

The next question was how to determine which copy a reader could trust.

## Understanding the Metadata Being Migrated

Pinecone stores its index data in immutable files in object storage. Incoming writes first enter a **write-ahead log (WAL)**, and index builders process those writes to produce files that query executors can load.

Two pieces of metadata are particularly relevant to the migration.

| Metadata | Responsibility | Rebuildable? |
| :--- | :--- | :--- |
| **Manifest** | Lists the files that currently make up a namespace | Yes, from the WAL |
| **Namespace mapping** | Identifies where a namespace's data lives | No |

A namespace is a partition of a Pinecone index.

If an index builder loses its latest manifest, it can resume from an earlier manifest and replay the remaining operations. That costs processing time, but the original writes are still available.

Losing a namespace mapping is a different problem. The files might still exist in object storage, but the system has lost the authoritative information it needs to locate the namespace's data.

That distinction determines how much concurrency the migration can safely tolerate.

## Migrating Manifests with Read Fallbacks

Pinecone migrated manifests in four phases.

| Phase | Reads | Application writes |
| :--- | :--- | :--- |
| 1. Introduce fallback | FoundationDB, then Postgres on a miss | Postgres |
| 2. Switch writers | FoundationDB, then Postgres on a miss | FoundationDB after rollout |
| 3. Backfill existing manifests | FoundationDB, then Postgres on a miss | FoundationDB |
| 4. Remove fallback | FoundationDB | FoundationDB |

Initially, FoundationDB contained no manifests, so every read fell back to Postgres. Once writers started publishing manifests to FoundationDB, frequently updated namespaces migrated naturally.

The read path is simple enough to express with Java's `Optional`.

```java
public Optional<Manifest> findManifest(String namespaceId) {
    return foundationDbRepository.find(namespaceId)
        .or(() -> postgresRepository.find(namespaceId));
}
```

Notice that the fallback happens when the record is missing. A database timeout is a different condition and needs its own error handling.

### Why the Order Matters

Suppose you run the backfill *before* switching the writers.

1. The backfill copies manifest `M1` from Postgres to FoundationDB.
2. An index builder publishes a newer manifest `M2` to Postgres.
3. A query finds `M1` in FoundationDB and returns it immediately.

The fallback never executes because FoundationDB already contains a record.

You could have a 0% fallback rate and still be serving stale manifests.

Switching the writers first prevents Postgres from continuously receiving new versions throughout the backfill. However, there's still a race to handle during deployment.

## Using WAL Positions to Protect Newer Manifests

Switching writers in a Kubernetes environment typically involves a rolling deployment. For a short period, old pods and new pods run alongside each other.

In Pinecone's case, an old pod could publish a manifest to Postgres while a new pod published another manifest for the same namespace to FoundationDB.

Each individual publication still went to one database, but both databases could receive competing versions.

Fortunately, every manifest records how far the index builder has progressed through **Pinecone's own WAL**. This is the log containing the underlying index operations, separate from PostgreSQL's internal replication WAL.

Consider the following illustrative positions for a single namespace.

| Event | Postgres WAL coverage | FoundationDB WAL coverage |
| :--- | ---: | ---: |
| Original manifest | 100 | — |
| New pod publishes a manifest | 100 | 150 |
| Old pod finishes an earlier build | 120 | 150 |
| Backfill processes the Postgres record | 120 | 150 |

An unconditional copy would move FoundationDB backwards from position `150` to `120`.

Instead, the backfill compares the WAL coverage of both manifests and replaces the destination only when the incoming manifest has progressed further.

The following pseudocode illustrates the comparison.

```python
def backfill_manifest(source):
    with foundationdb.transaction() as tx:
        current = tx.get_manifest(source.namespace_id)

        if current is None or source.wal_position > current.wal_position:
            tx.set_manifest(source.namespace_id, source)
```

The transaction boundary matters here. If you read the destination, compare the positions, and perform an independent write, a live index builder could publish a newer manifest between the comparison and the update.

FoundationDB's serializable transactions allow the comparison and replacement to execute as a single operation, with conflicting transactions retried as necessary.

### What Happens to a Discarded Manifest?

A WAL position tells you how much of the original write history a manifest covers. It doesn't necessarily tell you which manifest incorporates the most recent compaction work.

Two manifests can cover the same operations while referencing different sets of files.

Pinecone could afford to discard some of that work because the index builder could replay the WAL from the surviving manifest's position. The team also paused garbage collection during the migration, keeping files that a compaction would otherwise have made eligible for deletion.

Before completing the cutover for each cluster, Pinecone compared the WAL positions again to verify that no Postgres manifest was ahead of its FoundationDB counterpart.

That's a much stronger verification than simply comparing record counts.

## Migrating Authoritative Namespace Mappings

The namespace mappings required a different approach.

Multiple services could modify them, and there was no independent log from which Pinecone could reconstruct a lost mapping. Before starting the migration, the team also required continuous FoundationDB backups and daily snapshots on every production cluster.

To transfer write ownership, Pinecone introduced a small migration state table in Postgres. Each index had its own state.

| State | Mapping write behavior |
| :--- | :--- |
| `POSTGRES` | Lock the state row and update the mapping in Postgres within the same transaction |
| `MIGRATING` | Wait and retry |
| `FOUNDATIONDB` | Write directly to FoundationDB |

The state names below are illustrative. The important part is how the application coordinates its writes with the migration process.

### Why a Feature Flag Alone Isn't Enough

Imagine a service checking a feature flag before deciding where to write.

```java
if (migrationService.isMigrated(indexId)) {
    foundationDbRepository.save(mapping);
} else {
    postgresRepository.save(mapping);
}
```

There's a window between checking the flag and committing the write.

A service could read `false`, get suspended, and resume after the migration has already copied the last record and switched the index to FoundationDB. Its Postgres write would succeed, but subsequent reads would never see it.

Pinecone closed that window by locking the migration state row inside the same Postgres transaction that modified the mapping.

A simplified SQL example of the Postgres write path would look like this.

```sql
BEGIN;

SELECT state
FROM index_migration
WHERE index_id = 'products'
FOR UPDATE;

-- Continue only if the state is POSTGRES.
-- Otherwise end the transaction and retry or reroute.

UPDATE mappings
SET status = 'active'
WHERE index_id = 'products'
  AND namespace = 'tenant-42';

COMMIT;
```

As documented in [PostgreSQL's explicit locking documentation](https://www.postgresql.org/docs/17/explicit-locking.html), a `SELECT FOR UPDATE` prevents another transaction from modifying the locked row until the current transaction ends.

The migration process needs to update that same state row. Consequently, it has to wait for an in-flight Postgres mapping write to finish before changing the index's state.

Once the state changes to `MIGRATING`, subsequent writers wait. The migration process can now finish copying a stable set of records.

### Keeping the Write Freeze Short

Copying an entire index while holding up every mapping write would make the pause dependent on the size of the index.

Pinecone moved most of that work outside the critical section.

1. **Copy the existing mappings** to FoundationDB while Postgres continues accepting writes.
2. **Mark the index as migrating**, allowing existing Postgres transactions holding the state lock to finish.
3. **Copy and verify the remaining changes** accumulated during the initial copy.
4. **Switch the index to FoundationDB** and let waiting writers retry against the new database.

Reads continued throughout the process, and unrelated indexes could still accept writes.

According to Pinecone, the write pause for a typical index was well below one second. The longest recorded pause on a live index was approximately **3.5 seconds**.

Once every index had moved to FoundationDB, the team removed the migration state table along with the remaining Postgres infrastructure.

## Conclusion

The most useful question to ask before planning a database cutover is *what happens if two versions of this record disagree?*

For Pinecone's manifests, the answer was already available in the data model. The WAL position established how much work each manifest covered, and replay provided a recovery mechanism.

For namespace mappings, the application had to prevent conflicting updates during the handover. A per-index state row, a transactional lock, and a short write freeze provided that coordination.

Both migrations followed the same principle. Give each application write one destination, define how ownership changes, and verify that the destination contains everything it needs before retiring the source.

Sometimes a few milliseconds of deliberately blocked writes are considerably easier to reason about than months of maintaining two writable copies of the same data.

## Sources

- [Pinecone — Our data plane doesn't run on Postgres anymore](https://www.pinecone.io/blog/postgres-to-foundationdb/)
- [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)
- [PostgreSQL — pg_lsn Type and WAL Positions](https://www.postgresql.org/docs/current/datatype-pg-lsn.html)
