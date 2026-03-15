# Architecture & Flow Diagrams

This document provides visual representations of the Chat Agents system architecture and the specific interaction flows with the Zoom API.

## 1. High-Level System Architecture
This diagram illustrates the separation of concerns between our frontend, backend, and external service integrations.

```mermaid
graph LR
    User((User))
    
    subgraph "Frontend (React SPA)"
        UI[Chat Interface]
        Auth[Supabase Auth]
    end

    subgraph "Backend (FastAPI + ADK)"
        Agent[AI Orchestrator]
        MCP[Zoom MCP Server]
        Security[Encryption Layer]
    end

    subgraph "Cloud Data (Supabase)"
        DB[(PostgreSQL)]
        RLS[Row Level Security]
    end

    subgraph "External Providers"
        ZoomAPI[Zoom API v2]
        GoogleAPI[Google Workspace]
    end

    User <--> UI
    UI <--> Agent
    Agent <--> MCP
    MCP <--> ZoomAPI
    
    Agent -- Encrypted Tokens --> Security
    Security <--> DB
    DB <--- RLS --- Agent
```

## 2. Zoom Integration Detail
The Zoom integration is handled by a specialized MCP (Model Context Protocol) server to ensure process isolation and security.

```mermaid
graph TD
    A[AI Controller] -->|Request Meeting| B[Zoom MCP Server]
    B -->|Fetch Encrypted Tokens| C[Security Module]
    C -->|Decrypt| D[Supabase DB]
    D -->|access_token| C
    C -->|Bearer Token| B
    B -->|POST /users/me/meetings| E[Zoom API v2]
    E -->|Success Response| B
    B -->|join_url + Metadata| A
```

## 3. Sequence Flow: Scheduling a Strategy Session
This diagram shows the step-by-step communication during a typical meeting booking flow.

```mermaid
sequenceDiagram
    participant U as User
    participant A as AI Agent
    participant S as Supabase (DB/Auth)
    participant Z as Zoom API

    U->>A: "Schedule a meeting for tomorrow at 2 PM"
    A->>S: Fetch User Zoom Credentials & Timezone
    S-->>A: Encrypted Tokens & Config
    A->>A: Localize time & Logic check
    A->>Z: POST /meetings (with access_token)
    Z-->>A: 201 Created (join_url, password)
    A->>S: Save lead & meeting metadata
    A-->>U: "Confirmed! Your Zoom link is: https://zoom.us/..."
```

