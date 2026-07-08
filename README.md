# RiverGuard AI Platform — 长江重点岸段崩岸监测预警智能体

[![Java](https://img.shields.io/badge/Java-21-blue)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.7-brightgreen)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-Proprietary-red)](LICENSE)

**RiverGuard AI Platform** is an intelligent monitoring and early warning system for bank collapse along critical sections of the Yangtze River. It integrates multi-source remote sensing data, real-time sensor networks, and AI-driven risk prediction models to provide government-grade decision support for riverbank disaster prevention.

**长江重点岸段崩岸监测预警智能体（RiverGuard AI Platform）** 是针对长江重点岸段崩岸灾害的智能监测预警系统。系统融合多源遥感数据、实时传感器网络和 AI 风险预测模型，为河岸防灾减灾提供政务级决策支持。

---

## Architecture Overview — 总体架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│        riverguard-ai-web (React 19 + Ant Design 5)          │
├─────────────────────────────────────────────────────────────┤
│                    Service Layer                             │
│      riverguard-ai-server (Spring Boot 4 + JDK 21)          │
├─────────────────────────────────────────────────────────────┤
│                    Data Layer                                │
│             PostgreSQL 16 + GeoServer + TSDB                │
└─────────────────────────────────────────────────────────────┘
```

## Repository Structure — 仓库结构

| Repository | Description | Tech Stack |
|------------|-------------|------------|
| [riverguard-ai-server](../riverguard-ai-server) | Backend service — REST API, security, business logic | Java 21, Spring Boot 4, MyBatis-Plus, PostgreSQL |
| [riverguard-ai-web](../riverguard-ai-web) | Frontend application — user interface, visualization | React 19, Ant Design 5, Zustand, Vite |
| **riverguard-ai-platform** (this repo) | Documentation, deployment, architecture diagrams | Markdown, Docker Compose, Diagrams |

## Quick Start — 快速开始

### Prerequisites — 前置条件

- JDK 21+
- Node.js 20+
- PostgreSQL 16+
- Maven 3.9+

### 1. Database Setup — 数据库初始化

```bash
# Create database
createdb riverguard

# Execute DDL
psql -d riverguard -f ../riverguard-ai-server/docs/sql/V1__init.sql
```

### 2. Backend — 后端

```bash
cd ../riverguard-ai-server

# Copy example config (edit credentials as needed)
cp riverguard-server/src/main/resources/application.example.yml riverguard-server/src/main/resources/application.yml
cp riverguard-server/src/main/resources/application-dev.example.yml riverguard-server/src/main/resources/application-dev.yml

# Build and start
mvn clean package -DskipTests
mvn spring-boot:run -pl riverguard-server
```

### 3. Frontend — 前端

```bash
cd ../riverguard-ai-web

# Install dependencies
npm install

# Start dev server (proxy to localhost:8080)
npm run dev
```

Access the application at `http://localhost:3000`.

---

## Features — 功能特性

- **Three-tier RBAC** — SUPER_ADMIN / ADMIN / USER role management with configurable permission scopes
- **Government-grade security** — BCrypt password hashing, JWT with blacklisted jti, audit logging
- **Glassmorphism UI** — Modern frosted glass design with professional color palette
- **Microservice-ready architecture** — Domain-based modular monolith, easy to split
- **Multi-source data integration** — Satellite imagery, IoT sensors, hydrological station data

## Security & Compliance — 安全与合规

The system is designed to meet **Class 3 Information Security Protection** (等保 2.0 三级) requirements for government information systems:

- Transport encryption (HTTPS/TLS)
- Role-based access control (RBAC)
- Audit trail logging
- Password policy enforcement
- Session management with JWT blacklisting

---

## Development — 开发指南

See individual repository READMEs for detailed development instructions:

- [Backend Development Guide](../riverguard-ai-server/README.md)
- [Frontend Development Guide](../riverguard-ai-web/README.md)
- [Design Specification](docs/superpowers/specs/2026-07-07-riverguard-v1-design.md)

## License — 许可证

Proprietary. All rights reserved.

---

**RiverGuard AI Platform** — Safeguarding the Yangtze River with Intelligent Monitoring.
**长江重点岸段崩岸监测预警智能体** — 以智能监测守护长江安澜。
