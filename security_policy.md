# Security Policy

## 1. Overview
This document outlines the security measures and protocols implemented in the Chat Agents application to ensure the confidentiality, integrity, and availability of user data, particularly concerning integrations with third-party services like Zoom, Google, and HubSpot.

## 2. Data Encryption
The application prioritizes the protection of sensitive user credentials (OAuth tokens).
*   **Encryption at Rest**: All OAuth access and refresh tokens are encrypted before being stored in our database.
*   **Algorithm**: We utilize the **Fernet (symmetric encryption)** specification, which implements **AES-128 bit encryption in CBC mode**.
*   **Key Management**: Encryption keys are stored in secure environment variables, isolated from the secondary storage systems.

## 3. Data Isolation (Multi-Tenancy)
We implement a multi-tenant architecture powered by **Supabase Row-Level Security (RLS)**.
*   Each user's data is isolated at the database level.
*   Policies ensure that a user can only read or write their own integration settings, chat history, and credentials.
*   Unauthorized cross-tenant access is architecturally impossible.

## 4. API Security
*   **Secure Transport**: All communication between the frontend and backend, and between our backend and third-party APIs (Zoom, Google, HubSpot), is conducted over **HTTPS/TLS**.
*   **Input Validation**: Strict schema validation is performed on all incoming API requests using **Pydantic** models to prevent injection attacks and malformed data processing.
*   **Token Refresh Logic**: The system implements automated token refresh logic that never logs sensitive credentials and ensures that session-specific tokens are rotated as per provider requirements.

## 5. Security Scanning
*   The application codebase is regularly audited for vulnerabilities.
*   Dependency scanning is performed to ensure that all third-party libraries (FastAPI, ADK) are up to date and free from known CVEs.

## 6. Access Control
Access to the production infrastructure and environment variables is strictly limited to authorized administrative personnel and is protected by multi-factor authentication (MFA).
