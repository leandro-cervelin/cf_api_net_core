# Running it in production

The [README](../README.md) covers running the API and reading the code. This page is about what it takes to deploy
it: what Docker Compose sets up, logging, migrations, proxies, health checks and the hardening that's already in place.

Most of this code is in [`Startup/ProductionSetup.cs`](../src/CF.Api/Startup/ProductionSetup.cs).

## What Docker Compose runs

Compose starts four services, in this order:

| Service | What it does | Database login |
| --- | --- | --- |
| `db` | SQL Server, with data in the `mssql-data` volume. Reports healthy once it accepts connections. | |
| `db-init` | Creates the `CF` database and the API's `cf_app` login ([`init-app-login.sql`](../src/CF.Api/db/init-app-login.sql)), then exits. | `sa` |
| `migrate` | Runs the EF Core migration bundle against `db`, then exits. | `sa` |
| `api` | Starts once `migrate` has finished successfully. Listens on http://localhost:8888. | `cf_app` |

The API runs in the Production environment here, so there's no Scalar docs page. Compose also serves plain HTTP,
which is why it sets `HttpsRedirection__Enabled=false`. Don't copy that setting into a real deployment.

## Logging

Logging uses [Serilog](https://serilog.net/), configured in the `Serilog` section of `appsettings.json` and
`appsettings.Development.json`. Everything goes to the console, which is what containers expect.

- Each request is logged on one line, like `HTTP GET /api/v1/customer/1 responded 200 in 12.3 ms`. The query
  string is left out, since filters like `?email=` contain personal data.
- Client errors (`400`, `404`, `409`) are one-line warnings. Unexpected exceptions are errors with a stack trace.
- Change `MinimumLevel` to log more or less. Development sets `Microsoft` to `Information`, so you see the SQL that
  EF Core runs.

If your log tool wants JSON, replace `outputTemplate` with
`"formatter": "Serilog.Formatting.Compact.CompactJsonFormatter, Serilog.Formatting.Compact"`.

## Database migrations

Outside Development the API does **not** migrate on startup (`Database:MigrateOnStartup` defaults to `false`).
Several instances starting at once would race each other, and the app's login would need rights to change the
schema. Run migrations as their own step before rolling out a new version.

With Docker, build the `migrator` target and run it once with `ConnectionStrings__DbConnection` set. That's what
the `migrate` service in Compose does. In Kubernetes it fits a Job or an init container. From the `src` folder:

```bash
docker build -f CF.Api/Dockerfile --target migrator -t cf-api-migrator .
```

Without Docker, build a bundle and run it from your pipeline:

```bash
dotnet ef migrations bundle -o efbundle
```

```bash
./efbundle --connection "<connection string>"
```

The bundle skips migrations that were already applied, so it's safe to run on every deploy.

## Behind a reverse proxy or load balancer

Rate limiting works per client IP, and HTTPS redirection and HSTS look at the request scheme. Behind a proxy those
come from `X-Forwarded-For` and `X-Forwarded-Proto`, and the API only trusts them from proxies you list. Otherwise
any client could fake its IP and get around the rate limit.

```json
"ForwardedHeaders": {
  "KnownProxies": [ "10.0.0.5" ],
  "KnownNetworks": [ "10.0.0.0/8" ]
}
```

As an environment variable: `ForwardedHeaders__KnownProxies__0=10.0.0.5`. Loopback is always trusted.

## Health checks

| Endpoint | Checks | Access | Rate limited |
| --- | --- | --- | --- |
| `/health/live` | the process is up | anonymous | no |
| `/health/ready` | the database is reachable | anonymous | no |
| `/health` | everything, as a detailed JSON report | admin token | yes |

Point your liveness and readiness probes at the first two. The detailed report lists every check and its timing,
which is more than you want to show the public, so it's admin-only.

## Hardening

### Least privilege

- **Database.** The API connects as `cf_app`, which can read and write data (`db_datareader` and `db_datawriter`
  in `CF`) and nothing else. It can't change the schema or see other databases. Only the migration step uses a
  privileged login. Outside Compose, create the same login with the same script, run as an admin:
  `sqlcmd -v AppLogin=... AppPassword=...`. Leave `Database:MigrateOnStartup` off with this login, since it can't
  run migrations.
- **Container.** The API and migrator images run as the unprivileged `app` user (UID 1654) from the .NET base
  image and listen on port 8080. Logs go to stdout, so the app folder can be read-only.

### Rate limiting

Each client IP gets `RateLimiting:PermitLimit` requests per `RateLimiting:WindowSeconds` (60 per 60 seconds by
default). After that the API returns `429 Too Many Requests`, with a `Retry-After` header saying how many seconds
until the window resets.

### Security headers

Every response sends:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: no-referrer`
- `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'` (except the Scalar page in Development)

API responses also send `Cache-Control: no-store`, so browsers and proxies don't keep customer data. Outside
Development the API adds HSTS on HTTPS responses and removes Kestrel's `Server` header.
