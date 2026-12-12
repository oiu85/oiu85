# Abdullah Alatrash

**Senior Software Engineer · Software Architecture & Technical Leadership**

I design and lead software delivery across mobile clients, web applications, and backend services. I turn requirements into workflows, API contracts, and data models, then carry the work through testing, deployment, and production support.

**[Portfolio](https://abdullah-alatrash.vercel.app/)** · [LinkedIn](https://www.linkedin.com/in/abdullah-alatrash-6b91653b5) · [Email](mailto:abdullahalatrash.dev@gmail.com)

## Engineering focus

- **Product architecture.** I design systems for people with different roles, with clear boundaries between client apps, back-office workflows, APIs, and data access. I use database transactions for operations that must succeed or fail together and put authorization checks where the data is accessed.
- **Real-time and mobile reliability.** I define which component owns the state, how clients recover after a disconnect, and what remains usable offline. I profile rendering, memory, and network behavior on devices people actually use.
- **Technical leadership and delivery.** I lead design and code reviews, mentor engineers, and turn architecture decisions into testable delivery criteria. I use shared modules, automated checks, and repeatable release workflows to keep changes manageable.

I start with the business rules and choose the simplest design that preserves them. I add a queue, cache, or service boundary when it has a clear operational purpose. I treat data integrity, recovery paths, and the ability to change the system as part of the design.

## Selected engineering work

### Real-time coordination · Tonight TV

Synchronizes playback across browsers with different clocks and network conditions. PostgreSQL owns versioned playback state, clients compensate for clock skew, and database policies restrict real-time room access to members. Database tests cover concurrent playback updates and room access. [Source code](https://github.com/oiu85/tonight_tv)

### Inventory and dispatch · Warehouse operations

Coordinates warehouse stock, driver allocations, and stock orders across a Laravel API and a React dashboard. Order updates use transactions and row locks to protect stock records when operations overlap. Status events notify downstream clients of changes. [API](https://github.com/oiu85/invinetory-peoject-) · [Dashboard](https://github.com/oiu85/invintory-mangment-web-dashboard)

### Applied AI · Imagenz

Manages asynchronous image generation through job creation, provider polling, and result storage. Provider and storage adapters keep external integrations separate from job orchestration. [Backend source](https://github.com/oiu85/imagenz_backend)

### Cross-platform media · Seraj Aldeen

A Flutter app with audio, video, and book libraries. Feature modules separate search, playback, and library workflows. Platform-specific storage and permissions handle differences in downloading on Android and iOS. [Source code](https://github.com/oiu85/Seraj-Aldeen-Islamic-flutter-app)

## Technical practice

- **Mobile and native** · Flutter and Dart for cross-platform delivery. Kotlin and Jetpack Compose for Android integrations, with local persistence, rendering diagnostics, and app-store releases.
- **Web and APIs** · TypeScript, React, and Next.js for product interfaces and operational dashboards. NestJS and Node.js, Laravel, and Python with FastAPI for APIs and background processing.
- **Data and real-time systems** · PostgreSQL, Prisma, Supabase, and Redis. Schema migrations, row-level policies, WebSockets, MQTT, and queued work.
- **Applied AI** · Language model integration, retrieval, and speech-to-text.
- **Quality and delivery** · Unit and integration tests, Docker, GitHub Actions, and release automation.

## Recognition and education

- **Ranked #2 in Syria by total GitHub contributions** in the independent Top GitHub Users snapshot of **November 6, 2026**, with 6,424 contributions recorded. [Leaderboard snapshot](https://github.com/gayanvoice/top-github-users/blob/e244758893441055aaf8d2ae694688741d91deba/markdown/total_contributions/syria.md)
- **B.Sc. in Computer Science**, Ebla Private University, 2025.
