# SAST & DAST Methodology Report

## 1. Introduction
This report describes the methodology used for Static Application Security Testing (SAST) and Dynamic Application Security Testing (DAST) for the Chat Agents application.

## 2. Static Application Security Testing (SAST)
Our SAST process focuses on identifying vulnerabilities in the source code before deployment.

### Methodology:
- **Automated Code Analysis**: We utilize automated linting and security scanners (integrated into our development workflow) to detect common Python and JavaScript security pitfalls.
- **Dependency Audit**: Regular execution of security audits on `requirements.txt` and `package.json` to identify vulnerabilities in third-party libraries using tools such as `pip-audit` and `npm audit`.
- **Secret Detection**: Automated scans to ensure no API keys, client secrets, or encryption keys are committed to the source control.

### Key Controls Verified by SAST:
- Proper implementation of encryption logic (AES-128 via Fernet).
- Prevention of SQL injection through the use of PostgREST/Supabase client libraries.
- Elimination of hardcoded sensitive credentials.

## 3. Dynamic Application Security Testing (DAST)
Our DAST process evaluates the application in its running state to identify security flaws in the API and UI.

### Methodology:
- **API Security Testing**: Rigorous testing of the FastAPI endpoints to ensure proper authentication headers and the enforcement of Row-Level Security (RLS).
- **Session Management Testing**: Verification that session tokens are handled securely and that cross-user data access is prohibited.
- **Integration Flow Testing**: Testing the Zoom and Google OAuth flows to ensure tokens are securely exchanged and encrypted upon receipt.

### Key Controls Verified by DAST:
- Enforcement of secure communication over TLS 1.2+.
- Verification that API errors do not leak sensitive backend information.
- Validation that the AI orchestrator only interacts with the correct user's data context.

## 4. Conclusion
Through the continuous application of SAST and DAST methodologies, the Chat Agents application maintains a robust security posture, protecting user data and ensuring the reliability of its integrations.
