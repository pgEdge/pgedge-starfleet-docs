# Enabling and Using PostgREST

You can serve a REST API over your database with PostgREST. The tables,
views, and functions in the schemas you choose become HTTP endpoints on
your database's own domain. This page describes how pgEdge Starfleet runs
PostgREST, and how you turn it on, secure it, and call it. For information
about PostgREST's own features, such as its URL syntax, see the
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
  `admin`, `app`, `app_read_only`, or a reserved role. A reserved role is
  `postgres`, `streaming_replica`, or any role whose name starts with `pg_`,
  `pgedge_`, or `cnpg_`; Postgres or pgEdge Starfleet reserves these names.
  This applies directly or through a role that `anon` is a member of. The roles
  it reaches must not have the `SUPERUSER`, `CREATEROLE`, `REPLICATION`, or
  `BYPASSRLS` attribute.
- A `pgedge_postgrest` role, if one exists, must not own objects or hold
  privileges.
- A schema named `pgedge` must not be owned by your roles or allow them
  to create objects.
- After pgEdge Starfleet revokes `EXECUTE` from `PUBLIC` on the functions
  in a served schema, `PUBLIC` must not still be able to run any of them.
  A function's owner keeps its own `EXECUTE`, which is allowed.

If a requirement is not met, pgEdge Starfleet refuses to turn on PostgREST
and displays the reason, such as the missing schema, the membership, or the
function.

## Enabling PostgREST

Use the `Turn on PostgREST` wizard to enable PostgREST; the wizard walks you
through four steps:

- `Keys`
- `Network`
- `Data`
- `Connect`

Select `Next` to move to the following wizard step, or select the name of a
previous wizard step to return to that step. The wizard marks missing
information in red.

Use the following steps to open the wizard:

1. Open your database's management page, or its `Services` page.

    The management page shows a PostgREST pane under `AI Services`,
    beside the `MCP Server` and `RAG Server`.

2. Select `Enable PostgREST` on the PostgREST pane.

    If the button is inactive, its help icon displays `Database not
    available`. The database must be in one of the statuses listed
    [here](#before-you-start).

!!! note "Screenshot needed"

    `managed_postgrest_enable.png`: the PostgREST pane with the Enable
    PostgREST button

### Choosing Your Keys

The `Keys` wizard step asks where your code calls the API from. You can
create more keys after PostgREST is running, as described in
[Managing API Keys](#managing-api-keys).

Use the following steps to choose your keys:

1. For code in a browser or a mobile app, select `Your users' browsers or
   mobile app`.

    The wizard creates a publishable key named `browser`. A website also
    needs its origin listed under `Allowed origins (optional)`, as
    described in [Allowing Browser Origins](#allowing-browser-origins). A
    mobile app does not need an origin.

2. For your own server, select `Your own server`.

    The wizard creates a secret key named `server`.

3. For a secret key, enter the `Database role` that the server's requests
   act as, such as `api_server`.

    The role can be new, because the `Data` wizard step provides the SQL
    that creates the role.

4. Select `Next`.

!!! note "Screenshot needed"

    `managed_postgrest_setup_keys.png`: the Keys wizard step with both
    options selected

### Choosing Who Can Reach the API

The `Network` wizard step sets the PostgREST IP allowlist, which must hold
at least one range during setup. Ranges are IPv4 only.

Use the following steps to fill in the IP allowlist:

1. To try the examples from your computer, select `Add my current IP`.

    The button shows your address. If your computer has only an IPv6
    connection, connect through an IPv4 network or proxy, and add that
    connection's outgoing IPv4 address.

2. To add another range, enter the range under `Add a range`, then select
   `Add`.

3. For a public browser app or a server without a fixed address, select
   `Allow everyone · 0.0.0.0/0`.

    Your users connect from their own addresses, and so does a Vercel or
    Netlify function. With an open range, your keys and the grants on
    their roles are the only protection for your data.

4. For an open range, select `I understand the risk`, then select `Add`.

5. Select `Next`.

!!! note "Screenshot needed"

    `managed_postgrest_setup_network.png`: the Network wizard step with the
    current IP added

### Preparing Your Data

The `Data` wizard step chooses the schema to serve and gives you the SQL
that prepares your database.

Use the following steps to prepare your data:

1. To serve a schema other than `public`, select `Change` beside `Schema`,
   then enter the schema name.

    A schema name must start with a lowercase letter or an underscore,
    use only lowercase letters, digits, and underscores, and be at most
    63 characters.

2. If you have no table yet, select `No table yet? Use a sample table`.

    The wizard adds a `todos` table with one row, so that your first
    request returns data.

3. Run the SQL under `Run this in psql as admin first`, connected as
   `admin`.

    Depending on your choices, the SQL creates the schema, the sample
    table, and the secret key's role, and grants the role access to them.
    The SQL is safe to run twice. A schema that does not exist stops
    PostgREST from starting, and a role that does not exist causes the
    secret key to be refused.

4. Without the sample table, edit and run the separate `GRANT` statement
   for the secret key's role.

    Replace `my_table` with each table that your server needs. Add
    `INSERT`, `UPDATE`, or `DELETE` only if your server writes. You can
    run this statement at any time.

5. Select `Turn on PostgREST`.

    If pgEdge Starfleet refuses the settings, the wizard stays on the
    `Data` wizard step and displays the reason.

!!! note "Screenshot needed"

    `managed_postgrest_setup_data.png`: the Data wizard step with the SQL
    to run

### Connecting to the API

The `Connect` wizard step shows the progress of each key, then of
PostgREST itself, and then gives you each key's token and a first
request.

Use the following steps to connect to the API:

1. Wait for the wizard step to display `PostgREST running`.

    PostgREST moves from `Starting PostgREST` to `PostgREST running`. Each
    key moves from `Creating` to `Waits for PostgREST` or `Checking the
    role`, then to `Ready` or `Refused`. A key that cannot be created
    displays `Not created` with `Try again`. You can close the wizard
    while it shows progress, because the PostgREST pane shows the same
    progress. If PostgREST does not start, the wizard step displays the
    reason, or `PostgREST did not start with these settings. The
    PostgREST pane shows when it is running.`

2. For a secret key, copy its token and store it in your server's
   environment.

    The token is displayed only once. If you close the wizard first, the
    wizard asks `You will not see this key again. Close without saving
    it?`. Selecting `Close anyway` loses the token permanently, and you must
    revoke the key and create another key.

3. For a secret key, select `I've saved my key`.

4. For a publishable key, copy its token into your app.

    The token is safe to ship in your app, and you can copy it again
    later under `API keys`.

5. For a publishable key, run the displayed `GRANT` statement for the
   `anon` role as `admin`.

    Without the sample table, replace `my_table` with each table that
    browsers may read. Until you run the statement, requests to those
    tables are refused with a permission error.

6. Run the first request that the wizard step displays for each key.

    A publishable key gets `curl` and JavaScript examples, and a secret
    key gets `curl`, Node.js, and Python examples. Each request prints
    `Connected` when the API is reachable and the key works. With the
    sample table, the `curl` request reads the `todos` row instead. The
    Node.js and Python examples read the secret key from the
    `PGEDGE_API_KEY` environment variable. The JavaScript example works
    only from a page on one of your allowed origins.

7. Select `Done` to close the wizard.

!!! note "Screenshot needed"

    `managed_postgrest_setup_connect.png`: the Connect wizard step with a
    running PostgREST and the secret key's token

## Reviewing PostgREST Details

When PostgREST is on, the PostgREST pane on the `Services` page displays:

- a status badge with PostgREST's state, described in
  [Understanding PostgREST's State](#understanding-postgrests-state).
- the `Schemas` that PostgREST serves, with the first schema marked
  `(default)`.
- the `Endpoint` and a copy icon, while PostgREST is `Running` or
  `Refused`. In any other state, the pane displays `The endpoint appears
  here once PostgREST is running.`
- the IP allowlist, allowed origins, and API keys of the PostgREST API,
  each described later on this page.

Select `Manage` on the PostgREST pane to open the `Services` page. The endpoint
is your database's domain with `/rest/v1` appended, for example
`https://<your-domain>/rest/v1`. The Activity Log records each change to
PostgREST as an `update-managed` task on a database, or an
`update-branch-postgrest` task when you change a branch's allowed origins.

!!! note "Screenshot needed"

    `managed_postgrest_enabled.png`: the PostgREST pane on the Services
    page, running, with schemas, endpoint, allowlist, origins and keys

## Changing the Served Schemas

The setup serves one schema, and you can serve up to 16 schemas from the
PostgREST pane.

Use the following steps to change the served schemas:

1. Select `Configure` on the PostgREST pane.

    The `Configure PostgREST` dialog lists the `Schemas to serve`.

2. Select `Add schema` to serve another schema, up to a limit of 16.

3. Select `Save changes` to apply the list.

A request that does not name a schema uses the first schema in the list.
To name a schema, send its name in the `Accept-Profile` header on a read,
or the `Content-Profile` header on a write. A schema that is not served
returns [`406`](#troubleshooting).

## Understanding PostgREST's State

The status badge on the PostgREST pane shows one of the following states:

- `Not enabled` means that PostgREST is not running on the database.
- `Pending` means that pgEdge Starfleet is deploying or changing
  PostgREST.
- `Running` means that the deployment is complete and PostgREST is serving
  requests.
- `Refused` means that the database refused the latest settings, such as
  a schema that does not exist. The pane displays `Your saved schemas are
  not live` with the database's reason. The IP allowlist and allowed
  origins are already in effect. Fix the schemas and save again. If
  PostgREST was already running, it keeps serving its previous settings.
  If the refusal came when you turned on PostgREST, or because of the
  `anon` role, PostgREST serves no requests until you fix the cause.
- `Failed` means that PostgREST could not be deployed. The Activity Log
  records the cause, and the pane displays the reason when one is
  available.
- `Removing` means that pgEdge Starfleet is turning off PostgREST.

## Granting Access to the API

PostgREST serves only what a key's role is granted access to. When you turn on
PostgREST, pgEdge Starfleet creates the `anon` role with no grants. pgEdge
Starfleet also revokes `EXECUTE` from `PUBLIC` on your own functions in the
served schemas, and new functions there start closed to `PUBLIC`.

Connect as `admin` and grant access to those database objects each role should
be able to reach; for connection details, see
[Connecting to a pgEdge Starfleet Database](../connecting/managed_index.md).
For information about granting privileges, see
[Privileges](https://www.postgresql.org/docs/current/ddl-priv.html) in the
PostgreSQL documentation.

In the following example, the SQL statements let a publishable key read
the `products` table and call one function:

```sql
GRANT USAGE ON SCHEMA public TO anon;
GRANT SELECT ON public.products TO anon;
GRANT EXECUTE ON FUNCTION public.search_products(text) TO anon;
```

A secret key's role also needs its own `GRANT EXECUTE` for each function
that it calls, because pgEdge Starfleet revokes the `PUBLIC` grant.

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
    use, such as `public`. An extension that you install usually lets
    every role run its functions. A publishable key can then call those
    functions when the extension sits in a served schema. Install
    extensions in a schema that PostgREST does not serve, or revoke
    `EXECUTE` from `PUBLIC` on each extension function that `anon` should
    not reach.

Never let `anon` run a function that switches roles (`SET ROLE`) to a name that
the caller provides, or that pastes the caller's input into SQL it runs without
quoting it. Either function lets a publishable key act as another key's role.
To build SQL from input, quote it with
[`format()`](https://www.postgresql.org/docs/current/functions-string.html#FUNCTIONS-STRING-FORMAT),
using `%L` for values and `%I` for names.

### Reloading the Schema Cache

PostgREST detects new tables, views, and functions in a served schema
automatically, so you do not need to restart PostgREST. A change outside the
served schemas that affects the API is not detected; you must reload
PostgREST's schema cache manually. For example, reload the cache after you add
a foreign key to a table that a served view reads, or add a value to an enum
that a served column uses. The following SQL statement reloads the schema
cache:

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

PostgREST has its own IP allowlist, separate from the database's allowlist. An
empty IP allowlist refuses every request with `403`. The PostgREST pane on the
management page then displays
`Running, but connections are blocked until an IP range is allowed.` with an
`Add my IP` button, and the `Services` page displays `No IP ranges allowed`. On
the `Services` page, select the `Add my current IP` button to add the address
that the console sees you connecting from. To enter another range, select
`Add a range`. When the IP allowlist has a range, select `Edit` to change it.
For more information, see
[Controlling Network Access](../using_database/managed_network_access.md).

### Allowing Browser Origins

A web page can call the API from a browser only if the page's origin is
listed under `Allowed origins`. Server-side clients do not send an origin,
so this list does not affect them. Browser access is off by default.

To allow a web page to call the API, select `Edit` beside `Allowed origins` and
turn on `Allow browser requests from these origins`. Enter each origin in the
form `scheme://host[:port]`; for example, `https://app.example.com` for a
deployed site, or `http://localhost:3000` for an app that you run on your own
computer while you develop it. Select `Add origin` to add another origin, then
select `Save origins`.

!!! note "Screenshot needed"

    `managed_postgrest_origins.png`: the Allowed origins dialog

An origin consists of:

- an `http` or `https` scheme.
- the host identifier.
- an optional port.

An origin can be at most 255 characters long. The console accepts up to 32
origins, and refuses:

- any origin that includes a path.
- any origin that includes a wildcard.
- a duplicate origin.

Turning browser access off retains your list, so you can turn browser access on
again later without entering the origins again.

## Managing API Keys

The `API keys` list on the PostgREST pane shows your keys on two tabs,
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

2. Enter a unique `Name` for the key, up to 64 characters long.

    You can reuse the name of a revoked key, but not the name of a key that
    hasn't been revoked.

3. Choose `Secret` or `Publishable` as the `Kind`.

4. For a secret key, provide the name of an existing database `Role` that the
    key acts as.

    For more information, see
    [Choosing a Role for a Secret Key](#choosing-a-role-for-a-secret-key).

5. Select `Create key`.

    A task delivers the key to PostgREST, and the Activity Log records the
    task as `update-managed-postgrest-keys` on a database, or
    `update-branch-keys` on a branch. The key works when the task
    finishes and the key's status is `Active`. The status does not show
    whether the task has finished. For more information, see
    [Understanding a Key's Status](#understanding-a-keys-status).

6. For a secret key, select `Copy token` and store the token.

    The token is displayed only once. If you close the dialog first and
    select `Close anyway`, the token is lost, and you must revoke the key
    and create another key.

7. For a secret key, select `I've stored it`.

A publishable key's token stays visible in the list, and you can copy the
token at any time.

!!! note "Screenshot needed"

    `managed_postgrest_create_key.png`: the Create API key dialog for a
    secret key

!!! note "Screenshot needed"

    `managed_postgrest_secret_token.png`: the one-time secret token with
    Copy token

While a key task runs, the database or branch is busy. The busy database
or branch refuses other changes, such as PostgREST's settings, the IP
allowlist, allowed origins, turning PostgREST off, or a resize. You can
still create and revoke keys, and a later task delivers them.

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

If `orders` uses a `serial` column for its ID, also grant the role use of
the column's sequence; otherwise an insert fails with `permission denied for
sequence orders_id_seq`. An identity column needs no separate grant:

```sql
GRANT USAGE ON SEQUENCE public.orders_id_seq TO orders_api;
```

Run the `GRANT` statements as the owner of the schema and table, or as a
role that holds those privileges `WITH GRANT OPTION`. `CREATEROLE` lets
a role create `orders_api`, but not grant access to tables it does not
own.

A role name must:

- start with a lowercase letter or an underscore.
- use only lowercase letters, digits, and underscores.
- be at most 63 characters long.

The `Create API key` dialog refuses a role that:

- is `admin`, `app`, or `app_read_only`.
- is a [reserved role](#before-you-start).

The database checks the role, and marks the key `Refused` if the role:

- does not exist.
- is a member of `admin`, `app`, `app_read_only`, or a
  [reserved role](#before-you-start).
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
Clients that use the key lose access when the revocation task finishes.
If another key change is already in progress, the revocation takes effect
after that change finishes. Revoking a key does not affect other keys, and
a revoked key cannot be restored.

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
branch's allowed origins, on the PostgREST pane on the branch's page.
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

To turn off PostgREST, select `Disable` on the PostgREST pane, then select
`Disable PostgREST` in the confirmation dialog. Turning off PostgREST
revokes every API key, and a revoked key cannot be restored. If you turn
on PostgREST again, create new keys. Turning off PostgREST leaves your
data, the `anon` role and its grants, and the database's other services
unchanged.

## Troubleshooting

The following list describes common PostgREST errors, their causes, and how
to resolve them:

- **`401` with `An API key is required in the apikey or Authorization header`**

    The request carried no key. Send the key in the `apikey` or `Authorization`
    header.

- **`401` with `The API key is not a pgEdge key...`**

    pgEdge Starfleet did not issue the key, or the request sent more than one
    `apikey` or `Authorization` header. Send one header with a key from the
    `API keys` list.

- **`401` with `Secret keys belong on servers. Use a publishable key in the browser.`**

    The request sent a secret key with an `Origin` header. Browsers send that
    header, and so do some server HTTP clients. Use a publishable key in
    browser code, and configure a server client not to send `Origin`.

- **`401` with `API keys are not accepted in the URL...`**

    The request carried the key in its path or query string. Move the key to
    the `apikey` or `Authorization` header.

- **`401` with `The apikey and Authorization headers carry different keys`**

    The request sent a different key in each header. Send the same key in both
    headers, or use only one header.

- **`401` for a key that used to work**

    The key was revoked, or it belongs to another database or branch. For a
    secret key, its role may also have been dropped. Use a key from this
    database's `API keys` list. If the role is gone, create the role, then
    create a new key for the role.

- **`403` with `permission denied for table ...`**

    The key's role has no grant on the table. Grant access to the role, as
    described in [Granting Access to the API](#granting-access-to-the-api), or
    use a key whose role has the grant.

- **`403` with `permission denied to set role`**

    The database refused the secret key's role, or has not checked the role
    yet. Check the key's status in the `API keys` list, as described in
    [Understanding a Key's Status](#understanding-a-keys-status).

- **`403` with no PostgREST error body**

    Your address is not in the PostgREST IP allowlist. Add your address to the
    IP allowlist, as described in
    [Allowing Addresses to Reach the API](#allowing-addresses-to-reach-the-api).

- **`406`**

    The request named a schema in the `Accept-Profile` or `Content-Profile`
    header that PostgREST does not serve. Name a served schema, or add the
    schema as described in
    [Changing the Served Schemas](#changing-the-served-schemas).

- **`429` with a `Retry-After` header**

    The request went over a rate limit for your address or key. Wait for the
    time in the `Retry-After` header, then retry; see
    [Understanding Request Limits](#understanding-request-limits).

- **The browser console reports a CORS error for a request to the API**

    The page's origin is not listed under `Allowed origins`, or browser access
    is off. Add the origin, as described in
    [Allowing Browser Origins](#allowing-browser-origins).

- **`500` with `canceling statement due to statement timeout`**

    Postgres cancelled a query that ran longer than 8 seconds. Make the query
    faster, for example with an index or a smaller result; see
    [Understanding Request Limits](#understanding-request-limits).

- **`503` with `The database is not accepting connections right now` or `The connection to the database failed`**

    The database is restarting or unavailable. Retry the request after a short
    wait.

- **`504`**

    Every PostgREST connection to the database was busy for 2 seconds, or the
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
