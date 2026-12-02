# Technical Architecture & Implementation Runbook

> **Complete High-Level Design (HLD), Cross-Runtime Telemetry & Discovery Internals, Security Governance Workflows, and Parameterized Runbook for Observing and Securing a Multi-Agent System on Google Cloud.**

---

## Table of Contents

1. [System Architecture & High-Level Design (HLD)](#1-system-architecture--high-level-design-hld)
   - [End-to-End Multi-Plane Architecture Diagram](#11-end-to-end-multi-plane-architecture-diagram)
   - [Runtime Discovery & Telemetry Matrix](#12-runtime-discovery--telemetry-matrix)
   - [Agent Codebase & Instrumentation Internals](#13-agent-codebase--instrumentation-internals)
2. [Core Architectural Workflows](#2-core-architectural-workflows)
   - [Workflow 1: Distributed Tracing & OpenTelemetry Span Hierarchy](#21-workflow-1--distributed-tracing--opentelemetry-span-hierarchy)
   - [Workflow 2: Cross-Runtime Discovery & Registration](#22-workflow-2--cross-runtime-discovery--registration)
   - [Workflow 3: Security Remediation & Least-Privilege Verification Loop](#23-workflow-3--security-remediation--least-privilege-verification-loop)
3. [Step-by-Step Implementation & Verification Runbook](#3-step-by-step-implementation--verification-runbook)
   - [Phase 1: Environment Setup & API Enablement](#phase-1-environment-setup--api-enablement)
   - [Phase 2: Distributed Tracing & Traffic Generation](#phase-2-distributed-tracing--traffic-generation)
   - [Phase 3: Confirming Auto-Discovery (Vertex AI Agent Runtime)](#phase-3-confirming-auto-discovery-vertex-ai-agent-runtime)
   - [Phase 4: Registering the Cloud Run Agent (`salesforce-agent`)](#phase-4-registering-the-cloud-run-agent-salesforce-agent)
   - [Phase 5: Registering the External GitHub MCP Server (`github-mcp`)](#phase-5-registering-the-external-github-mcp-server-github-mcp)
   - [Phase 6: Viewing the Unified Agent Topology Graph](#phase-6-viewing-the-unified-agent-topology-graph)
   - [Phases 7–9: Security Posture, Blast-Radius Proof & Least-Privilege Remediation](#phases-79-security-posture-blast-radius-proof--least-privilege-remediation)
   - [Phase 10 (Optional): Runtime Threat Detection](#phase-10-optional-runtime-threat-detection)
4. [IAM Least-Privilege Reference & Operational Notes](#4-iam-least-privilege-reference--operational-notes)
   - [IAM Least-Privilege Reference Matrix](#41-iam-least-privilege-reference-matrix)
   - [Production & Operational Notes](#42-production--operational-notes)

---

## 1. System Architecture & High-Level Design (HLD)

Modern enterprise AI architectures combine managed agent runtimes, serverless microservice runtimes, and external SaaS tool servers. Without a unified telemetry and discovery plane, operators face two critical blind spots:
1. **Observability Fragmentation:** Requests traverse multiple runtimes over the **Agent2Agent (A2A)** protocol and **Model Context Protocol (MCP)** without a unified dependency map.
2. **Shadow AI & Over-Privileged Workload Identities:** Serverless agents running on default or broadly scoped service accounts (such as `roles/editor`) silently accumulate excessive project-wide blast radius.

![Two-stage operational lifecycle from multi-agent fleet to Agent Topology and SCC AI Protection](docs/images/multi-agent-observability-security-overview.png)
*Figure 1: Converged architecture pattern — instrumenting OpenTelemetry exporters and registering non-automatic workloads feeds both the Observability plane (Agent Topology) and the Security plane (SCC AI Protection).*

### 1.1 End-to-End Multi-Plane Architecture Diagram

```mermaid
flowchart TB
    subgraph RuntimePlane["Agent & Tool Runtime Plane"]
        ROOT["Root Orchestrator / Client<br/>(A2A / ADK Caller)"]

        subgraph VertexRuntime["Vertex AI Agent Runtime (Reasoning Engine)"]
            GH["github_agent<br/>ADK + McpToolset + A2A<br/>Managed Telemetry Enabled"]
        end

        subgraph CloudRunRuntime["Google Cloud Run (Serverless Container)"]
            SF["salesforce-agent<br/>FastAPI + ADK + a2a-sdk<br/>Card: /a2a/app/.well-known/agent-card.json<br/>Identity: <SF_SA>"]
        end

        subgraph ExternalSaaS["External Tooling & SaaS"]
            MCP["github-mcp<br/>https://api.githubcopilot.com/mcp/<br/>Protocol: JSONRPC"]
            SFAPI["Salesforce Files API<br/>REST / SOSL (2LO OAuth)"]
        end

        ROOT -->|"A2A / ADK Query"| GH
        ROOT -->|"A2A JSON-RPC"| SF
        GH -->|"Streamable HTTP / JSON-RPC"| MCP
        SF -->|"HTTPS REST / SOSL"| SFAPI
    end

    subgraph ControlDiscovery["Control & Discovery Plane"]
        APPHUB["App Hub<br/>(apphub.googleapis.com)<br/>Workload Classification: AGENT"]
        AREG["Agent Registry<br/>(agentregistry.googleapis.com)<br/>Services, Agents & MCP Catalog"]
        DESA["Discovery Engine Service Agent<br/>(service-<PROJECT_NUMBER>@gcp-sa-discoveryengine...)"]
        CAI["Cloud Asset Inventory<br/>(cloudasset.googleapis.com)"]
    end

    subgraph ObservabilityPlane["Observability Plane"]
        OTLP["Cloud Telemetry OTLP API<br/>(telemetry.googleapis.com)"]
        TRACE["Cloud Trace<br/>(cloudtrace.googleapis.com)"]
        LOGMON["Cloud Logging & Monitoring<br/>(logging / monitoring / observability)"]
        APPTOPO["App Topology & Agent Topology<br/>(apptopology.googleapis.com)"]
    end

    subgraph SecurityPlane["Security Governance Plane"]
        SCC["Security Command Center (SCC)<br/>AI Protection Inventory & Posture"]
        PA["IAM Policy Analyzer<br/>(Blast-Radius Proof)"]
        IAMREC["IAM Recommender<br/>(90-Day Usage Right-Sizing)"]
        APS["Attack Path Simulation<br/>(Org-Level Toxic Combinations)"]
        APTD["Agent Platform Threat Detection<br/>(Runtime & Control-Plane Threats)"]
    end

    %% Discovery Flows
    GH -->|"Auto-Cataloged & Classified"| APPHUB
    GH -->|"Auto-Registered"| AREG
    DESA -->|"roles/run.invoker (Reads A2A Card)"| SF
    SF -->|"Manual Registration (a2a-agent-card)"| AREG
    MCP -->|"Manual Registration (no-spec / JSONRPC)"| AREG
    AREG <-->|"Synchronizes Inventory"| APPHUB

    %% Telemetry Flows
    GH -->|"Managed Reasoning Engine OTel"| OTLP
    SF -->|"OTLP Exporter (roles/telemetry.tracesWriter)"| OTLP
    OTLP --> TRACE
    GH --> LOGMON
    SF --> LOGMON

    %% Topology & Security Convergence
    TRACE -->|"Batch Span Aggregation (Edges)"| APPTOPO
    APPHUB -->|"Classified Nodes"| APPTOPO
    AREG -->|"Agent + MCP Nodes"| APPTOPO

    APPHUB -->|"AI Asset Inventory"| SCC
    AREG -->|"Registered Agents & MCP"| SCC
    TRACE -->|"Agent Activity Signals"| SCC
    CAI -->|"IAM & Resource Graph"| PA
    CAI -->|"Asset & Policy State"| SCC
    SCC --> APS
    SCC --> IAMREC
    VertexRuntime -->|"Runtime Container Telemetry"| APTD
    APTD -->|"Near-Real-Time Threat Findings"| SCC
```

### 1.2 Runtime Discovery & Telemetry Matrix

The compute runtime hosting each component dictates whether Google Cloud discovers and instruments it automatically or requires explicit configuration:

| Dimension | `github_agent` (Vertex AI Agent Runtime) | `salesforce-agent` (Google Cloud Run) | `github-mcp` (External MCP Server) |
| :--- | :--- | :--- | :--- |
| **Compute Substrate** | Vertex AI Reasoning Engine (`aiplatform.googleapis.com`) | Cloud Run Service (`run.googleapis.com`) | External Hosted Endpoint (`api.githubcopilot.com`) |
| **Auto-Discovery** | **Yes** — Automatically discovered and indexed upon Reasoning Engine deployment | **No** — Treated as a generic container workload until registered | **No** — External to Google Cloud; invisible until registered |
| **Registration Method** | Automatic platform ingestion into Agent Registry & App Hub | Manual service creation via `gcloud alpha agent-registry services create` (`--agent-spec-type=a2a-agent-card`) | Manual service creation via `gcloud alpha agent-registry services create` (`--mcp-server-spec-type=no-spec` or `tool-spec`) |
| **App Hub Classification** | Automatically classified with `functionalType.type = AGENT` | Projected into Agent Registry / App Hub inventory via `Service` resource | Cataloged as an `McpServer` asset once `apphub.googleapis.com` is enabled and service is registered |
| **Telemetry Export Path** | Managed built-in Agent Runtime telemetry (`_default_instrumentor_builder` + `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=true`) | In-process OpenTelemetry OTLP exporter (`get_gcp_exporters(enable_cloud_tracing=True)`) targeting `telemetry.googleapis.com` | Inferred from client-side `execute_tool` spans emitted by calling agents (`github_agent`) |
| **Required Workload / Platform IAM** | Reasoning Engine Service Agent (`service-<PROJECT_NUMBER>@gcp-sa-aiplatform-re...`) with `roles/aiplatform.user`, `roles/cloudtrace.agent`, `roles/logging.logWriter` | Workload SA (`<SF_SA>`) needs `roles/telemetry.tracesWriter`, `roles/aiplatform.user`, `roles/logging.logWriter`, `roles/cloudtrace.agent`; Discovery Engine SA needs `roles/run.invoker` | None on external server; caller authenticates with scoped credentials / connector |

![Dataflow from Code Assist fleet into Cloud Trace, Agent Registry, App Hub, Agent Topology, and SCC AI Protection](docs/images/agent-topology-and-scc-dataflow-architecture.png)
*Figure 2: Architectural separation between node discovery (Agent Registry + App Hub) and edge derivation (OpenTelemetry spans in Cloud Trace).*

### 1.3 Agent Codebase & Instrumentation Internals

Both specialist agents in [`agents/`](./agents/) are built with **Google ADK (`google-adk[gcp,otel-gcp]`)** and **OpenTelemetry GenAI instrumentation (`opentelemetry-instrumentation-google-genai`)**:

- **`agents/github-agent/` (Vertex AI Agent Runtime):**
  - [`app/agent.py`](./agents/github-agent/app/agent.py): Configures `root_agent` (`name="github_agent"`) using Gemini with `McpToolset` over `StreamableHTTPConnectionParams` pointing at `https://api.githubcopilot.com/mcp/` (filtered to `search_repositories`, `search_issues`, and `list_issues`).
  - [`app/app_utils/telemetry.py`](./agents/github-agent/app/app_utils/telemetry.py): Sets `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS="false"` and `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY="true"`, and binds `_default_instrumentor_builder(project_id, enable_tracing=True, enable_logging=True)` so spans carry the `reasoningEngine` resource attributes.

- **`agents/salesforce-agent/` (Cloud Run A2A Service):**
  - [`pyproject.toml`](./agents/salesforce-agent/pyproject.toml): Declares `google-adk[gcp,otel-gcp]>=2.0.0,<3.0.0`, `opentelemetry-instrumentation-google-genai>=0.1.0,<1.0.0`, and `a2a-sdk[http-server]~=0.3.22`.
  - [`app/app_utils/telemetry.py`](./agents/salesforce-agent/app/app_utils/telemetry.py): Defines `setup_telemetry()`, which suppresses raw prompt/response text inside trace span attributes (`ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS="false"`), configures `get_gcp_exporters(enable_cloud_tracing=True, enable_cloud_metrics=False, enable_cloud_logging=True)`, registers the OpenTelemetry provider via `maybe_set_otel_providers()`, and activates GenAI span hooks via `_setup_instrumentation_lib_if_installed()`.
  - [`app/fast_api_app.py`](./agents/salesforce-agent/app/fast_api_app.py) & [`app/app_utils/a2a.py`](./agents/salesforce-agent/app/app_utils/a2a.py): During FastAPI `lifespan` startup, `attach_a2a_routes()` dynamically constructs an A2A v0.3.0 `AgentCard` via `AgentCardBuilder` (`rpc_path="/a2a/app"`) and mounts the well-known discovery route at `/a2a/app/.well-known/agent-card.json`.

---

## 2. Core Architectural Workflows

### 2.1 Workflow 1 — Distributed Tracing & OpenTelemetry Span Hierarchy

Getting usable topology edges out of an ADK agent requires three layers working together:
1. **Instrumentation Package (`pyproject.toml`):** `google-adk[otel-gcp]` installs `opentelemetry-instrumentation-google-genai`, generating `call_llm` and `generate_content` spans.
2. **Exporter Initialization (`telemetry.py`):** `setup_telemetry()` routes spans via OTLP to `telemetry.googleapis.com`.
3. **IAM Authorization:** The runtime identity must hold `roles/telemetry.tracesWriter` (explicitly granted for Cloud Run; managed automatically for Agent Runtime).

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Client / Root Orchestrator
    participant GH as github_agent (Agent Runtime)
    participant SF as salesforce-agent (Cloud Run)
    participant GEM as Vertex AI Gemini API
    participant MCP as GitHub MCP Server
    participant OTLP as Telemetry OTLP API (telemetry.googleapis.com)
    participant CT as Cloud Trace & Agent Topology

    Note over SF: Startup: setup_telemetry()<br/>ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=false<br/>get_gcp_exporters(enable_cloud_tracing=True)<br/>_setup_instrumentation_lib_if_installed()

    Caller->>GH: Query / A2A Request
    activate GH
    Note right of GH: Root Span: invocation / agent_run

    GH->>GEM: Generate Content (Tool Selection)
    Note right of GH: Child Span: call_llm / generate_content
    GEM-->>GH: Tool Call: search_repositories

    GH->>MCP: JSON-RPC tools/call (search_repositories)
    Note right of GH: Child Span: execute_tool search_repositories
    MCP-->>GH: Repository Metadata

    opt Cross-Agent A2A Handoff
        GH->>SF: POST /a2a/app (JSON-RPC)
        activate SF
        Note right of SF: Nested Span: agent_run / invoke_agent salesforce_agent
        SF->>GEM: Generate Content (SOSL Query Formulation)
        Note right of SF: Child Span: call_llm
        SF->>SF: execute_tool search_salesforce
        SF-->>OTLP: Export OTLP Spans (Auth: <SF_SA> with roles/telemetry.tracesWriter)
        SF-->>GH: A2A Task Artifact / Response
        deactivate SF
    end

    GH-->>OTLP: Export Spans (Managed Agent Runtime Telemetry)
    GH-->>Caller: Synthesized Final Response
    deactivate GH

    OTLP->>CT: Ingest Distributed Traces
    CT->>CT: Batch-Aggregate Span Relationships into Topology Graph Edges
```

#### Trace Explorer Waterfall Span Hierarchy

When inspecting a trace waterfall in **Cloud Trace Explorer**, spans nest top-to-bottom to mirror multi-agent execution:

```text
invocation / agent_run (Root handling agent)
├── call_llm
│   └── generate_content gemini-3.5-flash
├── execute_tool search_repositories          <-- Outbound MCP call to github-mcp
├── agent_run / invoke_agent salesforce_agent <-- Cross-runtime A2A specialist call
│   ├── call_llm
│   │   └── generate_content gemini-3.5-flash
│   ├── execute_tool search_salesforce        <-- Outbound tool call to Salesforce REST/SOSL
│   └── call_llm
│       └── generate_content gemini-3.5-flash
└── call_llm
    └── generate_content gemini-3.5-flash
```

---

### 2.2 Workflow 2 — Cross-Runtime Discovery & Registration

For Agent Topology and SCC AI Protection to correlate trace spans with real cloud assets, every agent and MCP server must exist in the discovery inventory (**App Hub** + **Agent Registry**).

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Cloud / Platform Engineer
    participant AR as Vertex AI Agent Runtime
    participant CR as salesforce-agent (Cloud Run)
    participant DE as Discovery Engine SA
    participant REG as Agent Registry (agentregistry.googleapis.com)
    participant AH as App Hub (apphub.googleapis.com)

    Note over AR,AH: Automatic Path (Agent Runtime)
    AR->>AH: Auto-catalogs workload (functionalType = AGENT)
    AR->>REG: Auto-registers github_agent in regional catalog

    Note over Admin,AH: Manual Registration Path (Cloud Run A2A Agent)
    Admin->>DE: gcloud beta services identity create --service=discoveryengine.googleapis.com
    Admin->>CR: Grant roles/run.invoker to service-<PROJECT_NUMBER>@gcp-sa-discoveryengine...
    Admin->>CR: GET /a2a/app/.well-known/agent-card.json (Bearer ID Token)
    CR-->>Admin: Return A2A Agent Card JSON (salesforce_card.json)
    Admin->>REG: services create salesforce-agent (--agent-spec-type=a2a-agent-card)
    REG-->>REG: Project read-only Agent resource (agents/agentregistry-*)

    Note over Admin,AH: Manual Registration Path (External MCP Server)
    Admin->>REG: services create github-mcp (--mcp-server-spec-type=no-spec, url=https://api.githubcopilot.com/mcp/, JSONRPC)
    REG-->>REG: Project read-only McpServer resource (mcpServers/agentregistry-*)
    REG->>AH: Expose unified Agent + MCP Server inventory to Topology & SCC
```

> **Design Note — `no-spec` vs. `tool-spec` for MCP Registration:**
> Use `--mcp-server-spec-type=no-spec` (with `--interfaces`) when registering an external MCP server's endpoint URL for topology and security inventory. Use `--mcp-server-spec-type=tool-spec` (with `--mcp-server-spec-content=toolspec.json`) when you also want Agent Registry to index individual MCP tool schemas for semantic/keyword tool discovery.

---

### 2.3 Workflow 3 — Security Remediation & Least-Privilege Verification Loop

Once workloads are registered, **SCC AI Protection** inventories non-human identities backing each agent and flags excessive IAM permissions. **Policy Analyzer** (backed by Cloud Asset Inventory) proves the exact blast radius so engineers can safely right-size roles to least privilege.

```mermaid
sequenceDiagram
    autonumber
    actor SecEng as Security / Cloud Engineer
    participant IAM as Cloud Resource Manager IAM
    participant CAI as Cloud Asset Inventory
    participant SCC as SCC AI Protection
    participant PA as IAM Policy Analyzer

    SCC->>CAI: Read discovered AI inventory + IAM bindings
    Note over SecEng,IAM: Simulate / Observe Common Misconfiguration
    SecEng->>IAM: Bind roles/editor to <SF_SA> (Cloud Run Default Compute SA)
    IAM->>CAI: Propagate policy update (~60s asset sync)
    CAI->>SCC: Surface finding under "Agents with excessive permissions"

    SecEng->>PA: Run Principal Query for <SF_SA> (Expand child resources)
    PA->>CAI: Analyze IAM policy graph across project hierarchy
    CAI-->>PA: Return broad read/write access across nearly all project resources
    PA-->>SecEng: Prove excessive blast radius of roles/editor

    SecEng->>IAM: Verify narrow runtime roles exist on <SF_SA><br/>(aiplatform.user, telemetry.tracesWriter, logging.logWriter, cloudtrace.agent)
    SecEng->>IAM: remove-iam-policy-binding <PROJECT_ID> (--member=serviceAccount:<SF_SA> --role=roles/editor)
    SecEng->>IAM: Query live IAM policy (Immediate source of truth)
    IAM-->>SecEng: Confirm roles/editor = empty (Least privilege enforced)
```

---

## 3. Step-by-Step Implementation & Verification Runbook

All commands below are parameterized for clean reproduction in any Google Cloud environment. Replace `<PROJECT_ID>`, `<REGION>` (e.g., `us-central1`), and related variables with your target environment values.

### Phase 1: Environment Setup & API Enablement

Configure shell environment variables, confirm the deployed multi-agent fleet across Cloud Run and Vertex AI Agent Runtime, and enable the 9 required observability and discovery APIs:

```bash
export PROJECT_ID="<PROJECT_ID>"
export LOCATION="us-central1"

gcloud config set project "${PROJECT_ID}"

export PROJECT_NUMBER=$(gcloud projects describe "${PROJECT_ID}" \
  --format="value(projectNumber)")
export ORGANIZATION_ID=$(gcloud projects get-ancestors "${PROJECT_ID}" \
  --format=json | jq -r '.[] | select(.type=="organization") | .id')

echo "Project: ${PROJECT_ID} (${PROJECT_NUMBER}), Org: ${ORGANIZATION_ID}, Location: ${LOCATION}"
```

Verify the Cloud Run A2A specialist (`salesforce-agent`) and Vertex AI Agent Runtime specialist (`github_agent`) are active:

```bash
# Confirm Cloud Run service
gcloud run services list \
  --project="${PROJECT_ID}" \
  --region="${LOCATION}" \
  --format="table(metadata.name,status.url)"

# Confirm Vertex AI Agent Runtime (Reasoning Engine) instance
curl -s -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  "https://${LOCATION}-aiplatform.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/reasoningEngines" \
  | jq -r '(.reasoningEngines // [])[] | "\(.displayName)\t\(.name)"'
```

Enable the observability, tracing, topology, asset inventory, and discovery APIs:

```bash
gcloud services enable \
  observability.googleapis.com \
  cloudtrace.googleapis.com \
  telemetry.googleapis.com \
  apphub.googleapis.com \
  apptopology.googleapis.com \
  agentregistry.googleapis.com \
  cloudasset.googleapis.com \
  monitoring.googleapis.com \
  logging.googleapis.com \
  --project="${PROJECT_ID}" \
  --quiet
```

---

### Phase 2: Distributed Tracing & Traffic Generation

1. **Verify OpenTelemetry Instrumentation in Source:**
   - Confirm [`agents/salesforce-agent/pyproject.toml`](./agents/salesforce-agent/pyproject.toml) includes `google-adk[gcp,otel-gcp]` and `opentelemetry-instrumentation-google-genai`.
   - Confirm [`agents/salesforce-agent/app/app_utils/telemetry.py`](./agents/salesforce-agent/app/app_utils/telemetry.py) invokes `get_gcp_exporters(enable_cloud_tracing=True)` inside `setup_telemetry()`.

2. **Grant Trace-Writer Permission to the Cloud Run Workload Identity:**
   Vertex AI Agent Runtime exports traces via managed telemetry automatically, whereas Cloud Run exports traces using its attached service account (`<SF_SA>`):

   ```bash
   export SF_SA=$(gcloud run services describe salesforce-agent \
     --project="${PROJECT_ID}" \
     --region="${LOCATION}" \
     --format="value(spec.template.spec.serviceAccountName)")

   # Fallback to Compute Engine default service account if unspecified on the revision
   export SF_SA="${SF_SA:-${PROJECT_NUMBER}-compute@developer.gserviceaccount.com}"

   gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
     --member="serviceAccount:${SF_SA}" \
     --role="roles/telemetry.tracesWriter" \
     --condition=None \
     --quiet
   ```

3. **Generate Live Traffic Across the Fleet:**
   Retrieve the Reasoning Engine resource URL (omitting any `:query` suffix) and invoke `github_agent` via `agents-cli`, then invoke `salesforce-agent` to emit spans from both runtimes:

   ```bash
   export REASONING_ENGINE_RES=$(curl -s \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     "https://${LOCATION}-aiplatform.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/reasoningEngines" \
     | jq -r '.reasoningEngines[] | select(.displayName=="github-agent" or .displayName=="github_agent") | .name' | head -n 1)

   export REASONING_ENGINE_URL="https://${LOCATION}-aiplatform.googleapis.com/v1/${REASONING_ENGINE_RES}"

   # Generate Agent Runtime + GitHub MCP traces
   agents-cli run \
     --url "${REASONING_ENGINE_URL}" \
     --mode adk \
     --app-name app \
     "Search for the google/adk-python repository on GitHub and summarize what it does"

   # Generate Cloud Run + Salesforce tool traces
   export SERVICE_URL=$(gcloud run services describe salesforce-agent \
     --project="${PROJECT_ID}" \
     --region="${LOCATION}" \
     --format="value(status.url)")

   agents-cli run \
     --url "${SERVICE_URL}" \
     --mode adk \
     --app-name app \
     "Search Salesforce files for architecture and security policy documents"
   ```

4. **Verify Spans Landed in Cloud Trace:**
   Open **Google Cloud Console → Monitoring → Trace explorer**, set the time window to the **Last 1 hour**, and filter by span name `call_llm` (or `agent_run`), or verify programmatically via the Cloud Trace API:

   ```bash
   curl -s \
     -H "Authorization: Bearer $(gcloud auth print-access-token)" \
     -H "x-goog-user-project: ${PROJECT_ID}" \
     "https://cloudtrace.googleapis.com/v1/projects/${PROJECT_ID}/traces?view=COMPLETE&pageSize=5&filter=%2Bspan%3Acall_llm" \
     | jq '.traces[]? | {traceId: .traceId, spanNames: [.spans[].name]}'
   ```

---

### Phase 3: Confirming Auto-Discovery (Vertex AI Agent Runtime)

Verify that `github_agent` on Vertex AI Agent Runtime was automatically cataloged in Agent Registry and classified as `AGENT` in App Hub:

```bash
# Confirm automatic listing in Agent Registry
gcloud alpha agent-registry agents list \
  --location="${LOCATION}" \
  --project="${PROJECT_ID}" \
  --format="table(displayName,agentId)"

# Confirm App Hub functionalType classification is AGENT
export TOKEN=$(gcloud auth print-access-token)
curl -s \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "x-goog-user-project: ${PROJECT_ID}" \
  "https://apphub.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/discoveredWorkloads" \
  | jq -r '(.discoveredWorkloads // [])[] | "\(.workloadProperties.functionalType.type // "-")\t\(.workloadReference.uri)"'
```

---

### Phase 4: Registering the Cloud Run Agent (`salesforce-agent`)

1. **Provision the Discovery Engine Service Identity & Grant Cloud Run Invoker Access:**
   A2A registration inspects the agent's endpoint/card, so grant the Discovery Engine service agent `roles/run.invoker` on `salesforce-agent`:

   ```bash
   gcloud beta services identity create \
     --service=discoveryengine.googleapis.com \
     --project="${PROJECT_ID}" \
     --quiet

   gcloud run services add-iam-policy-binding salesforce-agent \
     --project="${PROJECT_ID}" \
     --region="${LOCATION}" \
     --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-discoveryengine.iam.gserviceaccount.com" \
     --role="roles/run.invoker" \
     --quiet
   ```

2. **Download the Dynamic A2A Agent Card & Register in Agent Registry:**
   Fetch `/a2a/app/.well-known/agent-card.json` using an OIDC identity token and register the service idempotently:

   ```bash
   export SERVICE_URL=$(gcloud run services describe salesforce-agent \
     --project="${PROJECT_ID}" \
     --region="${LOCATION}" \
     --format="value(status.url)")
   export ID_TOKEN=$(gcloud auth print-identity-token)

   curl -s -H "Authorization: Bearer ${ID_TOKEN}" \
     "${SERVICE_URL}/a2a/app/.well-known/agent-card.json" \
     -o salesforce_card.json

   gcloud alpha agent-registry services create salesforce-agent \
     --project="${PROJECT_ID}" \
     --location="${LOCATION}" \
     --display-name="salesforce-agent" \
     --description="Salesforce A2A specialist agent on Cloud Run" \
     --agent-spec-type="a2a-agent-card" \
     --agent-spec-content="salesforce_card.json" \
     --quiet
   ```

3. **Confirm Both Agents Appear in Agent Registry:**

   ```bash
   gcloud alpha agent-registry agents list \
     --location="${LOCATION}" \
     --project="${PROJECT_ID}" \
     --format="table(displayName,agentId)"
   ```

---

### Phase 5: Registering the External GitHub MCP Server (`github-mcp`)

Register the external GitHub MCP endpoint (`https://api.githubcopilot.com/mcp/`) using `--mcp-server-spec-type=no-spec` and the JSON-RPC protocol binding:

```bash
gcloud alpha agent-registry services create github-mcp \
  --project="${PROJECT_ID}" \
  --location="${LOCATION}" \
  --display-name="github-mcp" \
  --description="External GitHub MCP server" \
  --mcp-server-spec-type="no-spec" \
  --interfaces="url=https://api.githubcopilot.com/mcp/,protocolBinding=jsonrpc" \
  --quiet
```

Verify the projected read-only `McpServer` discovery resource (the API normalizes and stores `protocolBinding` as `JSONRPC`):

```bash
gcloud alpha agent-registry mcp-servers list \
  --location="${LOCATION}" \
  --project="${PROJECT_ID}" \
  --format=yaml
```

---

### Phase 6: Viewing the Unified Agent Topology Graph

1. In the Google Cloud Console, navigate to **Agent Platform → Agent Registry** (`https://console.cloud.google.com/agent-platform/agent-registry`).
2. Select `<PROJECT_ID>` in the project picker and open the **Agents** tab.
3. Click **`github-agent`** (or **`salesforce_agent`**) and switch to the **Topology** tab.
4. Confirm the unified multi-runtime topology view:
   - **Nodes:** `github_agent` (Vertex AI Agent Runtime), `salesforce_agent` (Cloud Run), and `github-mcp` (External MCP Server) classified in a single graph.
   - **Edges:** Directional call relationships derived from aggregated OpenTelemetry trace spans.

> **Batch Aggregation Note:** Agent Topology aggregates OpenTelemetry trace spans in periodic batches. Immediately after registration and initial traffic generation, nodes or edges can take up to several hours to fully render. While batch aggregation is in flight, verify live pipeline health in **Monitoring → Trace explorer** by filtering for `call_llm` and `execute_tool` spans.

---

### Phases 7–9: Security Posture, Blast-Radius Proof & Least-Privilege Remediation

1. **Inspect Fleet Inventory in SCC AI Protection (Phase 7):**
   Navigate to **Agent Platform → Agents → Security** (`https://console.cloud.google.com/agent-platform/security`) to review AI asset inventory, `Agents with excessive permissions`, and `AI risks by severity`.

2. **Simulate (or Confirm) an Over-Privileged Agent Identity (Phase 7):**
   Granting `roles/editor` to an agent's service account (or inheriting it via the default Compute Engine service account) creates a severe over-privilege risk:

   ```bash
   gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
     --member="serviceAccount:${SF_SA}" \
     --role="roles/editor" \
     --condition=None \
     --quiet
   ```

3. **Prove Exact Blast Radius with IAM Policy Analyzer (Phase 8):**
   - **Console Workflow:** Open **IAM & Admin → Policy Analyzer** → **Create custom query** → Scope: `<PROJECT_ID>` → **Principal**: `${SF_SA}` → Under **Advanced options**, check **List resources within resource(s) matching your query** → **Analyze → Run query**.
   - **CLI Equivalent (`gcloud asset analyze-iam-policy`):**

     ```bash
     gcloud asset analyze-iam-policy \
       --project="${PROJECT_ID}" \
       --identity="serviceAccount:${SF_SA}" \
       --expand-resources \
       --quiet
     ```

   The analysis confirms `roles/editor` allows `<SF_SA>` to modify nearly every resource across `<PROJECT_ID>`, far exceeding an AI agent's operational scope.

4. **Verify Narrow Runtime Roles & Strip `roles/editor` (Phase 9):**
   Before removing `roles/editor`, ensure `<SF_SA>` holds all four narrow roles required for model inference, structured logging, and trace export:

   ```bash
   for ROLE in \
     roles/aiplatform.user \
     roles/telemetry.tracesWriter \
     roles/logging.logWriter \
     roles/cloudtrace.agent; do
     gcloud projects add-iam-policy-binding "${PROJECT_ID}" \
       --member="serviceAccount:${SF_SA}" \
       --role="${ROLE}" \
       --condition=None \
       --quiet
   done

   # Inspect current roles on <SF_SA>
   gcloud projects get-iam-policy "${PROJECT_ID}" \
     --flatten="bindings[].members" \
     --filter="bindings.members:${SF_SA}" \
     --format="value(bindings.role)"
   ```

   Remove the excessive `roles/editor` binding and verify against the live project IAM policy:

   ```bash
   gcloud projects remove-iam-policy-binding "${PROJECT_ID}" \
     --member="serviceAccount:${SF_SA}" \
     --role="roles/editor" \
     --condition=None \
     --quiet

   # Immediate verification — returns empty output when remediated
   gcloud projects get-iam-policy "${PROJECT_ID}" \
     --flatten="bindings[].members" \
     --filter="bindings.members:${SF_SA} AND bindings.role:roles/editor" \
     --format="value(bindings.role)"
   ```

---

### Phase 10 (Optional): Runtime Threat Detection

While IAM Policy Analyzer addresses **posture risks** (excessive permissions), **Agent Platform Threat Detection** (part of SCC AI Protection) monitors Vertex AI Agent Runtime containers and control-plane audit logs in near real time for active exploits:

- **Runtime Threats Monitored:** Malicious binary execution (e.g., EICAR test binary `Execution: Added Malicious Binary Executed`), reverse shell spawning, container escape attempts, and unexpected child process trees triggered via tool-use vulnerabilities.
- **Control-Plane Threats Monitored:** Anomalous Reasoning Engine mutations or unauthorized credential access patterns.
- **Defense-in-Depth Complementarity:**
  - **Model Armor** screens *inline prompts and model responses* (prompt injection, jailbreaks, sensitive data leakage) before/after LLM calls.
  - **Agent Platform Threat Detection** monitors *post-invocation runtime behavior* inside the agent execution sandbox and surfaces actionable findings in **Security Command Center → Findings** and the **AI threats** widget.

---

## 4. IAM Least-Privilege Reference & Operational Notes

### 4.1 IAM Least-Privilege Reference Matrix

| Principal / Identity | Required Role(s) | Resource Scope | Architectural Purpose |
| :--- | :--- | :--- | :--- |
| **Cloud Run Agent Workload SA** (`<SF_SA>`, ideally a dedicated per-agent SA in production) | `roles/aiplatform.user` | Project (`<PROJECT_ID>`) | Invoke Vertex AI Gemini models (`generateContent`) |
| **Cloud Run Agent Workload SA** (`<SF_SA>`) | `roles/telemetry.tracesWriter` | Project (`<PROJECT_ID>`) | Export OpenTelemetry GenAI spans via the Telemetry OTLP API (`telemetry.googleapis.com`) |
| **Cloud Run Agent Workload SA** (`<SF_SA>`) | `roles/cloudtrace.agent` | Project (`<PROJECT_ID>`) | Write trace data to Cloud Trace |
| **Cloud Run Agent Workload SA** (`<SF_SA>`) | `roles/logging.logWriter` | Project (`<PROJECT_ID>`) | Emit structured application and GenAI metadata logs to Cloud Logging |
| **Reasoning Engine Service Agent** (`service-<PROJECT_NUMBER>@gcp-sa-aiplatform-re.iam.gserviceaccount.com`) | `roles/aiplatform.user`<br/>`roles/cloudtrace.agent`<br/>`roles/logging.logWriter` | Project (`<PROJECT_ID>`) | Allow Vertex AI Agent Runtime (`github_agent`) to call Gemini models and export managed telemetry |
| **Discovery Engine Service Agent** (`service-<PROJECT_NUMBER>@gcp-sa-discoveryengine.iam.gserviceaccount.com`) | `roles/run.invoker` | Cloud Run Service (`salesforce-agent`) | Allow Agent Platform / A2A discovery to invoke the private Cloud Run service and inspect its A2A card |
| **Platform / DevOps Engineer** | `roles/agentregistry.editor`<br/>`roles/apptopology.viewer`<br/>`roles/cloudtrace.user`<br/>`roles/cloudasset.viewer` | Project (`<PROJECT_ID>`) | Register services in Agent Registry, inspect Agent Topology & Cloud Trace waterfalls, and run Policy Analyzer queries |

---

### 4.2 Production & Operational Notes

1. **Dynamic A2A Card Subpath (`/a2a/app/.well-known/agent-card.json` vs. Root `404`):**
   ADK FastAPI apps scaffolded with `attach_a2a_routes(rpc_path=f"/a2a/{adk_app.name}")` mount both the JSON-RPC handler and the `.well-known/agent-card.json` discovery route underneath `/a2a/<app_name>`. Requesting `${SERVICE_URL}/.well-known/agent-card.json` at the root returns `HTTP 404`; always fetch `${SERVICE_URL}/a2a/app/.well-known/agent-card.json` (authenticated with `gcloud auth print-identity-token` when Cloud Run ingress requires authentication).
2. **Cloud Asset Inventory Sync Lag vs. Live IAM Policy:**
   IAM Policy Analyzer queries **Cloud Asset Inventory**, which indexes IAM policy mutations asynchronously with up to a **~60-second lag**. Immediately after adding or removing `roles/editor`, Policy Analyzer may briefly reflect the prior state. Always treat `gcloud projects get-iam-policy` as the immediate, strongly consistent source of truth during remediation scripts.
3. **Agent Topology Batch Aggregation Latency:**
   Agent Topology constructs its cross-runtime graph from batched trace aggregations rather than synchronous per-request writes. Newly registered nodes or newly exercised A2A/MCP call edges can take up to a few hours to materialize in the Topology UI. Use **Cloud Trace Explorer** (`call_llm`, `invoke_agent`, `execute_tool`) for immediate real-time verification.
4. **Organization-Level SCC Enterprise/Premium & IAM Recommender Context:**
   - **Attack Path Simulation & Toxic Combinations:** Computing attack-exposure scores (e.g., *"over-privileged agent exposed to public ingress reaching high-value data"*) requires Security Command Center **Premium or Enterprise** activated at the **Google Cloud Organization** level, with the agent added to the **high-value resource set**; simulations run on a ~6-hour batch cadence.
   - **IAM Recommender Observation Window:** In long-lived production environments, **IAM Recommender** automatically proposes downsizing broad roles like `roles/editor` based on **~90 days** of actual permission usage history. For newly deployed or newly modified service accounts, combine **SCC AI Protection** with **IAM Policy Analyzer** to right-size permissions immediately.
5. **Dedicated Workload Identities in Production:**
   While default Compute Engine service accounts (`<PROJECT_NUMBER>-compute@developer.gserviceaccount.com`) frequently surface this exact `roles/editor` anti-pattern in brownfield projects, production Cloud Run agents should always run as a **dedicated per-agent service account** (or **SPIFFE Agent Identity** via `--identity-type=agent-identity`) to isolate credentials and blast radius per agent.
