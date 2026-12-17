# System Architecture

Rooted Hearths uses a modular monolithic architecture.

The application is divided into independent functional
modules while maintaining a unified backend and database.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Angular |
| Frontend language | TypeScript |
| Backend | ASP.NET Core |
| Backend language | C# |
| Runtime | .NET 10 |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Real-time communication | SignalR |
| Frontend testing | Vitest |
| Backend testing | xUnit |
| Continuous integration | GitHub Actions |
| Static security analysis | CodeQL |
| Dependency management | Dependabot |
| Production hardware | Raspberry Pi 5 |

## Application Modules

- Identity
- Household Management
- Dashboard
- Calendar
- Grocery Lists
- Tasks and Chores
- Media
- Personalization
- External Integrations
- Notifications
- Audit Logging
- AI Assistant (future)
- Location Sharing (future)

## Data Architecture

Users may belong to multiple households.

Personal records are associated with individual users.
Shared records are associated with households.

All access to private and shared data must be authorized
by the backend.

Frontend feature visibility is not a security boundary.

## Database Management

Entity Framework Core migrations will manage database
schema evolution.

Database migrations must be version-controlled and
tested before production deployment.

Personal records, database credentials, database dumps,
and production backups must never be committed to Git.

## Real-Time Synchronization

SignalR will distribute authorized change notifications.

Clients must recover cleanly after connection loss
and retrieve updated data after reconnection.

## Architecture Principles

- Separation of concerns
- Modular design
- Secure defaults
- Least privilege
- Maintainability
- Cross-platform compatibility
- Backward-compatible database migrations
- Minimal unnecessary dependencies
- Affordable self-hosting