# Understanding Replicas

A replica is a continuously updated, read-only copy of a pgEdge Starfleet
Managed database. Each replica runs in its own availability zone, in the same
region as the primary. The primary is the one instance that accepts writes. A
database can have up to two replicas.

Replicas serve two purposes:

- Replicas keep the database available. If the primary or its zone fails,
  pgEdge Starfleet promotes a replica to be the new primary. Your application
  then reconnects to the same hostname.
- Replicas add read capacity. Your application can send reports, dashboards,
  and other queries to the replicas, where the queries do not compete with
  writes on the primary.

A database without replicas runs in a single zone. If its server fails, the
database restarts on another server within a few minutes. If the zone fails,
the database is unavailable until the zone recovers.

## Understanding Replication

Replicas use Postgres physical streaming replication. The primary records every
change in the write-ahead log (WAL) before the change takes effect. The primary
streams the WAL to each replica continuously, and each replica applies the same
changes in the same order.

Streaming replication has the following consequences:

- Each replica has a separate storage volume that holds a full copy of the
  database. The primary and the replicas do not share storage.
- A replica copies everything in the database, including roles, extensions, and
  every schema. You cannot replicate a subset of the tables.
- A replica refuses every write, because a replica accepts changes only from
  the primary.
- A replica can be slightly behind the primary; the delay between the two is
  called replica lag.

## Choosing a Configuration

The number of replicas and one durability setting determine how a database
behaves during a failure. The console calls the setting
`No data loss on failover`; the API calls the setting
`synchronous_replication`. The following table compares the four
configurations:

| Configuration | If the primary fails | During planned maintenance | Write speed | Read capacity |
|---------------|----------------------|----------------------------|-------------|---------------|
| No replicas | The database restarts on another server. A zone failure makes the database unavailable until the zone recovers. | The database is briefly unavailable while it restarts. | Normal | Primary only |
| One replica | The replica becomes the primary. The database can lose the last few seconds of writes. | The replica becomes the primary, and the database does not lose writes. | Normal | One replica |
| Two replicas, `No data loss on failover` on (default) | A replica becomes the primary, and the database does not lose committed writes. | A replica becomes the primary, and the database does not lose writes. | Slower, because each commit waits for a replica | Two replicas |
| Two replicas, `No data loss on failover` off | A replica becomes the primary. The database can lose the last few seconds of writes. | A replica becomes the primary, and the database does not lose writes. | Normal | Two replicas |

Use the following guidelines to choose a configuration:

- Choose no replicas for development, testing, and workloads that can tolerate
  an outage.
- Choose one replica when the application must survive a zone failure, but can
  tolerate the loss of a few seconds of writes.
- Choose two replicas with `No data loss on failover` on when the application
  cannot lose a committed write, such as an order or a payment.
- Choose two replicas with `No data loss on failover` off when read capacity
  and write speed matter more than the guarantee.

## Understanding the Limits of Replicas

Replicas protect a database from the failure of a server or a zone. Replicas do
not protect a database from the following events:

- An accidental `DELETE`, `DROP TABLE`, or faulty migration reaches every
  replica almost immediately. Restore a backup to recover from a mistake; see
  [Managing Backups](../using_console/managed_backups.md).
- An outage of the whole region affects every instance, because the primary and
  the replicas run in the same region.

The following limits also apply to replicas:

- A database can have at most two replicas.
- Each replica has the same size and storage capacity as the primary.
- A branch cannot have replicas.
- You cannot detach a replica to create a separate database.
- An individual replica does not have a dedicated hostname.
- pgEdge does not offer an uptime service level agreement (SLA) for replicas;
  see
  [Reviewing Failover and Switchover Times](#reviewing-failover-and-switchover-times).

## Adding and Removing Replicas

You can choose the number of replicas when you create a database, and change
the number at any time. Adding a replica does not interrupt the primary; the
primary continues to accept reads and writes while pgEdge Starfleet builds the
replica.

### Preparing to Add Replicas

Before you add replicas, confirm that:

- your account has a payment method, because pgEdge bills each replica.
- your plan allows the number of replicas you want; the default limit is two
  replicas per database.
- the database status is `available` or `degraded`.

Adding replicas to a database on a free trial ends the trial. For details, see
[Adding Replicas to a Trial Database](#adding-replicas-to-a-trial-database).

### Using the Console

To add or remove replicas on an existing database:

1. Select the database name in the navigation pane.
2. Select `Change replicas` from the `Actions` menu.
3. Select `0`, `1`, or `2` replicas.
4. If you selected `2`, choose whether `No data loss on failover` is on.
5. Review the change in cost, and confirm the change.

The database status displays `modifying` until the change completes. To create
a database with replicas, select the number of replicas in the create wizard
when you select the size.

### Using the API

The `replicas` field sets the number of replicas, from 0 to 2. For details
about access tokens, see [Using the Managed API](../api/managed_index.md).

The following command creates a database with two replicas:

```bash
curl -X POST https://api.pgedge.com/managed/v1/databases \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "orders",
    "region": "<region>",
    "size": "medium",
    "replicas": 2
  }'
```

The following command changes an existing database to one replica:

```bash
curl -X PATCH https://api.pgedge.com/managed/v1/databases/<database-id> \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{"replicas": 1}'
```

Send a replica change in a separate request from any change to the database's
services or network access. The API refuses a request that combines a replica
change with either of the other changes.

### Monitoring a Change

A new replica copies the full database before serving reads, so a replica of a
large database takes longer to build. The following table describes the
database status during a change:

| Status | Meaning |
|--------|---------|
| `modifying` | pgEdge Starfleet is adding or removing replicas. The primary continues to serve connections. |
| `available` | The change is complete, or the change failed and the previous replicas are still running. |
| `degraded` | The change failed, and pgEdge Starfleet could not confirm that every replica is running. |

A change fails if no zone has capacity for a replica, or if a replica does not
finish building in time. The status `available` can follow a failed change. To
confirm the result, check the Activity Log, or the `replicas` and
`synchronous_replication` fields. To retry a failed change, send the same
request again.

The `instances` field in the API response lists the primary and each replica.
Each entry has a role, `primary` or `replica`, and one of the following
statuses:

| Instance status | Meaning |
|-----------------|---------|
| `healthy` | The instance is running normally. |
| `creating` | pgEdge Starfleet is building the replica for the first time. |
| `rebuilding` | pgEdge Starfleet is replacing a replica that failed. |
| `unhealthy` | The instance is not working, or no zone has capacity for the replica. |

### Understanding the Effect of Other Operations

Replicas follow the database through each operation. The following table
describes how each operation affects the replicas:

| Operation | Effect on replicas |
|-----------|--------------------|
| Upgrade the size | pgEdge Starfleet resizes the replicas first, and then switches the primary role to a resized replica. Open connections close once. |
| Suspend and reactivate | The replicas stop with the primary, and restart when you reactivate the database. |
| Restore from a backup | pgEdge Starfleet restores the primary first, and then rebuilds the replicas. The database cannot fail over until a replica is ready. |
| Create a branch | The branch has no replicas, even when the source database has replicas. |
| Delete the database | pgEdge Starfleet deletes the replicas with the database. |

If pgEdge Starfleet cannot build every replica after a restore, or after you
create a database, the database is `degraded`. The primary continues to serve
connections, and pgEdge Starfleet builds the missing replicas when a zone has
capacity. After pgEdge Starfleet builds the replicas, send the same `replicas`
value again to return the status to `available`.

## Reading from Replicas

A database with replicas has three hostnames. The main hostname always reaches
the primary; the two read hostnames spread queries across replicas. pgEdge
Starfleet does not redirect queries automatically, so your application must
connect to a read hostname to use the replicas.

### Choosing a Hostname

The following table compares the three hostnames:

| Hostname | API field | Reaches | When no replica is ready |
|----------|-----------|---------|--------------------------|
| `<name>.<domain>` | `host` | The primary | Continues to work |
| `<name>-ro.<domain>` | `read_only_host` | The replicas only | Refuses connections |
| `<name>-r.<domain>` | `read_any_host` | The primary and the replicas | Continues to work, using the primary |

Use the following guidelines to choose a hostname:

- Use the main hostname for every write, and for any read that must return the
  latest data.
- Use the replicas-only hostname for reports, analytics, and other
  resource-intensive queries that must not run on the primary.
- Use the any-instance hostname for reads that must continue to work when no
  replica is ready.

Each connection reaches one instance, and stays on that instance until the
connection closes. A connection pool therefore spreads queries across instances
by opening several connections.

### Connecting to a Replica

The read hostnames appear on the `Connect` pane and in the API response when
the first replica is ready. The API returns `null` for both hostnames until
then. The following example shows part of the `connection` object for a
database with replicas:

```json
{
  "host": "brave-lucky-otter-3f9a1c2.use2.pgedge.cloud",
  "read_only_host": "brave-lucky-otter-3f9a1c2-ro.use2.pgedge.cloud",
  "read_any_host": "brave-lucky-otter-3f9a1c2-r.use2.pgedge.cloud",
  "port": 5432,
  "database": "app"
}
```

To connect to a replica:

1. Confirm that the allowlist for the read hostname includes your IP address.
   Each read hostname has a separate allowlist, which starts as a copy of the
   database allowlist; see
   [Controlling Network Access](managed_network_access.md).

2. Copy the password for `app_read_only` from the `Read-only` tab of the
   `Connect` pane.

3. Connect to the replicas-only hostname as `app_read_only`:

    ```bash
    PGSSLMODE=require PGPASSWORD=<password> psql -U app_read_only \
      -h <name>-ro.<domain> -p 5432 -d <database>
    ```

4. Run the following query to confirm that you reached a replica:

    ```sql
    SELECT pg_is_in_recovery();
    ```

    The query returns `t` on a replica and `f` on the primary.

Always connect to the read hostnames as `app_read_only`. The any-instance
hostname can reach the primary, where the `app` and `admin` roles can write.
The `app_read_only` role cannot write on any instance. For more information,
see [Managing Database Roles](managed_roles.md).

### Accounting for Replica Lag

A query on a replica can return data that is slightly out of date. For example,
a page that reads from a replica might display an old profile immediately after
a customer updates the profile.

`No data loss on failover` does not remove replica lag. The setting guarantees
that a replica has stored each commit; the replica might not have applied the
commit yet.

Lag increases during periods of heavy writes, or when a long query on a replica
prevents the replica from applying changes. The following query, run on a
replica, shows the time since the replica last applied a transaction:

```sql
SELECT now() - pg_last_xact_replay_timestamp() AS replica_delay;
```

The value also grows when the primary has no new transactions; a large value on
an idle database does not indicate a problem. The metrics for the database also
report the lag of each replica.

Use the following practices to account for lag:

- Read from the main hostname immediately after a write, when the reader must
  see the change.
- Send only queries that tolerate slightly old data to the read hostnames.
- Prepare to retry a long query. Postgres can cancel a query on a replica when
  the query conflicts with a change from the primary; the error includes the
  text `conflict with recovery`.

### Using Replicas with the MCP and RAG Servers

The MCP Server and the RAG Server read from the primary by default. You can
turn on replica reads for each server to prevent queries from AI applications
from slowing writes on the primary. Replica reads affect each server as
follows:

- The MCP Server sends queries to a replica. Replica reads are not available
  when `Allow writes` is on.
- The RAG Server sends retrieval queries to a replica. Loading documents
  continues to use the primary.

If no replica is ready, both servers read from the primary.

To turn on replica reads in the console, use the replica reads switch on the
server's card in the `AI Services` pane. To turn on replica reads through the
API, set `replica_reads` to `true` in the server's configuration.

Leave replica reads off when:

- an agent must see data that the agent or your application wrote moments
  earlier.
- your application must retrieve documents immediately after loading the
  documents.

## Understanding Failover and Switchover

The primary role moves to a replica in two situations. A failover is unplanned;
pgEdge Starfleet promotes a replica because the primary failed. A switchover is
planned; pgEdge Starfleet moves the primary role so that maintenance does not
require downtime.

### Understanding the Steps of a Failover

pgEdge Starfleet detects a failed primary and responds without any action from
you. A failover proceeds in the following order:

1. pgEdge Starfleet detects that the primary is not responding.
2. pgEdge Starfleet promotes a healthy replica to be the new primary.
3. The main hostname routes new connections to the new primary.
4. pgEdge Starfleet builds a replacement replica, which returns the database to
   the configured number of replicas.

The hostnames, credentials, and allowlists do not change. With one replica, the
database has no replica to fail over to until the replacement is ready.

### Understanding the Steps of a Switchover

pgEdge Starfleet uses a switchover for size upgrades, Postgres updates, and
other maintenance that restarts an instance. pgEdge Starfleet updates the
replicas first, and then moves the primary role to an updated replica. A
switchover does not lose committed writes in any configuration. You cannot
start a switchover yourself.

### Preparing Your Application

A failover or a switchover closes every open connection to the previous
primary, and rolls back any transaction in progress. An application must
reconnect and retry to continue working.

Prepare your application as follows:

- Reconnect when a connection closes. Most connection pools reconnect
  automatically; confirm that the pool tests a connection before using the
  connection.
- Retry with a short delay that increases after each attempt; the first
  attempts can fail while a replica becomes the primary.
- Retry the whole transaction, not only the statement that failed.
- Make writes safe to repeat. If a connection closes during `COMMIT`, the
  application cannot tell whether the commit succeeded. A unique key, such as
  an order ID that the application generates, prevents a retry from creating a
  duplicate row.
- Set a connection timeout of a few seconds to prevent an attempt to reach a
  failed instance from blocking the application.

The following Python example retries a transaction with an increasing delay:

```python
import time
import psycopg

def save_order(dsn, order_id, total, attempts=8):
    for attempt in range(attempts):
        try:
            with psycopg.connect(dsn, connect_timeout=5) as conn:
                conn.execute(
                    "INSERT INTO orders (id, total) VALUES (%s, %s) "
                    "ON CONFLICT (id) DO NOTHING",
                    (order_id, total),
                )
            return
        except psycopg.OperationalError:
            if attempt == attempts - 1:
                raise
            time.sleep(min(2 ** attempt, 15))
```

### Reviewing Failover and Switchover Times

pgEdge publishes measured times in place of an uptime SLA. The following table
shows how long a database could not accept writes in our tests:

| Configuration | Failover | Switchover |
|---------------|----------|------------|
| No replicas | TBD (restart) | TBD (restart) |
| One replica | TBD | TBD |
| Two replicas, `No data loss on failover` on | TBD | TBD |
| Two replicas, `No data loss on failover` off | TBD | TBD |

### Reviewing the Failover History

pgEdge Starfleet records each failover and switchover. The database page in the
console displays the history, and the following command returns the history
from the API:

```bash
curl https://api.pgedge.com/managed/v1/databases/<database-id>/events \
  -H "Authorization: Bearer <access-token>"
```

Each entry includes the time, the kind of event, and the instance that became
the primary. A new event can take several minutes to appear.

## Using No Data Loss on Failover

Without this setting, the primary confirms a commit as soon as the primary has
stored the commit. If the primary fails before a replica receives the commit,
the database loses a commit that the application considers complete.

`No data loss on failover` prevents that loss. The primary confirms a commit
only after at least one replica has also stored the commit. pgEdge Starfleet
then promotes only a replica that has every confirmed commit. Postgres calls
this behavior synchronous replication.

### Understanding the Two-Replica Requirement

The primary waits for either replica, not for both. If one replica fails, the
primary continues to accept writes by using the other replica.

With only one replica, any problem with that replica would stop every write.
The database would then be less available than a database without replicas; for
this reason, the setting requires two replicas.

### Weighing the Costs

The guarantee has two costs:

- Each commit is slower, because the primary waits for a confirmation from a
  replica in another zone. The delay has the greatest effect on an application
  that commits many small transactions; combining several writes into one
  transaction reduces the effect.
- The database can stop accepting writes to protect data. Commits wait if both
  replicas are unavailable. Some network failures between zones also stop
  writes, or delay a failover, until the network recovers.

### Changing the Setting

The setting turns on automatically when a database changes to two replicas. The
setting turns off when a database changes to fewer than two replicas. In the
console, select `Change replicas` from the `Actions` menu to change the
setting. The following command turns off the setting on a database with two
replicas:

```bash
curl -X PATCH https://api.pgedge.com/managed/v1/databases/<database-id> \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{"synchronous_replication": false}'
```

To create a database with two replicas and the setting off, include
`"synchronous_replication": false` in the create request. The API refuses a
request that turns on the setting for a database with fewer than two replicas.

## Billing for Replicas

Each replica costs the same as the database itself. A database with one replica
therefore costs about twice as much as a database without replicas. A database
with two replicas costs about three times as much.

pgEdge bills replicas by the hour, at the monthly price of the database size
divided by 720. When billing for a replica stops, a partial final hour counts
as a full hour. Your invoice displays the replica charges for each database on
a separate line, such as `Replicas for orders (Medium)`.

The following table describes how each event affects replica billing:

| Event | Effect on billing |
|-------|-------------------|
| Add a replica | Billing starts when pgEdge Starfleet finishes building the replica. |
| Remove a replica | Billing for the replica stops. |
| Upgrade the size | The hourly rate changes to the rate for the new size. |
| Suspend the database | Billing for replicas pauses until you reactivate the database. |
| Restore from a backup | Billing for replicas stops during the restore, and starts again when the replicas are rebuilt. |
| Delete the database | Billing for replicas stops. |

Removing replicas and changing `No data loss on failover` do not require a
payment method.

### Adding Replicas to a Trial Database

Replicas are not part of the free trial. Adding replicas to a database on a
trial ends the trial. pgEdge charges the monthly price of the database before
building the replicas. If the charge fails, the database does not change and
the trial continues. A database created with replicas starts without a trial.
