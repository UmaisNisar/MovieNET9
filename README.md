# Movies API

A small CRUD API for movies, written to practise .NET 9 Minimal APIs with EF Core and PostgreSQL.

![.NET 9](https://img.shields.io/badge/.NET-9-512BD4)
![EF Core 9](https://img.shields.io/badge/EF_Core-9-512BD4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1)

| Method | Route | Result |
|---|---|---|
| `GET` | `/api/movies` | All movies |
| `GET` | `/api/movies/{id}` | One movie, or 404 |
| `POST` | `/api/movies` | Creates a movie |
| `PUT` | `/api/movies/{id}` | Updates a movie |
| `DELETE` | `/api/movies/{id}` | Deletes a movie |

## What it practises

- **An entity that protects itself.** [`Movie.cs`](NetCoreWebAPIProject1/Models/Movie.cs) has private setters and can
  only be created or changed through methods that check the title, genre, release date and rating.
- **Thin endpoints.** [`MovieEndpoints.cs`](NetCoreWebAPIProject1/Endpoints/MovieEndpoints.cs) maps routes and
  [`MovieService.cs`](NetCoreWebAPIProject1/Services/MovieService.cs) does the work, with record DTOs between them.
- **EF Core 9 seeding.** `UseSeeding` and `UseAsyncSeeding` in
  [`MovieDbContext.cs`](NetCoreWebAPIProject1/Persistence/MovieDbContext.cs) add a sample movie when the database is
  created.

## Run it locally

You need the .NET 9 SDK and Docker.

```bash
docker compose up -d                          # PostgreSQL on port 5432
dotnet run --project NetCoreWebAPIProject1    # API on http://localhost:5291
```

Interactive API docs (Scalar) are at <http://localhost:5291/scalar/v1>. The tables are created on startup. The
credentials in the repo are local development defaults.

The Compose file does not pin a PostgreSQL version. If a newer image refuses to start with this volume path, change the
image to `postgres:17`.

## Status

A finished learning exercise, not a production service. Known gaps:

- Invalid input, or updating a movie that does not exist, returns a 500 instead of a 400 or 404.
- Startup uses `EnsureCreated`, so the migrations in the repo are not applied.
- There is no authentication, paging or automated tests.
