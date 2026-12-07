<div align="center">

# Tran Trung Hieu (Trần Trung Hiếu)

**.NET Backend Developer** · Software Engineering graduate, FPT University (09/2026) · Ho Chi Minh City

Open to Intern/Fresher .NET Backend roles

[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:hieutran4525@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hi%E1%BA%BFu-tr%E1%BA%A7n-ba960634b/)

</div>

## About

Backend developer with two internships (FPT Software, RevoLand) and two shipped projects behind me. I build REST APIs with .NET, keep data consistent with transactions and retry-safe jobs, and ship my own code with Docker and CI/CD.

## What I Do

- **REST APIs:** design and build APIs with ASP.NET Core and EF Core, organized with Clean Architecture and CQRS.
- **Business workflows:** turn requirements into state machines and business rules, e.g. listing moderation, report lifecycles, booking flows.
- **Payments:** integrate VNPay, MoMo, PayOS and PayPal, handle callbacks and webhook signatures, cancel unpaid orders on expiry.
- **Background jobs:** schedule and automate work with Hangfire (SLA checks, auto-publish, cleanup) so jobs can retry without side effects.
- **Real-time features:** push live updates to dashboards and clients with SignalR.
- **Data:** model schemas in PostgreSQL, SQL Server and MongoDB, use Redis for caching and rate limits.
- **Testing and delivery:** write unit/integration tests (xUnit, Testcontainers), build Docker images and set up GitHub Actions pipelines that deploy to a Linux VPS and roll back on failure.

## Experience

### RevoLand · Backend Developer Intern · 09/2025 – 01/2026

Real estate listing and brokerage platform ([revoland.vn](https://www.revoland.vn)) with web and Flutter apps.\
**Tech:** .NET 8, ASP.NET Core, MongoDB, Redis, Hangfire, SignalR

- Built the listing moderation workflow: auto-saved drafts, a review queue, admin approve/reject and scheduled publish dates
- Automated the listing lifecycle with Hangfire: hourly auto-publish of scheduled listings, daily archiving after 180 inactive days
- Pushed real-time status updates to admin, manager and user dashboards with SignalR, followed by per-status email templates
- Added company listings with owner/manager permission checks, manager alerts and automatic lead assignment to sellers

### FPT Software Ho Chi Minh · Backend Developer Intern · 05/2025 – 09/2025

Viewora Cinema, a multi-branch cinema ticket booking system · 2-week Scrum sprints, Jira.\
**Tech:** .NET 9, MongoDB, Redis, SignalR

- Owned the booking flow: 10-minute seat holds, real-time seat status with SignalR, MongoDB transaction rollback, QR e-tickets
- Integrated VNPay and MoMo: handled payment callbacks, cancelled unpaid bookings on expiry, blocked double-selling of seats

## Featured Projects

### [GreenLens](https://github.com/Capstonne-Project/greenlens-service)

Crowdsourced pollution-reporting platform, capstone project.\
**Role:** Backend Developer (entire backend except the map module).\
**Tech:** .NET 9, ASP.NET Core, EF Core, PostgreSQL, Redis, Hangfire, SignalR, Docker, GitHub Actions

- ~300 REST APIs implementing 185 business rules for 8 roles (Clean Architecture + CQRS)
- Hangfire jobs for SLA alerts, overdue reports and auto-closing, safe to retry; 476 unit/integration tests (xUnit, Testcontainers)
- CI/CD with GitHub Actions: Docker image to GHCR, SSH deploy to a VPS, health check and automatic rollback
- Load-tested 6 core APIs on 100,000 reports with k6: p95 277 ms at 150 concurrent users, 0% errors

### [Bonddy](https://github.com/HieuTrannn/BonddyPlatform)

Platform connecting travelers with local buddies, EXE101 startup project, Top 10 FIP Youth Startup 2025.\
**Role:** Built the entire backend.\
**Tech:** ASP.NET Core, EF Core, PostgreSQL, SignalR, PayOS, PayPal, Docker, Nginx

- 135 REST APIs covering the trip → booking → payment → review flow
- PayOS/PayPal integration with webhook signature verification; production deployment on a VPS with Docker, Nginx, GitHub Actions

## Tech Stack

**Languages**<br>
![C#, Java](https://skillicons.dev/icons?i=cs,java)

**Backend**<br>
![.NET](https://skillicons.dev/icons?i=dotnet)

**Databases** (+ SQL Server)<br>
![PostgreSQL, MongoDB, Redis](https://skillicons.dev/icons?i=postgres,mongodb,redis)

**DevOps & Tools**<br>
![Docker, Nginx, GitHub Actions, Git, GitHub](https://skillicons.dev/icons?i=docker,nginx,githubactions,git,github)

Also: EF Core, SignalR, Hangfire, xUnit, Testcontainers, JWT/OAuth2, Jira, Scrum

Currently learning: Go, Azure

## Achievements

- Top 10 — FIP Youth Startup 2025 (FPT Innovation Path Club, FPT University)

---

Contact: [hieutran4525@gmail.com](mailto:hieutran4525@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hi%E1%BA%BFu-tr%E1%BA%A7n-ba960634b/)
