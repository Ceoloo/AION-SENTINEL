# Sentinel identity and security integration — proposed

Sentinel supplies trusted identity verification and security signals to Runtime/TechOps; Core retains authorization, Data retains durable actor/principal bindings, Infra owns deployment. Preserve the existing opt-in Keycloak integration work and default unchanged auth path; do not enable a new provider here.

## Trust boundary
- Verify signed tokens using configured trusted issuer, allowed audience, algorithm and keys; reject expired/not-yet-valid or malformed tokens. Key discovery/rotation fails closed; no automatic fallback on verification error.
- Runtime resolves enabled canonical bindings server-side. A valid token is not a permission grant. Ignore client-asserted roles/tenant; deny absent, disabled or mismatched bindings.
- Machine enrollment is a separate trust flow; scoped service identity, explicit administrator approval, revocation and audit. No shared human credential or raw ingress token passed to workers.
- Agent OS and Compute enforce scoped grants/leases and local isolation. Sentinel may report alerts or recommend quarantine; automated enforcement requires explicit Core policy and safe recovery procedure.
- Security event payloads minimize sensitive data; no external telemetry for protected information.

## Acceptance
Wrong issuer/audience, expired token, key rotation, disabled binding, cross-tenant approval, role spoofing, revoked machine, unavailable identity provider, no-fallback and recovery tests. Independent security review, isolated staging and authorized maintainer deployment required. No claim of verified implementation or production readiness.

## Cross-repository invariants
- Proposed architecture; requires ratification in aion-docs before implementation or activation. Existing ADR-002, ADR-003, ADR-016 and platform contract lock remain binding.
- Core decides; Runtime is the sole governed command ingress; Data persists canonical truth. Satellites are authenticated clients/adapters, never alternative authorization authorities.
- Use existing tenant, actor, run, execution and approval identifiers and pinned contracts. Never trust client-asserted tenant or role. Fail closed on missing/stale authority; no public inference for protected data.
- No production activation, migration, remote execution, or credential changes are authorized by this document.
- Shared proposal: https://github.com/Ceoloo/aion-docs/blob/architecture/sovereign-platform-consolidation/architecture/agent-platform-consolidation.md
