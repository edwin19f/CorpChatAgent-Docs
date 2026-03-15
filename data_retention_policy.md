# Data Retention & Protection Policy

## 1. Overview
This policy describes how Chat Agents manages the lifecycle of user data, ensuring that information is retained only as long as necessary and protected with high-grade security during its existence.

## 2. Data Protection Measures
*   **Encryption at Rest**: Sensitive data, including Zoom and Google OAuth tokens, is encrypted using **AES-128 bit symmetric encryption (Fernet)**.
*   **Encryption in Transit**: All data moving between the client, our backend, and external APIs is protected by **TLS 1.2+**.
*   **Access Control**: Row-Level Security (RLS) is enforced for all database queries to prevent cross-user data access.

## 3. Data Retention Schedule
*   **Active Integration Data**: OAuth tokens and configuration settings are retained as long as the user maintains an active integration.
*   **Chat History**: Conversation logs are retained to provide context for the AI agent. Users can request the deletion of their chat history at any time.
*   **Lead Data**: Information captured for CRM synchronization (HubSpot) is retained until the user deletes the lead or closes their account.

## 4. Data Deletion and Disposal
*   **User-Initiated Deletion**: When a user disconnects an integration or deletes their account, the associated OAuth tokens are immediately and permanently removed from our active database.
*   **Account Termination**: Upon account closure, all associated personal data and integration credentials are wiped following a 30-day grace period (to allow for accidental deletion recovery).
*   **Database Wiping**: Any decommissioned storage media or database instances are securely wiped according to cloud provider best practices.

## 5. Compliance
This policy is designed to align with data minimization principles, ensuring we only store what is required to provide the AI scheduling and CRM services.
