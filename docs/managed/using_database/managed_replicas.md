# Understanding Replicas

<!-- markdownlint-disable MD033 -->
<style>
/* Wrap table text on this page; extra.css keeps cells on one line. */
.md-typeset table:not([class]) td,
.md-typeset table:not([class]) th {
    white-space: normal;
}

/* Keep field names such as read_only_host in one piece. */
.md-typeset table:not([class]) code {
    word-break: normal;
}
</style>
<!-- markdownlint-enable MD033 -->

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
change in the
[write-ahead log (WAL)](https://www.postgresql.org/docs/current/wal-intro.html)
before the change takes effect. The primary streams the WAL to each replica
continuously, and each replica applies the same changes in the same order.

Streaming replication has the following consequences:

- Each replica has a separate storage volume that holds a full copy of the
  database. The primary and the replicas do not share storage.
- A replica copies everything in the database, including roles, extensions, and
  every schema. You cannot replicate a subset of the tables.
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
| One replica | The replica becomes the primary. The database can lose writes that the replica had not received. | The replica becomes the primary, and the database does not lose writes. | Normal | One replica |
| Two replicas, `No data loss on failover` on (default) | A replica becomes the primary, and the database does not lose committed writes. | A replica becomes the primary, and the database does not lose writes. | Slower, because each commit waits for a replica | Two replicas |
| Two replicas, `No data loss on failover` off | A replica becomes the primary. The database can lose writes that the replica had not received. | A replica becomes the primary, and the database does not lose writes. | Normal | Two replicas |

If a failover can lose writes, the amount depends on how far the replica was
behind when the primary failed. The loss has no fixed limit, and increases with
the delay.

Use the following guidelines to choose a configuration:

- Choose no replicas for development, testing, and workloads that can tolerate
  an outage.
- Choose one replica when the application must survive a zone failure, but can
  tolerate the loss of recent writes.
- Choose two replicas with `No data loss on failover` on when the application
  cannot lose a confirmed commit, such as an order or a payment.
- Choose two replicas with `No data loss on failover` off when read capacity
  and write speed matter more than the guarantee.

## Understanding the Limits of Replicas

Replicas protect a database from the failure of a server or a zone. Replicas do
not protect a database from the following events:

- An accidental `DELETE`, `DROP TABLE`, or faulty migration reaches every
  replica almost immediately. Restore a backup to recover from a mistake; see
  [Restoring from Backup](../using_console/managed_backups.md).
- An outage of the whole region affects every instance, because the primary and
  the replicas run in the same region.

The following limits also apply to replicas:

- Each replica has the same size and storage capacity as the primary.
- A branch cannot have replicas.
- You cannot detach a replica to create a separate database.
- An individual replica does not have a dedicated hostname.
- pgEdge does not offer an uptime service level agreement (SLA) for replicas;
  see
  [Reviewing Failover and Switchover Times](#reviewing-failover-and-switchover-times).

## Adding and Removing Replicas

You can choose the number of replicas when you create a database, and change
the number later. Adding a replica does not interrupt the primary; the primary
continues to accept reads and writes while pgEdge Starfleet builds the replica.

### Preparing to Add Replicas

Before you add replicas, confirm that:

- your account has a payment method, because pgEdge bills each replica.
- your plan allows the number of replicas you want, up to the maximum of two.
- the database status is `available` or `degraded`.

Adding replicas to a database on a free trial ends the trial. For details, see
[Adding Replicas to a Trial Database](#adding-replicas-to-a-trial-database).

### Using the Console

To create a database with replicas, select the number of replicas in the create
wizard when you select the size.

To add or remove replicas on an existing database:

1. Select the database name in the navigation pane.
2. Select `Change replicas` from the `Actions` menu.
3. Select `0`, `1`, or `2` replicas.
4. If you selected `2`, choose whether `No data loss on failover` is on. The
   setting requires two replicas; see
   [Understanding the Two-Replica Requirement](#understanding-the-two-replica-requirement).
5. Review the change in cost, and confirm the change.

<!-- TODO(screenshot): the Change replicas popup with 2 selected -->

The database status displays `modifying` until the change completes.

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

Creating a database with two replicas, or changing a database to two replicas,
also turns on `No data loss on failover`, which makes each commit slower. To
keep the setting off, include `"synchronous_replication": false` in the same
request.

The following command changes an existing database to one replica:

```bash
curl -X PATCH https://api.pgedge.com/managed/v1/databases/<database-id> \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{"replicas": 1}'
```

Send each replica change in a separate request. The API refuses a request that
also changes the database's services or network access.

### Monitoring a Change

Building a replica can take several minutes, even for a small database. A new
replica copies the full database before serving reads, so a replica of a large
database takes longer to build. The following table describes the database
status during a change:

| Status | Meaning |
|--------|---------|
| `modifying` | pgEdge Starfleet is adding or removing replicas. The primary continues to serve connections. |
| `available` | The change ended. The change either succeeded, or failed and left the previous replicas running. |
| `degraded` | The change failed, and pgEdge Starfleet could not confirm that every replica is running. |

A change fails if no zone has capacity for a replica, if a replica does not
finish building in time, or if `No data loss on failover` cannot be turned on.
To find out whether a change succeeded, compare the `replicas` and
`synchronous_replication` fields with your request, or check the
[Activity Log](../using_console/managed_activity_log.md). To retry a failed
change, send the same request again.

The `instances` field in the API response lists the primary and each replica.
Each entry has a role, `primary` or `replica`, and one of the following
statuses:

| Instance status | Meaning |
|-----------------|---------|
| `healthy` | The instance is running normally. |
| `creating` | pgEdge Starfleet is building the replica for the first time. |
| `rebuilding` | pgEdge Starfleet is replacing a replica that failed. |
| `unhealthy` | The instance is not working, or no zone has capacity for the replica. |

In the following example, a database with two replicas has lost one replica,
and pgEdge Starfleet is building a replacement. The example shows only the role
and status of each instance:

```json
{
  "replicas": 2,
  "instances": [
    {"role": "primary", "status": "healthy"},
    {"role": "replica", "status": "healthy"},
    {"role": "replica", "status": "rebuilding"}
  ]
}
```

The primary continues to accept writes, and the healthy replica continues to
serve reads.

<!-- TODO(screenshot): the database page with a primary and two replicas -->

### Understanding the Effect of Other Operations

The following table describes how each operation affects the replicas:

| Operation | Effect on replicas |
|-----------|--------------------|
| Upgrade the size | pgEdge Starfleet resizes the replicas first, and then switches the primary role to a resized replica. Open connections to the main hostname close once. Connections to the read hostnames can close more than once. |
| Suspend and resume | The replicas stop with the primary, and restart when the database resumes. |
| Restore from a backup | pgEdge Starfleet restores the primary first, and then rebuilds the replicas. The database cannot fail over, and the read hostnames do not accept connections, until a replica is ready. |
| Create a branch | The branch has no replicas, even when the source database has replicas. |
| Delete the database | pgEdge Starfleet deletes the replicas with the database. |

If pgEdge Starfleet cannot build every replica after a restore, or after you
create a database, the database is `degraded`. The primary continues to serve
connections, and pgEdge Starfleet builds the missing replicas when a zone has
capacity. The status returns to `available` within several minutes after every
replica is built. If the status remains `degraded` after every replica is
`healthy`, send a request that sets `replicas` to the current value.

## Reading from Replicas

A database with replicas has three hostnames. The main hostname always reaches
the primary. The two read hostnames spread connections across the replicas, and
one of the two can also reach the primary. pgEdge Starfleet does not redirect
queries automatically, so your application must connect to a read hostname to
use the replicas.

### Choosing a Hostname

pgEdge Starfleet generates the first part of the main hostname when you create
the database; the generated name is not the database name. Each read hostname
adds `-ro` or `-r` to the generated name. The following table compares the
three hostnames:

| Name | Hostname | API field | Reaches | When no replica is ready |
|------|----------|-----------|---------|--------------------------|
| Main | `<generated-name>.<domain>` | `host` | The primary | Continues to work |
| Replicas-only | `<generated-name>-ro.<domain>` | `read_only_host` | The replicas only | Refuses connections |
| Any-instance | `<generated-name>-r.<domain>` | `read_any_host` | The primary and the replicas | Continues to work, using the primary, except during a restore |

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

Set a maximum connection lifetime in the pool, such as 30 minutes. An older
connection can remain on a replica that has become the primary, and a pool that
never reconnects does not use a new replica.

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

<!-- TODO(screenshot): the Connect pane with read hostnames, Read-only tab -->

To connect to a replica:

1. Confirm that the allowlist for the read hostname includes your IP address.
   Each read hostname has a separate allowlist, which starts as a copy of the
   database allowlist; see
   [Controlling Network Access](managed_network_access.md). Later changes to
   the database allowlist do not affect the read hostnames. If you remove an
   address from the database allowlist, remove the address from each read
   allowlist too.

2. Copy the password for `app_read_only` from the `Read-only` tab of the
   `Connect` pane.

3. Connect as `app_read_only`, replacing `<read-only-host>` with the
   replicas-only hostname:

    ```bash
    PGSSLMODE=require PGPASSWORD=<password> psql -U app_read_only \
      -h <read-only-host> -p 5432 -d <database>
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
an application updates a customer profile on the primary, and then immediately
reads the profile from a replica. The application might display the old
profile.

Lag increases during periods of heavy writes, or when a long query on a replica
prevents the replica from applying changes. The read hostnames continue to
route connections to a replica that is behind.

`No data loss on failover` does not remove replica lag. With the setting on,
the primary waits for a replica to store each commit, but does not wait for the
replica to apply the commit. A query cannot see a commit until the replica
applies the commit.

The metrics for the database report the lag of each replica. You can also
measure lag with a query. The following query, run on a replica, shows the age
of the newest transaction that the replica has applied:

```sql
SELECT now() - pg_last_xact_replay_timestamp() AS replica_delay;
```

The value also grows when the primary has no new transactions; a large value on
an idle database does not indicate a problem.

Use the following practices to account for lag:

- Read from the main hostname immediately after a write, when the reader must
  see the change.
- Send only queries that tolerate slightly old data to the read hostnames.
- Prepare to retry a long query. Postgres can cancel a query on a replica when
  the query conflicts with a change from the primary; the error includes the
  text `conflict with recovery`.

### Using Replicas with the MCP and RAG Servers

The MCP Server and the RAG Server read from the primary by default. You can
turn on replica reads for each server, so that queries from AI applications do
not slow writes on the primary. Replica reads affect each server as follows:

- The MCP Server sends queries to a replica. By default, the MCP Server can
  only read data. The `Allow writes` setting lets an AI application also change
  data through the server. A replica cannot accept writes, so replica reads are
  not available when `Allow writes` is on. For details, see
  [Enabling the MCP Server](../serving_ai_content/managed_mcp.md#enabling-the-mcp-server).
- The RAG Server searches your documents on a replica. To answer a question,
  the RAG Server finds the relevant document chunks in the database, and sends
  the chunks to an LLM. The RAG Server only reads documents; you load documents
  with a separate tool, such as
  [pgEdge Docloader](https://docs.pgedge.com/pgedge-docloader/v1-0-0/).
  A replica cannot accept writes, so connect that tool to the main hostname.

If no replica is ready, both servers read from the primary.

To turn on replica reads in the console, use the replica reads switch on the
server's card in the `AI Services` pane.

<!-- TODO(screenshot): the replica reads switch on an AI Services card -->

To turn on replica reads through the API, set `replica_reads` to `true` in the
server's configuration: `mcp_config` for the MCP Server, or `rag_config` for
the RAG Server. The `services` field replaces the full list of services, so
first retrieve the database and copy the current `services` list. Then send the
full list with your change. A service that you leave out is removed.

The following command turns on replica reads for a database that runs only an
MCP Server with default settings:

```bash
curl -X PATCH https://api.pgedge.com/managed/v1/databases/<database-id> \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "services": [
      {
        "service_id": "<service-id>",
        "service_type": "mcp",
        "mcp_config": {"replica_reads": true}
      }
    ]
  }'
```

Leave replica reads off when:

- an agent must see data that your application wrote moments earlier.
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
4. pgEdge Starfleet restores the configured number of replicas. After a zone
   failure, this step can wait until the zone recovers.

Your application does not need new connection settings after a failover. The
hostnames, credentials, and allowlists stay the same.

The number of replicas that you configured determines what happens until pgEdge
Starfleet builds a new replica:

- If you configured one replica, that replica is now the primary, and no
  replica remains. The main hostname continues to work, but the replicas-only
  hostname refuses connections. The database cannot fail over again until the
  new replica is ready.
- If you configured two replicas, one replica remains. The replicas-only
  hostname continues to work.

With two replicas, the `No data loss on failover` setting determines whether
the database can fail over again before the new replica is ready:

- If the setting is off, pgEdge Starfleet can promote the remaining replica.
- If the setting is on, pgEdge Starfleet might wait for the new replica. Each
  commit is stored on at least one replica, but not always on both, so the
  remaining replica might not have every commit.

### Understanding the Steps of a Switchover

pgEdge Starfleet uses a switchover for size upgrades, Postgres updates, and
other maintenance that restarts an instance. pgEdge Starfleet updates the
replicas first, and then moves the primary role to an updated replica. Each
replica restarts during the update, which closes the connections to that
replica. With one replica, the replicas-only hostname refuses connections while
the replica restarts. A switchover does not lose committed writes in any
configuration. The console and the API do not offer a way to request a
switchover directly; upgrading the size of a database with replicas causes one.

### Preparing Your Application

A switchover closes every open connection to the previous primary with an
error. A failover can instead leave connections open but unresponsive, because
a failed server or zone cannot close its connections. In both cases, Postgres
rolls back any transaction that was not committed.

Until a replica becomes the primary, new connections can fail, often with an
SSL error. An application must reconnect and retry to continue working.

Prepare your application as follows:

- Reconnect when a connection closes. Most connection pools reconnect
  automatically; confirm that the pool tests a connection before using the
  connection.
- Retry with a short delay that increases after each attempt; the first
  attempts can fail while a replica becomes the primary. Continue to retry for
  several minutes, because a failover can take longer than a switchover.
- Retry the whole transaction, not only the statement that failed.
- Make writes safe to repeat. If a connection closes during `COMMIT`, the
  application cannot tell whether the commit succeeded. A unique key, such as
  an order ID that the application generates, prevents a retry from creating a
  duplicate row.
- Set a connection timeout of a few seconds to prevent an attempt to reach a
  failed instance from blocking the application.
- Set a query timeout in your application or driver, so that a query on an
  unresponsive connection fails. The Postgres parameter `statement_timeout` is
  not enough, because the failed server enforces the parameter.

The following Python example retries a transaction for up to five minutes, with
an increasing delay:

```python
import logging
import time
import psycopg

CONNECTION_OPTIONS = {
    "connect_timeout": 5,
    "keepalives_idle": 10,
    "keepalives_interval": 5,
    "keepalives_count": 3,
    "tcp_user_timeout": 25000,
}

def save_order(dsn, order_id, total, max_wait=300):
    deadline = time.monotonic() + max_wait
    delay = 1
    while True:
        try:
            with psycopg.connect(dsn, **CONNECTION_OPTIONS) as conn:
                conn.execute(
                    "INSERT INTO orders (id, total) VALUES (%s, %s) "
                    "ON CONFLICT (id) DO NOTHING",
                    (order_id, total),
                )
            return
        except psycopg.OperationalError as error:
            logging.warning("Could not save order %s: %s", order_id, error)
            if time.monotonic() + delay > deadline:
                raise
            time.sleep(delay)
            delay = min(delay * 2, 15)
```

The keepalive settings and `tcp_user_timeout` close a connection to a failed
server after about 25 seconds, so that the example retries instead of waiting.
The `tcp_user_timeout` setting works on Linux; other operating systems can
ignore the setting. These settings do not stop a slow query on a healthy
server; add a query timeout to limit slow queries.

The example also retries errors that a retry cannot fix, such as a wrong
password. The example logs each error so that you can identify the cause before
the five minutes end.

### Reviewing Failover and Switchover Times

pgEdge publishes measured times in place of an uptime SLA. The following table
shows how long a database could not accept writes in pgEdge tests:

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
the primary. A new event can take several minutes to appear, and two events
that occur close together can appear as one entry.

<!-- TODO(screenshot): the failover history on the database page -->

## Using No Data Loss on Failover

Without this setting, the primary confirms a commit as soon as the primary has
stored the commit. If the primary fails before a replica receives the commit,
the database loses a commit that the application considers complete.

`No data loss on failover` prevents that loss. The primary confirms a commit
only after at least one replica has also stored the commit. pgEdge Starfleet
then promotes only a replica that has every confirmed commit. Postgres calls
this behavior
[synchronous replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION).

### Understanding the Limits of the Guarantee

The guarantee covers only a commit that Postgres confirms to your application.
A failover can lose a commit in the following cases:

- The connection closes, or your application stops waiting, before the
  confirmation arrives. The application cannot tell whether the commit
  succeeded.
- Your application cancels a commit that is waiting for a replica. Postgres
  keeps the commit on the primary and returns a warning, but a replica might
  not have the commit.
- Your application sets the Postgres parameter
  [`synchronous_commit`](https://www.postgresql.org/docs/current/runtime-config-wal.html#GUC-SYNCHRONOUS-COMMIT)
  to `local` or `off`. The primary then does not wait for a replica. The
  default value is `on`.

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
- The database can stop accepting writes to protect data. If both replicas are
  unavailable, commits wait with no time limit until a replica recovers. A
  network failure between zones can also stop writes, or delay a failover,
  until the network recovers.

### Changing the Setting

The setting turns on automatically each time a database changes to two
replicas, unless the request turns off the setting. The setting turns off when
a database changes to fewer than two replicas. In the console, select
`Change replicas` from the `Actions` menu to change the setting. The following
command turns off the setting on a database with two replicas:

```bash
curl -X PATCH https://api.pgedge.com/managed/v1/databases/<database-id> \
  -H "Authorization: Bearer <access-token>" \
  -H "Content-Type: application/json" \
  -d '{"synchronous_replication": false}'
```

The API refuses a request that turns on the setting for a database with fewer
than two replicas.

## Billing for Replicas

Each replica costs about the same as the database itself. A database with one
replica therefore costs about twice as much as a database without replicas. A
database with two replicas costs about three times as much.

pgEdge bills replicas by the hour. The hourly price is the monthly price of the
database size divided by 720, the number of hours in a 30-day month. The charge
for a full month therefore varies slightly with the number of days in the
month.

pgEdge bills replica hours after use, so each monthly invoice includes the
hours from the previous billing period.

Your invoice displays one line for each database that has replicas. The line
shows the total hours of all the replicas of that database. For example, the
database `orders` has two Medium replicas that run for an entire 30-day month.
The invoice displays one line, `Replicas for orders (Medium)`, for 1,440 hours:
720 hours for each replica. The charge is twice the monthly price of a Medium
database.

The following rules also apply:

- A partial final hour counts as a full hour when billing for a replica stops,
  or when the database size changes.
- If you upgrade the size during a billing period, the invoice displays one
  line for each size, because each size has a different hourly price.

The following table describes how each event affects replica billing:

| Event | Effect on billing |
|-------|-------------------|
| Add a replica | Billing starts when pgEdge Starfleet finishes building the replica. |
| Remove a replica | Billing for the replica stops. |
| Replace a failed replica | Billing continues while pgEdge Starfleet builds the replacement. |
| Upgrade the size | The hourly price changes to the price for the new size. |
| Suspend the database | Billing for replicas pauses until the database resumes. |
| Restore from a backup | Billing for replicas stops during the restore, and starts again when the replicas are rebuilt. |
| Delete the database | Billing for replicas stops. |

When you create or restore a database, pgEdge Starfleet might be unable to
build every replica, such as when a zone has no capacity. pgEdge bills only the
replicas that pgEdge Starfleet has built. Billing for each remaining replica
starts after pgEdge Starfleet builds the replica.

### Adding Replicas to a Trial Database

Replicas are not part of the free trial. Adding replicas to a database on a
trial ends the trial. pgEdge first charges your payment method the monthly
price of the database, and then builds the replicas. If the charge fails, the
database does not change and the trial continues. A database created with
replicas starts without a trial.
