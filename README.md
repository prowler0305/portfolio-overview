# 🚀 Backend Systems & Platform Engineering Portfolio

This repository is part of a broader hands-on portfolio focused on building **production-grade backend systems, event-driven architectures, and platform engineering tooling**.

As a **Senior/Principal Backend Engineer (~14 years experience)**, this work is intentionally designed to demonstrate not just coding ability, but **system design, reliability, observability, and operational thinking**—the areas that matter most in real-world distributed systems.

---

## 🎯 Portfolio Goals

This portfolio focuses on strengthening and demonstrating:

- Event-driven system design (Kafka)
- Distributed system reliability patterns
- Observability (structured logging, metrics)
- Containerization and local infrastructure (Docker, WSL2)
- Infrastructure as Code (Terraform)
- Platform engineering principles (repeatable environments, developer enablement)

All projects are built to simulate **real production concerns**, not just “toy examples.”

---

## 🧩 Core Projects

### 📦 Event-Driven Order Processing System  
🔗 https://github.com/prowler0305/event_driven_processing_system

A production-style **event-driven microservice system** built with Kafka that models a realistic order processing pipeline.

#### Key Features

- **End-to-end event flow**
  - Flask API → Kafka → Consumer → Processing Service

- **Reliability Patterns**
  - Idempotency via `event_id`
  - Retry handling (retryable vs non-retryable errors)
  - Dead Letter Queue (DLQ) for failure isolation

- **Observability**
  - Structured JSON logging
  - Context-rich logs (event_id, order_id, partition, offset, retry_count)
  - Colorized logs for local debugging

- **Clean Architecture**
  - Separation of concerns (consumer, service, validation, retry logic)
  - Explicit error classification model
  - Validator pattern for event schema enforcement

- **Production Thinking**
  - Designed for extensibility (metrics, backoff strategies, external dependencies)
  - Failure scenarios explicitly modeled and tested

#### Why This Matters

This project demonstrates how to design systems that are:
- **Resilient to failure**
- **Observable in production**
- **Maintainable at scale**

---

### ⚙️ Platform Engineering Lab  
🔗 https://github.com/prowler0305/platform-engineering-lab

A hands-on lab focused on **developer platform design and infrastructure patterns**, inspired by real-world CI/CD and Kubernetes platform work.

#### Key Areas

- **Containerized environments**
  - Multi-service Docker setups
  - Shared build contexts and image strategies

- **Developer Experience**
  - Simplified local environments for complex systems
  - Repeatable infrastructure patterns

- **Platform Thinking**
  - Designing systems that abstract complexity from developers
  - Emphasis on consistency and reusability

#### Why This Matters

This reflects real-world platform engineering work:
- Reducing developer friction
- Standardizing deployments
- Enabling teams to ship faster without deep infra knowledge

---

### 🌍 Terraform & Helm Learning Lab

A growing set of work focused on **Infrastructure as Code and Kubernetes packaging**.

#### Focus Areas

- **Terraform**
  - Managing container infrastructure declaratively
  - Working with Docker provider resources (images, containers, networks)
  - State management and debugging (real-world failure scenarios)

- **Helm (in progress)**
  - Packaging Kubernetes applications
  - Moving toward reproducible deployments

#### Why This Matters

Bridges the gap between:
- Application development  
- Infrastructure ownership  

This is critical for **modern backend and platform roles**.

---

## 🧠 Engineering Principles Demonstrated

Across all projects, the focus is on:

### 1. Designing for Failure
- Retries with classification
- DLQs instead of silent failures
- Explicit error handling paths

### 2. Observability First
- Structured logs over plain text
- Context propagation across services
- Debuggability as a first-class concern

### 3. Clean, Maintainable Architecture
- Separation of concerns
- Avoiding tightly coupled logic
- Clear ownership of responsibilities

### 4. Production-Oriented Thinking
- Systems built as if they will run in production
- Not just “it works,” but **“it’s operable”**

---

## 🛠️ Tech Stack

- **Languages:** Python (primary)
- **Frameworks:** Flask
- **Messaging:** Apache Kafka
- **Containerization:** Docker (WSL2 environment)
- **Infrastructure as Code:** Terraform
- **Orchestration (learning):** Helm / Kubernetes concepts
- **Testing & Validation:** Pytest, schema validation patterns
- **Observability:** Structured logging (JSON), contextual logging

---

## 📈 What’s Next

This portfolio is actively evolving toward:

- Metrics & monitoring (Prometheus-style patterns)
- Distributed tracing concepts
- External dependency simulation (DBs, APIs)
- Kubernetes-native deployments (Helm charts)
- CI/CD pipeline integration

---

## 💬 Final Note

This portfolio is intentionally built to reflect **real-world engineering challenges**:

- Handling failure in distributed systems  
- Making systems observable and debuggable  
- Designing for long-term maintainability  

If you're evaluating this work, I’m happy to walk through:
- Design decisions
- Trade-offs made
- How this would evolve in a real production environment
