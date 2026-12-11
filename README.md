# AI Business Assistant

An enterprise-grade agent service built with Java, Spring Boot, and Spring AI.

## Purpose

AI Business Assistant is a backend service that answers business questions,
retrieves knowledge, produces reports, and helps troubleshoot operational issues
by combining LLM-driven agents with controlled access to enterprise data.

The long-term design covers four business capabilities: Business Agent,
Knowledge Assistant, Report Studio, and Log Intelligence. See
[`docs/product-charter.md`](docs/product-charter.md) and
[`docs/system-architecture.md`](docs/system-architecture.md).

## 项目目标

AI Business Assistant 是一个企业级 Agent 服务：通过 LLM 驱动的智能体与受控的企业数据访问，
回答业务问题、检索知识、生成报表并辅助排查运维问题。

长期设计包含四项业务能力：Business Agent、Knowledge Assistant、Report Studio 和
Log Intelligence。详见
[`docs/product-charter.md`](docs/product-charter.md) 与
[`docs/system-architecture.md`](docs/system-architecture.md)。

## Current Engineering Status

Day 5 milestone: a minimal, runnable Maven multi-module skeleton.

- Maven multi-module build with centralized version management.
- One runnable Spring Boot application module: `apps/ai-business-assistant-app`.
- One initialization-level health endpoint: `GET /api/v1/health`.
- Automated tests for application startup and the health endpoint.
- No business modules, Agent workflow, RAG pipeline, authentication, database,
  or frontend yet.

## 当前工程状态

Day 5 里程碑：最小可运行的 Maven 多模块工程骨架。

- Maven 多模块构建，版本集中管理。
- 一个可运行的 Spring Boot 应用模块：`apps/ai-business-assistant-app`。
- 一个初始化级别的健康检查接口：`GET /api/v1/health`。
- 覆盖应用启动与接口响应的自动化测试。
- 尚未包含业务模块、Agent 工作流、RAG 流程、认证系统、数据库集成和前端。

## Technology Baseline

- Java 21
- Spring Boot 4.1.2
- Spring AI 2.0.2 (BOM imported for version alignment; no Spring AI module in use yet)
- Maven multi-module build with Maven Wrapper
- JUnit 5 / Spring Boot Test

## 技术基线

- Java 21
- Spring Boot 4.1.2
- Spring AI 2.0.2（当前仅导入 BOM 做版本对齐，尚未使用任何 Spring AI 模块）
- Maven 多模块构建，附带 Maven Wrapper
- JUnit 5 / Spring Boot Test

## Prerequisites

- JDK 21 (`JAVA_HOME` must point to it)
- No API keys or external services required

## 环境要求

- JDK 21（`JAVA_HOME` 需指向 JDK 21）
- 无需任何 API Key 或外部服务

## Build

```bash
# Linux / macOS
./mvnw verify

# Windows (PowerShell)
.\mvnw.cmd verify
```

## 构建

```bash
# Linux / macOS
./mvnw verify

# Windows (PowerShell)
.\mvnw.cmd verify
```

## Test

```bash
# Linux / macOS
./mvnw test

# Windows (PowerShell)
.\mvnw.cmd test
```

## 测试

```bash
# Linux / macOS
./mvnw test

# Windows (PowerShell)
.\mvnw.cmd test
```

## Run

```bash
# Linux / macOS
./mvnw spring-boot:run -pl apps/ai-business-assistant-app

# Windows (PowerShell)
.\mvnw.cmd spring-boot:run -pl apps/ai-business-assistant-app
```

The application starts on `http://localhost:8080`.

## 启动

```bash
# Linux / macOS
./mvnw spring-boot:run -pl apps/ai-business-assistant-app

# Windows (PowerShell)
.\mvnw.cmd spring-boot:run -pl apps/ai-business-assistant-app
```

应用默认监听 `http://localhost:8080`。

## Health Endpoint

```bash
curl http://localhost:8080/api/v1/health
```

Response:

```json
{ "status": "UP", "application": "ai-business-assistant" }
```

This endpoint is an initialization check, not the final business API.

## 健康检查接口

```bash
curl http://localhost:8080/api/v1/health
```

响应：

```json
{ "status": "UP", "application": "ai-business-assistant" }
```

该接口仅用于验证工程初始化，不是最终业务 API。

## Current Limitations and Next Milestones

Limitations:

- Only the application skeleton exists; no business capability is implemented.
- No AI model provider is integrated; no API key is required or used.
- No database, cache, message broker, search engine, or container orchestration.

Next milestones:

1. Confirm the exact Spring Boot 4.1.x / Spring AI 2.0.x patch versions against
   official sources and record them in `docs/technology-stack.md`.
2. Select and integrate the first model provider behind an application-level
   integration boundary.
3. Build the first end-to-end vertical slice with the controlled Agent Runtime
   (tool registry, argument validation, authorization).

## 当前限制与后续里程碑

限制：

- 目前只有工程骨架，未实现任何业务能力。
- 未接入 AI 模型供应商，不使用也不要求 API Key。
- 未引入数据库、缓存、消息中间件、检索引擎和容器编排。

后续里程碑：

1. 通过官方来源确认 Spring Boot 4.1.x / Spring AI 2.0.x 的确切补丁版本，
   并记录到 `docs/technology-stack.md`。
2. 在应用级集成边界之后选择并接入首个模型供应商。
3. 基于受控的 Agent Runtime（工具注册、参数校验、权限控制）实现首个端到端业务切片。
