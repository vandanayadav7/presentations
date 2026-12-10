# GitOps Storage: Production Readiness

Presentation on the work done to take GitOps storage from experimental to production-ready in Apicurio Registry.

**Presented:** December 2026

**Topics covered:**
- What is GitOps Storage and how it compares to database storage
- Architecture: sidecar, shared folder, polling engine, blue-green swap
- CLI commands (acr gitops status/sync/validate)
- Read-only UI mode for GitOps
- Database-to-GitOps migration export
- Multi-replica support (pull/push modes, self-describing task IDs, sticky routing)
- Test coverage across three levels (unit, integration, system)

**To view:** Open `gitops-storage.html` in a browser (navigate with arrow keys or click the slide counter to jump to any slide), or use `gitops-storage.pdf` for offline viewing.
