# API reference (conceptual)

RC-API exposes HTTP endpoints grouped by **purpose**. Exact paths and payloads evolve — consult your deployed **OpenAPI / route list** or RC-API README for the canonical contract. This page lists **categories** integrators expect.

## Health & metadata

- **Liveness / readiness** — cheap checks for trays and load balancers.  
- **Version or build info** — optional; useful when supporting mixed installs.

## Authentication

- **Key verification** — validates an operator-supplied key against server policy.  
- **Authenticated requests** — tools and workflows require headers or tokens as documented by your RC-API release.

## Tools & catalog

- **List tools** — discovery for UI and MCP synchronization.  
- **Describe tool** — parameters and constraints for a single tool.  
- **Execute tool / workflow** — unified execution surface for declarative workflows where deployed.

## Rules & directives (when enabled)

- **Policy fragments** — blocks consumed when assembling agent-facing rules (profiles vary by deployment).

## Files & uploads (when enabled)

- Endpoints for attaching media or documents to workflows — always gated by auth and size limits in production.

---

**Integration hint:** MCP routes many calls to RC-API; trays typically validate keys and surface catalog **before** agents invoke heavy endpoints.
