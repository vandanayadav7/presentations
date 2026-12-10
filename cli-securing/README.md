# Securing the CLI: Basic Auth, OAuth2, and RBAC

Presentation on adding authentication and role-based access control to the Apicurio Registry CLI.

**Presented:** June 2026

**Topics covered:**
- Why the CLI needed authentication (previously only worked with unsecured registries)
- Basic Auth — login flow, request flow, credential storage
- OAuth2 Client Credentials — token-based auth for production and CI/CD
- Credential storage: OS Keychain with file-based fallback for headless environments
- Logout flow
- RBAC role mapping (ADMIN, DEVELOPER, READ_ONLY)
- Live demos of all auth modes and role management
