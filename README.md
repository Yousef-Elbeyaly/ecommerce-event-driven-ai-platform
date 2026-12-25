# E-commerce Marketing Automation & AI Platform

## Overview
An event-driven data and AI platform for e-commerce. It will replay customer behaviour as live traffic, detect abandoned carts, build customer preference profiles, generate daily RFM campaign segments and prepare the foundation for a governed AI layer.

> **Status:** Proposed, ready for review. This README describes the planned design.

## Project Team Members
| # | Team Members | Role |
| :---: | :---: | :---: |
| 1 | Yousef Amir Elbeyaly | Owner |
| 2 | Ahmed Mohamed Fathy | Contributor |
| 3 | Hasnaa Ahmed | Contributor |
| 4 | Hazem Saeed | Contributor |


## Problem Statement

Many data and AI portfolio projects rely on static, pre-cleaned CSV files and isolated notebooks. This project instead aims to build an end-to-end, production-style pipeline that processes behaviour as a stream of events.

## Dataset & Simulation

We use the **Retailrocket E-commerce Dataset**, 4.5 months of activity from a real website (`events.csv`, `item_properties.csv`, `category_tree.csv`).

| Measure | Count |
| :--- | ---: |
| Total interaction events | 2,756,101 |
| Views | 2,664,312 |
| Add-to-carts | 69,332 |
| Transactions | 22,457 |
| Unique visitors | 1,407,580 |
| Item-property snapshot rows (weekly) | 20,275,902 |
| Distinct items | 417,053 |

A containerized Python Producer replays events into Apache Kafka in timestamp order to simulate storefront traffic.

**Known challenges:** the data is anonymized/hashed, and `events.csv` has no price column. The Monetary (M) score in RFM therefore needs a proxy or snapshot-derived approach.

## Architecture

### Phase 1: Data Engineering & Analytics Core (current scope)

<img width="8192" height="1109" alt="Untitled diagram-2026-12-25-193235" src="https://github.com/user-attachments/assets/9c209263-4595-45d0-86c2-e97d3d0debb3" /><br/>

> A cart is flagged as abandoned when an add-to-cart event has no subsequent transaction within a configurable time window.

### Phase 2: AI, RAG & Governance (future extension)

- **Guardrails:** PII masking/sanitization and prompt-injection filtering before any LLM call.
- **Model routing:** a router sends complex customer-service requests to GPT-4o and simple ones to a local model.
- **AI customer service & RAG:** an AI agent that retrieves product and context data from Qdrant.
- **Deterministic controls:** a separate engine for pricing, offers and eligibility checks.
- **Human oversight:** Human-in-the-Loop approval before outbound SMS campaigns.
- **Observability:** Langfuse for tracing, evaluations, cost monitoring and audit logs.

## Team Structure

| Track | Responsibilities | Phase 1 deliverables |
| :--- | :--- | :--- |
| **Team Lead & Architect** | System design, Docker Compose, GitHub governance, cross-squad coordination | Architecture diagrams, repo setup, Compose stack, integration checkpoints |
| **Data Engineering** | Kafka, Producer, Sink, PostgreSQL CDP schema, Cart Detector, scheduler | Streaming ingestion, CDP tables, cart alerts, scheduled DAGs |
| **Data Analytics** | EDA, data quality, RFM scoring and Monetary proxy, cart time window | Data quality report, RFM rules, KPIs, dashboard |
| **AI Engineering** | Preference classification model, Phase 2 planning | Model, populated Preferences DB, Phase 2 technical spec |

## Phase 1 Deliverables

- [ ] One-command Docker Compose stack: Kafka, PostgreSQL, Producer, Consumers, Scheduler
- [ ] Real-time event replay with structured abandoned-cart alert records
- [ ] Daily RFM segments and a populated Customer Preferences DB
- [ ] Dashboard showing segments, abandoned carts and campaign candidates
- [ ] Repository README, schema documentation and a peer-reviewed codebase

## Tech Stack

- **Streaming:** Apache Kafka, Python Producer/Consumers
- **Storage:** PostgreSQL
- **Orchestration:** Docker Compose, Apache Airflow or Cron
- **Analytics & modeling:** Python, Pandas, scikit-learn
- **Phase 2:** Qdrant, Langfuse, LLM model router

## Getting Started

> These are the intended setup steps. They will work once the Compose stack is in the repository.

**Prerequisites:** Git, Docker Engine with Docker Compose, Python 3.10+

1. Clone the repository:

   ```bash
   git clone https://github.com/Yousef-Elbeyaly/ecommerce-event-driven-ai-platform ecommerce-ai-platform
   cd ecommerce-ai-platform
   ```

2. Download the Retailrocket dataset from Kaggle and put the CSV files in `data/`. Do not commit them.
3. Start the stack:

   ```bash
   docker compose up -d
   ```

4. Check the services:

   ```bash
   docker compose ps
   ```

| Service | Planned address |
| :--- | :--- |
| Kafka broker | `localhost:9092` |
| PostgreSQL | `localhost:5432` |
| Airflow web UI (if Airflow is chosen) | `localhost:8080` |

## Contributing

- `main` is protected.
- Work on a feature branch and open a Pull Request.
- Every Pull Request needs peer review before merging.
- Agree database schemas and Kafka event contracts first, so squads can work in parallel.
