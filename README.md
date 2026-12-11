# V-Eval-Gateway

> Unified **API Gateway & Edge Security Layer** built on **Microsoft YARP (Yet Another Reverse Proxy)** for the **V-Eval** microservices platform.

- **Repository**: `https://github.com/Capstone-OG/v-eval-gateway.git`
- **Default Branch**: `main`

---

## Business Role in the Ecosystem

`V-Eval-Gateway` acts as the single public boundary for both `V-Eval-Web_Client` and `V-Eval-Mobile`. It shields internal microservices from direct external exposure, enforces uniform authentication semantics, and decouples client route contracts from internal service topology.

---

## Architecture & Request Pipeline

```mermaid
flowchart LR
    Client["Web / Mobile Client"] --> CORS["CORS & Correlation Middleware"]
    CORS --> Auth["JWT Validation & Anti-Header Spoofing"]
    Auth --> YARP["YARP Route & Cluster Resolver"]
    YARP --> Identity["Identity Service"]
    YARP --> Content["Content Service"]
    YARP --> Practice["Practice Service"]
    YARP --> AiCore["AI Engine Core (.NET)"]
    YARP --> AiRag["AI RAG Service (FastAPI / SSE)"]
```

### Routing Domains

| Route Domain | Target Cluster | Responsibility |
| --- | --- | --- |
| `/api/[v1/]identity/**`, `/api/[v1/]auth/**` | `identity-service-cluster` | Authentication, OTP, profiles, branches, classes, billing |
| `/api/[v1/]content/**` | `content-service-cluster` | Curriculum DAG, exams, passages, questions, study materials |
| `/api/[v1/]practice/**`, `/api/v1/roadmaps/**`, `/api/v1/exams/**`, `/api/v1/analytics/**` | `practice-service-cluster` | Exam attempts, IRT/BKT profiling, P-L-A-R, prescriptions, heatmaps |
| `/api/ai-engine/**`, `/extracted_images/**`, `/view-*` | `ai-engine-cluster` | PDF exam/textbook OCR ingestion and extracted visual assets |
| `/api/[v1/]diagnostic/**`, `/api/[v1/]chat/**`, `/api/[v1/]socratic/**`, `/api/[v1/]documents/**`, `/api/v1/academic-graph/**` | `ai-rag-cluster` | GraphRAG retrieval, Socratic Tutor SSE streaming, AI question generation |

---

## Technical Design

- **Anti-Header Spoofing**: Strips client-supplied internal identity headers (such as `X-User-Id` or role headers) at the edge and injects verified claims exclusively from validated JWT tokens.
- **Distributed Request Tracing**: Attaches and propagates `X-Correlation-ID` across all downstream microservice hops for end-to-end log correlation.
- **Unbuffered SSE Streaming**: Configured for low-latency Server-Sent Events passthrough so token-by-token responses from the Python Socratic AI Tutor stream cleanly to clients without proxy buffering.
- **Environment-Driven Service Discovery**: Cluster destinations are externalized via ASP.NET Core configuration overrides (`ReverseProxy__Clusters__*`), allowing identical builds to run locally or inside Docker bridge networks.
- **Health Probes**: Exposes `/healthz` for container orchestration and uptime monitoring.

---

## Tech Stack & Project Structure

- **Runtime**: .NET 9, ASP.NET Core
- **Proxy**: `Yarp.ReverseProxy`
- **Security**: `Microsoft.AspNetCore.Authentication.JwtBearer`

```text
V-Eval-Gateway/
├── V-Eval-Gateway.API/
│   ├── Program.cs               # Middleware pipeline, JWT & YARP registration
│   └── appsettings.json         # Declarative route/cluster matrix
├── Dockerfile
└── V-Eval-Gateway.sln
```
