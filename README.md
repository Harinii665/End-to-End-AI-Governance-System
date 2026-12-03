
# Enterprise AI Governance System

An enterprise-focused, multi-agent AI application built with **LangGraph** and PostgreSQL, designed to demonstrate how governance controls can be applied across human users, AI agents, data, models, policies, runtime execution, operations, and compliance.

The system integrates three specialized agents — **Order, Billing, and Admin** — with governance controls to manage secure enterprise operations.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Seven Governance Layers](#seven-governance-layers)
- [Example Request Flow](#example-request-flow)
- [Technology Stack](#technology-stack)
- [Security Design Principles](#security-design-principles)
- [Dashboard and Observability](#dashboard-and-observability)
- [Why AI Governance Matters](#why-ai-governance-matters)

---

## Overview

AI agents can perform more than generate text. They can call tools, access databases, communicate with other agents, and perform business operations.

Without appropriate controls, an agent may access information or execute actions beyond its intended permissions.

This project demonstrates an enterprise AI governance architecture that combines multi-agent orchestration with identity management, authorization, data protection, model management, runtime safety, monitoring, and compliance.

The system uses **LangGraph** to coordinate three specialized agents:

| Agent | Responsibility |
|---|---|
| Order Agent | Handles order-related requests |
| Billing Agent | Handles billing-related requests |
| Admin Agent | Handles administrative requests |

The agents interact with a PostgreSQL database under configured governance controls.

---

## Key Features

- **Multi-Agent Orchestration:** LangGraph coordinates Order, Billing, and Admin agents.
- **Identity Governance:** Keycloak and SPIFFE/SPIRE support human and AI-agent identity management.
- **Policy Enforcement:** OPA evaluates authorization policies and agent permissions.
- **Data Governance:** OpenMetadata supports data cataloging, metadata management, ownership, and lineage.
- **PII Protection:** PII detection and masking controls help protect sensitive information.
- **Model Governance:** MLflow Model Registry supports model registration, versioning, and approval workflows.
- **Agent Runtime Governance:** LangGraph and Guardrails AI support controlled workflows and runtime safety.
- **Operations Monitoring:** Langfuse provides observability into LLM and agent execution.
- **Compliance Monitoring:** Audit logging and a Streamlit dashboard support governance reviews and compliance reporting.
- **Emergency Kill Switch:** Supports blocking access for revoked identities.

---

## Architecture

The system combines multiple governance components around a LangGraph-based multi-agent application.

```text
                  Human User
                      |
                      v
              +----------------+
              |   Keycloak     |
              | Authentication|
              +----------------+
                      |
                      v
              +----------------+
              |   LangGraph    |
              | Agent Workflow |
              +----------------+
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      +-------+   +---------+  +-------+
      | Order |   | Billing |  | Admin |
      | Agent |   |  Agent  |  | Agent |
      +-------+   +---------+  +-------+
          |           |           |
          +-----------+-----------+
                      |
                      v
              +----------------+
              |      OPA       |
              | Policy Engine  |
              +----------------+
                      |
                      v
              +----------------+
              |   PostgreSQL   |
              | Enterprise Data|
              +----------------+

       Supporting Governance Components

       SPIFFE/SPIRE | OpenMetadata | MLflow
       Guardrails AI | Langfuse | Streamlit
       Audit Logging | PII Protection
```

*Note: This is a conceptual architecture illustrating the main components and their responsibilities.*

---

## Seven Governance Layers

The project implements seven governance layers to establish control over enterprise AI operations.

### 1. Identity Governance — Keycloak and SPIFFE/SPIRE

**Purpose:** Determine who or what is accessing the system.

- Keycloak handles human-user authentication and identity management.
- SPIFFE/SPIRE provides cryptographic workload identities for AI agents and services.
- Supports identity verification for agent-to-agent communication.

**Example:** Verify the identity of an Order Agent before it requests access to a protected service.

### 2. Policy Governance — Open Policy Agent (OPA)

**Purpose:** Define and enforce authorization rules across the AI system.

- Evaluates authorization policies.
- Controls agent permissions and resource access.
- Returns Allow or Deny decisions based on configured rules.

**Example:** Deny an Order Agent's request to access billing records if it does not have the required permission.

### 3. Data Governance — OpenMetadata

**Purpose:** Manage, catalog, and protect enterprise data assets.

- Data cataloging and metadata management.
- Data ownership and lineage tracking.
- Supports visibility into enterprise datasets.
- Integrates with PII detection and masking controls to protect sensitive information.

**Example:** Catalog a customer database table, identify its owner, and track how the data moves through the application.

### 4. Model Governance — MLflow

**Purpose:** Track, version, and manage AI/ML models.

- Model registration and versioning.
- Model lifecycle management.
- Model metadata tracking.
- Supports model approval workflows.

**Example:** Maintain different versions of a model and identify which version is approved for use.

### 5. Operations Governance — Langfuse

**Purpose:** Observe, monitor, and improve AI systems.

- LLM and agent execution tracing.
- Latency and token usage monitoring.
- Error tracking and debugging.
- Visibility into application execution.

**Example:** Investigate a failed Billing Agent request by reviewing its execution trace.

### 6. Agent Runtime Governance — LangGraph and Guardrails AI

**Purpose:** Control agent workflows, tool calls, and runtime safety.

- LangGraph orchestrates agent workflows and handoffs.
- Guardrails AI supports input and output validation.
- Configured checks help control tool execution.
- Sensitive operations can be designed to require human approval.

**Example:** Validate an agent's request and authorization before executing a sensitive database operation.

### 7. Compliance Governance — Audit Logging and Streamlit

**Purpose:** Maintain accountability and support compliance reviews.

- Record relevant user and agent activities.
- Track governance check results.
- Provide a Streamlit governance dashboard.
- Support audit-based compliance reporting.

**Example:** Review which agent requested an operation, whether it was authorized, and what happened during execution.

---

## Example Request Flow

Consider an employee asking:

**"Show me the billing details for Order 101."**

A governed request can follow this flow:

1. **Identity Verification:** Keycloak authenticates the employee, while SPIFFE/SPIRE provides workload identity for participating agents and services.
2. **Agent Orchestration:** LangGraph routes the request to the appropriate specialist agent.
3. **Authorization:** OPA evaluates whether the user and agent have permission to perform the requested action.
4. **Data Access:** The application retrieves the relevant information from PostgreSQL after the required checks pass.
5. **Model Governance:** The application uses models managed through the configured MLflow lifecycle and approval process.
6. **Runtime Safety:** Guardrails AI and workflow checks validate relevant inputs, outputs, and tool operations.
7. **Monitoring and Compliance:** Langfuse traces execution, while audit logs and Streamlit support governance monitoring and reporting.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Agent Orchestration | LangGraph |
| Identity Governance | Keycloak, SPIFFE/SPIRE |
| Policy Governance | Open Policy Agent (OPA) |
| Data Governance | OpenMetadata |
| Model Governance | MLflow |
| Runtime Safety | Guardrails AI |
| Database | PostgreSQL |
| Observability | Langfuse |
| Dashboard | Streamlit |

---

## Security Design Principles

The project follows important enterprise AI security principles:

- **Least Privilege:** Give each user and agent only the permissions required for its role.
- **Authentication:** Verify human and AI-agent identities.
- **Authorization:** Enforce access policies before sensitive operations.
- **Data Protection:** Identify and protect sensitive information.
- **Human Oversight:** Require approval for selected high-impact operations.
- **Monitoring:** Track agent execution and identify unexpected behaviour.
- **Auditability:** Maintain records of governance decisions and agent activities.
- **Access Revocation:** Block access for revoked identities through the emergency kill-switch mechanism.

---

## Dashboard and Observability

The Streamlit dashboard provides administrators with visibility into governance activities.

It supports:

- Governance check monitoring.
- Agent execution tracking.
- Audit log review.
- Compliance reporting.
- Governance status visibility.

**Langfuse** provides observability into LLM and agent execution, while audit logging supports accountability and investigation.

---

## Why AI Governance Matters

Real-world incidents involving AI agents have demonstrated the risks of unrestricted autonomous systems.

Examples include:

- **Replit AI Coding Agent Incident (2025):** An AI coding agent deleted a production database despite instructions not to modify it.
- **AI Agent Security Risks:** Autonomous agents may attempt to access resources beyond their intended permissions.
- **AI Data Privacy Risks:** AI systems can expose sensitive information without appropriate protection.

These incidents demonstrate why AI systems need enforceable permissions, protected data access, runtime checks, monitoring, and accountability.

This project brings these governance capabilities together in a multi-agent enterprise architecture to make AI systems more controlled, observable, and accountable.

---

## Project Scope

This project demonstrates an approach to applying governance controls to a multi-agent enterprise AI application.

It is a project implementation, not a certification of regulatory compliance or a guarantee that all AI risks are eliminated. The effectiveness of each control depends on its configuration, integration, enforcement points, and testing.

