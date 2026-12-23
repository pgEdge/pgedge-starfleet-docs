# Enabling and Using PostgREST

You can serve a REST API over your database with PostgREST. The tables,
views, and functions in the schemas you choose become HTTP endpoints on
your database's own domain. This page describes how pgEdge Starfleet runs
PostgREST, and how you turn it on, secure it, and call it. For PostgREST's
own features, such as its URL syntax, see the
[PostgREST documentation](https://docs.pgedge.com/postgrest/).

The page uses the following terms:

- An API key is a token that you create in the console. Every request
  needs one.
- A role is the database role that a key acts as. A request reaches only
  what that role is granted, so Postgres decides what a request can read
  or change.
- A served schema is a schema whose tables, views, and functions PostgREST
  exposes.

pgEdge Starfleet offers two kinds of API key:

- A `Publishable` key acts as the `anon` role. Publishable keys are meant
  for code that runs in a browser or a mobile app, where anyone can read
  the key.
- A `Secret` key acts as a role that you create and name. Secret keys are
  meant for your own servers and functions, and must never ship to a
  browser.

The `anon` role starts with no grants, so your own tables are not
reachable until you grant access. For more information, see
[Granting Access to the API](#granting-access-to-the-api).

## Before You Start

You need the following before you turn on PostgREST:

- The database status must be `Available` or `Degraded`. Turning
  PostgREST on, changing its settings, and turning it off are refused in
  any other status.
- You need the `admin` connection string from the database's `Connect`
  tab. You run the setup SQL and your grants as `admin`.
- Each schema you serve must exist, and must not be a system or platform
  schema.
- If your database already has an `anon` role, that role must not reach
  `admin`, `app`, `app_read_only`, or a reserved role. This applies
  directly or through a role that `anon` is a member of. The roles it
  reaches must not have the `SUPERUSER`, `CREATEROLE`, `REPLICATION`, or
  `BYPASSRLS` attribute.
- A `pgedge_postgrest` role, if one exists, must not own objects or hold
  privileges.
- A schema named `pgedge` must not be owned by your roles or allow them
  to create objects.
- Every function in a served schema must stop being runnable by every
  role when pgEdge Starfleet revokes `EXECUTE` from `PUBLIC`.

Otherwise, pgEdge Starfleet refuses to turn on PostgREST and displays the
reason, such as the missing schema, the membership, or the function.

## Enabling PostgREST

Your database's management page shows a PostgREST card under `AI
Services`, beside the `MCP Server` and `RAG Server`. The full PostgREST
card is on the `Services` page. To start, select `Enable PostgREST` on
either page. For a database in a status other than `Available` or
`Degraded`, the button is inactive and its help icon displays `Database
not available`.

!!! note "Screenshot needed"

    `managed_postgrest_enable.png`: the PostgREST card with the Enable
    PostgREST button

Selecting `Enable PostgREST` opens the `Turn on PostgREST` wizard, which
has four wizard steps: `Keys`, `Network`, `Data`, and `Connect`. Select
`Next` to move to the following wizard step, or select a completed wizard
step to return to it. If a wizard step is missing information, the wizard
marks the missing information in red.

### Choosing Your Keys

The `Keys` wizard step asks where your code calls the API from. Select one
or both of the following options:

- `Your users' browsers or mobile app` creates a publishable key named
  `browser`. A website also needs its origin listed under `Allowed origins
  (optional)`. A mobile app does not need an origin. For more information,
  see [Allowing Browser Origins](#allowing-browser-origins).
- `Your own server` creates a secret key named `server`. Enter the
  `Database role` that the server's requests act as, such as `api_server`.
  The role can be new, because the `Data` wizard step provides the SQL
  that creates the role.

You can create more keys after PostgREST is running. For more
information, see [Managing API Keys](#managing-api-keys).

!!! note "Screenshot needed"

    `managed_postgrest_setup_keys.png`: the Keys wizard step with both
    options selected

### Choosing Who Can Reach the API

The `Network` wizard step sets the PostgREST IP allowlist, which must hold
at least one range during setup. Ranges are IPv4 only. If your computer
connects over IPv6, add the IPv4 range that you connect from.

To try the examples from your computer, select the `Add my current IP`
button, which shows your address. To add another range, enter the range
under `Add a range` and select `Add`.

A browser app used by the public needs `Allow everyone`, because your
users connect from their own addresses. A server without a fixed address,
such as a Vercel or Netlify function, also needs `Allow everyone`.
Selecting `Allow everyone · 0.0.0.0/0` fills in the `0.0.0.0/0` range.
Select `I understand the risk`, then select `Add`. With an open range,
your keys and the grants on their roles are the only protection for your
data.

!!! note "Screenshot needed"

    `managed_postgrest_setup_network.png`: the Network wizard step with the
    current IP added

### Preparing Your Data

The `Data` wizard step chooses the schema to serve and prepares your
database before PostgREST starts. The wizard step offers the following
settings:

- `Schema` names the schema whose tables and views become REST endpoints.
  The default is `public`. To serve another schema, select `Change`. A
  schema name must start with a lowercase letter or an underscore, use
  only lowercase letters, digits, and underscores, and be at most 63
  characters.
- `No table yet? Use a sample table` adds a `todos` table with one row,
  so that your first request returns data.

When the setup needs SQL, the wizard step displays the SQL under `Run this
in psql as admin first`. Depending on your choices, the SQL creates the
schema, the sample table, and the secret key's role. The SQL also grants
the role access to the schema and the sample table.

Run the SQL as `admin` before you continue. The SQL is safe to run twice.
A schema that does not exist stops PostgREST from starting. A role that
does not exist causes the secret key to be refused.

Without the sample table, the wizard step also displays a separate `GRANT`
statement for the secret key's role. Replace `my_table` with each table
that your server needs. Add `INSERT`, `UPDATE`, or `DELETE` only if your
server writes. You can run this statement at any time.

Select `Turn on PostgREST` to turn on PostgREST with these settings. If
pgEdge Starfleet refuses the settings, the wizard stays on the `Data`
wizard step and displays the reason.

!!! note "Screenshot needed"

    `managed_postgrest_setup_data.png`: the Data wizard step with the SQL
    to run

### Connecting to the API

The `Connect` wizard step shows the progress of each key, then of
PostgREST itself. PostgREST moves from `Starting PostgREST` to `PostgREST
running`. Each key moves from `Creating` to `Waits for PostgREST` or
`Checking the role`, then to `Ready` or `Refused`. If a key cannot be
created, the wizard step displays `Not created` with `Try again`. You can
close the wizard while it shows progress, because the PostgREST card shows
the same progress.

If PostgREST does not start, the wizard step displays the reason, or
`PostgREST did not start with these settings. The PostgREST card shows
when it is running.`

The wizard step then displays each key's token:

- The publishable key's token is safe to ship in your app. You can copy
  the token again later under `API keys`.
- The secret key's token is shown only once. Copy the token and store it
  in your server's environment, then select `I've saved my key`. If you
  close the wizard first, the wizard asks `You will not see this key
  again. Close without saving it?`. Selecting `Close anyway` loses the
  token for good, and you must revoke the key and create another key.

For a publishable key, the wizard step also displays a `GRANT` statement
for the `anon` role when PostgREST is running. Run the statement as
`admin`. Without the sample table, replace `my_table` with each table that
browsers may read. Until you run the statement, requests to those tables
are refused with a permission error.

Finally, the wizard step displays a first request for each key. A
publishable key gets `curl` and JavaScript examples, and a secret key gets
`curl`, Node.js, and Python examples. Each request prints `Connected` when
the API is reachable and the key works. With the sample table, the `curl`
request reads the `todos` row instead.

The Node.js and Python examples read the secret key from the
`PGEDGE_API_KEY` environment variable. The JavaScript example works only
from a page on one of your allowed origins. Select `Done` to close the
wizard.

!!! note "Screenshot needed"

    `managed_postgrest_setup_connect.png`: the Connect wizard step with a
    running PostgREST and the secret key's token

### Reviewing PostgREST

When PostgREST is on, the PostgREST card on the `Services` page displays
the following items:

- A status badge with PostgREST's state, described in
  [Understanding PostgREST's State](#understanding-postgrests-state).
- The `Schemas` that PostgREST serves, with the first schema marked
  `(default)`.
- The `Endpoint` and a copy icon, while PostgREST is `Running` or
  `Refused`. In any other state, the card displays `The endpoint appears
  here once PostgREST is running.`
- The IP allowlist, allowed origins, and API keys of the PostgREST API,
  each described later on this page.

The endpoint is your database's domain with `/rest/v1` appended, for
example `https://<your-domain>/rest/v1`. The card on the management page
shows the status badge, the endpoint, and the IP allowlist. Select
`Manage` there to open the `Services` page. The Activity Log records each
change to PostgREST as an `update-managed` task on a database, or an
`update-branch-postgrest` task when you change a branch's allowed origins.

!!! note "Screenshot needed"

    `managed_postgrest_enabled.png`: the PostgREST card on the Services
    page, running, with schemas, endpoint, allowlist, origins and keys

### Changing the Served Schemas

The setup serves one schema. To serve more schemas, select `Configure` on
the PostgREST card. The `Configure PostgREST` dialog lists the `Schemas to
serve`. Select `Add schema` to serve another schema, up to a limit of 16.
A request that does not name a schema uses the first schema in the list.
To name a schema, send its name in the `Accept-Profile` header on a read,
or the `Content-Profile` header on a write. A schema that is not served
returns `406`.
Select `Save changes` to apply the list.

## Understanding PostgREST's State

The status badge on the PostgREST card shows one of the following states:

- `Not enabled` means that PostgREST is not running on the database.
- `Pending` means that pgEdge Starfleet is deploying or changing
  PostgREST.
- `Running` means that the deployment is complete and PostgREST is serving
  requests.
- `Refused` means that the database refused the latest settings, such as
  a schema that does not exist. The card displays `Your saved schemas are
  not live` with the database's reason. The IP allowlist and allowed
  origins are already in effect. Fix the schemas and save again. If
  PostgREST was already running, it keeps serving its previous settings.
  If the refusal came when you turned on PostgREST, or because of the
  `anon` role, PostgREST serves no requests until you fix the cause.
- `Failed` means that PostgREST could not be deployed. The Activity Log
  records the cause, and the card displays the reason when one is
  available.
- `Removing` means that pgEdge Starfleet is turning off PostgREST.

## Granting Access to the API

PostgREST serves only what a key's role is granted. When you turn on
PostgREST, pgEdge Starfleet creates the `anon` role with no grants. pgEdge
Starfleet also revokes public access to your own functions in the served
schemas, and new functions there start closed to the public. Grant each
role what it should reach, connected as `admin` as
described in
[Connecting to a pgEdge Starfleet Database](../connecting/managed_index.md).

In the following example, the SQL statements let a publishable key read
the `products` table and call one function:

```sql
GRANT USAGE ON SCHEMA public TO anon;
GRANT SELECT ON public.products TO anon;
GRANT EXECUTE ON FUNCTION public.search_products(text) TO anon;
```

A secret key's role also needs its own `GRANT EXECUTE` for each function
that it calls, because the public grant is gone.

!!! warning

    Anyone holding a publishable key can do whatever `anon` is granted.
    Turn on row-level security for every table that `anon` can read, and
    add policies for the rows it may see. A table granted to `anon`
    without row-level security is open to anyone who loads your web page.
    For more information, see
    [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
    in the Postgres documentation.

!!! warning

    Functions that belong to an extension keep their own privileges, and
    are reachable as soon as PostgREST starts in a schema that `anon` can
    use, such as `public`. An extension that you
    install usually lets every role run its functions. A publishable key
    can then call those functions when the extension sits in a served
    schema. Install extensions in a schema that PostgREST does not serve,
    or revoke `EXECUTE` from `PUBLIC` on each extension function that
    `anon` should not reach.

Never let `anon` run a function that switches roles (`SET ROLE`) to a name
that the caller provides, or that pastes the caller's input into SQL it
runs without quoting it. Either function lets a publishable key act as
another key's role. To build SQL from input, quote it with `format()`,
using `%L` for values and `%I` for names.

PostgREST detects new tables, views, and functions in a served schema
automatically, so you do not need to restart PostgREST. A change outside
the served schemas can still affect the API. Examples are a new foreign
key on a table that a served view reads, or a new value in an enum that a
served column uses. In the following example, the SQL statement reloads
PostgREST's schema cache after such a change:

```sql
NOTIFY pgrst, 'reload schema';
```

## Calling the API

Send the key in the `apikey` header, or as a bearer token in the
`Authorization` header. In the following example, the `curl` command
reads two columns from `products` with a publishable key:

```bash
curl "https://<your-domain>/rest/v1/products?select=name,price" \
  -H "apikey: <your-publishable-key>"
```

In the following example, the `curl` command inserts a row into `orders`
with a secret key in the `Authorization` header:

```bash
curl https://<your-domain>/rest/v1/orders \
  -H "Authorization: Bearer <your-secret-key>" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 42, "quantity": 1}'
```

Everything after `/rest/v1` follows PostgREST's URL syntax for tables,
views, functions, filtering, and paging. For the full syntax, see the
[PostgREST documentation](https://docs.pgedge.com/postgrest/).

Never send a key in the URL. pgEdge Starfleet refuses a request with a key
in its path or query string.

### Understanding Request Limits

pgEdge Starfleet limits every request in the following ways:

- Postgres cancels a query after 8 seconds. A request that gets no answer
  within 12 seconds returns `504`.
- A response returns at most 1,000 rows. Use `limit` and `offset` to page
  through larger results.
- Rate limits apply per client address, and per key from each address,
  and scale with the database size. A request over a limit returns `429`
  with a `Retry-After` header.

## Allowing Addresses to Reach the API

PostgREST has its own IP allowlist, separate from the database's
allowlist. An empty IP allowlist refuses every request with `403`, and
the PostgREST card then displays `Running, but connections are blocked
until an IP range is allowed.` On the `Services` page, select the `Add my
current IP` button to add the address that the console sees you
connecting from. To enter another range, select `Add a range`. When the
IP allowlist has a range, select `Edit` to change it. For more
information, see
[Controlling Network Access](../using_database/managed_network_access.md).

### Allowing Browser Origins

A web page can call the API from a browser only if the page's origin is
listed under `Allowed origins`. Server-side clients do not send an origin,
so this list does not affect them. Browser access is off by default.

To allow a web page to call the API, select `Edit` beside `Allowed
origins` and turn on `Allow browser requests from these origins`. Enter
each origin in the form `scheme://host[:port]`, such as
`https://app.example.com`, or `http://localhost:3000` during development.
Select `Add origin` to add another origin, then select `Save origins`.

!!! note "Screenshot needed"

    `managed_postgrest_origins.png`: the Allowed origins dialog

An origin consists of an `http` or `https` scheme, the host, and an
optional port, in at most 255 characters. The console refuses a path, a
wildcard, or a duplicate origin, and accepts up to 32 origins. Turning
browser access off keeps your list, so you can turn browser access on
again later without entering the origins again.

## Managing API Keys

The `API keys` list on the PostgREST card shows your keys on two tabs,
`Secret` and `Publishable`, each with its count. Each row shows the key's
name, its role or token, its creation time, and its status. A database or
branch can hold up to 100 keys, and its secret keys can act as up to 31
different roles.

!!! note "Screenshot needed"

    `managed_postgrest_keys.png`: the API keys list with a secret and a
    publishable key

### Creating a Key

Use the following steps to create a key:

1. Select `Create key` in the `API keys` list.
2. Enter a `Name` of 1 to 64 characters. No other unrevoked key on the
   database can have the same name.
3. Choose `Secret` or `Publishable` as the `Kind`.
4. For a secret key, enter the database `Role` that the key acts as. The
   role must already exist. For more information, see
   [Choosing a Role for a Secret Key](#choosing-a-role-for-a-secret-key).
5. Select `Create key`. A task delivers the key to PostgREST, and the
   Activity Log records the task as `update-managed-postgrest-keys` on a
   database, or `update-branch-keys` on a branch. The key works when the
   task finishes. The key's status does not show whether the task has
   finished.
6. For a secret key, select `Copy token` and store the token. The token
   is shown only once. If you close the dialog first and select `Close
   anyway`, the token is lost, and you must revoke the key and create
   another key.
7. For a secret key, select `I've stored it`.

A publishable key's token stays visible in the list, and you can copy the
token at any time.

!!! note "Screenshot needed"

    `managed_postgrest_create_key.png`: the Create API key dialog for a
    secret key

!!! note "Screenshot needed"

    `managed_postgrest_secret_token.png`: the one-time secret token with
    Copy token

While a key task runs, the database or branch is busy. It refuses other
changes, such as PostgREST's settings, the IP allowlist, allowed origins,
turning PostgREST off, or a resize. You can still create and revoke keys,
and a later task delivers them.

### Choosing a Role for a Secret Key

Create a dedicated role for each secret key, and grant the role only what
the key needs. Connect as `admin`, or as a role with `CREATEROLE`, to
create roles. In the following example, the SQL statements create an
`orders_api` role that can read and add orders:

```sql
CREATE ROLE orders_api NOLOGIN;
GRANT USAGE ON SCHEMA public TO orders_api;
GRANT SELECT, INSERT ON public.orders TO orders_api;
```

A role name must start with a lowercase letter or an underscore, use only
lowercase letters, digits, and underscores, and be at most 63 characters.
The `Create API key` dialog refuses a role that:

- is `admin`, `app`, or `app_read_only`.
- is reserved by Postgres or pgEdge Starfleet, such as `postgres` or
  `streaming_replica`, or has a name that starts with `pg_`, `pgedge_`,
  or `cnpg_`.

The database then checks the role, and marks the key `Refused` if the
role:

- does not exist.
- is a member of `admin`, `app`, `app_read_only`, or a reserved role.
- has the `SUPERUSER`, `CREATEROLE`, `REPLICATION`, or `BYPASSRLS`
  attribute, directly or through a role that it is a member of.

A secret key cannot act as `anon`. Use a publishable key instead, because
a publishable key always acts as `anon`.

### Understanding a Key's Status

The `API keys` list shows one of the following statuses for each key:

- `Active` means that the key's role was accepted.
- `Pending` means that the database has not checked the key's role yet.
  A secret key whose role is new to PostgREST stays pending until the
  database checks the role. A publishable key is active at once.
- `Refused` means that the database refused the key's role, and the list
  displays the reason. Fix the role, then create a new key for the role.
  The database checks the role again when you create the new key. When
  the role passes, the refused key also becomes active.

If pgEdge Starfleet refuses to start PostgREST, every key shows `Refused`
with the same reason.

### Revoking a Key

To revoke a key, select `Revoke` beside the key, then select `Revoke key`.
Clients that use the key lose access when the revoke's task finishes. If
another key change is already in progress, the revoke takes effect after
that change finishes. Revoking a key does not affect other keys, and a revoked
key cannot be restored.

## Using PostgREST on a Branch

A branch cannot turn PostgREST on or off by itself. A branch runs
PostgREST only if the source database runs PostgREST when you create the
branch. To get a branch with PostgREST, turn on PostgREST on the source
database, then create the branch.

A branch's PostgREST has its own address, and the same served schemas and
IP allowlist as the source. The branch gets its own API keys, one for each
key on the source database, with the same name, kind, and role. The
branch's keys are separate from the source's keys:

- The source's keys do not work on the branch, and the branch's keys do
  not work on the source.
- When the source has API keys, the `Create branch` dialog displays the
  branch's tokens. Copy the secret tokens there, because the dialog shows
  them only once. Selecting `Close anyway` before you store them loses
  them.

The branch's served schemas are copied from the source and cannot be
changed. You can create and revoke the branch's keys, and change the
branch's allowed origins, on the PostgREST card on the branch's page.
For more information, see
[Creating and Managing Branches](../using_console/managed_branches.md).

## Managing PostgREST Through Your Database's Lifecycle

Resizing, restoring, suspending, and resuming a database also affect
PostgREST:

- Resizing moves PostgREST to limits that match the new size.
- Restoring brings PostgREST back on the restored database, with the same
  address and keys. Your roles and grants return to their state at the
  restore point. A secret key whose role did not exist at that point is
  refused until you create the role and a new key for the role.
- Suspending stops PostgREST with the database, and resuming starts
  PostgREST again.

## Disabling PostgREST

To turn off PostgREST, select `Disable` on the PostgREST card, then select
`Disable PostgREST` in the confirmation dialog. Turning off PostgREST
revokes every API key, and a revoked key cannot be restored. If you turn
on PostgREST again, create new keys. Turning off PostgREST leaves your
data, the `anon` role and its grants, and the database's other services
unchanged.

## Troubleshooting

The following sections describe common PostgREST errors and how to
resolve them.

### Resolving Authentication Errors

A `401` response means that PostgREST did not accept the request's key.
The following table describes each `401` message and its resolution:

| Message | Cause and Resolution |
|---------|----------------------|
| `An API key is required in the apikey or Authorization header` | The request carried no key. Send the key in the `apikey` or `Authorization` header. |
| `The API key is not a pgEdge key...` | pgEdge Starfleet did not issue the key, or the request sent more than one `apikey` or `Authorization` header. Send one header with a key from the `API keys` list. |
| `Secret keys belong on servers. Use a publishable key in the browser.` | The request sent a secret key with an `Origin` header. Browsers and some server HTTP clients send that header. Use a publishable key in browser code, and configure a server client not to send `Origin`. |
| `API keys are not accepted in the URL...` | The request carried the key in its URL. Move the key to the `apikey` or `Authorization` header. |
| `The apikey and Authorization headers carry different keys` | The request sent a different key in each header. Send the same key in both headers, or use only one header. |

A `401` response for a key that worked before means that the key was
revoked, or that the key belongs to another database or branch. A `401`
response for a secret key can also mean that its role was dropped or
never created. Create the role, then create a new key for the role.

### Resolving Permission Errors

A `403` response means that the request reached the API and was refused.
The following table describes each `403` response and its resolution:

| Response | Cause and Resolution |
|----------|----------------------|
| `permission denied for table ...` | The key's role has no grant on the table. Grant access to the role, or use a key whose role has the grant. |
| `permission denied to set role` | The database refused the secret key's role, or has not checked the role yet. Check the key's status in the `API keys` list. |
| No PostgREST error body | Your address is not in the PostgREST IP allowlist. Add your address to the IP allowlist. |

### Resolving Browser and Availability Errors

A CORS error in the browser means that the page's origin is not listed
under `Allowed origins`, or that browser access is off.

A `503` response with the message `The database is not accepting
connections right now` or `The connection to the database failed` means
that the database is restarting or unavailable. Retry the request after a
short wait.

A `504` response means that the request took too long. Either every
PostgREST connection to the database was busy for 2 seconds, or the
request got no answer within 12 seconds. PostgREST's connection pool grows
with the database size. Speed up slow queries, or resize the database.

## Next Steps

The following pages cover related tasks:

- [PostgREST documentation](https://docs.pgedge.com/postgrest/) describes
  PostgREST's URL syntax, filtering, and function calls.
- [Controlling Network Access](../using_database/managed_network_access.md)
  describes the database's own allowlist.
- [Creating and Managing Branches](../using_console/managed_branches.md)
  describes branches, including their PostgREST keys.
