# Security Implementation Roadmap: Gaps vs. Policies

This document outlines the specific technical gaps identified between our newly established security policies and the current state of the application. It serves as a working guide to bring the system into full compliance with Zoom's security requirements.

## 1. Identified Technical Gaps

### A. Data Deletion & Privacy (Privacy & Retention Policies)
*   **Current State**: We lack a programmatic way for users to permanently delete their chat history, lead data, or revoked integration tokens from our backend.
*   **Policy Commitment**: Commitment to "instant deletion" upon integration revoke and "30-day grace period" for account closure.
*   **Requirement**: Implement a `/api/user/cleanup` or `DELETE /api/account` endpoint that wipes Supabase records across `user_integrations`, `leads`, and `conversations`.

### B. Hardened Token Security (Security Policy)
*   **Current State**: `security.py` currently falls back to returning the token in plain text if decryption fails. This is a compatibility feature for migration but violates strict security principles.
*   **Policy Commitment**: "Strict isolation" and "Fail-secure" logic.
*   **Requirement**: Update `decrypt_token` to log a security alert and return `None` (or raise an error) if decryption fails, preventing accidental leakage of potentially malformed or plain-text tokens.

### C. Advanced Vulnerability Management (Vulnerability Policy)
*   **Current State**: Dependency scanning and SAST are performed manually during AI-assisted development.
*   **Policy Commitment**: "Regular automated scans for CVEs."
*   **Requirement**: Create a `scripts/security_audit.py` that wraps `pip-audit` and `npm audit`. This script should be run at least once per sprint to generate a baseline evidence report.

### D. Incident Monitoring (Incident Management Policy)
*   **Current State**: General application logging is in place, but we do not have specific monitors for "Security Events" (e.g., repeated decryption failures or unauthorized token access attempts).
*   **Policy Commitment**: "Identification of Level 1 (Critical) incidents via system monitoring."
*   **Requirement**: Implement specialized logging filters that tag decryption errors or RLS violations as `SECURITY_ALERT` for easier monitoring and response.

### E. TLS 1.2+ Enforcement (Infrastructure Policy)
*   **Current State**: We rely on the hosting provider (e.g., Cloud Run, Vercel) and default Python library settings for TLS negotiation.
*   **Policy Commitment**: "Only support TLS 1.2 or above."
*   **Requirement**: Explicitly configure the backend HTTP clients (`httpx`, `requests`) and server (Uvicorn/Nginx) to reject connections below TLS 1.2.

## 2. Priority List & Action Plan

| Task ID | Description | Priority | Estimated effort |
| :--- | :--- | :--- | :--- |
| **SEC-01** | Implementation of User Data Deletion endpoint | **Critical** | Low (Supabase DELETE) |
| **SEC-02** | Hardened Decryption Fail-Secure logic | **High** | Very Low |
| **SEC-03** | Automated Dependency Audit Script | **Medium** | Low |
| **SEC-04** | Security-specific logging tags | **Medium** | Medium |
| **SEC-05** | Forced TLS 1.2+ Backend Configuration | **Low** | Medium |

## 3. Next Steps
The immediate priority is **SEC-01** and **SEC-02** as they directly impact our ability to truthfully answer Zoom's compliance questionnaire regarding data retention and token protection.
