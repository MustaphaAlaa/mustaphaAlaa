# Mostafa Alaa
 
**.NET Backend Developer · Software Engineer · Giza, Egypt**
 
I build secure APIs, event-driven systems and data-intensive pipelines with .NET, with a focus on backend architecture and performance. I also work across the stack with React and TypeScript.
 
**Open to** backend, .NET and full-stack roles (full-time, freelance or contract, remote or Egypt-based) and open-source collaboration.
 
[LinkedIn](https://linkedin.com/in/mostafa-a-75b323120) · [GitHub](https://github.com/MustaphaAlaa) · [mostafaalaa11998@gmail.com](mailto:mostafaalaa11998@gmail.com)
 
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-D82C20?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
 
---
 
## Featured Projects
 
### Finova: Bank-Webhook Transaction Backend
 
A modular backend (Identity, Banks, Transactions) that ingests bank webhooks of up to 1,000 transactions each.
 
**Stack:** C#, .NET 10, ASP.NET Core, PostgreSQL, Entity Framework Core, Npgsql, RabbitMQ, MassTransit, Redis, Docker
 
- Rejects unauthenticated or replayed requests before parsing, using per-bank HMAC-SHA256, timestamp validation and constant-time signature comparison.
- Persists webhooks to a PostgreSQL inbox and acknowledges them immediately; workers claim 5 MB-capped batches with `FOR UPDATE SKIP LOCKED`.
- Parses with low-allocation, bank-specific parsers that isolate invalid records, then writes up to 32,000 rows per SQL statement using binary `COPY` staging.
- Prevents duplicates with unique delivery IDs, `ON CONFLICT DO NOTHING` and Redis idempotency keys.
 
**Repository:** [Finova](https://github.com/MustaphaAlaa/Finova)
 
### Metriflow: Event-Driven Analytics Pipeline
 
A web analytics ETL pipeline that processes **26 million records in under 3 minutes**.
 
**Stack:** C#, .NET, SQL Server, RabbitMQ, Redis, ADO.NET, Entity Framework Core, Docker, GitHub Actions, xUnit, Moq
 
- Runs a seven-stage RabbitMQ pipeline from raw ingestion to yearly aggregates, exposed through a secured REST API.
- Optimizes ingestion with `SqlBulkCopy`, streaming JSON deserialization and producer-consumer channels.
- Speeds up analytics with columnstore indexes, stored procedures and Redis caching of date-range queries.
- Handles late and duplicate events by recomputing affected aggregates.
 
**Repository:** [Metriflow](https://github.com/MustaphaAlaa/Metriflow)
 
## Other Projects
 
### Hyper JSON Generator
 
A .NET console tool that generates large datasets to load-test Metriflow.
 
- Streams output with `Utf8JsonWriter`.
- Eliminated OutOfMemory errors and reduced allocations using structs, compact enums and tick-based timestamps.
 
**Repository:** [HyperJSONGenerator](https://github.com/MustaphaAlaa/HyperJSONGenerator)
 
### GovConnect: Government Services Backend
 
REST APIs for driver, vehicle and license workflows, built with ASP.NET Core and EF Core.
 
- Layered architecture, role-based authorization, event-driven workflows, validation and unit tests.
 
---
 
## Experience
 
### Full Stack Developer: KESA'a (Freelance Client Project)
 
**Apr 2025 – Aug 2025, Feb 2026 – Apr 2026**
 
Delivered an e-commerce MVP, including full source code, to replace a spreadsheet-based order workflow.
 
**Stack:** ASP.NET Core, Entity Framework Core, PostgreSQL, React, TypeScript, Docker
 
- Built JWT/refresh-token authentication with role and ownership checks to prevent IDOR and privilege escalation.
- Modeled a six-stage fulfillment pipeline and a seven-state seller-subscription lifecycle.
- Used optimistic locking and deferred stock deduction to handle concurrent updates and prevent inventory abuse.
- Set up GitHub Actions CI/CD, Serilog logging, rate limiting and xUnit tests.
 
### Security Solution Engineer Intern: 1D Consulting, Cairo
 
**Jul 2026 – Aug 2026**
 
Integrated an HR database and Active Directory with One Identity as part of an identity governance training program.
 
---
 
## Tech Stack
 
- **Languages:** C#, TypeScript, JavaScript, C++
- **Backend:** .NET, ASP.NET Core, REST APIs, Entity Framework Core, ADO.NET, LINQ, Background Services
- **Data and messaging:** PostgreSQL, SQL Server, Redis, RabbitMQ, MassTransit
- **Architecture:** Clean Architecture, SOLID, event-driven processing, inbox pattern, idempotency
- **Security:** JWT, refresh tokens, RBAC, resource-based authorization, HMAC-SHA256, rate limiting
- **Frontend:** React, TanStack Query, Tailwind CSS, Angular, Bootstrap
- **DevOps and testing:** Docker, Docker Compose, GitHub Actions, CI/CD, Serilog, xUnit, Moq
 
