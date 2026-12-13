# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately through **GitHub Security Advisories** (`Security` tab -> `Report a vulnerability`) on `ZeleMate/glade`. Do not open public GitHub issues for suspected security flaws, secret exposure, or sandbox escapes.

## Security Architecture Posture

Glade is designed around defense-in-depth for autonomous, always-on agents:

- **Sandboxed Runners:** Agent tool execution runs inside isolated cloud or local **Runners** with deny-by-default network egress and least-privilege filesystem boundaries.
- **Credential-Injecting Proxy:** API keys, OAuth tokens, and sensitive credentials stay outside agent environments and are injected only at authorized proxy boundaries.
- **Deterministic Enforcement Outside the LLM:** Token, cost, wall-clock, and loop circuit breakers—as well as **Gates** for high-risk actions—are enforced deterministically by the **Control Plane**.
- **Sanctioned BYOS Interfaces Only:** Subscription harness integrations use official CLI, ACP, or OAuth flows only—never unofficial token extraction or Terms-of-Service workarounds.
- **OWASP Alignment:** Threat modeling and evaluations target the OWASP Top 10 for LLM Applications and OWASP Agentic AI Top 10 (`ASI01`–`ASI10`).
