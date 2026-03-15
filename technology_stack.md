Technical Stack & API Documentation.

1. Frontend (Client-Side Interface)

Core Framework: React 19 with TypeScript.
Build Tooling: Vite 6 for optimized development and production bundling.
State Management: Native React hooks (useState, useEffect, useContext) for application logic and auth flow.
UI Components:
Tailwind CSS (Design System): For responsive and custom interface layouts.
Lucide React: Vector icon library for interface elements.
Recharts: Data visualization library for the analytics dashboard.
External Integration:
Supabase JS SDK: For database interaction, user authentication, and persistent storage.
Nango SDK: Facilitates initial OAuth authorization handshakes.

2. Backend (Server-Side & AI Engine)

Primary Framework: FastAPI (Python 3.10+), handling high-speed asynchronous API requests.
AI Agent Framework: Google ADK (Agents Development Kit), used for complex multi-agent orchestration.
AI Models: Powering logic and tools via Google Gemini models (specifically gemini-2.0-flash and gemini-3.1-flash-lite-preview).
Tool Integration Protocol: MCP (Model Context Protocol). This isolates the AI's "brain" from external tools (Zoom, Gmail, etc.) using strictly defined Stdio server parameters.
Security & Encryption:
Cryptography (Fernet/AES-128 bit): Symmetric encryption used to protect user OAuth tokens at rest.
Pydantic: For strict data validation and API schema modeling.
Runtime Environment: Uvicorn (ASGI server) within a Dockerized infrastructure.

3. APIs & Third-Party Services

Zoom Video Communications API: For programmatic meeting scheduling, listing, and management.
Google Workspace APIs:
Gmail API: Inbox search, reading message threads, drafting, and sending emails.
Google Calendar API: Checking user availability, scheduling events, and sending invitations.
HubSpot CRM API: Management of contacts, leads, and company CRM records.
Supabase Backend-as-a-Service:
PostgreSQL: Secure relational database storage.
GoTrue: Identity management and session handling.
RLS (Row Level Security): Ensuring multi-tenant data isolation.
Google Gemini API: Native generative AI engine for natural language processing and tool calling.

4. Infrastructure

Containerization: Docker using multi-stage builds for both Frontend and Backend environments.
Environment Management: Secure secret handling via 

.env
 injection and server-side encryption keys.