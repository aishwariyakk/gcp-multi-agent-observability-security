# Observe and Secure a Multi-Agent System on Google Cloud

> **Production-grade observability, cross-runtime discovery, unified topology mapping, and least-privilege security governance for enterprise AI agent fleets.**

[![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)](https://cloud.google.com/)
[![Vertex AI Agent Runtime](https://img.shields.io/badge/Vertex_AI-Agent_Runtime-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)](https://cloud.google.com/vertex-ai)
[![Cloud Run](https://img.shields.io/badge/Cloud_Run-Serverless-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/run)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Instrumentation-F5A800?style=for-the-badge&logo=opentelemetry&logoColor=black)](https://opentelemetry.io/)
[![A2A Protocol](https://img.shields.io/badge/Protocol-Agent2Agent_(A2A)-0F9D58?style=for-the-badge)](https://a2a-protocol.org/)
[![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-181717?style=for-the-badge&logo=github&logoColor=white)](https://modelcontextprotocol.io/)
[![SCC AI Protection](https://img.shields.io/badge/Security-SCC_AI_Protection-EA4335?style=for-the-badge&logo=google-cloud&logoColor=white)](https://cloud.google.com/security-command-center)

---

## Executive Overview

Enterprise multi-agent architectures rarely run on a single compute substrate. In this reference implementation, a heterogeneous specialist fleet spans **Vertex AI Agent Runtime** (`github_agent`), **Google Cloud Run** (`salesforce-agent`), and an external **GitHub Model Context Protocol (MCP) Server** (`github-mcp`), collaborating over the **Agent2Agent (A2A)** protocol and **Google Agent Development Kit (ADK)**. While each agent can execute requests independently, operating the fleet in production requires end-to-end request visibility and continuous security posture governance across every runtime boundary.

This repository demonstrates how to instrument, discover, visualize, and harden a distributed multi-agent system on Google Cloud. By combining **OpenTelemetry GenAI tracing** with **App Hub** and **Agent Registry** inventory classification, the platform constructs a live **Agent Topology** dependency graph and powers **Security Command Center (SCC) AI Protection**—enabling security teams to detect over-privileged non-human identities, prove blast radius with **Policy Analyzer**, enforce least-privilege IAM, and monitor runtime threats.

> **Core Architectural Principle**
>
> *An agent's runtime determines its discovery and telemetry path: **Vertex AI Agent Runtime** workloads are cataloged and export traces automatically, whereas **Cloud Run** agents and **external MCP servers** require explicit Agent Registry registration and trace-writer IAM bindings. Crucially, both **Agent Topology** and **SCC AI Protection** share the exact same underlying foundation—**OpenTelemetry trace spans** (edges and activity) paired with **App Hub + Agent Registry** discovery (classified nodes and assets).*

![Two-stage operational workflow from deploying a multi-agent fleet across Agent Runtime, Cloud Run, and MCP to instrumenting and registering agents for Agent Topology and SCC AI Protection](docs/images/multi-agent-observability-security-overview.png)
*Figure 1: End-to-end operational lifecycle — instrumenting and registering a heterogeneous multi-agent fleet (Stage 1 & Stage 2) simultaneously unlocks unified observability in Agent Topology and security posture management in SCC AI Protection.*

---

## Architecture at a Glance

```mermaid
flowchart LR
    subgraph Fleet["Multi-Agent Fleet"]
        GH["github_agent<br/>(Vertex AI Agent Runtime)"]
        SF["salesforce-agent<br/>(Cloud Run · A2A)"]
        MCP["github-mcp<br/>(External GitHub MCP Server)"]
        GH -->|"JSON-RPC / HTTP"| MCP
    end

    subgraph Foundation["Shared Telemetry & Discovery Foundation"]
        TRACE["Cloud Trace & Telemetry OTLP API<br/>(OpenTelemetry GenAI Spans)"]
        INV["Agent Registry & App Hub<br/>(Classified Agent + MCP Inventory)"]
    end

    subgraph Governance["Observability & Security Plane"]
        TOPO["Agent Topology Graph<br/>(Cross-Runtime Nodes & Trace Edges)"]
        SCC["SCC AI Protection & Policy Analyzer<br/>(Posture, Least Privilege & Threat Detection)"]
    end

    GH -->|"Managed OTel"| TRACE
    SF -->|"roles/telemetry.tracesWriter"| TRACE
    GH -->|"Auto-Discovered"| INV
    SF -->|"A2A Card Registration"| INV
    MCP -->|"MCP Endpoint Registration"| INV

    TRACE -->|"Aggregated Edges"| TOPO
    TRACE -->|"Runtime Activity"| SCC
    INV -->|"Agent & MCP Nodes"| TOPO
    INV -->|"AI Asset Inventory"| SCC
```

![Dataflow architecture showing the Code Assist multi-agent fleet emitting OpenTelemetry traces to Cloud Trace and registering workloads in Agent Registry and App Hub to populate the Agent Topology graph and Security Command Center AI Protection](docs/images/agent-topology-and-scc-dataflow-architecture.png)
*Figure 2: Dual-input platform dataflow — OpenTelemetry spans exported to Cloud Trace generate call-graph edges (`call_llm`, `agent_run`, `execute_tool`), while Agent Registry and App Hub supply the classified agent and MCP server inventory consumed by both Agent Topology and SCC AI Protection.*

---

## Core Capabilities & Pillars

| Pillar | Platform Services | Architectural Outcome |
| :--- | :--- | :--- |
| **1. Distributed GenAI Tracing** | OpenTelemetry (`google-adk[otel-gcp]`), Telemetry OTLP API, Cloud Trace | Captures end-to-end waterfall spans (`invocation`, `agent_run`, `call_llm`, `execute_tool`) across ADK agents, A2A handoffs, and MCP tool invocations without logging sensitive prompt payloads in span attributes. |
| **2. Unified Cross-Runtime Discovery** | Agent Registry, App Hub, Discovery Engine Service Agent | Harmonizes automatic discovery for Agent Runtime Reasoning Engines (`functionalType: AGENT`) with declarative A2A Agent Card registration for Cloud Run services and JSON-RPC endpoint cataloging for external MCP servers. |
| **3. Multi-Runtime Agent Topology** | Agent Registry Topology, App Topology API, Trace Explorer | Renders heterogeneous agents and external MCP tool servers as a single interactive system graph, deriving live directional edges from aggregated OpenTelemetry traces. |
| **4. Least-Privilege Governance & Threat Detection** | SCC AI Protection, Cloud Asset Policy Analyzer, Agent Platform Threat Detection | Flags over-privileged agent service accounts (e.g., `roles/editor`), proves exact resource blast radius via Policy Analyzer, right-sizes workloads to narrow runtime roles, and detects container/runtime attacks in near real time. |

---

## Repository Map

| Path | Description |
| :--- | :--- |
| **[`ARCHITECTURE.md`](./ARCHITECTURE.md)** | **Complete Technical Deep Dive** — Full High-Level Design (HLD), runtime discovery/telemetry matrices, sequence diagrams, IAM reference tables, operational caveats, and the step-by-step reproduction runbook. |
| [`agents/github-agent/`](./agents/github-agent/) | ADK specialist agent deployed on **Vertex AI Agent Runtime**, integrating with the external GitHub MCP server via `McpToolset` and exposing an A2A interface. |
| [`agents/salesforce-agent/`](./agents/salesforce-agent/) | ADK specialist agent deployed on **Cloud Run** (`FastAPI` + `a2a-sdk`), serving a dynamic A2A Agent Card at `/a2a/app/.well-known/agent-card.json` and searching Salesforce Files via REST/SOSL. |
| [`docs/images/`](./docs/images/) | Architecture and dataflow diagrams illustrating the multi-agent observability and security pipeline. |

---

## Deep Dive & Implementation Guide

For complete architectural internals, sequence diagrams, least-privilege IAM matrices, and parameterized `gcloud` / `agents-cli` runbooks, proceed to **[`ARCHITECTURE.md`](./ARCHITECTURE.md)**.
