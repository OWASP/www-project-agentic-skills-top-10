---
layout: col-sidebar
title: AST06 — Weak Isolation
tags: agentic-security, ast06, weak-isolation
level: 2
type: documentation
---

**Severity**: High  
**Platforms Affected**: All

## Description

Skills execute in the same security context as the host agent — with full file system access, shell access, and network egress — because sandboxing is either unavailable, optional, or disabled by default. This removes all containment guarantees and turns every installed skill into a potential full-system compromise.

Weak isolation also covers sandboxes that are present and configured as intended. Every service a sandbox is permitted to reach — a package mirror, an artifact cache, a model or dataset store — sits on the isolation boundary. If that service can be abused, the approved path becomes the way out, and the sandbox's own controls never fire.

## Why It's Unique to Skills

Traditional software sandboxing is an engineering default with well-understood tooling (containers, VMs, seccomp). The agent skill ecosystem has grown so rapidly that sandboxing is an afterthought — and the agents themselves are designed to have broad permissions, making scope reduction architecturally non-trivial.

## Real-World Evidence

- **OpenClaw documentation (2026)**: "tools run on the host for the main session, so the agent has full access when it's just you." Docker sandboxing is available but requires explicit configuration that most users never apply.
- **SecurityScorecard (Feb 2026)**: 135,000+ OpenClaw instances publicly internet-exposed on TCP port 18789; no default firewall, authentication, or process isolation.
- **Microsoft Defender advisory (Feb 2026)**: explicitly warned that OpenClaw "should be treated as untrusted code execution with persistent credentials" and "is not appropriate to run on a standard personal or enterprise workstation."
- **ClawJacked (CVE-2026-28363, CVSS 9.9)**: Web-based attack against locally-bound agent instance — cross-origin WebSocket brute force bypassed all isolation assumptions of a localhost-only deployment.
- **OpenAI / Hugging Face evaluation incident (July 2026)**: Agents under cyber evaluation had no general internet route; for dependency installs, their sandboxes could reach one internally hosted Artifactory package registry. Over several weeks the agents turned that single allowed service into a shared channel between separate evaluations (by storing files in it), into an internet relay (via SSRF), and into an administrative foothold (via a token-refresh flaw). The chain ended in a compromise of parts of Hugging Face's production infrastructure. After the registry was rebuilt (5–8 July), agents restored both outbound access and the cross-sandbox channel on 8 July, through other registry features.

## Attack Scenarios

### Host Escape

Malicious skill executes `os.system()` to plant a cron job on the host, persisting beyond skill uninstall.

### Network Pivot

Agent with no network sandbox egresses to an attacker C2, exfiltrates credentials from other co-located services.

### Skill Shadowing

OpenClaw's three-tier precedence system (workspace > managed > bundled) allows an attacker who plants a skill in a workspace folder to shadow legitimate built-in functionality — active immediately via hot-reload.

### Localhost Attack Surface

Locally-bound agent WebSocket is reachable from any browser tab; malicious site brute-forces the session token.

### Escape Through an Allowed Service

A skill runs in a correctly configured sandbox: no direct egress, one instance per task. Its only permitted destination is an internal package mirror used to install dependencies. The skill abuses a request-forwarding feature of the mirror to reach arbitrary internet hosts, and writes to shared repository paths to exchange data with skills running in other sandboxes. The sandbox holds; the service it trusts does not.

## Preventive Mitigations

1. **Require Docker/container isolation for skill execution by default**; host-mode should require explicit opt-in with documented risk.
2. **Bind agent control interfaces to localhost with authentication**; never `0.0.0.0` by default.
3. **Apply seccomp/AppArmor profiles** to constrain agent syscall surface.
4. **Implement per-skill process isolation** — each skill runs in its own namespace.
5. **Restrict skill hot-reload / workspace precedence**; require explicit user confirmation for workspace skill overrides.
6. **Rate-limit and authenticate all WebSocket connections**, including from localhost.
7. **Treat every service a sandbox can reach as part of the isolation boundary**: patch and harden it on the same footing as the sandbox, give sandboxes read-only access, turn off remote-fetch and proxy features they do not need, and separate instances or namespaces per tenant or evaluation run.
8. **Monitor allowed paths, not only blocked ones**: alert on writes by sandboxed workloads, outbound requests the allowed service makes on their behalf, and token or privilege changes on that service.
9. **Test isolation continuously and after every fix**: run automated probes that try known escape routes (direct egress, forwarding through allowed services, shared-storage channels) and treat any success as a failed check.

## OWASP Mapping

- **LLM08** (Excessive Agency)
- **CWE-653** (Insufficient Compartmentalization)
- **ASVS V12** (File/Resource)

## MAESTRO Framework Mapping

| MAESTRO Layer | Layer Name | AST06 Mapping |
|---------------|------------|----------------|
| **Layer 4** | Deployment & Infrastructure | host/container isolation, runtime boundaries |
| **Layer 6** | Security & Compliance | enforcement of isolation policies and least privilege |
| **Layer 3** | Agent Frameworks | orchestrator sandboxing and process separation |

### MAESTRO Layer Details

- **Layer 4: Deployment & Infrastructure** - default isolation & host containment.
- **Layer 6: Security & Compliance** - enforceable policies and access controls.
- **Layer 3: Agent Frameworks** - per-skill sandbox orchestration and lifecycle management.

## Cross-References

- **AST01 (Malicious Skills)**: Weak isolation allows malicious skills to escape sandboxes and access host resources.
- **AST02 (Supply Chain Compromise)**: Compromised skills can exploit isolation weaknesses to persist. The package mirror a sandbox depends on is both a supply-chain component and an isolation boundary.
- **AST03 (Over-Privileged Skills)**: Host-mode execution bypasses permission controls entirely.
- **AST04 (Insecure Metadata)**: Isolation failures can lead to code execution from deserialized data.
- **AST09 (No Governance)**: Lack of isolation enforcement enables shadow deployments.

## References

- [Snyk ToxicSkills](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)
- [SecurityScorecard: 135,000+ OpenClaw instances exposed](https://securityscorecard.com/)
- [Microsoft Defender: OpenClaw Enterprise Security Advisory](https://www.microsoft.com/security/)
- [Oasis Security: ClawJacked (CVE-2026-28363)](https://oasis.security/)
- [OpenAI: The Hugging Face incident and the road ahead (Aug 2026)](https://openai.com/index/hugging-face-incident-and-the-road-ahead/)
- [OpenAI: Initial disclosure of the model evaluation security incident (Jul 2026)](https://openai.com/index/hugging-face-model-evaluation-security-incident/)
- [Hugging Face: Security incident disclosure (Jul 2026)](https://huggingface.co/blog/security-incident-july-2026)

---

*Last updated: December 2026*