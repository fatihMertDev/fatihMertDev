# Fatih Mert Akyüz

Software Engineer — backend & data engineering.

I build backend services and data pipelines — mostly in Python, with hands-on work in Java/Spring Boot and C#/.NET. Computer Engineering graduate of Ege University. Most of the work I care about is in the projects below.

## Featured Projects

### Educational mobile app *(in development)*

An educational mobile app for primary-school children, built as a React Native app with an embedded Unity layer. React Native handles navigation, auth, progress, and parent-facing reporting; Unity renders the interactive learning games. I work across both sides.

- **Architecture & bridge.** The React Native app (New Architecture / Fabric) hosts Unity as a library (UaaL) through the `@azesmway/react-native-unity` bridge. The two runtimes communicate over a small JSON envelope — `{ type, ts, payload }`: React Native sends game configuration and lifecycle messages into Unity, and Unity sends structured gameplay events and reports back. A clean boundary keeps every account, progress, and Firebase write on the React Native side; Unity stays focused on gameplay and telemetry.

- **Unity game layer.** A reusable mini-game framework plus the games built on it — six games spanning 40+ learning modes (counting, addition/subtraction, matching, direction, and Turkish reading/writing), aligned to the national first-grade curriculum. A shared core (bridge, analytics, adaptive difficulty, session tracking) is reused by every game, so each one plugs into the same config-in / report-out contract. Built in C# on Unity, with DOTween for animation and a coroutine-based game flow.

- **Tooling & workflow.** Developed with AI-assisted workflows using Claude (Claude Code). Architecture decisions, curriculum notes, and project memory are kept in Obsidian vaults.

### Caroloji — car wash booking platform

A startup team project where I owned full-stack work across the backend and admin dashboard.

- **Backend:** Spring Boot microservices with JWT authentication and role-based access control (Spring Security), exposing REST APIs for registration, login, token validation, password reset, and phone/email verification. Services communicate asynchronously over Apache Kafka, run on PostgreSQL, and are containerized with Docker Compose.
- **Admin dashboard:** React + Redux + PrimeReact to monitor authentication metrics, manage user roles, and configure system settings, with secure JWT handling through Axios interceptors.

## Tech Stack

| Area | Tools |
|------|-------|
| Languages | Python, C#, Java, JavaScript / TypeScript, SQL |
| Backend | Spring Boot, .NET Core, Entity Framework, FastAPI / REST APIs |
| Data & Messaging | Apache Kafka, Apache Spark, Apache Airflow, RabbitMQ, Celery |
| Databases | PostgreSQL, MongoDB, Elasticsearch, SQL Server |
| Cloud & Infra | Google Cloud Platform, Cloud Composer, Docker, Kubernetes |
| Mobile & Frontend | React Native, Unity, React, Redux |

## Contact

- LinkedIn: [linkedin.com/in/fatihmertakyuz](https://linkedin.com/in/fatihmertakyuz)
- Email: fatihhmertakyuz@gmail.com
