# OtelZone

A layered ASP.NET Core MVC application for searching hotels and booking rooms, with an admin panel. Built with .NET 8, Entity Framework Core and SQL Server.

## Features

**Customers**

- Sign up and sign in
- Filter hotels by name, city and district
- Hide rooms that already have an approved reservation on the selected dates
- Create, list and cancel reservations
- Rate and review hotels

**Admins**

- Add, edit and delete hotels and rooms
- Approve, reject or put reservations on hold
- List, edit and delete users

New reservations start out waiting for admin approval. Passwords are hashed with the `PasswordHasher` class from ASP.NET Core Identity, and hotel, room, user and approval actions require the admin role. There is a data model for payments, but no payment flow.

## Architecture

| Project | Responsibility |
| :--- | :--- |
| `OtelZone.Entity` | Entities and FluentValidation rules |
| `OtelZone.DataAccess` | `OtelZoneContext` and migrations |
| `OtelZone.Business` | Hotel and user services |
| `OtelZone.WebUI` | Controllers, Razor views and static files |

## Getting started

You need the .NET 8 SDK, SQL Server and the EF Core tools (`dotnet tool install --global dotnet-ef`).

```bash
git clone https://github.com/UmutGuvenUslu/hotel-reservation-mvc.git
cd hotel-reservation-mvc
```

Set `SqlConnection` in `OtelZone.WebUI/appsettings.json` to your own server, then run:

```bash
dotnet ef database update --project OtelZone.DataAccess --startup-project OtelZone.WebUI
dotnet run --project OtelZone.WebUI --launch-profile https
```

The application opens at `https://localhost:7137`.

> The database starts empty. You need to add city and district records yourself, and set a user's `UserRole` to `Admin` to use the admin panel.

## License

The source code is available under the [MIT License](LICENSE). Third-party libraries and themes under `OtelZone.WebUI/wwwroot` keep their own licenses.
