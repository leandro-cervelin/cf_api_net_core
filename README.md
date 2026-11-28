[![Build & Test .NET 11.0](https://github.com/leandro-cervelin/cf_api_net_core/actions/workflows/dotnet-core.yml/badge.svg)](https://github.com/leandro-cervelin/cf_api_net_core/actions/workflows/dotnet-core.yml) [![CodeQL .NET 11.0](https://github.com/leandro-cervelin/cf_api_net_core/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/leandro-cervelin/cf_api_net_core/actions/workflows/codeql-analysis.yml)

# .NET 11 Customer API

A small REST API for managing customers, built with ASP.NET Core, Entity Framework Core and SQL Server. You can
sign up, log in to get a token, and then read, update or delete your own record.

I keep this project up to date with each .NET release and use it as my reference for structuring an ASP.NET Core
app. There's only one entity, so you can read the whole thing in an afternoon. It still has the parts real apps
need: layers, tests, auth, migrations and a Docker setup.

- [Quick start](#quick-start)
- [Try it](#try-it)
- [How the code is organized](#how-the-code-is-organized)
- [Running the tests](#running-the-tests)
- [Local development without Docker](#local-development-without-docker)
- [Authentication](#authentication)
- [What this doesn't do](#what-this-doesnt-do)
- [Running it in production](docs/production.md)

## Quick start

All you need is [Docker](https://www.docker.com/products/docker-desktop/) with Linux containers. Docker builds the
app and runs SQL Server too.

1. Clone the repository and go to the `src` folder:

   ```bash
   git clone https://github.com/leandro-cervelin/cf_api_net_core.git
   cd cf_api_net_core/src
   ```

2. Create the settings file, which holds the database passwords and the key used to sign login tokens:

   ```bash
   cp CF.Api/.env.example CF.Api/.env
   ```

   The sample values are fine for running it on your own machine. Change them before running it anywhere else.
   `.env` is gitignored.

3. Start everything:

   ```bash
   docker compose -f CF.Api/docker-compose.yml up --build
   ```

   The first run takes a few minutes to download the images. Once the API logs that it's listening, go to
   **http://localhost:8888**.

Press `Ctrl+C` to stop. `docker compose -f CF.Api/docker-compose.yml down` removes the containers, and adding `-v`
deletes the database as well.

## Try it

These examples use `curl` against the Docker setup. If you'd rather click around, run the API
[without Docker](#local-development-without-docker) and open the interactive docs at
https://localhost:7242/scalar/v1.

**1. Sign up.** Anyone can create an account:

```bash
curl -i -X POST http://localhost:8888/api/v1/customer \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Sam","surname":"Taylor","email":"sam@example.com","password":"Str0ng-pass","confirmPassword":"Str0ng-pass"}'
```

You get back `201 Created` and the new id, e.g. `{"id":1}`.

**2. Log in** with the same email and password to get a token:

```bash
curl -X POST http://localhost:8888/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email":"sam@example.com","password":"Str0ng-pass"}'
```

```json
{ "accessToken": "eyJhbGciOi...", "tokenType": "Bearer", "expiresAt": "..." }
```

**3. Read your record**, sending the token in the `Authorization` header:

```bash
curl http://localhost:8888/api/v1/customer/1 \
  -H "Authorization: Bearer <paste the accessToken here>"
```

```json
{ "id": 1, "email": "sam@example.com", "firstName": "Sam", "surname": "Taylor", "fullName": "Sam Taylor" }
```

Now try to break it:

- Drop the header and you get `401 Unauthorized`.
- Ask for someone else's id and you get `403 Forbidden`.
- Sign up with a weak password, or an email that's taken, and you get `400 Bad Request` with the reason.

All the endpoints:

| Endpoint | What it does | Who can call it |
| --- | --- | --- |
| `POST /api/v1/customer` | sign up | anyone |
| `POST /api/v1/auth/token` | log in, returns a token | anyone |
| `GET /api/v1/customer/{id}` | read a customer | that customer, or an admin |
| `PUT /api/v1/customer/{id}` | update a customer | that customer, or an admin |
| `DELETE /api/v1/customer/{id}` | delete a customer | that customer, or an admin |
| `GET /api/v1/customer` | list and search customers | admins only |

[Admins](#admins) are set in configuration.

## How the code is organized

Each project has one job. The arrows show which project uses which:

```text
CF.Api / CF.ConsoleApp        entry points: HTTP endpoints, configuration, startup
        │
        ▼
CF.Customer.Application       use cases and DTOs (the shapes of requests and responses)
        │
        ▼
CF.Customer.Domain            the Customer entity and the business rules

CF.Customer.Infrastructure    database access with EF Core (implements interfaces from Domain and Application)
CF.Migrations                 EF Core migrations, which create and update the database schema
```

The one rule worth remembering: **Domain and Application know nothing about ASP.NET or EF Core.** They declare
interfaces like `ICustomerRepository`, and Infrastructure implements them. That's what lets the business rules be
tested without a web server or a database.

### Following one request

Here's the path of `GET /api/v1/customer/1`:

1. **[`CustomerController`](src/CF.Api/Controllers/CustomerController.cs)** (Api) receives the request, checks
   the caller is allowed to see customer 1, and hands off to the facade.
2. **[`CustomerFacade`](src/CF.Customer.Application/Facades/CustomerFacade.cs)** (Application) is the layer the
   controller talks to. It turns DTOs into domain objects with
   [`CustomerMapper`](src/CF.Customer.Application/Mappers/CustomerMapper.cs) and calls the service.
3. **[`CustomerService`](src/CF.Customer.Domain/Services/CustomerService.cs)** (Domain) applies the rules that
   need the database, like unique emails and page size limits, and hashes passwords. Rules about a single
   customer, like a valid email, live on the [`Customer`](src/CF.Customer.Domain/Entities/Customer.cs) entity.
4. **[`CustomerRepository`](src/CF.Customer.Infrastructure/Repositories/CustomerRepository.cs)** (Infrastructure)
   queries SQL Server through
   [`CustomerContext`](src/CF.Customer.Infrastructure/DbContext/CustomerContext.cs).
5. On the way back, the facade maps the entity to a `CustomerResponseDto`. The password hash never leaves the API.

When a rule is broken, the service throws a `ValidationException` or `EntityNotFoundException`.
[`ExceptionFilter`](src/CF.Api/Filters/ExceptionFilter.cs) turns those into `400` and `404`. It's the only place
that maps exceptions to status codes.

Everything is wired up for dependency injection in
[`AddCustomerCore`](src/CF.Customer.Infrastructure/DependencyInjection/ServiceCollectionExtensions.cs).

### The console app

[`CF.ConsoleApp`](src/CF.ConsoleApp/Program.cs) is a second entry point built on the same `AddCustomerCore` call.
It creates a customer, reads it back and lists the first page, with no ASP.NET at all. It exists to prove the core
really doesn't depend on the web layer.

### Where to start reading

- [`Program.cs`](src/CF.Api/Program.cs): API startup, about 40 lines.
- [`Customer.cs`](src/CF.Customer.Domain/Entities/Customer.cs): the entity and its validation.
- [`CustomerService.cs`](src/CF.Customer.Domain/Services/CustomerService.cs): rules like "the email isn't taken".
- [`CustomerController.cs`](src/CF.Api/Controllers/CustomerController.cs): the endpoints.
- [`CustomerServiceTest.cs`](src/CF.Customer.UnitTest/Domain/Services/CustomerServiceTest.cs): how the rules are
  tested.

You can skip [`Startup/ProductionSetup.cs`](src/CF.Api/Startup/ProductionSetup.cs) for now. It's rate limiting,
security headers and health checks, covered in [docs/production.md](docs/production.md).

### Adding another entity

Say you want customers to have addresses. Add an `Address` class and repeat what `Customer` does in each layer:

| Layer | Add |
| --- | --- |
| Domain | `Entities/Address.cs` with its validation; `Repositories/IAddressRepository.cs` extending `IRepositoryBase<Address>`; `Services/AddressService.cs` and its interface |
| Infrastructure | a `DbSet<Address>` and its mapping in `CustomerContext`; `Repositories/AddressRepository.cs`; registrations in `AddCustomerCore` |
| Application | the DTOs, an `AddressMapper`, and `AddressFacade` with its interface |
| Api | `Controllers/AddressController.cs` |
| Migrations | a new migration (below) |
| Tests | the same kinds of tests `Customer` has |

[`RepositoryBase<T>`](src/CF.Customer.Infrastructure/Repositories/RepositoryBase.cs) already handles add, get,
update, remove and save, so your repository only needs its own queries:

```csharp
public class AddressRepository(CustomerContext context)
    : RepositoryBase<Address>(context), IAddressRepository
{
    // Only address-specific queries go here, e.g. GetByCustomerIdAsync.
}
```

Then create the migration from anywhere in the repository. You'll need the EF Core tool, version 11 or later
(`dotnet tool install --global dotnet-ef`):

```bash
dotnet ef migrations add AddAddress
```

A generic repository is just one way to do data access. EF Core's `DbContext` is already a repository of sorts,
and plenty of projects use it straight from their services.

## Running the tests

You need the [.NET 11 SDK](https://dotnet.microsoft.com/download). From the repository root:

```bash
dotnet test
```

`CF.Customer.UnitTest` and `CF.Api.UnitTest` run without a database. `CF.IntegrationTest` starts a real SQL Server
with [Testcontainers](https://testcontainers.com/) and calls the real API, so Docker has to be running.

## Local development without Docker

You need the [.NET 11 SDK](https://dotnet.microsoft.com/download) and a SQL Server you can connect to.

`appsettings.json` has no database password or signing key in it. Set them with
[user-secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets), from the `src` folder:

```bash
dotnet user-secrets --project CF.Api set "ConnectionStrings:DbConnection" "Data Source=localhost;Initial Catalog=CF;User ID=sa;Password=<your-password>;TrustServerCertificate=True;"
```

```bash
dotnet user-secrets --project CF.Api set "Jwt:SigningKey" "<random value, e.g. from: openssl rand -base64 48>"
```

Then run it:

```bash
dotnet run --project CF.Api
```

In Development the API creates and migrates the database on startup. Open https://localhost:7242/scalar/v1, call
`POST /api/v1/auth/token`, and paste the `accessToken` into the authentication panel. The endpoints marked with a
lock then send it for you.

To run the console app:

```bash
dotnet run --project CF.ConsoleApp
```

It shares the API's user-secrets, so there's nothing else to set up. You can also pass the connection string in
the `ConnectionStrings__DbConnection` environment variable.

## Authentication

Login returns a JWT signed with `Jwt:SigningKey` (HMAC-SHA256, at least 32 bytes). The app won't start without
the key. Locally it comes from user-secrets, and with Docker Compose from `JWT_SIGNING_KEY` in `CF.Api/.env`.
The code is in [`src/CF.Api/Authentication`](src/CF.Api/Authentication).

### Admins

Admins are listed by customer id in `Jwt:AdminCustomerIds`, e.g. `Jwt__AdminCustomerIds__0=1`. It's ids and not
emails because emails aren't verified. Otherwise someone could sign up with the admin's address before the admin
did.

### Changing your password

`PUT /api/v1/customer/{id}` takes the whole record, password included. To change only your name or email, send
your current password as `password`:

```json
{ "firstName": "Sam", "surname": "Lee", "email": "sam@example.com", "password": "Str0ng-pass", "confirmPassword": "Str0ng-pass" }
```

To change the password, put the new one in `password` and the old one in `currentPassword`:

```json
{ "firstName": "Sam", "surname": "Lee", "email": "sam@example.com", "password": "N3w-pass!", "confirmPassword": "N3w-pass!", "currentPassword": "Str0ng-pass" }
```

If `currentPassword` is missing or wrong, you get a `400`. That way someone who steals a token still can't lock
you out of your account. An admin editing someone else's account doesn't need it.

Passwords are capped at 72 bytes, since bcrypt ignores the rest.

### When tokens stop working

Changing your password or email logs you out everywhere: every token issued before the change gets a `401`.
Deleting the account does the same. Changing your name doesn't.

Under the hood each customer has a security stamp that's copied into their tokens and replaced on those changes.
Each instance caches stamps for `Jwt:SecurityStampCacheSeconds` (30 by default), so with several instances a
change can take up to that long to reach all of them. Set it to `0` to check the database on every request.

## What this doesn't do

It's a sample, and some things are left out on purpose:

- No refresh tokens. When a token expires, you log in again.
- No email verification or password reset.
- Admins are set in configuration. There's no roles table.
- Only the one entity, `Customer`.

For deployment, logging, migrations in CI and the hardening that's already in place, see
[docs/production.md](docs/production.md).
